---
title: "2.1.354：opus 指到 Opus 5.6，你存的 effort 和 autocompact 配不上去"
description: "alias 解到新版號，modelSettings 那筆用舊版號當 key 的設定就落空了。effort 掉回 medium 不是預設被調低，是你的覆蓋值沒對上。另外 mcp_tool hook 兩天內第二次翻面。"
published: 2026-12-22
category: "Changelog"
tags: ["claude-code", "changelog", "models", "settings", "hooks"]
annotation: "modelSettings 的 key 是 canonical model name，不是 alias"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.354 | npm 12-21 18:16 UTC 發的，距這篇約 6 小時。`latest` 和 `next` 是它，`stable` 還在 2.1.352 |
| `opus` / `sonnet` | 指到 Opus 5.6 和 Sonnet 5.6。Pro、Max、Ultra、Team 的預設跟著換，Enterprise 留在 5.5 等管理員開 |
| 存好的 effort 和 autocompact | 配不到新版號，等於沒設。兩個指令都寫進 `modelSettings`，key 是 canonical model name |
| fast mode | 開著的話，預設到 Opus 5.6 的新 session 會留在 Opus 5.5 |
| `mcp_tool` hook | 353 的「伺服器掉線就擋人」改成重試，可能跑兩次。要它擋人得自己寫 `"onFailure": "block"` |
| `SubagentStop` 讀 structured output | 353 加的，354 撤掉 |
| `/usage` Stats | 之前 token 總數多算二到三倍，現在一個回覆算一次，你看到的數字會掉下來 |
| `CLAUDE_CODE_EXTRA_BODY` | thinking 設成 `disabled` 或 `between_tools`，Sonnet 5.6 直接報錯，標了 breaking |
| 價格 | Opus 5.6 $4/$20 per Mtok，Sonnet 5.6 $2/$10，兩個都 1M context |
| `sandbox.filesystem.ask` | 新的路徑清單，沙箱指令要碰得先問過你 |

剩下的是 Bedrock、Vertex、Foundry 三家的 region 和 quota、Enterprise 開關、ZDR 的 Covered Model，加上一長串 `claude -p` 和 subagent worktree 的修正。這個容器的 `api.github.com` 回 403，拿不到 repo 的 `pushed_at`，表格裡的時間是 npm 發佈時間。

## 為什麼要改

effort 掉回 medium 不是預設值被調低。medium 本來就是 Opus 5.5 的預設，[model-config](https://code.claude.com/docs/en/model-config) 那張表 5.5 和 5.6 都寫 medium。掉的是你自己存的那個覆蓋值。

原因在存的地方。[settings-reference](https://code.claude.com/docs/en/settings-reference) 這樣講 `modelSettings`（官方文件）：

> Claude Code writes each entry under the model's canonical name, such as `claude-opus-5-5`, and matches that model's alias, date-suffixed, `[1m]`, and recognized provider-specific IDs to the same entry.

`opus` 配得到 `claude-opus-5-5` 那筆，是因為 alias 當時解到那一版。2.1.354 把它解到 `claude-opus-5-6`，同一筆就配不上了，`effortLevel` 和 `autoCompactWindow` 一起落空。autocompact 那一節講得更白，說的是 400K 那個一次性詢問選 Keep 之後會怎樣：

> When you switch to a model version released later, you have no saved size for it.

沒有東西壞掉，是 key 沒對上。這個設計本來就要你每換一次版號重設一次，只是沒人記得住。

`mcp_tool` 那條是兩天內第二次翻面。353 讓 hook 給不出答案就擋人，354 改成重試。`"onFailure": "block"` 在 353 的執行檔裡就已經是合法值，數量一個沒動（二進位比對）。這個值以前寫不寫都一樣，現在不寫就等於放行。

## 對你的流程有什麼影響

1. 開一個新 session，`/effort` 和 `/autocompact` 各跑一次看現值，不對就重設。或者直接補 `~/.claude/settings.json`：

   ```json
   {
     "modelSettings": {
       "claude-opus-5-6": { "effortLevel": "high", "autoCompactWindow": 1000000 },
       "claude-sonnet-5-6": { "effortLevel": "high" }
     }
   }
   ```

   `claude-opus-5-5` 那筆留著，哪天用 `/model claude-opus-5-5` 退回去還要。

2. `/fast` 有開就先看一眼 `/status` 的模型那行。文件寫訂閱制「new sessions that default to Opus 5.6 can start on Opus 5.5 if you have fast mode on」，畫面不會特別提，你會以為自己在 5.6。要 5.6 就去 `/model` 挑。

3. 12-19 那篇第二項要反過來讀。補了 `"onFailure": "continue"` 的 hook 現在不擋你了，但會重試，非冪等的那種（寫檔案或打外部 API）可能跑兩次。真的在守安全檢查的，值改成 `"block"`，不然 353 那個行為已經沒了。這個欄位我暫時當成還沒定案的東西在看，三天翻兩次，下一版再翻回去我不會意外。

4. `SubagentStop` 讀 structured output 撤回了。有接的話改成 `PreToolUse` 掛在 `StructuredOutput` 上。

5. `/usage` 的歷史數字不能拿來比。之前每個回覆重複算二到三次，修好之後總數會掉，磁碟上還留著 transcript 的那幾天會回頭更正。有在記每天燒多少的話，基準線作廢，重抓一週。

6. Sonnet 這一版在終端機工作上沒有變好。Terminal-Bench 4.1 上 Opus 從 69.2% 升到 73%，Sonnet 從 68.8% 掉到 67.9%（[9to5Mac](https://9to5mac.com/2026/12/21/claude-opus-5-6-sonnet-5-6/)，發佈當天的媒體報導，不是官方數字）。同一篇說 Sonnet 5.6 在預設設定下貴大約一成，因為它多叫工具自己複查。subagent 大量跑 Sonnet 的話，這兩件事會疊起來。

7. `CLAUDE_CODE_EXTRA_BODY` 裡有 thinking 設定的先 grep 一次。`disabled` 和 `between_tools` 在 Sonnet 5.6 上是錯誤而不是忽略，拿掉，或者把 Sonnet 釘回 5.5。

8. 其他不用管。Bedrock、Vertex、Foundry 那十幾條跟單機訂閱無關；ZDR 把 Opus 5.6 列成 Covered Model，而 ZDR 只有 Enterprise 申請得到。connector 檔案傳輸那兩條寫 Added，可是 353 的執行檔裡 `connector-downloads` 就有 27 處、上下文一字不差（二進位比對），開關在伺服器和 owner 那邊，升級不會讓它冒出來。
