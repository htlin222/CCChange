---
title: "沒有新版：2.1.358 空了 92 小時，`effortLevel` 寫在使用者設定裡對 5.6 不算數"
description: "12 月最久的一次空窗。回頭追 354 那句「存過的 effort 不會帶過來」，補救最直覺的做法寫在使用者設定檔裡偏偏不算數，而三個設定入口打錯字只有一個吭聲。"
published: 2026-12-28
category: "Changelog"
tags: ["claude-code", "changelog", "effort", "settings", "ci"]
annotation: "low 到 xhigh 在 -p 的輸出裡長得一模一樣"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 92.4 小時 |
| 空窗長度 | 12 月最久，前一名是 339 前面那 74.5 小時。11 月有過 141 小時，落在感恩節那週 |
| `stable` | 還是 2.1.352，12-17 15:32 UTC，10.36 天。npm dist-tag 和 GCS release bucket 回同一個號 |
| `effortLevel` 在 `~/.claude/settings.json` | Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 以後的模型一律不讀這個 key（官方文件）|
| 它收的值 | 只有 `low`、`medium`、`high`、`xhigh`。拿 `--settings` 餵 `"max"` 跑兩次，結果跟沒設一樣（官方文件＋本機實測）|
| `--effort` 打錯字 | stderr 一行 `Unknown --effort value`，退回預設，exit 0（本機實測）|
| `CLAUDE_CODE_EFFORT_LEVEL` 打錯字 | 一聲都不吭。stdout、stderr、exit code 全部跟沒設一樣（本機實測）|
| `maxEffortLevel` 打錯字 | 上限整個不見。`"low"` 壓得住 `--effort max`，`"bogus"` 壓不住（本機實測）|
| `-p` 裡看得出 effort 嗎 | `--output-format json` 五十幾欄沒有一欄叫 effort；`stream-json` 的 init 只有一個恆為 `true` 的 `per_turn_effort_active`（本機實測）|
| 唯一會動的數字 | `modelUsage[].thinkingTokens`。low 到 xhigh 全是 0，只有 `max` 跳到 22–24（本機實測）|
| `modelSettings` 認哪些名字 | 一條 `claude-opus-5-6` 同時吃 `claude-opus-5-6`、`claude-opus-5-6[1m]` 和 `opus`（本機實測）|
| 社群 | 「設了沒用」的回報從 Opus 4.7 一路開到 5.5，重複最多的是 `"max"` 被默默丟掉 |

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間全是 npm 發佈時間。

## 為什麼要改

354 那行寫得很輕：effort 在 5.6 上從 medium 起跳，你替 5.5 存過的級別不會帶過來，用 `/effort` 重設一次。看到這種句子，手會自己往 `~/.claude/settings.json` 裡加一個 `effortLevel`。

[settings-reference](https://code.claude.com/docs/en/settings-reference) 在那一條的最後一句擋住了這條路（官方文件）：

> In your user settings file, `~/.claude/settings.json`, Claude Code ignores this key for Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, and newer models.

你手上在跑的模型全部落在這句的射程裡。同一個 key 放進專案設定、local、managed，或者 `--settings` 帶進去，就算數；放在使用者設定檔就是不算。這不是 bug，是寫在規格裡的，只是那句話排在型別表、預設值和覆寫順序後面，不捲到底看不見。難怪 GitHub 上這組回報從 4.7 累到 5.5 都還有人在開。

另一邊更安靜。我把三個入口各餵一次垃圾字串：`--effort bogus` 至少在 stderr 留了一行，`CLAUDE_CODE_EFFORT_LEVEL=bogus` 和 `maxEffortLevel: "bogus"` 一個字都沒有。後面那個最糟，你以為設了上限，實際上 `--effort max` 照樣通過，`thinkingTokens` 從 0 變 24。

## 對你的流程有什麼影響

1. 先看自己到底設了什麼。三個檔案都要看，使用者設定裡的那份最可能是白寫的：

   ```bash
   grep -n -e effortLevel -e modelSettings \
     ~/.claude/settings.json .claude/settings.json .claude/settings.local.json
   ```

2. 使用者設定裡如果有頂層 `effortLevel`，改寫成 `modelSettings` 的 per-model 條目。這條路在使用者設定檔裡是通的：

   ```json
   { "modelSettings": { "claude-opus-5-6": { "effortLevel": "xhigh" } } }
   ```

   一條就夠。我實測過 `claude-opus-5-6[1m]` 和 `opus` 都歸到同一條，不用寫三份。

3. 兩個 `effortLevel` 欄位都別填 `max`。enum 只到 `xhigh`，填了不報錯也不生效。要 max 得走 `--effort max` 或 `CLAUDE_CODE_EFFORT_LEVEL=max`，設定檔沒有這一格。

4. CI 和 `-p` 裡用環境變數，它的優先序壓過設定檔和 `--effort`。但值要自己守，`claude` 不會幫你擋：

   ```bash
   case "$CC_EFFORT" in low|medium|high|xhigh|max) ;; *) echo "bad effort" >&2; exit 1 ;; esac
   export CLAUDE_CODE_EFFORT_LEVEL="$CC_EFFORT"
   ```

5. 有拿 `maxEffortLevel` 當成本閘門的，拼字要驗一次。打錯不會報錯，這道閘門就這樣不見，exit code 照樣是 0。

6. 別想在 CI 裡斷言這次跑的是哪一級。JSON 沒有這個欄位，`stream-json` 的 init 也沒有，唯一會動的是 `modelUsage` 底下的 `thinkingTokens`，而它只分得出 `max` 和「其他」。low 跟 xhigh 在輸出上長得一模一樣。

7. 盯 359。92 小時已經是這個月最長的一次，但 11 月底那次 141 小時也是卡在假期，過完就恢復每天一包：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
