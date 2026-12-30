---
title: "沒有新版：2.1.358 空了 140 小時，`claude -p` 裡專案的 allow 規則一條都不算數"
description: "連續第六天沒有新版。回頭量 claude -p 到底讀不讀得到專案的 .claude/settings.json，答案是 deny 算數、allow 不算數，而 --restricted 兩個都不讀，還不印半個字。"
published: 2026-12-30
category: "Changelog"
tags: ["claude-code", "changelog", "permissions", "headless", "ci"]
annotation: "`--restricted` 把 deny 一起拿走，而且不說一聲"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 140.4 小時 |
| packument | `time.modified` 停在 12-24 04:00 UTC，592 個版本，拉 `2.1.359` 回 404 |
| `stable` | 還是 2.1.352，12-17 15:32 UTC 發的，到這篇 12.36 天 |
| 專案的 `allow` 在 `-p` 裡 | 不算數。stderr 一行 `this workspace has not been trusted`，工具照樣被擋（本機實測）|
| 同一個檔案裡的 `deny` | 照常生效（本機實測＋官方文件）|
| 同一條 `allow` 改用 `--settings` 帶 | 生效，不吃 trust 這一關（本機實測）|
| git repo 的 root 標了 trust | 從子目錄起跑，子目錄自己的 `allow` 也算數（本機實測）|
| 同樣的目錄結構但沒有 `.git` | 父目錄標了也沒用，子目錄的 `allow` 還是被丟掉（本機實測）|
| `--restricted` 碰 `deny` | 一起丟掉。同一條規則，不加旗標時擋住 `Read`，加了就把檔案內容讀出來（本機實測）|
| 丟掉的時候有沒有說一聲 | 沒有。stderr 全空，`permission_denials` 是空陣列（本機實測）|
| `--restricted` 拿掉哪些工具 | `Bash`、`Workflow`、`Monitor`、`CronCreate` 不見了，`Agent`、`Skill`、`Write`、`Edit` 留著；文件另外說 `WebFetch` 也拿掉（本機實測＋官方文件）|
| `--restricted` 配 `--settings` 裡的 hook | 照跑。我埋的那支在 `Read` 之前以 uid 0 執行完（本機實測）|
| `bypassPermissions` 配 `--restricted` | 開機就擋，exit 1，一個 token 都沒花（本機實測）|
| 352 和 358 的這塊 | `--restricted` 相關字串 15 比 15，沒動過（本機實測）|

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間全是 npm 發佈時間。

## 為什麼要改

[permissions 頁](https://code.claude.com/docs/en/permissions)把分法寫得很清楚（官方文件）：

> `permissions.allow` rules and `permissions.additionalDirectories` entries in a project's `.claude/settings.json` grant capability, so Claude Code applies them only after you accept the workspace trust dialog for that folder. `deny` and `ask` rules aren't affected, since they only restrict.

放行的規則要等你點頭，擋人的規則不用。拿一個沒讀過的 repo 來跑，這樣分是對的。問題在下一句：

> Claude Code shows the trust dialog in interactive terminal sessions, but not in `claude -p` or SDK sessions.

CI 裡那個對話框永遠不會出現，於是「等你點頭」在 `-p` 底下就等於「永遠不算數」。[issue 79707](https://claudeissues.com/issue/79707-no-non-interactive-way-to-trust-a-workspace-headless-claude-p-silently-ignores-p) 要的正是一個非互動的信任指令，到現在還沒有（社群）。

`--restricted` 走的是另一條路。文件寫它 loads only managed settings and `--settings`，這句讀起來像多一層防護，實際動作是把你整個設定檔抽掉，`deny` 也跟著走。而且它什麼都不印。trust 那條至少還在 stderr 留一行，設定檔整個被忽略的時候，`permission_denials` 是空的，stderr 也是空的。

## 對你的流程有什麼影響

1. 先確認 CI 裡的 `-p` 有沒有靠專案的 allow 過日子。那行警告只走 stderr，收起來當閘門：

   ```bash
   claude -p "$PROMPT" 2>cc.err
   if grep -q 'has not been trusted' cc.err; then cat cc.err >&2; exit 1; fi
   ```

2. 規則搬去 `--settings`。我會整包搬，不要兩邊各留一半。它不吃 trust 這一關，`allow` 和 `deny` 都照算，而且 `--restricted` 底下只剩它讀得到：

   ```bash
   claude -p --settings .ci/claude-settings.json "$PROMPT"
   ```

3. 想留在專案設定檔裡的話，trust 要標在 repo root，不是你 `cd` 進去的那一層：

   ```bash
   jq --arg p "$(git rev-parse --show-toplevel)" \
      '.projects[$p].hasTrustDialogAccepted = true' \
      ~/.claude.json > ~/.claude.json.new && mv ~/.claude.json.new ~/.claude.json
   ```

   我在 repo 裡從子目錄起跑，子目錄的 allow 生效了；同一個結構拿掉 `.git`，父目錄標過也沒用。

4. `--restricted` 一定配 `--settings` 一起下。單獨用它，你寫的每一條 deny 都不算數，而且沒有任何訊息告訴你，`permission_denials` 回空陣列。

5. 別把 `--restricted` 讀成「跑不了指令」。`Bash` 確實拿掉了，`--settings` 裡的 hook 照樣跑，我埋的那支在 `Read` 之前就以 uid 0 跑完。要真的縮小範圍得用 `--setting-sources user` 或 `--bare`，那兩個管的是設定從哪幾個來源讀，跟工具清單是兩件事。

6. `bypassPermissions` 配 `--restricted` 不用自己測，開機就擋。`--dangerously-skip-permissions` 走同一條路，同樣 exit 1。

7. 359 還是別等。140.4 小時是連續第四天刷新這個月的紀錄，但去年這個檔期停過 336.5 小時。要確認就自己拉：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
