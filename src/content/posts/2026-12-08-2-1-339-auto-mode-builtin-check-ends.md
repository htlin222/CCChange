---
title: "2.1.339：auto mode 的內建安全檢查要收了，改 tool input 的 hook 先中槍"
description: "123 條的一版。在倒數的是 auto mode 自己發 classifier 請求那條路。今天就會咬到你的是改 tool input 的 PreToolUse hook，那個拒絕在 2.1.337 的執行檔裡就有了。"
published: 2026-12-08
category: "Changelog"
tags: ["claude-code", "changelog", "auto-mode", "hooks", "remote-control", "automation"]
annotation: "警告是新的，拒絕不是"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.339 | 12-07 19:41 UTC 上 npm，我查的時候過了 4.4 小時。離 2.1.337 隔 3.1 天，2.1.338 沒公開發 |
| dist-tags | `next` 是 2.1.339，`latest` 還在 2.1.337，`stable` 還停在 2.1.332 |
| 規模 | 123 條，其中 42 條 VS Code、7 條雲端。337 是 120 條 |
| auto mode 內建檢查 | 多了一句「即將結束」的警告。直連 Anthropic 或走 gateway、又拿不到伺服器端檢查的 session 會看到 |
| 改 tool input 的 hook | 內建檢查收掉以後，被 hook 改過的動作會先被拒一次，Claude 得帶著那個修改重送 |
| Remote Control | 預設不再自己開，終端機先問一次。`remoteControlAtStartup` 只剩 MDM 和 `managed-settings.json` 開得動 |
| `disableRemoteControl` | 讀法改了。要把 RC 弄回來得去設定檔把 `disableRemoteControl: true` 刪掉 |
| 帶單位的數字環境變數 | `64k` 現在真的是 64000；`60s` 這種帶時間單位的直接忽略，不再讀成 60 |
| 排程任務 | resume 或重啟後漏跑一次、還有 `*/11` 和 `*/55` 分鐘排程會多跑，都修了 |
| `/btw` | 隔一陣子再用不會讓整段對話重新計費了，它現在吃 `promptCacheTtl`，不是 `subagentPromptCacheTtl` |
| 執行檔 | 全平台改成預先編譯，忽略 `BUN_INSPECT` 和大部分 `BUN_OPTIONS`，Linux 和 macOS 要 stack limit 至少 540 KB |

剩下的大半是 VS Code 面板和各家 gateway 的重試，單人帳號碰不到。

## 為什麼要改

auto mode 的檢查一直有兩條路走。一條是 Claude Code 自己發 classifier 請求，另一條是把要審的動作掛在 session 本來就要發的 model request 上，讓伺服器一起審。[permission-modes 那頁](https://code.claude.com/docs/en/permission-modes)講的是後者：

> In auto mode, Claude Code can ask the server to check the actions that the decision order sends for review, as part of the session's model requests, in place of sending its own classifier requests.

要收的是前面那條。它每次都得自己花一輪請求，而且在某些帳號上那輪是算錢的。

伺服器那條也有自己的問題。anthropics/claude-code#97854 還開著，標題就是伺服器端 classifier 間歇性不給判決，回報的人連 `echo ok` 都被擋掉，說 read-only 工具還能動、其他全停（社群）。11-20 有 maintainer 把另外五支併進去當追蹤單，到今天沒有官方回覆。

那句警告本身，文件也還沒跟上。permission-modes 搜不到內建檢查要結束這件事。

## 對你的流程有什麼影響

1. 先跑 `/status`，看 `Auto mode server` 那一行。`Enabled` 表示你已經在伺服器那條路上，這次的倒數跟你無關；`Disabled` 才是要收掉的那條。
2. 有 PreToolUse hook 在改 tool input 的，現在就去看，別等倒數。`a hook changed this call's input after auto mode reviewed it` 這句在 2.1.337 的執行檔裡就有了，339 只是補上警告（二進位比對）。走伺服器審的 session 今天就會踩到。
3. 只會 allow 或 deny 的 hook 不用管。那句警告自己寫了 `Hooks that only allow or block actions aren't affected`（二進位比對）。
4. 警告上的日期不要照抄去排工作。執行檔裡那句是 `Auto mode's built-in safety check ends by `，日期是跑的時候才從伺服器填進去，二進位本身沒有寫死任何一天（二進位比對）。
5. 直連 Anthropic 又想現在就換過去，設 `CLAUDE_CODE_AUTO_MODE_SERVER=1`。文件寫它要 2.1.281 以上，而且 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 會壓過它（官方文件）。看完第 2 點再設，不然你是把 hook 那個拒絕提前打開。
6. 翻一下 `settings.json` 的 `env`，看有沒有寫成 `64k`、`60s` 這種帶單位的值。`64k` 以前讀成 64，現在是 64000；`60s` 以前讀成 60，現在整個忽略。兩種寫法吃到的值都變了，而你不會收到任何通知。
7. 排程任務的 cron 落在 `*/11` 或 `*/55` 的話，之前會多跑幾次。這個 repo 的每日出刊就是排程在跑，分鐘欄位順手確認一下。
8. `disableRemoteControl: true` 還留在設定檔裡的話，RC 現在是關的，而且要刪掉它才回得來。終端機改成開機問一次，`Turn on Remote Control?` 和 `Keep Remote Control on?` 兩個對話框 337 沒有、339 才有（二進位比對）。
9. 容器或 CI 裡要升的先量 stack limit。預先編譯的執行檔在 Linux 和 macOS 要 540 KB 以上，Linux 另外在 `vm.overcommit_memory=2` 可能根本起不來，`ulimit -d` 低於 7 GB 的某些值也一樣。`BUN_OPTIONS` 有在用的會失效。
10. 這版在 `next`，`latest` 還是 337。auto mode 是倒數不是今天壞，但第 2 點今天就該看。這個 repo 本身不用動。

*版號、發版時間與 dist-tags 來自 npm registry，條目數是本次抓下來的 CHANGELOG.md 數的。permission-modes 的引文，以及該頁搜不到內建檢查要結束這件事，來自 code.claude.com（官方文件）。issue #97854 的狀態與引述來自 GitHub（社群）。標「二進位比對」的每一項，來自本次用 npm pack 下載並比對 2.1.337 與 2.1.339 兩版 linux-x64 執行檔的字串；這次只做字串比對，沒有實際執行那兩個執行檔。`pushed_at` 一樣拿不到，容器的 egress 讓 GitHub API 回 403。*
