---
title: "2.1.333：--allowedTools 的清單吃掉 prompt 時會中止啟動，/code-review 開始讀 REVIEW.md"
description: "268 條的一版。會咬到自動化的是命令列那條：prompt 被 variadic 吃掉時，現在整個不開機。另外本機 /code-review 開始讀預設分支的 REVIEW.md，而官方文件還寫著它不讀。"
published: 2026-12-01
category: "Changelog"
tags: ["claude-code", "changelog", "cli", "automation", "code-review", "hooks"]
annotation: "文件兩種寫法並存，卻沒有一句講 prompt 該放在 flag 的哪一邊"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.333 | 11-30 19:04 UTC 上 npm，我查的時候過了 5.1 小時。離 2.1.332 隔 141.0 小時 |
| 規模 | changelog 268 條，其中 78 條是 VS Code 面板。332 是 150 條 |
| `--allowedTools` `--tools` | 清單裡有一個值看起來是 prompt 而不是工具名，啟動直接中止 |
| `/code-review` | 改讀 repo 預設分支根目錄的 `REVIEW.md`。332 的執行檔裡這條路只給雲端 PR 審查 |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | 同一個變數多管一件事：背景 rewake 連續喚醒滿 8 次，輸出押到下一輪 |
| compaction | 壓縮完不再把上傳的檔案、下載、存下來的工具結果重新附上 |
| mods | `$.*` 一整批新增。`/compact` 的輸出改走 `compaction` 這道門，原本比對 `command` 的 mod 會壞 |
| dist-tags | `latest` 和 `next` 都是 2.1.333，`stable` 從 2.1.326 跳到 2.1.330 |

`anthropics/claude-code` 的 `pushed_at` 還是拿不到，容器的 egress 讓 GitHub API 回 403。時間全部來自 npm registry。

## 為什麼要改

`--allowedTools` 在 commander 裡宣告成 `<tools...>`，會一路吃掉後面的裸參數。`claude -p --allowedTools Read Edit "寫今天這篇"` 的 prompt 就變成清單的第三項，然後 session 這樣跑完，沒有 prompt。

[CLI reference](https://code.claude.com/docs/en/cli-reference) 給 `--allowedTools` 的範例到今天還是空白分隔：

> `"Bash(git log *)" "Bash(git diff *)" "Read"`

同一張表裡 `--tools` 的範例卻是 `"Bash,Edit,Read"`。兩種寫法並存，而文件沒有一句講 prompt 該放在 flag 的哪一邊。

2.1.326 補過這件事的一半。清單在逗號那裡斷掉會印一行警告，key 叫 `cut-tool-list`，那支函式在 333 裡一個字都沒變（本機實測）。333 補的是另外一半：多了一支掃 argv 的檢查，認的三個 flag 正好是 `--allowedTools`、`--allowed-tools`、`--tools`。它看的是值裡有沒有空白或中文、像不像路徑、項目開頭有沒有大寫。中了就中止啟動：

> `"寫今天這篇" was read as a value of --allowedTools, not as a prompt`
> `put a prompt before --allowedTools or after --`

這支檢查在 2.1.332 的執行檔裡零次（本機實測）。帶括號的規則和純工具名都過得去，`Bash(git log *)` 在它眼裡還是一條規則；會中的是那個像句子的值。

`REVIEW.md` 是另一種落差。[本機 /code-review 的文件](https://code.claude.com/docs/en/code-review-local)現在還寫著：

> the review follows your `CLAUDE.md`, including in a non-interactive `-p` run. It doesn't read `REVIEW.md`.

333 的執行檔裡那條路已經在了，而且讀的是預設分支，不是工作目錄。工作目錄和 diff 裡的副本被當成受審的程式碼，不是指令。

## 對你的流程有什麼影響

1. 把傳 `--allowedTools` 或 `--tools` 的呼叫翻一遍。prompt 移到 flag 前面，或放在 `--` 後面，兩種都能讓新的檢查放手。純工具名的清單不用改。
2. 這個 repo 不用動。`.claude/settings.json` 25 條 allow、4 條 deny，權限一條都沒從命令列進去，整個 repo 也搜不到 `claude -p`。
3. `REVIEW.md` 要合進 `main` 才算，放在出刊分支上沒有用。這個分法我覺得是對的：審查規則如果能從被審的分支改，就不算規則。
4. 寫 `REVIEW.md` 的時候開另一支 PR。它不在 `src/content/` 底下，混進講義那支會卡住等人審。
5. 跑審查那台先確認有載 project settings、資料夾也是信任的。少一個條件它就不跟，只在結果裡回一句沒跟的理由，不會中斷審查。
6. `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 調過的話回去看一眼。它原本只管 Stop/SubagentStop 擋回合，現在同一個數字也是背景 rewake 的連續喚醒上限，預設 8。一個變數管兩件事，我不會為了一支 Stop hook 去動它。
7. 長 session 裡別再假設壓縮後上傳的檔案還在。要用就讓它重讀一次。
8. 升。這版大半在修記憶體、CPU 和卡住，會動到既有設定的只有命令列那條，而它從印警告變成不開機。
9. `stable` 那台停在 2.1.330，以上都沒有。
