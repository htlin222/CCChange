---
title: "2.1.345：裸裝的 npm 在 Node 18/20 會給你六月那顆 2.1.197"
description: "2.1.345 上了 npm 的 next，修的是一條躺了五個月的安裝路徑：Node 18 或 20 上不指定版本跑 npm install，裝到的是 6-30 發的 2.1.197。修法只有一行 engines，而且你現在還裝不到。"
published: 2026-12-11
category: "Changelog"
tags: ["claude-code", "changelog", "npm", "node", "release-channel", "ci"]
annotation: "往回掉五個多月，npm 一聲都不出"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.345 | 12-10 19:01 UTC 上 npm 的 `next`，我查的時候過了 5.1 小時 |
| npm dist-tags | `latest` 是 2.1.341，`stable` 是 2.1.332，只有 `next` 指到 345 |
| `downloads.claude.ai` 的 `latest` | 已經回 2.1.345。原生通道跟 npm 的 `latest` 現在差四版 |
| `engines.node` | 2.1.198 到 2.1.341 一路寫 `>=22.0.0`，2.1.345 改回 `>=18.0.0` |
| 2.1.197 | 最後一顆還寫 `>=18.0.0` 的版本，6-30 13:31 UTC 發的 |
| 兩支 shim 腳本 | `install.cjs` 和 `cli-wrapper.cjs` 在 341 跟 345 之間 byte 完全一樣 |
| fast mode | 開著的時候啟動畫面和 `/fast` 會講它吃 usage credits，雲端 session 沒有這個模式 |
| hook payload | tool、permission、Stop 三種 hook 多收 `model` 和 `context_window.context_window_size` |
| `webFetchAllowRulesSkipAsk` | 新的 managed setting，341 的執行檔裡這個字串一次都找不到 |

Workforce Identity 登入、`sandbox.allowManagedExcludedCommandsOnly`、cryptanalysis 判定觸發的模型降級、`/workflows` 按 `p` 續跑，這四條在 341 的執行檔裡字串就都在了，345 做的是接上開關或綁按鍵。

## 為什麼要改

2.1.198 在 7-01 把 `engines.node` 從 18 提到 22。後面 129 個發出來的版本都照抄這一行，沒人改回去。npm 在 Node 18 或 20 上挑版本的時候就往下找，找到最後一顆還符合的，6-30 的 2.1.197。然後它正常結束，什麼都不講。

[setup 那頁](https://code.claude.com/docs/en/setup)到現在還是照舊的行為寫的（官方文件）：

> The npm package requires Node.js 22 or later. On an older Node.js version, npm by default prints an EBADENGINE warning and completes the install rather than failing. The installed `claude` still runs, since the package downloads a native binary that doesn't use your Node.js at runtime.

警告加裝到當前版，聽起來沒事。實際上你拿到的是半年前那顆。引文最後那句倒是真的：執行檔是編譯好的原生二進位，跑的時候根本不碰你的 Node，所以版本差了半年也沒有任何一層會跳出來抱怨。

同一頁給的指令是 `npm install -g @anthropic-ai/claude-code@latest`。那個 `@latest` 把 tag 釘死了，所以照抄文件的人沒事。真正會中的是 README 和 CI 腳本裡省掉 tag 的那種寫法。

## 對你的流程有什麼影響

1. 先去你每台機器和每條 pipeline 上跑 `claude --version`。看到 `2.1.1xx` 就是中了，不是你忘記更新。
2. CI 是最可能中的地方，因為它每次都重裝一次，自動更新沒有機會把你救回來。桌機裝一次之後原生 updater 會自己往前爬，所以不一定看得出來。
3. 修好的那版你現在還拿不到。`npm i -g @anthropic-ai/claude-code@latest` 解到 2.1.341，`engines` 還是 `>=22.0.0`，等於原地踏步。要嘛指名 `@2.1.345`，要嘛把 Node 升到 22，後者才是一次解決。
4. 改完之後在 CI 裡把版本寫死，別留 `@latest`。版本選擇只要交給 npm，這條路就還開著。
5. 原生安裝、apt、dnf、apk 裝的不用管，`downloads.claude.ai/claude-code-releases/latest` 早就回 2.1.345 了。要注意的是你的 npm 機器跟原生機器現在不同版。
6. `stable` 還是 11-24 的 2.1.332，到今天 16.1 天。12-06 那篇講的降版行為沒變，手改 `autoUpdatesChannel` 切過去之前先把 `minimumVersion` 設好。
7. fast mode 的提醒只是提醒，計費沒動。排程和雲端 session 本來就沒有這個模式，不用管。
8. cryptanalysis 的模型降級關不掉，而且 341 就會發生了：客戶端沒有新字串，模型 ID 的出現次數兩版也一樣，決定是在伺服器那邊做的。你如果有腳本假設回來的模型等於你送出去的，那個假設不成立。
9. hook 多的那兩個欄位可以拿來做事。`model` 讓你在 PreToolUse 裡分模型給不同規則，`context_window.context_window_size` 省掉自己推算分母，12-04 那篇 status line 換分母的坑就是這個。

*版號、發版時間、dist-tags 和每個版本的 `engines.node` 都來自 npm registry；`latest` 與 `stable` 兩條原生通道的值來自 `downloads.claude.ai/claude-code-releases`，`next` 在那裡回 404（官方文件）。EBADENGINE 那段引自 setup 頁（官方文件），該頁尚未更新。shim 腳本相同、`webFetchAllowRulesSkipAsk` 與 `canonical_model` 由 0 變 1、cryptanalysis 與各模型 ID 兩版次數相同，來自本次 `npm pack` 下載 2.1.341 與 2.1.345 的 linux-x64 執行檔後比對 `strings` 並各跑一次 `--version`（本機實測）。本次無法連 `api.github.com`，repo 的 `pushed_at` 沒有取得。*
