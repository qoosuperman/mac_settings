---
name: codex-cli-review
description: 想用 Codex CLI 對本機變更做獨立 code review 時使用，審查對象是未提交的變更或 branch diff。適用於使用者說「用 codex review」「codex cli review」。不適用於 GitHub PR（→ review-pr），或需要兩個 reviewer 意見（→ dual-review）。
allowed-tools: Bash(codex review:*), Bash(git:*), Read, Grep, Glob
context: fork
---

# Codex CLI Review

用 `codex review` 讓 Codex 自行讀取 repo 並審查變更。全程唯讀，只回報問題，不修改檔案。

## 1. 選擇模式

先用 `codex review --help` 確認本機版本支援的參數，再依情況選一種：

| 情況 | 指令 |
|---|---|
| 未提交的變更（預設），包含 staged、unstaged、untracked | `codex review --uncommitted` |
| branch 上的變更 | `codex review --base <base>`，base 可以是 branch 或 commit SHA |
| 有自訂審查重點，或要審查的內容不在目前的 checkout | `codex review -`，從 stdin 傳入完整任務 |

- `--base` 會執行 `git diff <base>`，把已追蹤檔案的未提交修改一併納入。`git status --porcelain --untracked-files=no` 有輸出、又只要審查已 commit 的內容時，改用 stdin 模式，並在 prompt 寫明 `git diff <base-sha>...<head-sha>`。
- `--uncommitted` 會讀取所有未追蹤檔案並送給 Codex。執行前先看 `git status --short`，有無關或可能含敏感資料的檔案時，改用 stdin 模式只列出要審查的檔案。
- 自訂 prompt 與 `--uncommitted`、`--base` 分開使用，有些版本不接受同時指定。
- stdin 模式的 prompt 要寫明審查範圍、唯讀限制與審查重點，Codex 才不會自行選擇範圍。內容先寫入檔案再以 `< file` 傳入，避免 shell 解讀 prompt 裡的字元。
- 沿用目前的 sandbox 與核准設定，不加上略過核准或擴大權限的參數。

完成條件：模式與審查範圍一致，且範圍內確實有變更。沒有變更時直接回報並結束。

## 2. 執行並等待結果

把 stdout 與 stderr 分別導向不同檔案：結論在 stdout，過程紀錄在 stderr，可能有數千行，只在需要查明執行方式時搜尋。在背景執行時，等 process 結束後再讀取。

Codex 沿用本機設定，sandbox 可能允許寫入，因此執行前後各記錄一次 HEAD 與 `git status --porcelain`。

完成條件：exit code 為 0、輸出包含審查結論，且前後的 Git 狀態相同。狀態不同時，回報差異，由使用者決定如何處理。`codex` 不存在、未登入或執行失敗時，回報錯誤訊息並結束，由使用者處理安裝或登入。

## 3. 回報

```markdown
## Codex CLI Review

範圍：<模式與 base>
設定：<Codex 版本、model、reasoning effort>

### Findings
- [P0] [file:line] 問題 → 修正建議

### Merge Gate
✅ Ready / ⛔ Blocked（原因）
```

- 分級使用 P0–P3，保留 Codex 給的級別；沒有標示時依影響判斷。
- 沒有發現問題時，Findings 寫 `None`。reasoning effort 為 `low` 時，註明審查深度有限。
- 有 P0 或 P1 時，Merge Gate 為 Blocked。
