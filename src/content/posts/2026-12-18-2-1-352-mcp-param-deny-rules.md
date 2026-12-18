---
title: "2.1.352：MCP 工具的 deny 規則可以鎖參數，settings.json 不再把它跳掉"
description: "112 條裡 56 條是 Fixed，其中三條在修前天的 349。真正要今天動手的是 MCP 參數規則：以前只有命令列的 --disallowedTools 吃得下，寫進 settings.json 會被靜默跳過。"
published: 2026-12-18
category: "Changelog"
tags: ["claude-code", "changelog", "permissions", "mcp", "sandbox", "cloud"]
annotation: "被跳掉的那條規則，doctor 裡其實一直列著"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 2.1.352，12-17 15:32 UTC 發，距這篇約 9 小時，112 條 |
| MCP 規則鎖參數 | `settings.json` 的 deny／ask 可以寫 `mcp__github__create_pull_request(repo:acme*)`，以前只有命令列的 `--disallowedTools` 吃得下 |
| `claude -p` 的回答 | 只拿到最後一段，結尾是 thinking 的時候整個是空的，修掉了 |
| 349 的 git 一直問 | 家目錄本身是 git repo 的人每次都被問，現在信任對話框會明講這件事 |
| `X=1; ls` | session 剛開時會跳權限、`-p` 下直接被拒，2.1.333 起的毛病 |
| 長 session 的 transcript | 每次壓縮都另存一份完整 tool call 清單，檔案漲到 GB 級、resume 很慢，修掉了 |
| 雲端 session | 按 Stop 之後因為有通知在排隊而自己開一輪，修掉了；跑背景建置時側欄顯示 idle 也修掉了 |
| 自己排的 wakeup | 常常被當成沒人開的 `/loop` 在跑 |
| 移除 worktree | Linux 和 WSL 上會把掛在 worktree 裡的磁碟或資料夾的檔案一起刪掉 |
| `claude purge` | 會順手清掉路徑相近的專案，清 `my-app` 連 `my_app` 一起，修掉了；兩邊共用的 memory 還是會刪 |
| `sandbox.network.allowLocalPorts` | 新的，macOS 限定，指定哪幾個 localhost 連接埠能連 |
| `CLAUDE_CONFIG_DIR` | 開頭寫 `~` 不會展開，啟動時開始警告 |
| `/code-review --stack` | 新的，一次審一整疊分支，findings 照分支分組 |
| `xaaIdp` | 實驗性的 MCP 登入整組移除，設定檔裡留著這個 key 會被叫去刪掉 |
| `stable` | 跟上 2.1.345，離 latest 還差七版 |

剩下的對你沒差：Artifact 的上限從 23 MiB 改到 32 MiB，`OTEL_LOG_TOOL_NAMES` 可以把 MCP、skill、plugin 的名字寫進 telemetry，`pluginRedirects` 讓組織把人導到自己審過的 plugin 副本，Google Cloud 上也有 `/fast` 了。另有九條 VS Code、七條雲端、兩條 Claude Tag 的改動。

## 為什麼要改

MCP 那條補的是一個你踩得到的洞。[權限文件](https://code.claude.com/docs/en/permissions#match-by-input-parameter)到現在還這樣寫（官方文件）：

> To match a parameter on an MCP tool, pass a deny rule with `--disallowedTools`. When Claude Code loads a settings file, it skips any `mcp__` rule that has parentheses.

所以要擋 `mcp__github__create_pull_request` 只對某些 repo，以前唯一的辦法是寫在命令列上。寫進 `settings.json` 不報錯，就是被跳過，然後在 `claude doctor` 的輸出裡躺著。352 的執行檔多了一句 351 沒有的提示：「Parentheses in an MCP rule work only in deny and ask rules on one tool」（本機實測）。規則只能擋不能放行，而且一條規則管一個參數。

`allowLocalPorts` 則是因為舊的那顆開關太粗。文件對 [`allowLocalBinding`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding) 的說法是「opens every localhost port to sandboxed commands」（官方文件），還特別提醒沒驗證的 localhost 服務等於幫沙箱裡的指令開後門。新的 key 讓你只開 dev server 那一個連接埠。文件還沒有這一頁。

另外半支版本是在收拾前面幾支。112 條裡 56 條是 Fixed，其中三條標著 349 的 regression，而 349 就是前天那支一百條的。`X=1; ls` 那條躺得更久，從 2.1.333 一路掛到現在。

## 對你的流程有什麼影響

1. 先升上去：`claude update`，npm 裝的話 `npm i -g @anthropic-ai/claude-code@2.1.352`。昨天寫的那條 git 讀取一直問人，你如果當時加了放行規則去壓它，現在把那條規則拿掉。
2. 挑一個會動到外面的 MCP 工具，寫一條參數規則進 `~/.claude/settings.json`：

   ```json
   {
     "permissions": {
       "ask": ["mcp__github__create_pull_request(repo:*)"]
     }
   }
   ```

   參數名得是工具 input 的第一層欄位，巢狀在物件或陣列裡的不吃。值比對的是模型送出的原字串，沒寫 `*` 就是完全相等。模型沒帶那個參數的呼叫永遠不會命中，我因此寧願寫 `ask` 不寫 `deny`：一條靠模型有沒有填欄位才生效的規則，哪天它換個寫法就安靜失效，而我會以為自己還擋著。
3. 開一次互動 session，或跑 `claude doctor`，看無效設定那一段。你以前如果試過寫這種規則，它會從被跳過變成生效，權限行為當場就不一樣。
4. `du -sh ~/.claude/projects/`。transcript 重複存 tool call 清單是修在新版，已經脹起來的舊檔案不會自己縮。
5. `grep -r xaaIdp ~/.claude/`，順便看一眼 `CLAUDE_CONFIG_DIR` 的值。前者留著會跳警告。後者如果寫在設定的 `env` 區塊裡而且開頭是 `~`，改成絕對路徑，不然每個專案會各自開一個 config 資料夾。
6. `allowLocalPorts` 和 `--stack` 不用管。前者 macOS 限定，Linux 每個沙箱指令本來就有自己的 loopback；後者要你真的在疊分支才有東西給它審。
