---
title: "2.1.337：auto mode 檢查不到的動作，會讓跑完的 claude -p 收 exit 1"
description: "120 條的一版。會咬到自動化的是結果那一層：headless run 裡有動作沒通過 auto mode 的檢查，整個 run 就被改標成 is_error、退出碼 1，即使任務做完了。"
published: 2026-12-05
category: "Changelog"
tags: ["claude-code", "changelog", "automation", "auto-mode", "hooks", "mcp"]
annotation: "run 是成功的，退出碼說它失敗"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.337 | 12-04 17:10 UTC 上 npm，我查的時候過了 7.0 小時。離 2.1.336 隔 23.0 小時 |
| dist-tags | `latest` 和 `next` 都是 2.1.337，`stable` 還停在 2.1.332 |
| 規模 | 120 條，26 條 VS Code。336 是 182 條 |
| `claude -p`、SDK | run 裡有動作沒通過 auto mode 的檢查，結果被改成 `is_error: true`，退出碼 1 |
| `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` | 新變數，把上面那條關掉。認 `1`、`true`、`yes`、`on` |
| hook 的 `mcp_server` | 多一個 `built_in`，只在 Claude Desktop 或 VS Code 擴充套件說這台是自己的時候出現 |
| `allowedMcpServers` | 不再擋內建的 `claude-artifacts`。`deniedMcpServers` 還是擋得掉 |
| `--allowedTools` | 12-01 那個清單吃掉 prompt 就不開機的 regression 修了 |
| 跑到一半的 skill | Desktop、雲端、Remote Control 可以丟到背景。frontmatter 的 `background: false` 讓它留在對話裡 |
| `/plugin install` | 吃 `git@`、`https://`、`owner/repo` 位址 |

剩下的 64 條 Fixed 大半在 VS Code 面板和各家 gateway 的登入，單人帳號碰不到。

## 為什麼要改

headless run 裡 auto mode 的分類器給不出判決，那個動作就不會跑。到 2.1.336 為止，run 照樣走完、`subtype` 照樣是 `success`、退出碼照樣 0。CI 看到綠燈，中間少做了一件事，而你得翻 transcript 才知道少了哪一件。

[errors 那頁](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)給的處置是這樣：

> Retry after a few seconds; Claude sees the same message and usually retries on its own.

這句是對著坐在終端機前面的人講的。`claude -p` 沒有那個人。

337 補的是結果那一層。被翻掉的有兩種 run：`subtype` 是 `success` 的，和停在權限檢查上的 `error_during_execution`。兩種都會多一條 error，然後標成 `is_error: true`（本機實測）：

> Auto mode could not check some actions Claude tried, so they did not run: Bash (2 calls). To run them, try again or use another permission mode. [auto_mode_unchecked]

`try again or` 這半句是有條件的，只要有一筆的 `auto_mode_unchecked` 是 `no_check_in_session` 就不印。這個 session 本來就檢查不了，重試得到的是同一個結果。

兩件事都還沒進文件。errors、env-vars、hooks、headless 四頁都搜不到 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR`，也搜不到 hook 的 `built_in`。

## 對你的流程有什麼影響

1. 先確認你有沒有在 auto mode 底下跑 `claude -p`。有的話，一個把事情做完的 run 今天也可能回 exit 1。別急著設變數，先看 stderr 那條 error 說哪個工具沒跑。
2. 要讓退出碼回到舊行為就設 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`。它認 `1`、`true`、`yes`、`on`，寫 `0` 等於沒設，錯誤照報（本機實測）。我自己不會設：舊行為是安靜地少做一件事，新行為至少會吵。
3. 包 `claude -p` 的腳本拿退出碼當「任務成功了嗎」的，它現在答的是另一個問題。要分開就讀 `--output-format json` 的 `errors`，訊息尾巴的 `[auto_mode_unchecked]` 標記認得出來。
4. 看到錯誤訊息裡沒有 `try again or`，不要重跑。那表示這個 session 沒有檢查能力，換 permission mode 才有用。
5. `--output-format stream-json` 的 SDK 呼叫有一條豁免，不會被標成失敗（本機實測）。別拿它來繞，那條是給 SDK 用的，不是給 CI 腳本用的。
6. 接 hook 讀 `built_in` 的話，千萬不要把「欄位不在」當成「不是內建的」。schema 自己寫了 `Absence means unknown: cloud sessions, most nested ones, older versions and some of the app's own servers leave it out.`（本機實測）。真要擋就連 `name` 和 `tool_name` 一起看。
7. 拿 `allowedMcpServers` 當白名單的，Artifacts 從這版起不受它管。要關還是走 `deniedMcpServers` 或 `enableArtifact: false`。那條豁免認的是名字 `claude-artifacts` 加設定的形狀，自己加一條同名的不會跟著被放行（本機實測）。
8. 有腳本靠「Claude 在等你輸入」這個通知判斷 subagent 狀態的，這版把背景 subagent 等自己指令時的通知關掉了。已經有人在追（社群，issue 還開著）。
9. 這個 repo 不用動。`.claude/settings.json` 25 條 allow、4 條 deny，沒有 hook，三支 workflow 裡也沒有任何 Claude 呼叫。
10. 升。120 條裡會動到既有設定的只有退出碼那條，而它改的是你讀結果的方式，不是 Claude 的行為。`stable` 還在 2.1.332，那台以上全部沒有。

*版號、發版時間與 dist-tags 來自 npm registry，條目數是本次抓下來的 CHANGELOG.md 數的。errors 那頁的引文，以及四頁文件都搜不到新變數和 `built_in`，來自 code.claude.com（官方文件）。文中標「本機實測」的每一項，都來自本次下載並比對兩版 linux-x64 執行檔；遙測事件 `print_unchecked_refusals_exit` 在 336 就有，新的是變數和翻退出碼那段。subagent 通知那條來自 Eden-Sun/agents-manager#2307（社群）。`pushed_at` 這次還是拿不到，容器的 egress 讓 GitHub API 回 403。*
