---
title: "2.1.349：git 唯讀指令開始問人，subagent 並行上限從 20 跳到 64"
description: "一個晚上連發三支，349 是有一百條的那支，350 和 351 的 changelog 各只有一行。真正要今天處理的是並行上限的預設值，它從 20 變成 64，而文件還寫 20。"
published: 2026-12-17
category: "Changelog"
tags: ["claude-code", "changelog", "permissions", "subagents", "sandbox", "mcp"]
annotation: "額度燒完的時候我不在場"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 2.1.349、350、351，12-16 傍晚到深夜連發三支，最後一支距這篇約 1 小時 |
| 條目 | 349 約一百條，350 和 351 的 changelog 各只有一行「Bug fixes and reliability improvements」 |
| subagent 並行上限 | 預設從 20 改成 64，記憶體 4 GB 以下是 32，`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 可以改回來 |
| `git status`／`diff`／`log` | 改成會先問，auto mode 例外，踩到的是只把 repo 裡某一層資料夾加進信任範圍的人 |
| MCP 事件訂閱 | changelog 寫 Added，348 的執行檔裡就有了，349 開的是 beta 閘門 |
| `CLAUDE_CODE_WEB_SEARCH_MODEL` | 新的，指定誰去跑網頁搜尋和寫摘要 |
| 長 `sleep` | 不再被擋，到 timeout 丟背景，`PostToolUse` 幾乎拿不到那條指令的輸出 |
| sandbox 網路 | 沒允許的網站當場失敗，問你的卡片等 turn 結束才出現 |
| sandbox 裡的 shell 啟動檔 | 在空資料夾裡跑，專案自己的 alias 和 function 不載入 |
| 347 的 heredoc regression | 超過一萬字元的 Bash 指令，因為 heredoc 裡的 commit message 提到 deny 規則裡的指令而被擋，修掉了 |
| `/web-setup` | 不再上傳雲端 session 換不了的 `gh` token，改成開連 GitHub 的網頁 |
| `stable` | 還停在 2.1.345 |

剩下的對你沒差：`/design-login` 那組指令移除，Claude Platform 變成內建 plugin（`/plugin` 關得掉），Linux 上吃光 inotify watch、害 dev server 回 `No space left on device` 的毛病修了，`cost_usd` 拆成每次重試各一筆。另有十四條 VS Code 的改動。

## 為什麼要改

git 那條是讀取範圍。`git status` 會摸到工作目錄以外的東西，而[工作目錄預設只有你啟動 Claude 的那個資料夾](https://code.claude.com/docs/en/permissions#working-directories)（官方文件）。在 repo 的子目錄裡開 session，它就跨出去了，以前不問。

MCP 事件那條反過來，官方文件比 changelog 誠實。[MCP 頁](https://code.claude.com/docs/en/mcp)寫（官方文件）：

> MCP events require Claude Code v2.1.345 or later.

`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS` 這個字串在 2.1.348 的執行檔裡就有，349 的數量一樣（本機實測）。349 開的是 Pro／Max／Ultra 的 beta 閘門，不是新功能。

並行上限則是文件沒跟上。[SDK 的 subagents 頁](https://code.claude.com/docs/en/agent-sdk/subagents#cap-subagent-depth-concurrency-and-spend)到現在還寫 `At least 20 subagents running at once`（官方文件），changelog 說 64。

## 對你的流程有什麼影響

1. 先把並行上限釘死，再做下面任何一件事。寫進 `~/.claude/settings.json`：

   ```json
   { "env": { "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "20" } }
   ```

   預設翻成 64 是說一次 session 可以有六十四支 subagent 各自打 API，全記在同一份額度上。我會釘回 20。64 跑得動，我介意的是額度燒完的時候我通常不在場。

2. 升到 2.1.351。

   ```bash
   npm i -g @anthropic-ai/claude-code@2.1.351
   ```

   知道自己在升什麼：350 和 351 在 349 之後七個半小時內接著發，兩支都只寫「Bug fixes and reliability improvements」。`stable` 還在 345，Anthropic 自己也沒把 346 以後任何一支推上去。

3. 習慣在 repo 子目錄裡開 session 的話要改。`git status`、`git diff`、`git log` 現在會問，auto mode 除外。把 repo 最上層加進信任範圍，家目錄的話啟動時帶 `--add-dir ~`。這個 repo 不受影響，`.claude/settings.json` 的 allow 裡本來就有那三條（本機實測）。

4. 有 `PostToolUse` hook 在讀指令輸出的，去看一眼。長 `sleep` 的指令不再被擋，改成到 timeout 丟背景，而丟了背景的指令傳給 hook 的輸出幾乎是空的。要回原本的行為就設 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`，代價是背景任務整個關掉。

5. MCP 事件訂閱不用接。MCP 頁上那串條件要全中：本機互動 session、Code Mode 關掉、沒有 LLM gateway、server 跑在 protocol revision 2026-07-28 上，claude.ai connector 目前不算。跟你手上那幾支不重疊，等它出 beta。

6. `CLAUDE_CODE_WEB_SEARCH_MODEL` 想玩可以，別假設它生效。執行檔裡擺著一句 `Ignoring CLAUDE_CODE_WEB_SEARCH_MODEL because`，同一區塊的理由字串有兩條：那個模型要你沒開的 usage credits，或組織的 model 設定不允許（本機實測）。它不會喊，默默換回預設。

7. 開 sandbox 的機器，shell 啟動檔改在空資料夾裡跑，專案自己的 alias 和 function 不載入了，要用的搬到 settings 的 `env`。`allowRead` 和 `allowWrite` 也順手看一下，結尾多打空格的路徑現在只開那個帶空格的名字。

8. 長的 PR 內文可以放心用了。347 和 348 會擋下超過一萬字元的 Bash 指令，只要 heredoc 裡引的字提到你 deny 或 ask 規則裡的指令。這個 repo 的 deny 有 `Bash(gh pr merge:*)`，PR 內文正好會提到它。

9. 雲端 session 兩件小事：`/web-setup` 不再上傳雲端換不了的過期 `gh` token，排程任務被取消之後也不再顯示成失敗。

*版號和 dist-tag 來自 npm registry，條目措辭引自 CHANGELOG。工作目錄範圍、MCP 事件條件清單、並行上限預設值引自 permissions 頁、MCP 頁與 SDK subagents 頁（官方文件）。`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS`、`CLAUDE_CODE_WEB_SEARCH_MODEL` 的有無與那句 ignore 訊息，來自 `npm pack` 取 348／349／351 的 linux-x64 執行檔跑 `strings` 比對（本機實測）。本次 `api.github.com` 的 repo 查詢回 403，沒取到 `pushed_at`。*
