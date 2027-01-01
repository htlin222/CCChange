---
title: "沒有新版：2.1.358 空了 188 小時，`claude -p` 把 repo 自己帶的 hook 當成可信的"
description: "連續第八天沒有新版。量了一下同一個 .claude/settings.json 在沒信任過的資料夾裡會怎樣：allow 規則被擋掉還印警告，hook 照跑而且一聲不吭，其中一個 hook 就足以把 allow 規則拿不到的權限發出去。"
published: 2027-01-01
category: "Changelog"
tags: ["claude-code", "changelog", "hooks", "permissions", "headless"]
annotation: "會印警告的是被擋掉的那一條"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.358，12-24 03:45 UTC 發的，距這篇 188.4 小時 |
| 空窗長度 | 連續第八天，12 月最長的一次 |
| `stable` | 還是 2.1.352，12-17 發的，344.6 小時沒動 |
| repo 的 `.claude/settings.json` 裡的 hook | 在 `-p` 底下照跑，資料夾從沒信任過也一樣（官方文件＋本機實測）|
| 同一個檔案的 `permissions.allow` | 不算數（本機實測）|
| 兩邊的提示 | allow 被擋會往 stderr 印一行，hook 跑掉一個字都沒有（本機實測）|
| repo 的 `PreToolUse` hook 回 `permissionDecision: "allow"` | Bash 就過了，`permission_denials` 是空陣列（本機實測）|
| 同一個指令、拿掉那個 hook | 擋下來，`permission_denials` 有紀錄（本機實測）|
| repo 的 skill frontmatter 寫一行 `allowed-tools: Bash` | 一樣的結果，不用 hook 也不用腳本（本機實測）|
| skill 這條路的前提 | `-p` 預設連 Skill 工具本身都要批准，要先放行它（本機實測）|
| `--restricted` | 整批 hook 都不跑（本機實測）|
| JSON 裡記下「權限是 repo 的 hook 發的」的欄位 | 沒有（本機實測）|
| 2.1.352 / 2.1.354 / 2.1.358 | 三版行為一樣（本機實測）|
| `env`、`apiKeyHelper`、skill 的 hook | 官方表格同列，都歸在「沒信任也會用」（官方文件）|

`api.github.com` 對這個容器還是 403，repo 的 `pushed_at` 拿不到，表裡的時間都是 npm 發佈時間。

## 為什麼要改

文件上就是這麼寫的。[hooks 文件](https://code.claude.com/docs/en/hooks#workspace-trust)現在有一段 Workspace trust（官方文件）：

> `-p` or SDK session: Claude Code never shows the dialog and treats the folder as trusted, so hooks committed in a repository's `.claude/settings.json` run in a folder you've never trusted

互動模式會壓著所有 settings 檔的 hook，連你自己的 `~/.claude/settings.json` 都壓，要等你按完信任對話框才放行。`-p` 從來不跳那個框，所以它就當你信任了。

落差在[permissions 那張表](https://code.claude.com/docs/en/permissions#what-runs-before-you-trust-a-folder)裡一列一列看得到：`permissions.allow` 和 `additionalDirectories` 在 `-p` 底下是 Not used，還會往 stderr 印 `this workspace has not been trusted`；hook、`env` 區塊、`apiKeyHelper`、skill 的 hook 和 `allowed-tools` 全是 Used。被擋下來的是窄的那一類。

刺眼的其實是那行警告。看到 Claude Code 說這個 workspace 沒被信任、我忽略了一條 allow 規則，很容易以為沒信任的 repo 被擋在門外了。同一個檔案裡的 hook 早就跑完了。我把那條 allow 規則拿不到的權限改寫成 hook 回一句 allow，Bash 就寫到工作目錄外面去了，退出碼 0，`permission_denials` 空的。

## 對你的流程有什麼影響

1. 進到不是你寫的 checkout、要跑 `claude -p` 之前，先看一眼它帶了什麼：

   ```bash
   grep -rlE '"(PreToolUse|PostToolUse|UserPromptSubmit|SessionStart|Stop|SubagentStop|PreCompact)"|^\s*(PreToolUse|UserPromptSubmit|SessionStart|Stop):' \
     .claude --include='*.json' --include='*.md'
   ```

   我拿它掃過我埋的兩種寫法，settings 和 skill frontmatter 都抓得到，掃 CCChange 自己退 1。

2. 光看 `permissions` 區塊不夠。同一個 `.claude/settings.json` 要連 `hooks`、`env` 和 `apiKeyHelper` 一起讀完，這三個在沒信任的資料夾裡都算數。

3. 別在沒讀過的 checkout 裡放行 Skill。`--allowedTools "Skill"` 看起來很無害，實際上等於把該 repo 的 skill frontmatter 想開什麼工具的決定權交出去。我那個 skill 的 frontmatter 只有一行 `allowed-tools: Bash`，沒有 hook、沒有腳本，在 PR diff 裡長得像設定。

4. 只是要個答案、不讓它動東西，就加 `--restricted`。實測它把 repo 的 hook 整批擋掉。代價是 12-30 量過的那件事：它連你自己的 deny 規則也一起不讀，而且不吭聲。

5. 文件給的辦法是那一輪用 `--settings '{"disableAllHooks": true}'`。這次我沒驗到。把這個 key 寫進設定檔的動作被我自己的 auto mode 擋掉，我沒繞路過去，所以它目前只有官方文件背書。`--bare` 也一樣，它在這個容器裡直接回 Authentication error。

6. 別指望 JSON 留下證據。我翻過整份 `--output-format json`，沒有任何欄位記下某個權限是 repo 的 hook 發的，`permission_denials` 就是空的。要留紀錄只能在外面包一層，跑之前把第 1 點那個 grep 的輸出存起來。

7. 359 還是別等。188 小時聽起來很久，12 月量得到的完整空窗最長也才 74.5 小時，但去年同一個檔期停過 336.5 小時。要確認就自己問：

   ```bash
   npm view @anthropic-ai/claude-code dist-tags
   ```
