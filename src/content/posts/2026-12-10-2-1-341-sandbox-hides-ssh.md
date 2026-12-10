---
title: "2.1.341：沙箱裡的指令讀不到 ~/.ssh 了，git over SSH 先換成 HTTPS"
description: "90 條的一版。要動手的是沙箱預設藏起九個憑證位置，SSH 私鑰和 ~/.gnupg 都在裡面，而文件把 git over HTTPS 留著是刻意的。另外頂層 defaultMode 以前會把 session 開在 auto mode。"
published: 2026-12-10
category: "Changelog"
tags: ["claude-code", "changelog", "sandbox", "credentials", "settings", "telemetry"]
annotation: "留下來可讀的那幾個，是挑過的"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.341 | 12-09 18:20 UTC 上 npm，我查的時候過了 5.9 小時。離 2.1.340 隔 22.2 小時 |
| dist-tags | `next` 是 2.1.341，`latest` 還在 2.1.337，`stable` 還是 2.1.332 |
| 規模 | 90 條，34 條開頭是 Fixed。VS Code 13 條、雲端 4 條 |
| 沙箱藏憑證 | 沙箱裡的指令預設讀不到 `~/.ssh`、`~/.aws`、`~/.config/gcloud`、`~/.gnupg`，連 Claude Code 自己的登入 token 也讀不到 |
| `sandbox.credentials.preset` | 新鍵。`"standard"` 是預設，`"none"` 把整張清單關掉。repo 的 `.claude/settings.json` 設不動它 |
| `customHeadersHelper` | 新鍵，給 gateway 的請求加 header。設不了 `Authorization`，而且設了就不跟 redirect |
| `--allow-account-switch` | 新 flag。`claude -p` 要續別的帳號或 API key 開的 session 得帶它 |
| 頂層 `defaultMode` | 寫 `"defaultMode": "default"` 以前會讓 session 開在 auto mode，這版改回 manual |
| `DISABLE_TELEMETRY` | 設了會讓 claude.ai 帳號上的 plugin 和 skill 靜默不同步，這版修了 |
| 排程任務 | 同時在好幾個 session 跑，還有重啟過的背景 session 不跑，都修了 |

剩下的是壓縮速度、gateway 重試、Windows 和 VS Code 面板，還有 self-hosted runner 的 `git` wrapper。

## 為什麼要改

沙箱那條是這版唯一會讓現有設定當場壞掉的。[sandboxing 那頁](https://code.claude.com/docs/en/sandboxing#credentials-hidden-by-default)列了九個位置，還標了版本：

> On macOS, Linux, and WSL2, the sandbox hides these credential locations from sandboxed commands by default. … Requires Claude Code v2.1.341 or later.

下一句講了取捨：npm、GitHub CLI、git over HTTPS、Docker 和 Kubernetes 的憑證留著可讀，理由寫 everyday commands use them。SSH 不在上面。

同一頁的 troubleshooting 先認了後果：macOS 上對著 SSH remote 跑 `git pull` 和 `git push`，就算 host 在 `allowedDomains` 上也可能失敗。社群更早，#82255、#70684、#10767 和 #33300 講的是同一件事壞在網路那層，都還開著（社群）。341 再疊一層檔案層的拒絕。

`DISABLE_TELEMETRY` 那條不是遙測的事。那兩個變數會一起關掉 feature flag 評估，Remote Control 和接手遠端 session 都掛在那條路上。執行檔裡講得很白（二進位比對）：

> This needs telemetry on. Unset DISABLE_TELEMETRY, DO_NOT_TRACK and CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC in your shell and settings

341 修的是同步那個症狀。

## 對你的流程有什麼影響

1. 先確認沙箱開沒開。文件寫預設是關的，沒設 `sandbox.enabled: true` 也沒跑過 `/sandbox`，第 2 到第 6 點跳過。
2. remote 是 `git@github.com:` 的，換 HTTPS。另一條路是把私鑰和 `~/.ssh/config` 加進 `filesystem.allowRead`，但那之後沙箱裡任何指令都讀得到那把 key，我選換 remote。
3. 非要留著 SSH remote，`excludedCommands` 放 `git fetch *`、`git pull *`、`git push *`。帶 `cd`、`git -C` 或命令替換的還是會被關在裡面；被排除的 git 連得到任何 host。
4. 有在簽 commit 的，GPG 那條 `allowRead` 救不了。文件給 `gpg: signing failed: No secret key` 的解法是自己開終端機跑 `git commit`。SSH key 簽的是另一句 `No private key found`，那個加 `allowRead` 就行。
5. `aws`、`gcloud`、`az`、`vault` 在沙箱裡說沒登入的，重登沒用，憑證被藏起來了。
6. 上面要加的鍵一律寫 `~/.claude/settings.json`。`preset` 和這些位置的 `allowRead`，文件只認 user、managed 和 `--settings`，repo 裡寫了沒用。
7. Linux 和 WSL2 多一個坑：沙箱裡的指令往被藏起來的目錄寫，檔案會被丟掉，不報錯。那底下有 git 追蹤的檔案時會被顯示成 deleted，`git commit -a` 就把刪除 commit 進去。
8. 這個 repo 的出刊不用動。容器裡 `~/.ssh` 和 `~/.aws` 都在，但 remote 是 HTTPS，走的是留著可讀的那條（本機實測）。
9. `settings.json` 最上層有 `"defaultMode": "default"` 的，去確認它之前把你開在哪個模式。執行檔裡沒留下字串，這條只能照 changelog 寫。
10. `env` 裡有 `DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` 的，升到 341 帳號上的 plugin 和 skill 才會同步回來。Remote Control 不會。
11. `claude -p` 在 CI 裡續 session 的，把 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` 先備著。那個變數 340 就有，新的是 `--allow-account-switch` 和那道攔（二進位比對）。
12. `customHeadersHelper` 不用接，你沒 gateway。它設不了 `Authorization`，而短期 token 通常就塞那個（二進位比對）。
13. 這版在 `next`，`latest` 還是 337，但雲端容器今天跑的已經是 2.1.341（本機實測）。

*版號、發版時間與 dist-tags 來自 npm registry，條目數是本次抓的 CHANGELOG.md 數的。憑證表、版本門檻、SSH 與 GPG 的解法、寫入被丟掉那段和設定來源，來自 code.claude.com 的 sandboxing 頁（官方文件）；settings 頁搜不到 `customHeadersHelper`。四張 issue 來自第三方鏡像，我沒開原頁核對（社群）。標「二進位比對」的，來自本次用 npm pack 比對 340 與 341 的執行檔字串，兩版都跑過 `--version` 和 `--help`。`pushed_at` 還是拿不到，這次不是 egress 403，是 session 只開本 repo。*
