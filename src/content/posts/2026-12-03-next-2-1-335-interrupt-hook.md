---
title: "2.1.335 掛在 next 上：hook 多了 Interrupt，latest 還是 334"
description: "npm 的 next 走到 2.1.335，latest 沒動，changelog 也還沒有這一節。335 補了一個被要求很久的 hook 事件，按 Esc 終於會發東西出來，但它的輸出被忽略，而且你現在加進 settings 不會跑。"
published: 2026-12-03
category: "Changelog"
tags: ["claude-code", "changelog", "hooks", "release-channel", "interrupt"]
annotation: "Stop 不管 Esc，這件事官方文件自己寫了很久"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| `latest` | 還是 2.1.334，昨天那篇講 400K 的那顆 |
| npm `next` | 12-02 21:54 UTC 走到 2.1.335，我查的時候過了 2.3 小時 |
| changelog | 沒有 2.1.335 這一節，最上面還是 334 |
| `Interrupt` | 335 新增的 hook 事件，334 的執行檔裡這個字串一次都找不到 |
| 更新端點 | updater 只打 `/latest` 和 `/stable`，`/next` 回 404 |
| Claude Science | 名字在 335 第一次出現，限 Linux 5.14 以上而且要先裝 bubblewrap |

`autoUpdatesChannel` 那套東西兩版之間沒動，收的值還是 `latest`、`stable`、`rc`，沒有 `next`。

## 為什麼要改

Stop hook 不管使用者打斷。這不是隱藏行為，[hooks 文件](https://code.claude.com/docs/en/hooks)自己寫著：

> Runs when the main Claude Code agent has finished responding. Does not run if the stoppage occurred due to a user interrupt.

所以你掛在 Stop 上做收尾的事，按 Esc 之後一件都不會發生。要這個事件的 issue 開過四次，#9516、#45289、#70370、#71652 講的都是同一件事，最後都被 stale bot 關掉，沒有維護者回過（社群）。社群自己的解法是去盯鍵盤，`nightlab-agent/interrupt-hook` 就是那樣做的。

335 的 `Interrupt` 補這個洞，範圍圈得很小。它只在主對話的 turn 被打斷時發一次，工作自己繼續下去或 Claude Code 正在結束都不發，而且輸出會被忽略（本機實測）。

## 對你的流程有什麼影響

1. 先別動 `~/.claude/settings.json`。沒設 `autoUpdatesChannel` 的話你手上是 334，加 `hooks.Interrupt` 進去不會報錯，也不會跑。`claude doctor` 是唯一看得到的地方，334 把它列在 Invalid settings 底下：`Unknown hook event "Interrupt" was ignored`。同一份設定餵 335，一聲都不出。
2. 想現在試就找台測試機 `npm i -g @anthropic-ai/claude-code@next`，別讓它變成你每天在用的那顆。`claude update` 不會給你 335，`autoUpdatesChannel` 也沒有指得到 `next` 的值。
3. 接之前先看 `reason` 的四個值：`stop`、`permission_denied`、`rewind`、`other`。`rewind` 是你跳回前面某則訊息或改 prompt 也算，不是只有按 Esc。拿它當中斷次數會虛高。
4. `source` 分 `user`、`session`、`system`。SDK 程式呼叫 `interrupt()` 歸在 `user`，欄位說明直接這樣寫，所以別拿它來分人和程式。
5. 輸出被忽略，`Interrupt` 只能記錄，不能擋也不能補一段 context 回去。你 Stop hook 裡會回話的那些邏輯不能原封不動搬過來。
6. 有裝那支盯 Esc 的 mod 就先留著。等 335 真的上 `latest`、而且你的機器更新到了再拆，不然中間幾天兩邊都是空的。
7. Claude Science 不在 Linux 上就不用管。它現在上來先問三件事：作業系統是不是 Linux、核心有沒有到 5.14、`bwrap` 在不在。

*版號、發版時間與 dist-tags 來自 npm registry，`latest` 與 `stable` 兩個 channel 的值來自 `downloads.claude.ai/claude-code-releases`（官方文件）。Stop 不在打斷時執行的原文引自 hooks 參考頁（官方文件），該頁目前沒有 `Interrupt` 這個事件。`Interrupt` 的 `source`、`reason`、`via` 三個欄位和「輸出被忽略」，來自本次下載並比對 2.1.334（commit 7b0da60fc41d）與 2.1.335（commit fe3dd25ac087）的 linux-x64 執行檔，兩版各餵同一份含 `hooks.Interrupt` 的設定跑 `claude doctor`（本機實測）。四個 issue 編號和那支社群 mod 來自 web search 與 GitHub issue 頁（社群），#70370 是 stale bot 關的，不是被否決。*
