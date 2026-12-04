---
title: "2.1.336：status line 的 used_percentage 換了分母"
description: "182 條的一版，83 條是 VS Code。真的會動到你的是 status line：used_percentage 的分母從 context_window_size 換成 auto 壓縮窗口，同一個 session 的數字一夜之間跳 2.5 倍。"
published: 2026-12-04
category: "Changelog"
tags: ["claude-code", "changelog", "statusline", "compaction", "bash"]
annotation: "分母換了，context_window_size 沒換，兩個欄位不再除得通"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.336 | 12-03 18:09 UTC 上 npm，我查的時候過了 6.0 小時。離 2.1.335 隔 20.3 小時 |
| dist-tags | `latest` 和 `next` 都是 2.1.336，`stable` 還停在 2.1.332。昨天我查的時候 `latest` 是 334 |
| 規模 | 182 條，83 條 VS Code、5 條雲端、15 條提到 Enterprise Admin Console |
| `used_percentage`、`remaining_percentage` | 分母從 `context_window_size` 換成 auto 壓縮窗口。`context_window_size` 自己沒變，還是模型的完整窗口 |
| `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` | 新變數，把背景指令的 30 分鐘預設往上拉，上限 2 小時 |
| WebFetch | 站台 30 秒沒給資料就放棄，以前要等一分多鐘 |
| `CLAUDE_CODE_WEBFETCH_SILENCE_MS` | 這個變數 335 就認，335 的預設值是 0，也就是不啟用 |
| Glob | `src/**/*.ts` 這種前面帶資料夾的 pattern 只掃那個資料夾 |
| auto mode | 會被送去複審的 Bash 和 PowerShell 指令變多 |
| `Interrupt` hook | 昨天那個只在 `next` 上的事件，隨 336 進了 `latest` |

另外有 15 條在講 Enterprise Admin Console 的 base URL、IdP 登入和 `/status` 欄位，單人帳號碰不到。

## 為什麼要改

2.1.334 把原生 1M 模型的 auto 壓縮窗口降到 400K 之後，status line 的百分比就開始說謊。[官方文件](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)寫 `auto` 是 400K、壓縮大概在 367K 跑，但那兩版的 `used_percentage` 還是拿完整窗口當分母。於是一個燒掉 348K tokens 的 session 給你看 35%，而它離壓縮只剩半步。

koinon 那支交接 hook 就是這樣爆的。它讀 `context_window_size` 當上限、`total_input_tokens` 當用量，自己算出 35%，判定 `below_threshold`，同一個 session Claude Code 自己顯示 85%，交接循環一次都沒跑起來（社群，issue 還開著）。

336 把分母指向真正會壓縮的那個窗口，[status line 文件](https://code.claude.com/docs/en/statusline#context-window-fields)也補了一句：

> In a local session, `used_percentage` is `total_input_tokens` as a percentage of your auto-compact window, or of `context_window_size` when auto-compact is off. (…) Before v2.1.336, `used_percentage` was a percentage of `context_window_size`.

不一致沒有消失，只是換了位置。`context_window_size` 還是完整窗口，所以同一包 JSON 裡這兩個欄位現在除不通了，`used_percentage × context_window_size ÷ 100` 不等於 `total_input_tokens`。

## 對你的流程有什麼影響

1. 先確認你的 status line 腳本讀的是哪個欄位。讀 `used_percentage` 的，本機終端機上那個數字今天會自己往上跳，auto 落在 400K 就是 2.5 倍上下。別急著重調配色門檻，新的數字才是跟 `/context` 對得起來的那個。
2. 自己拿 `total_input_tokens * 100 / context_window_size` 算的，今天什麼都不會變。它從 2.1.334 起就一直報低。改讀 `used_percentage`，記得帶 `// 0`，第一次 API 回應之前它是 `null`。
3. 別把兩個數字排在同一行，看起來會像壞掉。要顯示離完整窗口還有多少就自己乘 `context_window_size`，不要拿 `used_percentage` 回推 token 數。我覺得這比舊行為更難防，舊的至少整包是自洽的。
4. 雲端排程任務的 status line 不用動。官方文件的例外表裡排程任務的 auto 窗口是 1M，分母本來就等於 `context_window_size`，那些 run 的百分比不會變。拿排程 run 去驗這個改動只會得到「沒事發生」。
5. `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` 只能往上拉。程式裡是 `Math.max(1800000, 你設的值)`，設比 30 分鐘小的等於沒設；天花板 2 小時，要更長得把 `BASH_MAX_TIMEOUT_MS` 一起調（本機實測）。
6. CI 裡那種一次性 `claude -p` 設這個變數沒用。那條路徑走的是 `max(10 分鐘, BASH_DEFAULT_TIMEOUT_MS)`，新變數在上面一次都沒被讀到（本機實測）。要延長 CI 的背景指令，設 `BASH_DEFAULT_TIMEOUT_MS`。
7. 會抓慢站台的 WebFetch 現在 30 秒就斷。`CLAUDE_CODE_WEBFETCH_SILENCE_MS=0` 關掉它，335 就認這個變數，不必為它升級。
8. `Interrupt` 可以接了。昨天那篇叫你先別動 `settings.json`，現在 `latest` 就是 336，`reason` 和 `source` 那幾個值照昨天寫的對待。
9. VS Code 那 83 條不用管。

*版號、發版時間與 dist-tags 來自 npm registry。條目數是本次抓下來的 CHANGELOG.md 用 `grep -c` 數的。400K/367K、排程任務是 1M、分母的新舊定義與 `Before v2.1.336` 那句引文，來自 model-config 與 statusline 兩頁（官方文件）。`BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` 的下限與上限、一次性 `claude -p` 走另一條分支不讀它、`CLAUDE_CODE_WEBFETCH_SILENCE_MS` 在 335 的 fallback 是 0，來自本次下載並比對兩版 linux-x64 執行檔（本機實測，336 的 GIT_SHA `ad4c1fe6f953`）。koinon 的 348,135 tokens、35% 對 85%、issue 仍開著，來自 rwcii/koinon#908（社群）。`anthropics/claude-code` 的 `pushed_at` 這次又拿不到，容器的 egress 讓 GitHub API 回 403。*
