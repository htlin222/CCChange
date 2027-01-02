---
title: "沒有新版：2.1.358 空了 212 小時，`claude rm` 拆 worktree 時被 gitignore 的檔案不算數"
description: "連續第九天沒有新版。量了 claude rm 收掉背景 session 的 worktree 時看什麼、不看什麼：擋人的那層整個掛在 git status 上，被 ignore 的檔案一聲不吭跟著刪，而 .worktreeinclude 才剛幫你把 .env 複製進去。"
published: 2027-01-02
category: "Changelog"
tags: ["claude-code", "changelog", "worktree", "background-agents", "git"]
annotation: "擋得下來的是 git 看得見的那一種"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 212.6 小時 |
| 空窗長度 | 連續第九天 |
| packument | `time.modified` 停在 12-24 04:00 UTC，592 個版本，沒有 359 |
| `stable` | 還是 2.1.352，12-17 15:32 UTC 發的，368.7 小時沒動 |
| `claude rm <id>` 跑成功 | 連 worktree 目錄一起刪（本機實測）|
| worktree 裡被 gitignore 的檔案 | 不算「還有工作」，跟著刪，輸出一個字沒提（本機實測）|
| 同樣那個檔案、沒被 ignore | 擋下來，但訊息只寫 uncommitted changes（本機實測）|
| `.worktreeinclude` 裡列的 `.env` | 開 worktree 時確實複製進去了（本機實測）|
| 接著 `claude rm` | 把那份 `.env` 一起刪掉，exit 0（本機實測）|
| 2.1.352 | 同一套行為，不是 358 帶進來的（本機實測）|
| 官方文件 | exit 和定期清掃兩處都寫了 gitignored files don't count（官方文件）|
| `claude rm` 這條路 | 文件沒寫（官方文件查不到）|
| `--force-remove-worktree`、`--discard-unpushed` | 只在 `claude rm --help` 看得到，主 help 那行沒列 |
| `--force-remove-worktree` | 過不了「tracked 檔有改動」那關，而且要先跑一次去拿 worktree-id |
| 執行檔裡 `connector-downloads` 字樣 | 352 和 358 都是 27 處，我跑得到的兩條路一句都沒叫出來（本機實測）|

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間都是 npm 發佈時間。

## 為什麼要改

文件寫過這件事，只是寫在你不會去翻的那一段。[worktrees 文件](https://code.claude.com/docs/en/worktrees)講 exit 的清理時有一句（官方文件）：

> Claude checks for work: changed or untracked files, uncommitted work inside checked-out submodules, and new commits. Your gitignored files, such as `.env`, don't count, so you can lose them at exit.

同一頁講定期清掃時又寫一次：gitignored files 不算，要留的自己先拷出來。

會變成這樣，是因為那層保護拿 `git status` 當證據。worktree 裡還有沒有人的東西，它問 git。而 gitignore 做的事，就是從 git 的回答裡把檔案拿掉。

我照這個猜測去量，結果比文件那句話再難看一點。把一個檔案丟在 worktree 裡、沒加進 `.gitignore`，`claude rm` 會擋，但它說的是 The worktree has uncommitted changes，叫你 commit 或 stash。同一個檔案加進 `.gitignore`、分支推上去之後再跑一次，它回 `removed`，退出碼 0，訊息裡只剩 worktree 的路徑。`dist/app.js`、`.env`、`coverage/index.html` 三個一起沒了。2.1.352 跑同一輪，一樣的結果。

`.worktreeinclude` 讓這件事更難看一層。那個檔案存在的理由就是把 `.env` 這種東西複製進每個新 worktree，我驗過它真的會動。複製進去的那份，後面沒有任何一步把它帶回來。

執行檔裡有一整批講 connector-downloads 的字串，說那些檔案可能是某個 session 唯一的產出、所以不會替你刪。352 和 358 都是 27 處。我把檔案放進 worktree 的 `connector-downloads/` 再跑一次：沒加進 `.gitignore` 的時候擋下來了，吐的是那句通用的 uncommitted changes；加進去之後就直接刪掉。兩條路都沒叫出那些字串。

## 對你的流程有什麼影響

1. 背景 agent 的 worktree 裡有東西要留，收掉之前自己拷出來。沒有任何一層會替你擋：

   ```bash
   git -C .claude/worktrees/<name> status --short --ignored
   ```

   `!!` 開頭的那幾行就是 `claude rm` 看不見的。我拿它掃過埋了 `dist/`、`.env`、`coverage/` 的 worktree，三個都列出來。

2. 別把 `.worktreeinclude` 當成那份 `.env` 還在的理由。它只管複製進去，回程沒有對應的動作。worktree 裡那份如果被 agent 改過、或是它自己生出來的，刪掉就沒了。

3. 看 `claude rm` 的輸出判斷不了。它回 `removed` 的意思是 git 沒話說。要確定就在跑之前做第 1 點。

4. `cleanupPeriodDays` 帶的那個定期清掃照同一條規則走。你手不碰，時間到了一樣會收，所以 worktree 裡的 build 產物別當暫存用。

5. `--force-remove-worktree` 和 `--discard-unpushed` 要先跑一次 `claude rm <id>` 被擋、把它印的 worktree-id 抄下來，第二趟才帶得上去。直接猜一個值會被退。主 help 裡看不到這兩個，只有 `claude rm --help` 有。

6. 執行檔裡那些 connector-downloads 的保證別信。文案讀起來像有一層專門的保護，實測擋下檔案的是 git。真要留連接器抓回來的東西，當成第 1 點的一部分處理。

7. 359 還是別等。12 月量得到的完整空窗最長才 74.5 小時（2.1.337 到 2.1.339），現在這段已經 212.6 小時，不過去年同一個檔期停過 336.5 小時（2.0.76 到 2.0.77，2025-12-22 起算）。要確認自己問：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
