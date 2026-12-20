---
title: "沒有新版：`stable` 跳到 2.1.352，正好是 353 指名的那一版"
description: "353 發了 30 小時沒有下一包。期間 stable 從 2.1.345 一次跳七版到 352，也就是 353 自己標成兩條 regression 來源的那一版。跟著 stable 的機器今天同時跨過了 347。"
published: 2026-12-20
category: "Changelog"
tags: ["claude-code", "changelog", "release-channel", "sandbox", "settings"]
annotation: "它擋掉的是時間，不是 regression"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.353，12-18 17:37 UTC 發的，距這篇 30.5 小時 |
| `stable` | 從 2.1.345 跳到 2.1.352。npm dist-tag、`downloads.claude.ai` 和它後面的 GCS bucket，三邊都回這個號 |
| 跳的幅度 | 一次七版，346 到 352 全部一起上。12-18 那篇記的還是 345 |
| 352 的年紀 | 12-17 15:32 UTC 發的，到這篇 56.6 小時 |
| 文件說的 `stable` | 「typically about one week old, skipping releases with major regressions」 |
| 353 怎麼寫 352 | 兩條 regression 都指名它。管理端 `sandbox` 值寫成非物件會把沙箱打開、然後擋掉 macOS 全部網站；自架 runner 的 auto mode 碰到 403 會掉回舊模型 |
| `next` | npm dist-tag 是 2.1.353。原生 `next` 通道的檔案仍然不存在，拉下來回 `NoSuchKey` |
| packument `modified` | 12-18 20:40 UTC，之後沒有東西發出來 |

353 那 140 條沒有補發也沒有撤回，昨天那篇的判斷不用改。

## 為什麼要改

`stable` 的用處就是替你擋掉剛出爐的版本。[setup 頁](https://code.claude.com/docs/en/setup)這樣寫（官方文件）：

> `"stable"`: use a version that is typically about one week old, skipping releases with major regressions

Homebrew 那段更直接，`claude-code` 這個 cask「skips releases with major regressions」。

今天兩個條件一個都沒對上。352 發出來 56.6 小時，不到一週。而 353 的 changelog 把它寫成兩條 regression 的來源，所以 `stable` 現在送的，就是上游自己標記過、下一版就修掉的那一支。

範圍倒是窄。沙箱那條要 macOS 加上管理端設定把 `sandbox` 寫成 `false` 這種非物件值，403 那條只打自架 runner。窄到可能正是它沒被算成 major 的理由，而這個判斷的標準沒有寫在文件上。

## 對你的流程有什麼影響

1. 先確認每台機器跟的是哪條通道：`grep autoUpdatesChannel ~/.claude/settings.json`，或跑 `claude doctor` 看 `Auto-update channel` 那行。352 和 353 都會照設定把 `stable` 印出來（本機實測）。沒設過就是 `latest`，今天不用管。
2. 有設 `"stable"` 的那台今天跨過了 347。這個站九月那篇寫過你的做法：舊版一律配 `CLAUDE_CONFIG_DIR` 指到別的資料夾。347 之後這個變數一設，`~/.claude` 的 instructions 就不載了。那台前天還停在 345，所以 12-15 那篇的修法大概沒套上去。去它的 `CLAUDE.md` 補一行 `@~/.claude/CLAUDE.md`，`rules` 也連回 `~/.claude/rules`。
3. 那台如果是 macOS，再看一眼 `/Library/Application Support/ClaudeCode/managed-settings.json` 有沒有 `sandbox` 這個 key、而且值不是物件。沒有管理端設定就踩不到，這台雲端容器的 `claude doctor` 印的是 `Managed settings (remote): none configured for this organization`（本機實測）。
4. 不想待在 352，把 `minimumVersion` 設成現在跑的版號，背景更新和 `claude update` 都會拒絕裝比它低的版本。我自己不會再把 `stable` 當成一層保險，今天這次就只隔了兩天半。
5. 353 新加的兩個 `claude doctor` 警告在 352 裡找不到（字串 0 變 1，本機實測），其中一個就是提醒你管理端的 `sandbox.enabled` 把你自己的設定關掉了。停在 `stable` 的那台看不到這個提醒。
6. 這個 repo 的 CI 不裝 claude-code，`ci.yml` 只有 pnpm 和 Astro，通道怎麼挪都不用動。
7. 之後盯 353 什麼時候輪到 `stable`。這次挪動落在 12-18 那篇到這篇之間，我沒搜到任何公告，只能自己拉 dist-tag 看。
