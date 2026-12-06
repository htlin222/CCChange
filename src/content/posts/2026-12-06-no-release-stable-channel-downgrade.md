---
title: "沒有新版：stable 停在 2.1.332 第 11 天，手改設定切過去會被降版"
description: "latest 還是 2.1.337，31 小時沒動。今天值得看的是另一條通道：stable 從 11-24 就沒再往前，而手改 settings.json 切過去會把你從 337 降回 332，訊息還寫 Successfully updated。"
published: 2026-12-06
category: "Changelog"
tags: ["claude-code", "changelog", "release-channel", "autoupdates", "settings"]
annotation: "降了五版，它說更新成功"
---

## 改了什麼

沒有新版。

| 項目 | 一句話 |
| --- | --- |
| 2.1.337 | 還是 `latest`。12-04 17:10 UTC 上 npm，我查的時候過了 31.0 小時 |
| CHANGELOG | 最上面還是 337 那 120 條，沒有新的一節 |
| dist-tags | `latest` 和 `next` 都是 2.1.337，`stable` 是 2.1.332 |
| `stable` | 11-24 22:06 UTC 發的，到現在 11.1 天。文件說這條通道大概落後一週 |
| 手改成 `"stable"` | 337 會被降回 332，`claude update` 的訊息寫 `Successfully updated` |
| `minimumVersion` | 擋得住。設 2.1.337 之後它改口說 `Staying on 2.1.337` |
| `"rc"` | schema 收這個值，文件沒有它，`doctor` 把通道顯示成 `slow`，`claude update` 失敗 |

## 為什麼要改

[setup 那頁](https://code.claude.com/docs/en/setup#configure-release-channel)對 stable 的說法是：

> `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

一週是這條通道的設計值，現在是 11.1 天，中間 `latest` 走了五版。會落後是講好的，查不到落後多少才麻煩：`claude doctor` 只印你設的通道名稱，不會告訴你那個通道現在指到哪一版。

降版這件事文件自己交代了，位置在同一頁：

> With this setting, a native installation updates to the stable version even when that version is older than yours. To avoid the downgrade, also pin a minimum version.

讀起來像一行補充，跑起來是這樣（本機實測）：

```
@stable is at 2.1.332 (older than 2.1.337)…
Successfully updated from 2.1.337 to version 2.1.332
```

它沒問我，退五版也照樣講 updated。補上 `minimumVersion` 之後同一條指令換一種回答：

```
The stable channel is at 2.1.332, which is below your
minimumVersion setting (2.1.337). Staying on 2.1.337.
```

`/config` 走的是另一條路。切 stable 的時候它會多一個降版確認的步驟，選留在現在這版就順手把 `minimumVersion` 填好（本機實測）。手改檔案沒有那一步，下一次背景更新就把你帶下去了。社群那邊有人根本不是自己切的，#82194 說 npm 轉 native 的遷移自己把 `"stable"` 寫進設定檔，人什麼都沒改就降版，`/model` 裡的新模型跟著消失（社群）。

`rc` 是另一個坑，而且 332 也有，不是這幾天才壞的。settings 的 schema 收 `latest`、`stable`、`rc`，文件只寫前兩個。填 `rc` 進去，`doctor` 不當它是錯的，通道那行顯示 `slow`，然後 `claude update` 死在這裡：

```
Error: Failed to install native update
TelemetrySafeError: Invalid channel: rc. Use 'stable' or 'latest'
```

它叫你去跑 `claude doctor`，而 doctor 對這件事一個字都不會說。隨便填一個 `banana` 反而安全：doctor 立刻把它列進 Invalid settings，通道退回 `latest`（本機實測）。

## 對你的流程有什麼影響

1. 開 `~/.claude/settings.json` 看有沒有 `autoUpdatesChannel`。沒有這個鍵就是 `latest`，你手上是 337，這篇剩下的你都不用管。
2. 有，而且值是 `"stable"`、但你不記得自己寫過，那就是被遷移寫進去的。跑 `claude --version`，印出來的比 2.1.332 新，你就排在下次降版的隊伍裡了。
3. 真要跟 stable，從 `/config` → Auto-update channel 進去，別手改檔案。它會問你要不要留在現在這版，答要，`minimumVersion` 就寫好了。我自己不跟 stable，因為少掉的五版裡有 334 的壓縮窗口和 336 的分母，兩個都會改變 status line 上的數字。
4. 已經手改過的，現在把 `minimumVersion` 補成 `claude --version` 印出來的號碼。這個鍵只管更新，不管啟動；要讓低於某版的直接開不起來，那是 managed settings 的 `requiredMinimumVersion`。
5. `autoUpdatesChannel` 不要填 `rc`。它過 schema、過 doctor，只在真的要更新的時候失敗，而失敗訊息叫你跑的那支工具查不出來。
6. 停在 332 的機器，少掉的東西比版號差距看起來多。原生 1M 模型的 auto 壓縮窗口還沒降到 400K，`Interrupt` hook 事件在那顆執行檔裡一次都找不到，`used_percentage` 還在拿完整窗口當分母，auto mode 檢查不到動作時也還不會翻 `claude -p` 的退出碼，`BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` 也沒有（本機實測）。
7. 昨天那條退出碼還是今天唯一要動手的事。auto mode 底下跑 `claude -p` 的話，先看 stderr 有沒有 `[auto_mode_unchecked]`，再決定要不要設 `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR`。
8. 這個 repo 不用動。沒有 `autoUpdatesChannel`、沒有 `minimumVersion`，三支 workflow 裡 `claude` 這個字只出現在 `claude-daily` 這個 label 名字上。
9. 333 到 337 每版間隔 20 到 27 小時，現在停了 31 小時。明天還是沒有的話，這個節奏就不是常態了，到時候再看 `stable` 有沒有跟著動。

*版號、發版時間與 dist-tags 來自 npm registry，CHANGELOG 的條目數是本次抓下來數的。兩段引文來自 code.claude.com 的 setup 頁（官方文件）。標「本機實測」的每一項，都來自本次下載 2.1.332 與 2.1.337 的 linux-x64 執行檔，在隔離的 HOME 底下跑 `claude doctor` 和 `claude update` 得到的輸出。#82194 來自搜尋結果，我沒有打開那張 issue 確認現況（社群）。`pushed_at` 這次還是拿不到，容器的 egress 讓 GitHub API 回 403。*
