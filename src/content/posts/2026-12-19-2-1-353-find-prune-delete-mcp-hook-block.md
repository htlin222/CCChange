---
title: "2.1.353：find 的 -prune 配 -delete 會被擋，mcp_tool hook 掉線改成擋人"
description: "140 條裡真正要今天動手的有兩個：Bash 的 find 多了一層 shell 攔截，以及 mcp_tool hook 在伺服器掉線時從放行改成擋人，要自己補 onFailure 才拿得回來。"
published: 2026-12-19
category: "Changelog"
tags: ["claude-code", "changelog", "hooks", "bash", "mcp", "settings"]
annotation: "昨天那個 purge 會刪掉共用 memory 的洞，今天補上了"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 2.1.353，12-18 17:37 UTC 發，距這篇約七小時，140 條 |
| `find -prune -delete` | 同一條命令裡兩個都出現就直接拒絕，不執行，退出碼 2 |
| `mcp_tool` hook | 伺服器的連線或 session 掉了，有些情況會擋掉它守的那個動作；要放行得自己寫 `"onFailure": "continue"` |
| 三個 key 的優先序 | `disableAllHooks`、`disableSkillShellExecution`、`"skipWebFetchPreflight": false` 寫在 `~/.claude/settings.json` 開始贏過專案的 `.claude/settings.json`，但還是輸給 `settings.local.json` |
| 管理端的 `sandbox: false` | 352 那條把沙箱打開、然後擋掉所有網站的 regression，修掉了 |
| `claude purge` | 不再刪掉和名字相近的專案共用的 memory，改成留著並列出來 |
| `claude -p --output-format json` | 多了 `earlier_results`，背景工作另外開一輪時，前幾輪的答案放在這裡 |
| `sleep` 後面的工具呼叫 | 排在短 `sleep` 或 Playwright `browser_wait_for` 之後的呼叫會在等待結束前就跑掉，可能讀到舊頁面，修掉了 |
| auto mode | 開始把 `permissions.deny`、`autoMode.soft_deny`、`autoMode.hard_deny` 拿給模型看，撞牆會變少；Opus 5 上安全檢查失敗就誤拒的毛病也修了 |
| `/rewind` | 三條資料遺失：resume 進沒有 checkpoint 的對話會蓋掉上一輪改的檔，壓縮後沒重開就 rewind 會還原錯的內容 |
| MCP server 的 skills | 正式推出 |
| 原生安裝 | 2027-01-06 起，發布通道退回 2.1.353 以前的版本時不會跟著退，要退得自己 `claude install <版本>` |
| 自架 runner | 沒有 workspace trust 時，git 讀取碰到 split index 改成失敗（breaking），`git update-index --no-split-index` 解得掉 |

剩下的對你沒差。Ghostty 和 kitty 的圖片縮圖、懸停顯示網址、對話框變暗、隱藏字元印成 `U+`，這四個的開關字串 352 的執行檔裡就有了，這版只是打開（二進位比對）。雲端的 `with-network-secrets` 和排程任務失敗通知也一樣，不必為了它們升級。另有十九條 VS Code、四條螢幕閱讀器修正，以及 Opus 4.1 的退役警告（Bedrock 2027-01-08）。

## 為什麼要改

`find` 那條本來是會吃掉檔案的 bug。`-delete` 會先走進每個資料夾再刪，`-prune` 攔不住它，所以你以為跳過的目錄照刪不誤。新的做法不是權限規則。它在 Bash 的 shell 裡塞一個同名函式，命中就印這句然後 `return 2`（二進位比對，352 裡一個字都沒有）：

> find: -prune does nothing with -delete, because -delete visits each folder's contents first. Nothing was deleted. Use -exec rm {} + in place of -delete.

它跟 `grep -r`、`pkill` 那幾個早就存在的 shim 住在一起，訊息裡直接給了替代寫法。

`mcp_tool` 那條方向相反，它讓文件變成錯的。[hooks 文件](https://code.claude.com/docs/en/hooks)現在還這樣寫（官方文件）：

> On most events, when a hook fails or times out, Claude Code still carries out the action.

而「伺服器沒連上」在同一頁被歸類成 MCP failure。353 之後它在某些情況會擋人，預設從放行翻成擋人，文件說的那個放行要你自己寫 `"onFailure": "continue"` 才拿得回來。`onFailure` 的字串數兩版都是 40，所以改的是行為，沒有多出任何 key。

三個 key 的優先序倒過來也還沒進文件，[設定優先序](https://code.claude.com/docs/en/settings)那頁的例外表列了十幾個 key，這三個不在上面。

## 對你的流程有什麼影響

1. 先搜一次自己的 hook 和 script：`grep -rn -- '-prune' ~/.claude scripts/ .github/`。只要同一條 `find` 裡也帶 `-delete`，下次跑就是 exit 2，照訊息換成 `-exec rm {} +`。這件事排第一，因為它會讓原本會動的東西直接失敗。
2. `grep -rn 'mcp_tool' ~/.claude/settings.json .claude/settings.json`。有的話每一條都要自己決定：守安全檢查的留著讓它擋，只是順手通知或記 log 的補上 `"onFailure": "continue"`，不然 MCP 伺服器一掉線，你的編輯就卡在那裡。
3. 那三個 key 對你是零，這個 repo 的 `.claude/settings.json` 沒有 `disableAllHooks` 也沒有 `disableSkillShellExecution`。要記的是順序變了：以後想靠專案檔關掉自己在全域開的 hook，關不掉，得走 `settings.local.json`。
4. 昨天那篇結尾寫 `claude purge` 共用的 memory 還是會刪，今天補了。執行檔裡多出兩句 352 沒有的：「These stay, because they may belong to」和「If no other project needs them, delete them by hand.」（二進位比對）。它現在會留著並列給你看，刪不刪自己決定。昨天因此沒敢清 `my_app` 的話，今天可以清。
5. CI 裡的 `claude -p` 現在拿得到 `earlier_results`，字串從 0 變 1，確實是新的。如果你有流程靠 `--output-format json` 最後那段判成敗，而且會被背景工作切成多輪，現在不用再自己拼。沒有這種流程就不用管。
6. 不用為了雲端那幾條升級。`with-network-secrets`、排程任務的失敗通知、四個終端機開關，字串 352 就在了，開關在伺服器那邊。
7. `claude install` 的退版行為 2027-01-06 才變，記一筆就好。這版發出來七小時，社群還沒有討論可以抄。
