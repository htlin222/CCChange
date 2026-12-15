---
title: "2.1.347：五個 breaking change，`CLAUDE_CONFIG_DIR` 一設就不讀 `~/.claude`"
description: "347 一次帶了五條標記 breaking 的變更。打得最痛的是 allow rule 和全域 CLAUDE.md 這兩條，而 xargs 那條在執行檔裡涵蓋的指令比 changelog 點名的寬得多。"
published: 2026-12-15
category: "Changelog"
tags: ["claude-code", "changelog", "permissions", "ci", "breaking-change"]
annotation: "一條 allow rule 配 xargs，過去等於預先批准"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 2.1.347，12-14 17:01 UTC 發的，距這篇 7.3 小時 |
| 標記 breaking 的條目 | 五條 |
| `CLAUDE_CONFIG_DIR` | 設了就不再載入 `~/.claude` 的 instructions，要留著得自己 import 回來 |
| `xargs` | `Bash(rm *)`、`Bash(sed *)` 不再涵蓋 `xargs` 轉手跑的同一條指令，改成問你，`claude -p` 下直接拒絕 |
| Agent SDK 和 GitHub Actions | 帶 `$` 或中括號的唯讀指令，現在要 app 的權限或一條 `Bash` allow rule |
| TLS | 沒標成 CA、或被限定在別的用途的根憑證和中介憑證，一律拒絕 |
| 自架 runner | `--nested-model-access` 配 server-managed settings 時，裡面起的舊版 Claude Code 會被擋下來 |
| 新的 `rm` 檢查 | macOS、Linux、WSL 擋掉砍家目錄、整顆磁碟和頂層系統目錄，腳本裡也擋 |
| `$N` 接在大寫後面 | `ID$1` 這種保持原樣，要取值改寫成 `$ARGUMENTS[1]` |
| npm 和原生 `stable` | 兩邊都還是 2.1.345，`latest` 兩邊都是 347，原生 `next` 的檔案仍然回 404 |

其餘的 `/eval-builder`、`/desktop`、MCP task 擴到 fork 和 subagent、OpenTelemetry 的重試和 IPv6，加上六十幾條修正和十九條 VS Code 的改動，都不用動設定。

## 為什麼要改

allow rule 一直有個洞：`xargs` 不帶旗標的時候會被剝掉再比對。[權限頁](https://code.claude.com/docs/en/permissions)到今天還是這樣寫（官方文件）：

> **`xargs` with no flags**: an allow rule such as `Bash(grep *)` matches `xargs grep pattern`, but not `xargs -n1 grep pattern`.

所以 `Bash(rm *)` 放進 allow，`find . -name '*.log' | xargs rm` 就是預先批准過的。347 之後，有一串指令不再適用這個剝除。

執行檔裡的那串指令比 changelog 寫的寬。changelog 只點名 `rm` 和 `sed`，實際的比對規則是這樣（本機實測）：

```
(?:\bxargs\b|(?:^|\s)-(?:exec|ok)(?:dir)?\b)[^;&|\n]*\b(?:rm|git\s+(?:push|branch|reset|clean|checkout)|kubectl|terraform|find|(?:ba|z|da|k|mk)?sh)\b
```

`git push`、`kubectl`、`terraform` 和各種 shell 也在裡面，而且 `find -exec` 跟 `-ok` 走的是同一條。這條規則在 2.1.346 的執行檔裡一字不差地存在，新的 `rm` 檢查那句錯誤訊息也一樣（本機實測）。所以 347 動的不是這部分的程式碼，是把閘門推上去。

`CLAUDE_CONFIG_DIR` 那條則是文件還沒跟上。[設定頁](https://code.claude.com/docs/en/settings)只說它會把 settings、session history 和 plugins 搬過去，[memory 頁](https://code.claude.com/docs/en/memory)把 `~/.claude/CLAUDE.md` 列成 User instructions，兩邊都沒提到會停（官方文件）。

## 對你的流程有什麼影響

1. 先確認這個變數：

   ```bash
   echo "${CLAUDE_CONFIG_DIR:-(unset)}"
   ```

   沒值就跳過第 2 點。有值的話，全域 `CLAUDE.md` 和 `rules/` 從升上 347 的那一刻起就不載入了，而且不會有任何提示。

2. 在 `$CLAUDE_CONFIG_DIR/CLAUDE.md` 開頭補一行 `@~/.claude/CLAUDE.md`，再把 `$CLAUDE_CONFIG_DIR/rules` 連到 `~/.claude/rules`。升級後用 `/memory` 對一次路徑清單，確定兩邊都回來了。

3. 翻 `~/.claude/settings.json` 的 `permissions.allow`，找 `rm`、`sed`、`git push`、`kubectl`、`terraform`、`find` 和 shell 開頭的規則。這些指令只要是被 `xargs` 或 `find -exec` 帶起來的，現在會跳權限提示，`claude -p` 底下則是直接拒絕。補一條 `Bash(xargs rm *)` 可以讓它不再問，但我不會這樣補，那等於把剛補起來的洞再挖開一次；CI 裡真的需要就把完整那條指令寫死成一條規則。這個 repo 的 `.claude/settings.json` 不用動，裡面六條 `Bash(...)` 全是 `pnpm` 和 `git` 的唯讀操作，沒有 `xargs`（本機實測）。

4. CI 裡跑 Claude Code GitHub Actions 或 Agent SDK 的，把 workflow 裡會展開變數或用到中括號的唯讀指令挑出來，補成 allow rule。這類指令以前不需要權限就能跑。

5. 新的 `rm` 檢查不用管。它擋的是變數空掉或 `cd` 失敗之後的 `rm`，正常的刪檔不會碰到。真的被擋到的話訊息會指名是 rm check 停的，照著去追腳本本身會白費工夫。釘在 2.1.346 的 pipeline 別假設自己還在舊行為上，那條檢查的程式碼 346 就有了，先實跑一次。

6. 用公司憑證的機器升級前先確認根憑證和中介憑證都標了 CA、而且沒被限定在別的用途。這條踩到不會降級，是直接連不上。

7. 跟著 `stable` 的機器今天不用管，npm 和原生兩條 `stable` 都停在 2.1.345。`.claude/skills` 和 commands 也不用動，裡面沒有 `ID$1` 那種接在大寫後面的 `$N`（本機實測）。

*版號、發版時間和 dist-tag 來自 npm registry，三條原生通道的值來自 `downloads.claude.ai/claude-code-releases`。breaking 條目的措辭引自 `raw.githubusercontent.com` 上的 CHANGELOG。xargs 剝除規則和 `~/.claude/CLAUDE.md` 的定位引自權限頁、設定頁和 memory 頁（官方文件）。比對規則與 `rm` 檢查訊息在 346／347 的存在，來自本次用 `npm pack` 取兩版 linux-x64 執行檔後跑 `strings` 比對（本機實測）。本次 `api.github.com` 回 403，沒有取得 repo 的 `pushed_at`。*
