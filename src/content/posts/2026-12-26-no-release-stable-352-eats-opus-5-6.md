---
title: "沒有新版：2.1.352 在 `stable` 卡了八天半，照樣叫得動 Opus 5.6"
description: "2.1.358 發出來 44 小時沒有下一包。stable 還停在 12-17 的 352，後面積了六版。文件說新模型得換通道才用得到，實測 352 直接吃 --model claude-opus-5-6。"
published: 2026-12-26
category: "Changelog"
tags: ["claude-code", "changelog", "release-channel", "model", "mcp"]
annotation: "那行 unrecognized_model 只是本機的別名表不認得"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 44.4 小時 |
| packument | `time.modified` 停在 12-24 04:00 UTC，之後沒有東西推出來 |
| `stable` | 還是 2.1.352，12-17 15:32 UTC 發的，到這篇 200.6 小時。npm dist-tag 和 GCS release bucket 回同一個號 |
| 積的量 | 353 到 358 六版，全部排在 `stable` 後面 |
| 352 裡的 5.6 | `claude-opus-5-6` 和 `claude-sonnet-5-6` 兩個字串都是 0 次；358 各 3 次和 2 次（本機實測）|
| 352 跑 5.6 | `--model claude-opus-5-6` 在 stderr 印一行 `unrecognized_model`，然後照常回答，exit 0（本機實測）|
| 同一版打假模型 | `--model claude-opus-9-9` 印同一行警告，接著硬失敗，說模型不存在或你沒權限（本機實測）|
| `sandbox.filesystem.ask` | 352 裡 0 次，358 裡 1 次。這個是真的新的（本機實測）|
| 354 那串 Added | `connector-downloads` 42 比 42、`CLAUDE_CODE_HORIZONTAL_SCROLL` 1 比 1、`iTerm2` 63 比 63，352 的執行檔裡本來就有（本機實測）|
| `--strict-mcp-config` | 說明在 353 改成 Only use built-in MCP servers and those from --mcp-config，353 的 137 條裡一條都沒提（本機實測）|
| 第三方 | 搜不到 359（社群）|

`api.github.com` 對這個容器一律 403，repo 的 `pushed_at` 拿不到，表裡的時間全是 npm 發佈時間。

## 為什麼要改

[setup 頁](https://code.claude.com/docs/en/setup)這樣描述 `stable`（官方文件）：

> `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

352 現在 8.4 天，過了那個 about one week。同一頁還有一句正好講到今天的狀況：

> A newly launched model can require a Claude Code version newer than the stable channel serves. To run the model now, move to the latest channel.

352 的執行檔裡確實找不到 `claude-opus-5-6`。照文件讀下去，要用新模型就得離開這條通道。

實際上不必。352 吃下那個模型名，只往 stderr 丟一行 `unrecognized_model`，回答照常。拿真的不存在的 `claude-opus-9-9` 去打，同一行警告之後它硬失敗。解析模型名的是伺服器，那行警告只說明本機的別名表沒收錄。文件那句 move to the latest channel 寫得比實情強。

354 條列了三十幾條 Added，看起來嚇人，比對下來多半是 352 就編進去的程式碼被打開而已。檔案傳輸、橫向捲動和 iTerm2 縮圖的字串，兩版裡一個數字都沒差。停在 352 真正少掉的是 `sandbox.filesystem.ask`，以及 `/model` 選單認得 5.6 這件事。

## 對你的流程有什麼影響

1. 先確認哪幾台在 `stable`：`grep autoUpdatesChannel ~/.claude/settings.json`。沒設過就是 `latest`，這篇跟它無關。

2. 那台要用 Opus 5.6 的話，不必為了它換通道。在 `~/.claude/settings.json` 的 `env` 裡設死：

   ```json
   { "env": { "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-6" } }
   ```

   352 配這個變數跑 `--model opus` 會解到 5.6，一樣只有那行警告（本機實測）。

3. 腳本裡寫完整 ID，別靠 `opus` 這個別名。352 的執行檔裡沒有這個字串，`/model` 選單列不出它，只剩 `--model` 和 `env` 兩個入口。警告走 stderr，`2>/dev/null` 就安靜了。

4. 別把 `unrecognized_model` 接進告警規則。352 上每一個 5.6 的請求都會印它一次，而那些請求全部成功。要接就接下一句的 There's an issue with the selected model，只有那句代表真的沒打到。

5. 有在 CI 或 `-p` 裡帶 `--strict-mcp-config` 的，重新確認它現在擋掉的範圍。353 之後它放行 built-in MCP server，而雲端 session 本來就配著那些。這條不在 changelog 裡，我是在 353 的執行檔裡撞到字串才知道。

6. 盯 353 什麼時候輪到 `stable`。上一次挪動落在 12-18 到 12-20 之間，沒有公告，只能自己拉 dist-tag：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
