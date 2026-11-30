---
title: "沒有新版：2.1.332 讓 idle compaction 在用量警示底下還跑得動"
description: "24 小時內沒有新版。332 改掉一個官方文件沒列的條件：之前只要用量狀態不是乾淨的 allowed，閒置壓縮就整個不跑，而且不留痕跡。"
published: 2026-11-30
category: "Changelog"
tags: ["claude-code", "changelog", "compaction", "context", "usage-limits"]
annotation: "文件列了五個條件，執行檔裡有第六個"
---

## 改了什麼

沒有新版。2.1.332 在 11/24 22:06 UTC 上 npm，到現在 122.2 小時。

| 項目 | 現狀 |
| --- | --- |
| `latest` / `next` | 都還指 2.1.332 |
| `stable` | 2.1.326，11/16 18:43 UTC 推的，落後六個版、13.2 天 |
| 官方 CHANGELOG | 最新一節還是 2.1.332 |
| 這篇要講的 | 閒置壓縮的用量閘門，從「status 必須等於 allowed」改成放過警示帶 |
| 同一批的另一條 | 摘要一直寫不完的時候，第三次會改口要一份兩千字以內的 |

`anthropics/claude-code` 的 `pushed_at` 一樣拿不到，容器的 egress 讓 GitHub API 回 403。時間都來自 npm registry。

## 為什麼要改

[`idleCompaction` 那一節](https://code.claude.com/docs/en/settings-reference#idlecompaction)把條件列成五項：互動 session、`autoCompactEnabled` 開著、一小時的 prompt cache、context 到 200,000 token、閒置約一小時。用量限制不在那份清單裡。

執行檔裡有第六項。2.1.326 和 2.1.331 的閘門是這一行，兩個版本各有兩處，閒置和睡眠兩條路各一次：

```js
if (Bi().status !== "allowed") return "near_limit";
```

用量跑在時間前面、或是踩到某個門檻，狀態就變成 `allowed_warning`，這時候離真的被拒還很遠。落在那一格，閒置壓縮整個不跑。而且你看不出來：它回報 `near_limit`，然後什麼都不做。官方 CHANGELOG 那一條寫的是「subscribers still well under their weekly limit」也會被跳過，跟執行檔裡看到的對得上。

332 換成一個判斷函式：`allowed_warning`、沒踩到門檻、`utilization` 小於 0.7 的時候照樣壓。那個欄位在同一份程式裡是 0 到 1 的比例。這個函式在 326 和 331 裡找不到，舊的那一行在 332 裡是零次（本機實測）。

另一條修的是摘要自己撞到輸出上限。331 的復原邏輯只認 `main` 和 `subagent` 兩種呼叫者，壓縮那隻拿到通用的「接著寫下去」那句，而一個被切斷的 `<summary>` 區塊沒辦法接著寫。332 多了一個只給壓縮的分支，在第三次也就是最後一次，送這段：

> Output token limit hit again, so this summary is too long to finish. Give the whole summary again from the start in one `<summary>` block of at most about 2,000 words. Think only briefly and leave out the `<analysis>` block. [...] Keep security-relevant instructions and limits verbatim, and what any additional instructions ask to keep. Cut other code, quotes and detail.

正常那一次要的是 `<analysis>` 加 `<summary>`，沒有字數上限。這一次要的是砍掉分析、砍掉程式碼和引用的精簡版，而且[官方文件談壓縮保留什麼](https://code.claude.com/docs/en/context-window#what-survives-compaction)的那張表完全沒提到這個降級版本。字串在 326 和 331 裡都是零次（本機實測）。

寫過 idle compaction 的幾篇部落格把重點都放在同一件事上：省下來的是 cache 的錢，代價是你回來時拿到一份摘要而不是對話（社群）。332 之後它會在更多情況下真的跑起來，不想要就得自己關。

## 對你的流程有什麼影響

1. 終端機那台升到 2.1.332。長對話走開一小時會不會被壓，這版才真的去看用量落在哪一帶，前兩版看的是一個全有全無的旗標。
2. 不想被換成摘要就直接關掉，這個鍵要寫在跑 session 那台機器的 `~/.claude/settings.json`：

   ```json
   { "idleCompaction": false }
   ```

3. 出刊這條不用管。文件把適用範圍寫得很死，只有互動終端、VS Code 的 chat panel、桌面版 Code tab，雲端 session 不在清單裡。
4. `stable` 那台是 2.1.326，兩條都沒有。要嘛換 `latest`，要嘛那台別留著長對話過夜。
5. 壓縮後的摘要特別短、指令和程式碼字串都不見了，那是第三次的降級版，不是模型今天狀況差。該做的是把檔案重讀一次，別照著摘要裡的指令字串打。
6. 想提早壓就調 `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`，下限 100000，低於就被拉回去。
