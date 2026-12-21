---
title: "沒有新版：2.1.353 的 find 攔截只住在 Bash 的殼裡，腳本裡那支照跑"
description: "353 發出來 55 小時沒有下一包，停頓橫跨週五到週日，不是什麼訊號。要改的是昨天給的範圍：find 的攔截是一個沒有 export 的 shell 函式，子行程完全碰不到。"
published: 2026-12-21
category: "Changelog"
tags: ["claude-code", "changelog", "bash", "hooks", "settings"]
annotation: "doctor 讀你的 settings，但不看 hook 欄位的值"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.353，12-18 17:37 UTC 發的，距這篇 55 小時 |
| 週末發版 | 近 90 天的 26 個週末日裡只有 3 天發過東西，週間 64 天裡有 10 天空著 |
| 近 90 天最長空窗 | 141 小時，卡在 2.1.332 和 2.1.333 之間，也就是感恩節那週 |
| `stable` | 還是 2.1.352，一天下來沒動。那一版現在 81 小時大 |
| `find` 攔截在哪一層 | Bash 工具那個 shell 裡的函式。執行檔的 shell 片段只有 `rm` 帶 `export -f` |
| 什麼會中 | 參數串裡 `-prune` 和 `-delete` 兩個完整的字同時出現就擋，順序不管，拆成兩組括號也擋 |
| `claude doctor` | 讀得到 `settings.json`，JSON 壞了會講，hook 欄位的值不驗 |
| `tools-reference` 文件 | 91 KB 裡找不到 prune 或 delete |

353 那 140 條沒有補發，也沒有撤回。

## 為什麼要改

停兩天半不用解讀。發版一向集中在週間，近 90 天的週末只有三天出過東西，上個月感恩節那週直接空了 141 小時。353 現在還掛在 npm 的 `latest` 和 `next`，GCS 的 `latest` 也回 2.1.353。沒有 354。

`stable` 反而是今天該看一眼的。[setup 頁](https://code.claude.com/docs/en/setup)這樣寫（官方文件）：

> `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

它在 2.1.352 上坐了 81 小時，而 353 的 changelog 把那一版寫成兩條 regression 的來源。昨天那篇的描述今天一字沒變。

至於 `find` 那條為什麼不走權限規則。`-delete` 在 GNU find 裡自帶 `-depth`，會先走進每個資料夾再回頭處理，`-prune` 來不及生效，你以為跳過的目錄照刪。問題出在 find 自己的語意，不在哪個指令危不危險，allow/deny 那層擋不乾淨。所以他們塞了一個同名的 shell 函式進去。[tools-reference](https://code.claude.com/docs/en/tools-reference) 到今天還沒提這件事。

## 對你的流程有什麼影響

1. 昨天第一項的範圍縮小了。那個函式只活在 Bash 工具那層 shell，沒有 `export -f`，2.1.353 執行檔裡帶 `export -f` 的只有 `rm`（二進位比對）。`bash scripts/clean.sh` 開的是子行程，函式傳不過去，裡面的 `find -prune -delete` 照跑照刪。`grep -rn -- '-prune' scripts/ .github/` 還是要跑，理由換成那個寫法本來就錯，不是怕被擋。這個 repo 跑出來 0 筆。
2. 什麼會中，把條件抄進 bash 跑一次就知道（本機實測）：

   ```bash
   [[ " ${1+$*} " == *' -prune '* && " ${1+$*} " == *' -delete '* ]]
   ```

   兩個字只要都落在同一次呼叫的參數裡就 `return 2`。倒過來寫的 `find . -name '*.log' -delete -o -name node_modules -prune` 擋，拆成 `\( … -prune \) -o \( … -delete \)` 兩組也擋。`-delete` 自己出現、或 `-name '*-delete-me*'` 這種不會中。真要刪就照它給的 `-exec rm {} +` 改。
3. 補 `"onFailure": "continue"` 的時候自己盯拼字。我在 `$CLAUDE_CONFIG_DIR/settings.json` 塞了一個 `mcp_tool` hook，值寫成 `"onFailure": "bogus_value"`，2.1.353 的 `claude doctor` 一聲不吭；把 JSON 弄壞它倒是會印 `Invalid or malformed JSON`（本機實測）。拼錯等於沒寫，而沒寫就是 353 新的擋人行為。改完 `grep -o '"onFailure": *"[a-z]*"' ~/.claude/settings.json` 看一眼字串對不對。
4. 跟 `stable` 的那台還在 352，昨天列的照舊：`CLAUDE.md` 裡補 `@~/.claude/CLAUDE.md`、看 macOS 管理端有沒有把 `sandbox` 寫成非物件的值、不想待在 352 就把 `minimumVersion` 設成現在跑的版號。
5. 今天不用為了等 354 停手。真要盯就盯 `stable` 而不是 `latest`，`npm view @anthropic-ai/claude-code dist-tags --json` 一行看得完，353 什麼時候輪到 `stable`，沒有公告會通知你。
