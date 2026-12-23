---
title: "2.1.355 和 2.1.356：兩版都只寫 bug fixes，設定面一格沒動"
description: "一天之內兩版，changelog 各一行。比對三個執行檔，telemetry 事件、環境變數、設定 key 的數量完全一樣。今天真正要處理的是 stable 還停在 2.1.352，而那一版認不得 Opus 5.6。"
published: 2026-12-23
category: "Changelog"
tags: ["claude-code", "changelog", "settings", "release-channel"]
annotation: "stable 的執行檔裡 claude-opus-5-6 出現 0 次"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.355 | npm 12-22 05:44 UTC 發的，距這篇 18 小時。changelog 全文就是 Bug fixes and reliability improvements |
| 2.1.356 | npm 12-22 18:39 UTC，距這篇 5.5 小時。同樣那一行字 |
| `latest` / `next` | 兩個都指 2.1.356 |
| `stable` | 還在 2.1.352，12-17 發的，到現在五天多 |
| 設定面 | `modelSettings`、`effortLevel`、`autoCompactWindow`、`onFailure`、`sandbox.filesystem.ask`、`disableAutoMode` 三版對下來一個都沒動（本機實測）|
| telemetry 和環境變數 | 354 到 356 之間沒有新增，也沒有移除（本機實測）|
| 356 唯一的新字串 | `This command isn't available now. Try /effort.`，而且沒有任何指令跟著被拿掉（本機實測）|
| 2.1.352 認不認得 5.6 | 不認得。`claude-opus-5-6` 這個字串在 352 的執行檔裡根本找不到（本機實測）|

這個容器的 `api.github.com` 回 403，拿不到 repo 的 `pushed_at`，表格裡的時間都是 npm 發佈時間。

## 為什麼要改

兩版隔得很近。354 發出來 11.5 小時後是 355，再過 13 小時是 356。354 是換模型預設的大版，這種節奏多半是在收尾巴。

收了什麼沒講。[changelog](https://code.claude.com/docs/en/changelog) 上 355 和 356 各一行 Bug fixes and reliability improvements，沒有細項（官方文件）。執行檔也問不出來，修 bug 動的是邏輯不是字串，我能查的只有「有沒有多出新東西」，而答案是沒有。

今天比較值得看的其實不是這兩版，是 `stable` 沒跟上。[setup](https://code.claude.com/docs/en/setup) 這樣描述這個 channel（官方文件）：

> `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

同一頁下面還有一句更直接的：

> A newly launched model can require a Claude Code version newer than the stable channel serves. To run the model now, move to the latest channel.

Opus 5.6 正好是這個情況。352 的執行檔裡搜不到 `claude-opus-5-6`，不是預設沒指過去，是那一版根本不知道有這個模型。

## 對你的流程有什麼影響

1. 直接升上去，升完不用重設任何東西。昨天提到的那幾個 key 我在三個執行檔上都查過，沒有一個動到，`modelSettings` 不會因為這兩版再落空一次。

2. 昨天那篇第一項要是還沒做，今天補還是同一份工。`/effort` 和 `/autocompact` 存在 canonical model name 底下，跟 355、356 無關，升級不會順手幫你補上。

3. 在 `stable` 的話，你沒有 Opus 5.6，`/model` 也挑不到它。要用就得換 channel，順手把版號釘住，免得切過去反而被降版：

   ```json
   {
     "autoUpdatesChannel": "latest",
     "minimumVersion": "2.1.356"
   }
   ```

   反過來說，如果你本來就打算在大改版之後躲一個禮拜，`stable` 現在正在替你做這件事，停在 5.6 之前的那一版。兩種都說得通。麻煩的是以為自己在 latest，其實在 stable。

4. 不確定自己在哪個 channel 就跑 `claude doctor`，它不用開 session。我在這個容器裡拿 2.1.356 的執行檔跑過，`Auto-update channel:` 那行會直接把答案印出來，上面幾行是版本和安裝方式（本機實測）。

5. `This command isn't available now. Try /effort.` 這句不用管。`/thinking`、`/think`、`/reasoning` 三版都還在，什麼都沒退場，多出來的只有這句提示。
