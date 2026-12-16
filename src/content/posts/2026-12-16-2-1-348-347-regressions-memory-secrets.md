---
title: "2.1.348：347 的三個 regression 收掉，auto memory 不再幫你清密碼"
description: "348 是一包回收。347 自己帶進來的三個 regression 全修了，昨天那篇講的 xargs 和 --nested-model-access 兩條建議今天要改。另外，你請它記的密碼從今天起真的會留在磁碟上。"
published: 2026-12-16
category: "Changelog"
tags: ["claude-code", "changelog", "memory", "hooks", "permissions"]
annotation: "那份 memory 檔案的生命週期比我記得住的長"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 2.1.348，12-15 17:10 UTC 發的，距這篇約 7 小時 |
| 條目 | 104 條，其中 52 條是修正 |
| 347 帶進來的三個 regression | gateway 擋下新的 beta header 回 403、HTTP MCP server 短暫斷線後掉工具、auto mode 被 400/422 退回時重送最多 13 次 |
| auto memory 和密碼 | 你明講要它記的密碼和驗證碼不再被清掉，影響的是 341 到 346 之間開的對話 |
| `MEMORY.md` | 不再當成必須照做的指令餵給模型 |
| `gh` | 2.103 以上會被 Claude Code 登出，修掉了 |
| `UserPromptSubmit` | 輸入多了 `attachments`，列出這次 prompt 帶的圖和文件 |
| `claude -p` 的 `xargs` | 規則允許那支程式、但不允許 `xargs` 帶它時，改成直接跑那支程式 |
| `/code-review` | Opus 5.5 和 Fable 在 max effort 以下會藏起小問題 |
| 自架 runner | 四條 breaking，`--nested-model-access` 回到 2.1.346 的行為 |
| `stable` | npm 和原生都還停在 2.1.345 |

另外，auto mode 不再因為 hook 提到 `package.json` 就拒絕第一次編輯（346 的 regression），plugin marketplace 更新不再刪掉你沒推的改動，`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 開始真的生效，加上十一條 VS Code 的改動。

## 為什麼要改

347 自己就寫了那個 header 被擋要怎麼辦（官方文件）：

> Changed Bedrock, Google Cloud and Claude apps gateway requests to carry one more beta header. If a proxy refuses it, let it through, or drop them all with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`

403 回來時訊息裡就指名了是哪個 header，347 不讀它，於是整個 session 每一則都失敗。

memory 那條值得停一下。[memory 頁](https://code.claude.com/docs/en/memory)寫 auto memory 的檔案放在 `~/.claude/projects/<project>/memory/`，同一個 repo 的所有 worktree 共用一份，本機 session 預設開著（官方文件）。那一頁從頭到尾沒有一個字提到密碼或金鑰該怎麼處理。

`attachments` 是把早就在跑的東西接給 hook 看。[hooks 頁](https://code.claude.com/docs/en/hooks)說它 2.1.348 起才有，每一筆帶 `type`（`image` 或 `document`）、可能有 `media_type`，圖片還會有 `file_path`，並且特別註明一句（官方文件）：

> Files referenced by path, such as with `@`, aren't listed.

## 對你的流程有什麼影響

1. 先升級，再做下面任何一件事。

   ```bash
   npm i -g @anthropic-ai/claude-code@2.1.348
   ```

   那三個 regression 踩到任何一個都是整個 session 作廢，不是慢一點的差別。跟著 `stable` 的機器不用動，兩邊都還停在 2.1.345。

2. 升完之後，密碼就別再請它記了。348 以後你說「記住這個 token」它真的會寫進 `~/.claude/projects/<project>/memory/`，純文字，而且那份目錄是整個 repo 的 worktree 共用。我不會開這個口，不是怕它外洩，是那份檔案的生命週期比我記得住的長。整個關掉就設 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。

3. 有靠 `MEMORY.md` 擋事情的規則就搬到 `CLAUDE.md`。348 起它不再被當成指令餵進去。真的要擋的東西用 `PreToolUse` hook，memory 頁自己也是這樣寫的。

4. 查一下 `gh` 的版本：

   ```bash
   gh --version
   ```

   2.103 以上就升到 2.104 以上。舊版在 Claude Code 停掉一個正在換 token 的 `gh` 呼叫時會把你登出，Linux 上又開了 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 的更要升。這個雲端容器裡是 2.89.0，不受影響（本機實測）。

5. 昨天那條 `xargs` 的建議可以放寬。`claude -p` 和 `dontAsk` 現在遇到「規則允許這支程式、但不允許 `xargs` 帶它」會直接跑那支程式，不再整條放棄。別因此就回頭補 `Bash(xargs rm *)`。執行檔裡那條新判斷式涵蓋的前綴比 `xargs` 寬，`command`、`env`、`nice`、`nohup`、`setsid`、`stdbuf`、`time`／`timeout` 和 `find -exec` 都在內（本機實測），所以 CI 裡包 `timeout` 的指令會走到同一條。

6. `/code-review` 在 Opus 5.5 和 Fable 上（max effort 除外）會把小問題藏起來。要看就加 `--include-nits` 或 `--include-pre-existing`。

7. 自架 runner 的話，`--nested-model-access` 回到 2.1.346 的行為，昨天那條「347 會擋下裡面起的舊版」今天作廢。另外三條 breaking 都在 git 讀取上：`git ls-remote` 現在會先問，符號連結的 `.git/index` 和 `.git/objects` 直接失敗，部分 clone 可能要補一次完整 fetch。沒自架就不用管。

8. `attachments` 不急著接。`@` 帶進來的檔案不列在裡面，想靠它做附件稽核會有個洞。

9. Remote Control 要按 `/restart` 的先等等。有人在 2.1.348 上回報它會另開一個 claude.ai session、把舊的用同名封存，累積上百筆（社群，anthropics/claude-code#117570）。

*版號和 dist-tag 來自 npm registry，原生通道的值來自 `downloads.claude.ai/claude-code-releases`（`next` 仍回 404）。條目措辭引自 CHANGELOG。memory 目錄、auto memory 預設狀態和 `attachments` 欄位引自 memory 頁與 hooks 頁（官方文件）。`xargs` 前綴清單和 `gh` 比對式為 348 新增，來自 `npm pack` 取 347／348 執行檔跑 `strings` 比對（本機實測）。本次 `api.github.com` 回 403，沒取到 `pushed_at`。*
