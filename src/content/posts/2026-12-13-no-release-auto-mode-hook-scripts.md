---
title: "沒有新版：npm 的 `latest` 跟上 2.1.346，auto mode 開始讀 hook 跑的腳本"
description: "2.1.346 發了 29 小時，沒有下一包。期間 npm 的 latest 從 341 挪到 346，留 @latest 的機器今天會自己吃到那三條靜默改行為。346 那條 auto mode 的改動沒有動規則表，動的是餵進去的東西。"
published: 2026-12-13
category: "Changelog"
tags: ["claude-code", "changelog", "auto-mode", "hooks", "npm", "ci"]
annotation: "規則表一個 byte 沒動，改的是輸入"
---

## 改了什麼

| 項目 | 一句話 |
| --- | --- |
| 新版 | 沒有。最新還是 2.1.346，12-11 18:45 UTC 發的，距這篇 29.4 小時 |
| npm `latest` | 從 2.1.341 挪到 2.1.346 了，昨天那篇寫的時候還是 341 |
| packument `modified` | 12-12 01:24 UTC，之後沒有新版本發出來 |
| `engines.node` | 跟著 346 變成 `>=18.0.0`，341 是 `>=22.0.0` |
| npm `stable` tag | 2.1.332，11-24 22:06 UTC 發的，第 18 天 |
| 原生 `stable` 通道 | 也是 2.1.332，離 latest 隔了十個發出來的版本 |
| 原生 `next` 通道 | 檔案不存在，拉下來是 `NoSuchKey` |
| auto mode 規則表 | 341、345、346 三版 `claude auto-mode defaults` 都是 82359 bytes，md5 同一個（本機實測） |
| `hookScriptText` | 346 的執行檔裡找得到，341 和 345 一次都沒有（本機實測） |
| `CLAUDE_CODE_AUTO_MODE_CLASSIFY_EDITS` | 不是新的，341 就在裡面了（本機實測） |
| Self-Modification 的 config surface | 列了 `.claude/hooks/`、`.claude/settings*.json` 這些固定位置，沒有 hook 指出去的腳本路徑 |

## 為什麼要改

346 那包 83 條裡有這麼一條（官方文件）：

> Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run

缺口在路徑。auto mode 管「改自己設定」的那條規則叫 Self-Modification，它認一張固定清單，`.claude/hooks/` 在上面。但 hook 實際跑什麼是 `command` 那個字串說的。指到 `scripts/guard.sh` 就跑那支，而那個檔案在 repo 裡跟別的腳本長得一樣，改它以前就只是一次普通編輯。

[auto mode 的設定頁](https://code.claude.com/docs/en/auto-mode-config)把同一個形狀的洞寫在 shell 那一側（官方文件）：

> A narrow rule can still let a destructive argument through without the classifier seeing it, for example a script path or flag the rule's prefix didn't anticipate.

346 補的是輸入，不是規則。三個版本的規則表 md5 一樣，新冒出來的只有 `hookScriptText` 這個欄位名（本機實測）。它實際掛在哪一條底下，得有登入的 session 才看得到，我這裡驗不出來。文件那頁到今天還沒寫這件事。

## 對你的流程有什麼影響

1. CI 和機器上留 `@latest` 的地方，今天會自己從 341 走到 346。昨天那三條今天到位：slash command 的 shell 步驟失敗時 `claude -p` 退 1、`claude mcp get` 把密鑰印成 `[REDACTED]`、失敗的 turn 帶 `error` 的 span status。不想今天就吃到，安裝那行寫成 `@2.1.341`。否則今天第一件事是把那幾條 `claude -p` 的 pipeline 跑一次。
2. Node 18 和 20 的機器可以放 `@latest` 了。`engines.node` 現在是 `>=18.0.0`，不會再悄悄裝成 2.1.197。
3. 把 hook 的 `command` 翻一遍，挑出不在 `.claude/` 底下的腳本路徑記下來。那些檔案以後要 Claude 動，開場先寫明是哪一支 hook 的腳本。Self-Modification 在 soft_deny，講明了就過得去。
4. 有流程是讓 agent 自己維護 hook 腳本的（幫你跑 lint、改路徑那種），346 之後 auto mode 會看那次編輯（官方文件），落在 soft_deny 就是停下來等你點頭。以前把腳本放在 `.claude/` 外面不會被看，現在會。
5. 自己印一份規則表對照，不用登入也跑得動：

   ```bash
   claude auto-mode defaults --label 'Self-Modification'
   ```

   印出來那段的 config surface 清單沒有 `scripts/` 這類路徑。

6. `CLAUDE_CODE_AUTO_MODE_CLASSIFY_EDITS` 不要去設。它 341 就在了，`autoMode` 的設定頁和 settings 頁兩邊都沒寫它，預設值和效果我沒驗出來。
7. 原生 stable 那台不用管。它還在 2.1.332，第 18 天，後面十個版本都還沒輪到它。

*版號與發版時間來自 npm registry；`stable` / `latest` 兩條原生通道的值來自 `downloads.claude.ai/claude-code-releases`；`next` 通道回 `NoSuchKey`。changelog 引文來自 `raw.githubusercontent.com` 上的 CHANGELOG，shell allow rule 那段引文出自 auto mode 設定頁（官方文件）。規則表的 byte 數與 md5、`hookScriptText` 和 `CLAUDE_CODE_AUTO_MODE_CLASSIFY_EDITS` 在三版的出現次數，來自本次用 `npm pack` 取 341 / 345 / 346 的 linux-x64 執行檔後跑 `claude auto-mode defaults` 與 `strings` 比對（本機實測）。本次連不上 `api.github.com`，repo 的 `pushed_at` 沒有取得。*
