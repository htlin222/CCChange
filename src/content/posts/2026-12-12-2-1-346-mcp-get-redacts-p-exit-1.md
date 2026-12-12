---
title: "2.1.346：`claude mcp get` 開始遮密鑰，`claude -p` 失敗時退出碼變 1"
description: "83 條的大包，裡面有三條會讓既有腳本安靜改行為：slash command 的 shell 步驟失敗時 claude -p 從退 0 變退 1、claude mcp get 的密鑰值變成 [REDACTED]、失敗的 turn 開始帶 error 的 span status。"
published: 2026-12-12
category: "Changelog"
tags: ["claude-code", "changelog", "mcp", "otel", "sandbox", "ci"]
annotation: "退出碼變了，錯誤訊息一個字沒改"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.346 | 12-11 18:45 UTC 上 npm 的 `next`，我查的時候過了 5.4 小時 |
| 原生 `latest` | 已經指到 346，桌機今天會自己爬上去 |
| npm `latest` | 還停在 12-09 的 2.1.341，`engines.node` 也還是 `>=22.0.0` |
| 改動量 | 83 條。16 條只影響 VS Code、5 條只影響 self-hosted runner，剩下 62 條裡有 44 條是 Fixed |
| `claude -p "/cmd"` | slash command 的 `` !`…` `` 步驟失敗時，341 退 0，346 退 1 |
| `claude mcp get` | 密鑰類的 header 和 env 值印成 `[REDACTED]`，341 印明文 |
| 遮罩判準 | 看變數名字。`TOKEN`、`PASSWORD`、`API_KEY`、`ACCESS_TOKEN`、`BEARER`、`PRIVATE_KEY`、`SESSION_COOKIE`、`CONNECTION_STRING`、`SIGNING_SECRET` 會遮；`Authorization`、`Cookie`、`X-Api-Key`、`X-Auth-Token`、`X-Gitlab-Token` 也會 |
| 遮不到的 | 單獨的 `KEY`、`PAT`、`GITHUB_PAT`、`DB_DSN`、`AUTH_DIR` 照樣明文 |
| `.mcp.json` | 檔案本身沒動，值還是明文躺在那裡 |
| 沙箱 | macOS 和 Linux 都開始把 Claude Code 自己的程式鎖成唯讀 |
| OTel turn span | 失敗的 turn 的 status 從 `UNSET` 變 `error` |
| `gen_ai.request.*` | span 多了 `temperature`、`max_tokens`、`top_p`、`stream`、`reasoning.level`，加上 `gen_ai.output.type`，六個字串在 341 都還是 0 |
| `OTEL_LOG_SYSTEM_PROMPTS` | 新變數，預設關，341 的執行檔裡這個字串一次都找不到 |
| `sandbox.allowNewRepositories` | 只有 macOS，開了之後沙箱裡的指令才能 clone 或建 repo |
| `cc_entrypoint` | 經 gateway 的 `metadata.user_id` 多帶 app 名稱，不過這個字串 341 就有了 |

VS Code 那 16 條裡有一條跟你有關，session 搜尋以前找不到兩個字的中日韓詞，現在找得到。另外背景 MCP 工具回傳超過 50,000 字元的結果改成落檔，不再整包吃掉 context。

## 為什麼要改

`claude mcp get` 印明文這件事社群從 3 月報到 8 月，至少六張票，其中一張還被結成不予處理（社群）。346 補的就是它。

補法是比對變數名字，不看值長什麼樣。好處是不會誤遮，`KEYBOARD_LAYOUT` 和 `MONKEY_MODE` 名字裡都有 key，兩個都原樣印出來（本機實測）。代價是漏網的也照這個規則走，`GITHUB_PAT` 就這樣印在你的 scrollback 裡。

OTel 那條得自己去看一眼，因為[監控那頁](https://code.claude.com/docs/en/monitoring-usage)寫的還是舊行為（官方文件）：

> The `llm_request`, `tool.execution`, and `hook` spans set OpenTelemetry status `ERROR` when they record a failure; the other spans always end with status `UNSET`.

turn 的根 span 就是那句話裡的 other spans。346 之後它失敗時帶 error，所以同一個失敗的 turn 在你的儀表板上會多算一筆。

## 對你的流程有什麼影響

1. 先把 CI 裡那幾條 `claude -p "/something"` 跑一次。341 在 slash command 的 shell 步驟失敗時照樣退 0，下游當成功收下；346 退 1。兩版印的 `Shell command failed for pattern` 一字不差，差的只有退出碼（本機實測）。修對了，不過你要是有 pipeline 靠那個 0 活著，今天就會紅。
2. 拿 `claude mcp get` 撈 token 的腳本會收到 `[REDACTED]`。改成直接讀 `.mcp.json`。
3. 遮罩別當安全措施用。它認名字，不認值，`GITHUB_PAT=` 和 `KEY=` 原封不動印出來。
4. `.mcp.json` 裡的明文沒動。project scope 那份如果進了 git，346 一點都沒幫到你，該做的還是把值換成 `${VAR}`。
5. OTel 的告警規則去看一遍，特別是拿 span status 數錯誤率那種。
6. `OTEL_LOG_SYSTEM_PROMPTS` 不要開，它會把你 append 的 system prompt 整段送進 collector。預設是關的，維持原樣。
7. 有哪個專案的 `package.json` 裝了 Claude Code 或 Agent SDK，`npm ci` 要挪到沙箱外面跑。沙箱現在把自己的程式鎖唯讀了，macOS 和 Linux 都算。
8. `sandbox.allowNewRepositories` 只有 macOS。Linux 和 WSL2 不用管。
9. npm 機器跟原生機器今天不同版。原生 `latest` 是 346，npm `latest` 還是 341，中間只隔 345 一顆（342 到 344 沒發出來）。要對齊就指名 `@2.1.346`，別留 `@latest`。

*版號與發版時間來自 npm registry，`latest` / `stable` / `next` 三條原生通道的值來自 `downloads.claude.ai/claude-code-releases`。span status 的引文出自監控頁（官方文件），該頁尚未更新。退出碼、遮罩範圍與各字串在 341 / 345 / 346 的出現次數，來自本次用 `npm pack` 取三版 linux-x64 執行檔後比對 `strings`，並實際執行 `claude mcp get`、`claude -p` 各版（本機實測）。`claude purge` 那條因為容器裡是 root，權限擋不住，沒驗出來。社群那幾張票來自第三方的 issue 索引站，本次連不上 `api.github.com`，沒能回官方 repo 核對票號，repo 的 `pushed_at` 也沒有取得。*
