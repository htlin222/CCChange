---
title: "2.1.340：accept edits 不再自動放過 mv，官方文件還列著它"
description: "75 條的一版，VS Code 只占 6 條。要動手的是 accept edits 底下的 mv，permission-modes 那頁還寫著它自動通過。auto mode 擋 MCP 瀏覽器那條則完全沒有文件。"
published: 2026-12-09
category: "Changelog"
tags: ["claude-code", "changelog", "permissions", "auto-mode", "hooks", "mcp"]
annotation: "文件和執行檔講的不是同一件事"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 2.1.340 | 12-08 20:08 UTC 上 npm，我查的時候過了 4.0 小時。離 2.1.339 隔 24.4 小時 |
| dist-tags | `next` 是 2.1.340，`latest` 還在 2.1.337，`stable` 還是 2.1.332 |
| 規模 | 75 條。339 有 123 條、其中 42 條是 VS Code，這次只有 6 條 |
| accept edits 的 `mv` | 每個 `mv` 都要問。headless、背景、排程在這個模式底下要有 `Bash(mv *)` 才過 |
| auto mode 擋瀏覽器 | MCP 的瀏覽器和模擬器動作被安全檢查點到就拒，allow 規則壓不過，重試也不會過 |
| 改 tool input 的 hook | changelog 說修了。那段拒絕的字在 340 的執行檔裡一個字沒變 |
| frontmatter 上限 | 專案和 plugin 的 skill、command、agent，frontmatter 超過 64 KB 或 YAML alias 太多就不載 |
| 339 的 plugin 回歸 | 升級會把某些 plugin 關掉，這版修了 |
| `lockedEffortLevel` | managed settings 新鍵，組織可以鎖住 effort level |

剩下的是 gateway 稽核欄位、self-hosted runner 改用 `managed-settings.json` 的雲端帳、Windows 的反斜線處理，還有 `claude -p` 存不了 transcript 時多一句警告。單人帳號、Linux 或 Mac，這些都不用管。

## 為什麼要改

`mv` 的麻煩不在改動本身，在文件沒跟上。[permission-modes](https://code.claude.com/docs/en/permission-modes) 現在還寫著：

> In addition to file edits, `acceptEdits` mode auto-approves common filesystem Bash commands: `mkdir`, `touch`, `rm`, `rmdir`, `mv`, `cp`, and `sed`.

同一頁「還是會問你」那張清單裡也沒有 `mv`。但 340 執行檔自己的兩處說明都把它拿掉了：`commands such as rm and mv` 變成 `rm and cp`，`rm, mv, cp, and sed` 變成 `rm, cp, and sed`（二進位比對）。照文件排的人會以為 `mv` 還在白名單上。

官方沒說為什麼挑 `mv`。七個裡面只動它，`cp` 留著，差別就是 `mv` 會把原來那份弄掉，這是我的讀法，changelog 沒解釋。

auto mode 擋 MCP 瀏覽器動作那條更乾脆，文件上沒有這件事。permission-modes 講的是 Claude in Chrome 的瀏覽器動作，MCP 伺服器的瀏覽器和模擬器完全不在那頁上。

## 對你的流程有什麼影響

1. 這個 repo 不用動。`.claude/settings.json` 沒設 `defaultMode`，排程出刊跑的是 auto mode，`mv` 那條碰不到它。
2. 別處有用 `--permission-mode acceptEdits` 跑 `claude -p` 的，現在就把 `Bash(mv *)` 補進 allow。不補的話 `mv` 會停在那裡等人答，而那邊沒有人。
3. 昨天那批 PreToolUse hook，會改 tool input 的那些，不要因為 changelog 寫了修好就收手。`a hook changed this call's input after auto mode reviewed it` 這段字 339 和 340 一模一樣，動的是什麼時候觸發，不是那條拒絕不見了（二進位比對）。
4. auto mode 底下在跑 Playwright MCP 的，心裡先有個底：被點到的動作是直接拒，重試不會過。執行檔新加的那句很白，`Other browser actions that need the check are refused too, and retrying won't help`，唯一的出路是換 permission mode（二進位比對）。
5. skill 和 agent 的 frontmatter 不用量。64 KB 算的是 YAML 頭而不是整個檔，正常的 skill 差了三個數量級。真的沒載到的時候 `/status` 會點名是哪個檔。
6. 升完版看一眼 plugin 清單。被 339 關掉的那些不會自己回來。同一類的通報（#76064，`settings.json` 被重寫時第三方 plugin 靜默消失）9 月被 bot 以沒人回應關掉、10 月鎖起來，整串沒有 maintainer 回過話（社群）。
7. 這版在 `next`。留在 `latest` 的話，上面只有第 3 點今天就會咬到你。

*版號、發版時間與 dist-tags 來自 npm registry，條目數是本次抓下來的 CHANGELOG.md 數的。permission-modes 的引文與該頁對 MCP 瀏覽器動作的沉默，來自 code.claude.com（官方文件）。issue #76064 的狀態與引述來自 GitHub（社群）。標「二進位比對」的每一項，來自本次用 npm pack 下載並比對 2.1.339 與 2.1.340 兩版 linux-x64 執行檔的字串。兩版都實際跑過 `--version`，帶著 `NODE_OPTIONS=--inspect` 也都正常啟動，所以那條啟動失敗的修正我沒有重現出來，沒寫進上面。`pushed_at` 一樣拿不到，容器的 egress 讓 GitHub API 回 403。*
