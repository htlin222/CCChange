---
title: "沒有新版：2.1.358 空了 116 小時，`claude -p` 丟掉背景 subagent 時 exit code 還是 0"
description: "連續第二天沒有新版。拿 353、354、358 三個版本實測 -p 收尾背景 subagent 的行為，三個版本一模一樣：工作被丟掉，JSON 照樣說 success，唯一記下這件事的欄位官方文件沒寫。"
published: 2026-12-29
category: "Changelog"
tags: ["claude-code", "changelog", "headless", "subagent", "ci"]
annotation: "記得住這件事的只有一個沒文件的欄位"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 116.4 小時 |
| 空窗長度 | 這個月最長，紀錄昨天才剛被 92.4 小時拿走 |
| `stable` | 還是 2.1.352，11.36 天沒動 |
| 背景 subagent 被丟掉時的 exit code | `0`（本機實測）|
| 同一次跑的 `is_error` 和 `subtype` | `false` 和 `"success"`（本機實測）|
| 唯一記下這件事的地方 | JSON 裡的 `subagent_stats`，官方文件從頭到尾沒有這個欄位 |
| 撞到等待上限 | `killed.system` 加一，`completed` 留在 0（本機實測）|
| 被 SIGTERM 砍掉 | 三個 `killed` 計數器全是 0，只有 `spawned` 和 `completed` 對不起來（本機實測）|
| `result` 裝哪一輪 | 順利跑完是最後一輪，被切斷是第一輪（官方文件＋本機實測）|
| `earlier_results` | 只有順利跑完才出現，被切斷時整個不存在（本機實測）|
| `num_turns` | 順利跑完是 1，被切斷是 2（本機實測）|
| `duration_ms` | 不含等背景工作的時間。965 ms 對上 34 秒牆鐘（本機實測）|
| 預設等多久 | 最後一輪之後 10 分鐘，然後把部分結果丟掉（官方文件）|

353、354、358 三個版本在這件事上的行為沒有任何差別。354 那串 `claude -p` 修的是 usage limit、計時器、第二次回答這些邊角，順利跑完的那條路本來就沒壞。

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間全是 npm 發佈時間。

## 為什麼要改

353 加 `earlier_results` 就是在補一個洞：背景工作會另外開一輪，而 `result` 只裝最後一輪。[headless 文件](https://code.claude.com/docs/en/headless)在講 `--output-format json` 的時候給了一句防身術（官方文件）：

> To avoid treating an error as Claude's answer, check the `is_error` field before you use the `result` field. If an API error such as a failed sign-in or a rate limit ends the run, `is_error` is `true`. The `subtype` field is still `"success"`.

這句話只守得住 API 錯誤。我把同一個 prompt 在三個版本上各跑三種結局，背景 subagent 被等待上限砍掉那次，`is_error` 也是 `false`，`subtype` 也是 `"success"`，`terminal_reason` 也是 `"completed"`，exit code 是 0。照文件教的方式檢查，這次跑看起來跟成功的那次一模一樣，只是 `result` 裡換成了第一輪那句沒有內容的回報。

有意思的是同一份文件另一邊：`--max-budget-usd` 撞上限會停掉背景 subagent，而那條路有自己的 subtype，`error_max_budget_usd`。表達「我把背景工作砍了」的格子是存在的，等待上限這條路就是沒用它。

`num_turns` 那個反過來的數字我看了兩遍才相信。順利跑完回報 1，被切斷回報 2。拿它當健康指標會得到完全相反的結論。

## 對你的流程有什麼影響

1. CI 的閘門從 `is_error` 換成 `subagent_stats`。這是唯一記得住背景 subagent 有沒有交差的地方，而且 `killed` 不夠用，SIGTERM 那次三個計數器都是 0：

   ```bash
   claude -p "$PROMPT" --output-format json > r.json
   jq -e '.subagent_stats and (.subagent_stats | .spawned == (.completed + .failed))' \
     r.json >/dev/null || { echo "background subagent dropped" >&2; exit 1; }
   ```

2. 前面那行的 `.subagent_stats and` 不是裝飾。這個欄位沒有文件，headless 和 agent-sdk/subagents 兩頁都沒提到它，搜 `subagent_stats` 只搜得到講 depth、concurrency、budget 上限的那一段，所以它哪天改名或消失不會有人通知你。少了那半句，欄位不存在時 `jq` 會拿 null 去比 null，回 true、退 0，閘門就這樣靜悄悄地放行。我試過了。

3. 等待上限自己寫死，別留給預設值。預設是最後一輪之後 10 分鐘，然後丟掉；要等完就給 0：

   ```bash
   export CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0
   ```

   我自己會給一個明確的毫秒數而不是 0，因為 0 等於把 CI 這一步的時間上限交給模型決定。

4. stderr 要收。撞到上限的時候它會寫一行，而且只有這一行是給人看的，JSON 裡沒有對應欄位：

   ```
   Background tasks still running 5s after the last turn (subagent "..."); stopping them.
   ```

   我是把上限調成 5000 ms 逼出這行的，等十分鐘才看得到同一句話。

5. 別拿 `duration_ms` 當這一步的耗時。它不含等背景工作的時間，實測報 965 ms 的那次牆鐘走了 34 秒。要量就在外面包 `date +%s`。

6. `num_turns` 從任何判斷式裡拿掉。它在被切斷的時候比順利跑完還大。

7. SIGTERM 另外接。它退 143，JSON 照樣完整寫出來，裡面照樣寫 success，但那一輪官方明講「records no result for it」。`kill` 和 process supervisor 走的都是這條路。第 1 點那個閘門擋得住它，我實測過；別順手把 143 當成「反正沒跑完，沒差」。

8. 359 先別等。116 小時連兩天破這個月的紀錄，但去年同一個檔期停了 336.5 小時，2.0.76 發在 12-22，2.0.77 要等到 1-06；11 月感恩節那週也停了 141 小時。真要確認就自己問，不用每天開 changelog：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
