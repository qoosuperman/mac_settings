---
name: dual-review
description: 想讓兩個獨立 reviewer 審查同一份變更並整合結論時使用，對象可以是 PR、本機變更或 branch diff。適用於使用者說「dual review」「double review」「雙重審查」。只需要一個 reviewer 時不適用（→ review-pr 或 codex-cli-review）。
allowed-tools: Agent, Bash, Read, Grep, Glob
---

# Dual Review

由兩個獨立的 reviewer 審查同一份變更：A 使用 `review-pr` 的審查方式，B 使用 Codex CLI。保留兩份報告，再整合結論。

全程唯讀：不修改檔案、規則或 Git 狀態，也不發佈留言。PR 的 GitHub 操作依 `review-pr` 的「操作權限」；fetch 與建立 worktree 比照 checkout，要先取得同意。使用者的限制同樣適用於兩個 reviewer。

## 參數

| 參數 | 用途 |
|---|---|
| PR URL / number | 審查 GitHub PR；只有 number 時使用目前的 repo |
| `--uncommitted` | 審查所有未提交的變更；沒有指定對象時的預設值 |
| `--base <branch>` | 審查 branch 上已 commit 的變更 |
| `--title "text"` | 報告標題 |
| `--prompt "text"` | 兩個 reviewer 共同採用的審查重點 |

## 1. 固定審查對象

產生一份 target brief，A、B 使用相同內容：模式、repo 絕對路徑、變更範圍、可用資料、使用者限制、`--title`、`--prompt`。

| 模式 | 範圍 |
|---|---|
| Local | `git diff`、`git diff --cached`，以及 `git ls-files --others --exclude-standard` 列出的檔案 |
| Branch | `git diff <base-sha>...<head-sha>`，只含已 commit 的變更 |
| PR | 依 `review-pr` 的「確認 PR」取得資訊與 diff，並記錄 base 與 head SHA |

PR 模式下，本機 HEAD 等於 PR head SHA 且有 base commit 時，B 才能直接審查 checkout。否則把 PR diff、metadata 與必要的檔案內容寫進 prompt，讓 B 以 stdin 模式審查。

完成條件：對象有變更，並已記錄能判斷它是否變動的依據（SHA，或 local diff 與 untracked 檔案的快照）。沒有變更時直接回報並結束。無法審查的 binary 或大型檔案要列出。

## 2. 啟動兩個 reviewer

從 session 的 skill 清單找出 `review-pr` 與 `codex-cli-review`；清單沒有位置時，先找與本 skill 同層的資料夾，再找 host 的 skill 目錄（Claude Code 是 `~/.claude/skills`，Codex 是 `${CODEX_HOME:-~/.codex}/skills`）。把確認存在的絕對路徑交給 reviewer，它們不會繼承目前 session 的 skill 內容。

在同一回合啟動 A 與 B，再等待兩份結果：

| Host | 啟動方式 |
|---|---|
| Claude Code | `Agent` |
| Codex | `spawn_agent` 與對應的等待工具；支援 `fork_turns` 時設為 `none` |
| 沒有 subagent 工具 | 主 agent 執行 A，另以獨立的 Codex CLI process 執行 B |

兩個任務都附上 target brief 與以下限制，且不提供另一方的 findings：

```text
只對指定對象做唯讀 review，不修改檔案或 Git 狀態，不發佈留言。
遵守 target brief 的使用者限制。由你自己完成審查，不再啟動其他 reviewer 或 dual-review。
只回報與這次變更有關、可驗證的問題，附上 file:line、影響與修正建議。
列出實際審查範圍、執行方式、未檢查的部分，以及測試是否真的執行過。
沒有發現時寫 None。
```

**Reviewer A**：依 `review-pr` 的「審查流程」與「輸出格式」執行，略過規則更新與發佈留言。Local 與 Branch 模式沒有 PR，因此跳過流程 1–3 與 `gh pr checks`，改讀 target brief 的 diff；摘要的作者改寫成對象描述。找不到 `review-pr` 時，以相同的 Critical / Major / Minor 分級審查，並標示為 fallback。

**Reviewer B**：依 `codex-cli-review` 選擇模式、執行並回報。Codex CLI 無法使用時，由 B 在自己的 subagent context 直接審查同一對象，標示 `Independent agent fallback` 與失敗原因。B 沒有獨立 context 時，回報 B 未完成；主 agent 自己重讀一次不算獨立 review。

完成條件：A、B 都有完整報告，或已記錄未完成的原因。

## 3. 整合

1. 確認審查對象沒有變動。SHA 或快照不同時，結果標示為 `Stale`。
2. 統一分級，以下對照也供引用本 skill 的流程判斷是否阻擋：

   | Codex | 統一分級 |
   |---|---|
   | P0 | Critical |
   | P1 | Major |
   | P2、P3 | Minor |

3. 回到程式碼核對每個 finding 的 `file:line` 與影響，依根因合併重複項目。兩人都提出不代表已證實，只有一人提出也不代表不成立；核對後需要調整級別時，寫明原因。

完成條件：每個 Critical 與 Major 都已核對，並標明來源 A、B 或 Both。

## 輸出格式

使用使用者的語言：

```markdown
# Dual Review Report

Target: <模式、repo、SHA 或 local 快照範圍>
Execution: <host；平行或序列；A、B 的實際執行方式與 fallback>
Status: Complete / Incomplete / Stale

## Review A: Structured Review
<A 的完整報告>

## Review B: Codex CLI Review
<B 的完整報告；fallback 時標題改為 Independent Agent Review；未完成時寫原因>

## Consolidated Conclusion
### Agreement
<共同的 findings；沒有則寫 None>
### Divergence
<只有一方提出的 findings 與分歧；沒有則寫 None>
### Combined Merge Recommendation
✅ Ready / ⚠️ Ready with minor fixes / ⛔ Blocked / ❔ Incomplete
<原因>
### Action Items
<依統一分級排序，每項附 file:line 與來源；沒有則寫 None>
```

`Ready` 與 `Ready with minor fixes` 只用在 Status 為 `Complete` 時。
