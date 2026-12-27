---
title: "沒有新版：2.1.354 混進來的兩個 sandbox key，和 `failIfUnavailable` 在雲端的例外"
description: "2.1.358 發出來 68 小時沒有下一包。回頭查 354 那批設定，sandbox.network.covers 和 sandbox.limits 兩個 key 進了執行檔，changelog 和文件頁都沒提。今天真正要處理的是沙盒起不來的時候預設繼續跑。"
published: 2026-12-27
category: "Changelog"
tags: ["claude-code", "changelog", "sandbox", "settings", "ci"]
annotation: "沒裝 bwrap 的那台，我埋的 canary 自己 cat 出來了"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 68.4 小時 |
| packument | `time.modified` 停在 12-24 04:00 UTC，592 個版本，沒有 359（社群也搜不到）|
| `stable` | 還是 2.1.352，12-17 15:32 UTC 發的，到這篇 9.36 天 |
| `sandbox.filesystem.ask` | 352 裡 0 次，354 起 1 次。changelog 有一行，`settings-reference` 也有條目（本機實測＋官方文件）|
| `sandbox.network.covers` | 352=0、354=4，跟上面同一批進來。changelog 零次，五個文件頁都查不到（本機實測）|
| `sandbox.limits` | 352=0、354=3，情況同上 |
| 這兩個在哪生效 | 執行檔自己寫 work on macOS only。`sandbox.limits` 要設成 `"network"` 還只有 managed settings 能設（本機實測）|
| `sandbox.failIfUnavailable` | 352、354、357、358 都是 6 次，不是新東西（本機實測）|
| 沒裝 bwrap 的下場 | `sandbox.enabled: true` 照跑，指令完全沒進沙盒，我埋的 canary 被 `cat` 讀出來，exit 0（本機實測）|
| JSON 裡看不到 | `--output-format json` 回五十幾個欄位，沒有一個提 sandbox，`is_error` 是 `false`（本機實測）|
| `claude doctor` | 不吃 `--settings`，回 `unknown option`，拿它驗設定檔驗不了（本機實測）|

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間全是 npm 發佈時間。

## 為什麼要改

354 一口氣列了三十幾條，sandbox 的東西夾在模型改版中間。`filesystem.ask` 拿到一行，另外兩個一個字都沒有。`covers` 設成 `"everything"` 會做什麼，執行檔裡那句話講得很白：

> `sandbox.network.covers` is "everything" in …, and the rules in `network.allow`, `ask` and `deny` are ignored, except a deny of a whole domain, but the network filter runs only on macOS

你整份 allow 清單就這樣被跳過，而這個 key 在 changelog 和文件裡都找不到。

不過這兩個都還排在後面。更該花時間的是它們底下那層預設：沙盒起不來的時候，Claude Code 照樣跑下去。[settings-reference](https://code.claude.com/docs/en/settings-reference) 對那個開關的描述只有一行（官方文件）：

> `sandbox.failIfUnavailable` — Refuse to start when the sandbox can't, instead of running unsandboxed, except in an Anthropic-hosted environment

後半句才是今天的重點。我在這個容器裡實測，它確實被讀到了，然後被跳過，訊息自己說 this session runs in Anthropic's cloud container … so it starts anyway，exit 0。同一個設定檔、同一支執行檔，把 `CLAUDE_CODE_REMOTE` 拿掉再跑，它就硬擋了，exit 1。這是文件裡寫明的例外，不算 bug，只是那句話擠在表格的一格裡，不翻到底看不到。

## 對你的流程有什麼影響

1. 先確認自己有沒有真的在用：

   ```bash
   grep -A4 '"sandbox"' ~/.claude/settings.json
   ```

   沒設過就沒事，底下幾項跟你無關。

2. 有設 `enabled: true` 的機器，先看相依裝了沒：`which bwrap socat`。缺任何一個，那台的 `allowRead`、`denyRead`、`filesystem.ask` 全部等於沒寫。警告印在 stderr，exit code 還是 0。

3. 補上 `failIfUnavailable`，讓它改成擋人而不是放行：

   ```json
   { "sandbox": { "enabled": true, "failIfUnavailable": true } }
   ```

   `settings-reference` 標的 scope 是 Any file，所以自己的 `~/.claude/settings.json` 就設得動，不用等 managed settings。

4. 雲端 session 別把它算進防線。這個 repo 的每日出刊就跑在雲端，那裡 `failIfUnavailable` 是被明文豁免的。要在雲端限制檔案範圍，靠的是 `permissions.deny` 那套，不是 sandbox。

5. CI 裡的 `claude -p` 要自己驗，JSON 幫不上忙。我把回傳的五十幾個欄位翻過一遍，沒有一欄提到 sandbox，`is_error` 是 `false`。要擋就接 stderr：

   ```bash
   claude -p "$PROMPT" 2> >(tee /tmp/cc.err >&2) && \
     ! grep -q 'Commands will run WITHOUT sandboxing' /tmp/cc.err
   ```

   別想用 `claude doctor` 代勞，它連 `--settings` 都不收。

6. `covers` 和 `limits` 這兩個不用管。你不在 macOS，兩個都只在那邊生效；`limits` 想設成 `"network"` 還得經過 managed settings，你的使用者設定檔寫了也不算。

7. 盯 359。68.5 小時的空窗還沒破紀錄，12 月最長的一次是 353 到 354 的 72.7 小時，那次之後出來的就是 Opus 5.6 那包。`stable` 倒是停在 352 九天多了：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
