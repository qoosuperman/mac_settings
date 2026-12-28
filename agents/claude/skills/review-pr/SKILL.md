---
name: review-pr
description: 要審查 GitHub PR，或查看 PR 的 diff、留言、review、CI 狀態時使用。適用於使用者貼上 PR 連結，或說「review 這支 PR」「看一下 PR 的留言」。不適用於建立或合併 PR、只審查本機變更（→ codex-cli-review），或需要兩個 reviewer 意見（→ dual-review）。
allowed-tools: Bash(git:*), Bash(gh pr view:*), Bash(gh pr diff:*), Bash(gh pr checks:*), Bash(gh api:*), Read, Grep, Glob
---

# Review PR

用 `gh` CLI 讀取 PR，產出經過驗證並依嚴重度分級的審查報告。

## 操作權限

- **直接執行**：`gh pr view`、`gh pr diff`、`gh pr checks`、`gh api` 的 GET、`git log`、`git blame`、`git show`，以及讀取本機檔案。
- **先詢問**：`gh pr checkout` 等會改變本機 branch 的指令，以及發佈留言。
- **使用者明確要求才做**：merge、關閉或 approve PR，以及修改檔案（包含 `CLAUDE.md` 與 rules）。

`gh api` 不會跳出權限確認，所以唯讀要靠這條規則維持：帶有 `-X POST/PATCH/PUT/DELETE` 或 `-f`、`-F` 的呼叫都是寫入，一律先詢問。

## 確認 PR

PR 連結取出 `owner/repo` 與 number；只有 number 時使用目前的 repo；都沒有時詢問使用者。`gh` 未登入時停止，請使用者執行 `gh auth login`。

## 常用指令

```bash
gh pr view <number> --repo <owner/repo> --json title,body,author,baseRefName,headRefName,headRefOid,additions,deletions,changedFiles
gh pr diff <number> --repo <owner/repo> [--name-only]
gh pr checks <number> --repo <owner/repo>

# 行內留言、一般留言、review
gh api repos/<owner>/<repo>/pulls/<number>/comments --paginate
gh api repos/<owner>/<repo>/issues/<number>/comments --paginate
gh api repos/<owner>/<repo>/pulls/<number>/reviews --paginate

# 不 checkout，直接讀取 PR head 的檔案
gh api "repos/<owner>/<repo>/contents/<path>?ref=<headRefOid>" --jq .content | base64 -d
```

使用者只想查看留言、diff 或 CI 狀態時，取得資料後直接回答，不必執行審查流程。

## 審查流程

1. **背景**：取得標題、描述、作者、base、head 與 `headRefOid`。
2. **Diff**：超過 20 個檔案或 800 行時，先用 `--name-only` 列出檔案，再逐檔審查。
3. **既有討論**：讀取所有留言與 review。已提出或已解決的問題不重複提出；仍未處理的，引用原留言。
4. **規則**：讀取根目錄與變更檔案所在目錄的 `CLAUDE.md`、`.claude/rules/`，並留意變更檔案中程式碼註解寫明的限制。
5. **審查變更的行**，每個面向都要檢查：

   | 面向 | 檢查內容 | 寫到 |
   |---|---|---|
   | 正確性 | 邏輯錯誤、條件錯誤、遺漏 edge case、呼叫端受影響 | Findings |
   | 安全 | injection、認證與授權缺口、機密外洩、未驗證的輸入 | Findings、Checklist |
   | 效能 | N+1、沒有上限的迴圈或查詢、熱路徑變慢 | Findings |
   | 規則 | 違反步驟 4 的規則或限制 | Findings，引用規則原文與檔名 |
   | 測試 | 變更的行為沒有測試，或測試沒有驗證到變更 | Checklist |
   | 相容與上線 | API、schema、介面不相容，migration 順序，feature flag | Checklist |

6. **驗證**：依「驗證 finding」確認每個候選問題。
7. **歷史（選擇性）**：遇到可疑或高風險的區塊，或使用者要求深入審查時，用 `git blame`、`git log -L` 和過去 PR 的留言確認原意。
8. **規則更新**：發現規則未涵蓋、且會重複出現的問題時，在報告中提出建議。

### 驗證 finding

每個 Critical 與 Major 候選問題都要：

- 重讀 diff 以外的相關程式碼，包含呼叫端、型別與測試。
- 寫出具體的失敗情境：什麼輸入或狀態 → 什麼錯誤結果。
- 無法確認時，降為 Minor 或標示 `（未驗證）`。Critical 只放已確認的問題。

### 不回報的項目

- PR 之前就存在，或不在變更行上的問題
- linter、型別檢查、編譯器或 CI 會抓到的問題（改看 `gh pr checks`）
- PR 描述中說明過的刻意變更
- 程式碼中已明確停用的規則
- 沒有專案規則依據的風格偏好

## 輸出格式

```markdown
## Summary

- **What**: 一句話說明這支 PR 做了什麼
- **Author**: PR 作者
- **Scope**: 檔案數、新增行數、刪除行數

## Findings

### Critical（阻擋 merge）
- [file:line] 問題。失敗情境：<輸入或狀態> → <錯誤結果>

### Major（merge 前應修正）
- [file:line] 問題。失敗情境：<輸入或狀態> → <錯誤結果>

### Minor
- [file:line] 問題

## PR Checklist

- [ ] 測試涵蓋變更的行為
- [ ] 沒有安全問題（injection、授權、機密）
- [ ] 沒有不相容的 API 或介面變更，或已有說明
- [ ] 已處理 edge case 的錯誤
- [ ] 符合專案規則（`CLAUDE.md`、`.claude/rules/`）

## Merge Recommendation

✅ Ready / ⚠️ Ready with minor fixes / ⛔ Blocked（原因）

## Rules Update

- 建議新增或修改的規則（尚未套用）
```

- 沒有 finding 的級別寫 `None`；沒有規則建議時省略 Rules Update。
- Checklist 只勾選實際檢查過且通過的項目，未勾選的附上原因。
- `[file:line]` 可以改用 permalink：`https://github.com/<owner>/<repo>/blob/<headRefOid>/<path>#L<start>-L<end>`。

完成條件：每個段落都已填寫，且每個 Critical 與 Major 都有 `file:line` 與失敗情境。

## 發佈留言

使用者同意後，把 findings 合併成一則 review 送出：

```bash
gh api repos/<owner>/<repo>/pulls/<number>/reviews -X POST --input - <<'EOF'
{
  "commit_id": "<headRefOid>",
  "event": "COMMENT",
  "body": "<整體摘要>",
  "comments": [
    { "path": "app/models/foo.rb", "line": 42, "side": "RIGHT", "body": "<finding>" }
  ]
}
EOF
```

- `event` 固定用 `COMMENT`；使用者明確要求時才用 `APPROVE` 或 `REQUEST_CHANGES`。
- `line` 必須是 diff 中該 `side` 的行，否則 API 會拒絕整則 review。
