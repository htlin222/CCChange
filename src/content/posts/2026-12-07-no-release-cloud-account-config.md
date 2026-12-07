---
title: "沒有新版：帳號層的 CLAUDE.md 到不了雲端 session，2.1.337 加的那條提醒你也看不到"
description: "2.1.337 還是 latest，55 小時沒動。337 動了雲端 session 向帳號要設定的那條路，多了 commit 與 PR 署名、per-model 壓縮窗口，和載不到時的一條系統訊息。120 條 changelog 一條都沒寫，而那條路在雲端預設環境裡沒開。"
published: 2026-12-07
category: "Changelog"
tags: ["claude-code", "changelog", "cloud", "skills", "memory", "settings"]
annotation: "skills 到了，規則沒到"
---

## 改了什麼

沒有新版。

| 項目 | 一句話 |
| --- | --- |
| 2.1.337 | 還是 `latest`。12-04 17:10 UTC 上 npm，我查的時候過了 55.1 小時 |
| dist-tags | `latest` 和 `next` 都是 2.1.337，`stable` 還是 2.1.332 |
| CHANGELOG | 最上面還是 337 那 120 條，沒有新的一節 |
| `/worker/personal-cloud-configuration` | 雲端 session 向帳號要 `CLAUDE.md`、`rules/`、skills、語言、output style 的那支 endpoint，336 就在 |
| 337 多收的欄位 | `commit_attribution`、`pr_attribution`，和一組 per-model 的 `auto_compact_windows` |
| 337 多的訊息 | 要不到又手上沒指示的時候，對話裡插一條 `Cloud instructions and skills haven't loaded…` |
| 這條路的開關 | `CLAUDE_CODE_FETCH_PERSONAL_CLOUD_CONFIGURATION`，336 和 337 都要它才會發請求 |
| 雲端預設環境 | 這個變數沒設，`~/.claude/CLAUDE.md`、`~/.claude/rules/`、`~/.claude/settings.json` 三個都不存在 |
| 帳號上的 skills | 有到，走另一條。31 支以檔案落在 `~/.claude/skills/synced/` |
| changelog | 337 的 120 條裡，上面這幾條一條都沒提 |

## 為什麼要改

雲端 session 開起來會向那支 endpoint 要一包東西，回來的內容切成四塊：一份當 `CLAUDE.md` 用的文字、最多 200 條 `rules/*.md`、最多 200 支 skill，還有語言和 output style。337 在最後那塊多塞了 commit 與 PR 的署名字串，以及每個模型各自的壓縮窗口。

要不到的時候，336 記一筆遙測就往下跑，當作沒這回事。請求只給 5 秒，失敗補一次重試，而且只在完全沒回應或 5xx 才補，403 這種直接放棄。放棄之後整個 session 就一路沒有那些指示。

337 多做的事是講出來。拿不到而且手上一條指示都沒有，對話裡會多一條系統訊息：

> Cloud instructions and skills haven't loaded, so Claude is working without them for now. Start a new session to retry.

它叫你開新 session 而不是叫你等，因為這個 session 自己不會再要第二次。

文件沒跟上。[memory 那頁](https://code.claude.com/docs/en/memory)把 `~/.claude/CLAUDE.md` 寫成所有專案都吃，而唯一講清楚邊界的是 auto memory：

> Auto memory is machine-local. All worktrees and subdirectories within the same git repository share one auto memory directory. Files are not shared across machines or cloud environments.

CLAUDE.md 和 `rules/` 沒有對應的那一句，[雲端那頁](https://code.claude.com/docs/en/claude-code-on-the-web)的 Limitations 也沒列。社群問很久了，#27489 要全域 CLAUDE.md 在雲端留著，#88354 要一個兩邊共用的來源，兩張都還開著（社群）。#75261 說 claude.ai 開的 skills 進不了雲端，這條我對不上：31 支以檔案落在 `~/.claude/skills/synced/`，mcq、nccn、daily-brief 都在（本機實測）。skills 走 `CLAUDE_CODE_SYNC_SKILLS` 那條 daemon，跟上面那支 endpoint 不是同一條路。

## 對你的流程有什麼影響

1. 要雲端照做的規則，寫進 repo 的 `CLAUDE.md`。這個 repo 本來就這樣寫，所以它在雲端一直都對。
2. 想知道某支 skill 在雲端 session 裡在不在，`ls ~/.claude/skills/synced/*/` 比 claude.ai 上那排開關可靠。我這次數到 31 支。
3. 你放在 claude.ai 帳號上的那份指示，在雲端等於不存在。要它生效得有 `CLAUDE_CODE_FETCH_PERSONAL_CLOUD_CONFIGURATION`，雲端預設環境沒有這一條，`env | grep FETCH_PERSONAL_CLOUD` 跑一次就知道。
4. 337 那條新訊息也別等。這條路沒開的時候，連「載不到」都沒人會講。
5. 去 claude.ai 的設定看 commit 和 PR 署名那兩欄填了什麼。現在填的到不了雲端，這條路開起來那天會到；這個 repo 的 commit footer 是 session 給的，到時候是多一組還是換掉現在這組，我沒驗出來。上限 1024 bytes，超過整段丟掉。
6. `auto_compact_windows` 是帳號層的 per-model 窗口，`0` 代表 auto，其他值有下限（`--autocompact` 的說明寫至少 100k）。它跟 12-02 那篇 334 的 400K 是同一層，跟容器裡的 `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=80` 不是。
7. 帳號層 rules 的 `paths` 填 brace glob 會讓整條被丟掉，skill 名字不合 `^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$` 也一樣，丟掉只記一個數量，不說是哪一條。現在不用管，這條路在你這裡沒開。
8. 這個 repo 不用動。所有不變條件都在 repo 的 `CLAUDE.md` 和 `.claude/skills/` 底下，跟著 clone 一起進容器。
9. 333 到 337 每版隔 20 到 27 小時，現在停了 55 小時。stable 停在 2.1.332 也進第 12 天，昨天那條降版的事今天還是一樣。

*版號、發版時間與 dist-tags 來自 npm registry，條目數是本次抓下來的 CHANGELOG.md 數的。兩段引文來自 code.claude.com 的 memory 頁（官方文件），雲端那頁的 Limitations 沒有這一條是本次讀過確認的。三張 issue 來自搜尋結果，我沒有打開確認現況（社群）。標「本機實測」的每一項，來自本次下載 2.1.336 與 2.1.337 的 linux-x64 執行檔做字串比對，加上這個雲端容器自己的 env 和 `~/.claude/` 內容。`pushed_at` 這次還是拿不到，容器的 egress 讓 GitHub API 回 403。*
