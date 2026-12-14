---
title: "沒有新版：2.1.346 修掉 `claude -p` 把超過十分鐘的 timeout 砍短"
description: "346 發了 53 小時，週末兩天都沒有下一包。期間值得回頭處理的是那條 timeout 修正：背景指令的時限只打沒人看著的 session，而用文字帶 prompt 的 claude -p 又比其他無人 session 再短三分之二。"
published: 2026-12-14
category: "Changelog"
tags: ["claude-code", "changelog", "ci", "headless", "timeout"]
annotation: "本機怎麼跑都正常，一進 CI 就斷"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.346，12-11 18:45 UTC 發的，距這篇 53.4 小時 |
| 週末 | 346 是週五那包，六日都沒東西，packument 的 `modified` 停在 12-12 01:24 UTC |
| npm `stable` | 2.1.332，11-24 發的，第 19 天 |
| 原生 `stable` / `latest` | 2.1.332 和 2.1.346，兩條通道差了十個發出來的版本 |
| 原生 `next` | 檔案還是不存在，拉下來回 `NoSuchKey` |
| 346 裡回頭要處理的那條 | 「Fixed commands with a `timeout` over 10 minutes being stopped early in `claude -p`, the Agent SDK and cloud sessions」 |
| 時限適用範圍 | 只有沒人看著的 session：`-p`、Agent SDK、CI job、雲端 session。本機終端機、桌機、VS Code 都沒有（官方文件） |
| 時限本身 | Claude 直接起在背景的指令給 30 分鐘，上限兩小時；前景指令逾時被移到背景的，從移動那刻起算 30 分鐘（官方文件） |
| `-p` 用文字帶 prompt | 上面兩個 30 分鐘都掉成 10 分鐘（官方文件） |
| 版本門檻 | 時限 2.1.285 才有，2.1.288 以前它對每一種 session 都生效（官方文件） |
| 346 多出來的字 | 時限說明的結尾多了 `unless the script's output names a longer limit`，345 的執行檔裡這句一次都找不到（本機實測） |
| 三個旋鈕 | `BASH_DEFAULT_TIMEOUT_MS`、`BASH_MAX_TIMEOUT_MS`、`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` 在 345 和 346 出現次數一樣，346 沒有加新開關（本機實測） |

## 為什麼要改

背景指令的時限只打沒人看著的 session。[工具參考頁](https://code.claude.com/docs/en/tools-reference)列得很直接（官方文件）：

> In a session that runs unattended, such as a run with the `-p` flag, an Agent SDK application, a CI job, or a cloud session, background Bash and PowerShell commands have a time limit. A local session you work in from a terminal, the desktop app, or the VS Code extension has no time limit on background commands.

同一頁再往下，`-p` 又被單獨砍一刀：

> In a run with the `-p` flag whose prompt you pass as text rather than with `--input-format stream-json`, both defaults are 10 minutes instead of 30.

本機怎麼跑都正常、一進 CI 就斷，缺口在這裡。346 以前這個十分鐘還會壓過 Claude 自己帶的 `timeout`，它要了比十分鐘長的時間，指令照樣在第十分鐘被停掉。社群在 2.1.220 前後報過 headless 跑到剛好 600 秒回來，背景 subagent 的完成紀錄整包不見（社群）。

346 把壓制拿掉。執行檔裡看得到的差別只有一句話，時限說明的結尾多了「除非腳本輸出指定了更長的上限」，345 沒有這句（本機實測）。三個相關的環境變數在兩版的出現次數一字不差，所以不是多了開關要設，是 Claude 帶的 `timeout` 終於算數。

## 對你的流程有什麼影響

1. CI 裡用文字帶 prompt 的 `claude -p`，只要底下有指令會跑超過十分鐘，把預設調上去：

   ```bash
   BASH_DEFAULT_TIMEOUT_MS=1800000 claude -p "<prompt>"
   ```

   文件寫明這個變數縮不短任何東西，值設低了就是留著原本的預設（官方文件）。

2. 要跑超過兩小時才需要動 `BASH_MAX_TIMEOUT_MS`，設到 `7200000` 以上。沒有這種工作就不用管。
3. 退場時那十分鐘是另一個計時器，歸 `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` 管，跟 Bash 那兩個沒關係。主對話自己起的背景指令在跑的時候它不會收掉，背景 subagent 和 Monitor 則會被它掐掉（官方文件）。CI 裡有派背景 subagent 的話設 `0`。
4. 長的 build 和測試別塞進 subagent。[headless 那頁](https://code.claude.com/docs/en/headless)到今天還寫著 subagent 的長指令移到背景以後，`claude -p` 可能在它跑完以前就以 0 退出（官方文件）。346 沒碰這一半。
5. 本機那幾台不用管，終端機、桌機和 VS Code 的 session 背景指令本來就沒有時限。
6. 有哪條 pipeline 釘在 2.1.345 或更早，這條修正就沒進去。升到 346，不然就在那條 pipeline 裡把長指令拆開跑。
7. 跟著 `stable` 的機器今天還是不用管。npm 和原生兩條 `stable` 都停在 2.1.332，第 19 天。

*版號與發版時間來自 npm registry，三條原生通道的值來自 `downloads.claude.ai/claude-code-releases`。時限範圍、預設值、版本門檻與環境變數的行為引自工具參考頁和 headless 頁（官方文件）；changelog 引文來自 `raw.githubusercontent.com` 上的 CHANGELOG。那句新增字串與三個環境變數在 345 / 346 的出現次數，來自本次用 `npm pack` 取兩版 linux-x64 執行檔後跑 `strings` 比對（本機實測）。社群那筆來自第三方 issue 索引站，本次連不上 `api.github.com`，沒能回官方 repo 核對票號，repo 的 `pushed_at` 也沒有取得。*
