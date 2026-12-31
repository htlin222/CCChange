---
title: "沒有新版：2.1.358 空了 164 小時，兩個 `claude -p` 同時 resume 同一個 session 會吃掉一邊"
description: "連續第七天沒有新版。實測兩個 -p 相隔半秒 resume 同一個 session id，兩邊都 exit 0、都回報 success，但下一次 resume 只讀得到其中一支，另一支那一輪還在 .jsonl 裡，叫不出來。"
published: 2026-12-31
category: "Changelog"
tags: ["claude-code", "changelog", "sessions", "headless", "ci"]
annotation: "兩邊的 user 列指著同一個父節點，檔案就在那裡分岔"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 164.4 小時 |
| packument | `time.modified` 停在 12-24 04:00 UTC，592 個版本，拉 `2.1.359` 回 404 |
| `stable` | 還是 2.1.352，12-17 15:32 UTC 發的，到這篇 13.36 天 |
| 兩個 `-p` 同時 resume 同一個 id | 兩邊都 exit 0，`is_error` 都是 `false`，`subtype` 都是 `"success"`（本機實測）|
| 兩邊回傳的 `session_id` | 都是原本那一個，沒有任何一邊被改名（本機實測）|
| transcript 長什麼樣 | 兩邊的 `user` 列 `parentUuid` 指著同一個父節點，寫入時間差 477 ms，檔案從那裡分岔成兩支（本機實測）|
| 下一次 resume 讀到哪一支 | 排在檔案後面那一支。`DELTA` 之後分出 `ECHO` 和 `FOXTROT`，再問它記得哪些字，答 `DELTA, FOXTROT`（本機實測）|
| 被丟掉的那一輪 | 還在 `.jsonl` 裡，`ECHO` 在那 42 行中出現三次，但兩支共用同一個 session id，resume 沒有入口指得到它（本機實測）|
| 有沒有警告 | 沒有。兩邊 stderr 全空，JSON 也沒多出任何欄位（本機實測）|
| 354 加的那句提示 | 執行檔裡 `can't see each other's work` 這段 353 是 0 次、354 起 1 次，走的是互動介面（本機實測）|
| 加上 `--fork-session` | 兩邊各拿到新的 session id 和各自的 `.jsonl`，兩個字都留著（本機實測）|
| 社群 | 同一件事至少兩筆回報，標題是 same session open in two VS Code windows forks the transcript 和 claude --resume allows concurrent access to same session from multiple terminals |

`api.github.com` 和 `claudeissues.com` 對這個容器都連不出去，repo 的 `pushed_at` 和那兩筆回報的內文都拿不到；表裡的時間全是 npm 發佈時間，社群那一列只有搜尋結果給的標題。

## 為什麼要改

354 在這件事上加的是一句提示。你在終端機 resume 一個還開在桌面 app 或另一個終端機裡的對話，它會先跟你說一聲，因為兩邊看不到對方做了什麼。執行檔裡那段字串 353 還沒有，354 才進去，而且只在互動介面出現。`-p` 這條路上什麼都不印。

被提示擋住的那個狀況，[sessions 頁](https://code.claude.com/docs/en/sessions)在 Branch a session 底下寫得很直白（官方文件）：

> If you resume the same session in two terminals or two `claude -p` runs at the same time, both write to one transcript. When you resume that session later, messages from one of them can be missing. To keep both conversations, add `--fork-session` to each `claude` command.

can be missing 這個講法算客氣。我拿三個字串各跑一次：先存 `DELTA`，再讓兩個 `-p` 相隔半秒同時 resume 同一個 id，一個存 `ECHO`，一個存 `FOXTROT`。兩邊都回 success，都退 0。接著問它記得哪些字，拿到的是 `DELTA, FOXTROT`，缺的那一輪沒有任何地方提過。

檔案裡看得到原因。兩個 `user` 列的 `parentUuid` 是同一個值，transcript 從那裡長出兩支，resume 只走排在後面的那一支。`ECHO` 的字句還在那 42 行裡面，一個字都沒少，但兩支共用一個 session id，沒有任何 resume 參數指得到它。同一份文件順帶提到 `-p` 開出來的 session 不會列進 picker，連人工翻找都少一個入口。

`--fork-session` 做的事和文件寫的一樣。兩邊各自拿到新的 session id、各自一個 `.jsonl`，兩個字各留在自己那條線上。

## 對你的流程有什麼影響

1. CI 和腳本裡每一個 `--resume` 都補上 `--fork-session`。只要有兩個步驟可能同時碰到同一個 id，這是唯一會分開寫的方式：

   ```bash
   claude -p "$PROMPT" --resume "$SID" --fork-session --output-format json > r.json
   ```

2. 然後把回傳的 id 收起來，別再用你傳進去的那個。fork 出來的是新 session，下一步要接著做就得指到新的：

   ```bash
   SID=$(jq -r '.session_id' r.json)
   ```

   不加 `--fork-session` 的時候兩邊回的都是原本那個 id，所以這行兩種情況下都該有，差別只在它會不會變。

3. 別想靠 exit code 或 JSON 判斷有沒有撞到。兩邊都是 0，`is_error` 都是 `false`，`subtype` 都是 `"success"`，stderr 兩邊全空。真要偵測只剩自己 parse `.jsonl` 去找共用 `parentUuid` 的手足節點，而文件明寫那個格式是內部的、每一版都可能變。所以這條路我不走，改成一開始就 fork。

4. 把 fork 寫進包 `claude` 的那層 wrapper，不要靠自己記得在每個呼叫點加。排程、webhook、重試這些入口本來就會重入，而撞上去的時候沒有人會喊停。

5. 本機這邊，桌面 app 裡開著的對話別在終端機再 resume 一次。354 之後互動介面會提醒你，那句提醒守的是你手打的那次；背景跑的腳本走 `-p`，它不會出現。

6. 已經撞過的 session 不用急著救，也別指望 resume 救得回來。字還在檔案裡，直接讀 `.jsonl` 看得到，接回對話則沒有路。`/export` 幫不上忙，它匯出的是當下這條線，也就是活下來的那一支。

7. 359 還是別等。164.4 小時是連續第七天沒有新版，而去年同一個檔期停了 336.5 小時，2.0.76 發在 12-22，2.0.77 要等到 1-06。要確認就自己拉：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
