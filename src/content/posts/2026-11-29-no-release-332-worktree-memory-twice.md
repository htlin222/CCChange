---
title: "沒有新版：2.1.332 修掉 worktree 裡 CLAUDE.md 被送兩份"
description: "24 小時內沒有新版。332 裡唯一值得為它升版的修正：用 EnterWorktree 進去之後，CLAUDE.md 和 rules 檔會整份再送一次。"
published: 2026-11-29
category: "Changelog"
tags: ["claude-code", "changelog", "worktree", "memory", "context"]
annotation: "同一個檔案，從兩條路徑各撿一次"
---

## 改了什麼

沒有新版。2.1.332 在 11/24 22:06 UTC 上 npm，到現在 98.3 小時。

| 項目 | 現狀 |
| --- | --- |
| `latest` / `next` | 都還指 2.1.332 |
| `stable` | 2.1.326，11/16 18:43 UTC 推的，落後六個版、12.2 天 |
| 官方 CHANGELOG | 最新一節還是 2.1.332 |
| 這篇要講的 | 進 worktree 之後 CLAUDE.md 和 rules 檔被送第二次 |
| 觸發的是哪條路 | `EnterWorktree`，不是 `claude --worktree` 起的那種 |

`anthropics/claude-code` 的 `pushed_at` 又拿不到，容器的 egress 讓 GitHub API 回 403。時間都來自 npm registry。

## 為什麼要改

`.claude/worktrees/wt1` 這個位置本身就在主 checkout 底下。規則檔是從工作目錄往上找的，走到 worktree 根目錄撿一份，再往上走到 repo 根目錄又撿一份。兩條路徑指向同一個檔案，而沒有人比對過它們是不是同一份。這類回報從春天排到現在都還有人在開，其中一個量到指令檔吃掉 109k token，每個 rules 檔都列兩次（社群）。

[官方文件](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees)講的是另一回事。worktree 放在預設的 `.claude/worktrees/` 底下時，指令檔「takes the instruction files it starts with from your main conversation, not from its worktree」，worktree 根目錄那一份不該載。331 載了。

我拿一個 37,836 byte 的 CLAUDE.md 量過，單獨一份值 14,458 token。叫 session 用 `EnterWorktree` 進去、在裡面讀一個檔案，下一輪的 context 在 331 是 78,029 和 78,054（跑了兩次），332 是 63,478。差的 14,576 剛好是一份（本機實測）。

332 多了一個叫 `filterDuplicateMemoryAttachments` 的函式，331 的執行檔裡一次都沒有。是新程式，不是把本來就在的開關打開（本機實測）。

## 對你的流程有什麼影響

1. 出刊這條不用管。整個流程從頭到尾不進 worktree，而且這個 repo 連 `.claude/rules/` 都沒有，`CLAUDE.md` 也只有 3,984 byte（本機實測）。
2. 會叫 Claude「開個 worktree 做」的那些 session 升到 2.1.332。觸發點是 `EnterWorktree` 這顆工具，`claude --worktree` 起的不算：我在 331 上用 `--resume` 回 worktree，context 61,744，332 是 61,787，兩邊沒差。changelog 把 resume 也寫進去了，我做不出來（本機實測）。
3. `stable` 那台現在是 2.1.326，照樣送兩份。要嘛改走 `latest`，要嘛那台別碰 worktree。
4. 自己要確認的話接 [`InstructionsLoaded`](https://code.claude.com/docs/en/hooks#instructionsloaded) hook，把 `file_path` 和 `load_reason` 印出來，同一個檔案出現兩次就是它。這個事件擋不了東西，只能記錄。
5. 驗的時候別把測試 repo 放在 session 的 scratchpad 底下。同一份 repo、同一顆執行檔，放 `/home/user` 或 `/tmp` 底下 CLAUDE.md 會載進去（context 61,356），放進 scratchpad 一個字都不載（46,898），而且不會有任何警告（本機實測）。
