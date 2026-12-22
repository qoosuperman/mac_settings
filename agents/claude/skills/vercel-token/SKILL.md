---
name: vercel-token
description: Vercel access token 的交接流程：教使用者建一個只限單一專案、短效期的 token，交給 Claude 用 REST API 唯讀查詢，用完收回。當使用者問怎麼建 Vercel token、要給 Claude Vercel 權限，或需要查 Vercel 上的實際狀態（專案設定、production 跑的 Node 版本、build log、deployment）時使用。
---

# Vercel token 交接

Vercel 沒有 service account，也沒有唯讀 token：每個 token 都掛在個人帳號下、可讀可寫。安全靠三件事：**最小 scope**（單一專案）、**最短效期**、**用完即收回**。

## 1. 教使用者建 token

把這段轉述給使用者：

1. 開 https://vercel.com/account/tokens 。token 在個人帳號設定裡；團隊的 Settings 頁（Apps、Key Management 等）都不是。
2. **Scope** 選 `qoosuperman's projects` 團隊，再從跳出的專案清單選**單一專案**。選 All Projects 會變成整個團隊的 token。
3. **Expiration** 選最短。
4. 複製 token（只會顯示一次，開頭是 `vcp_`），在自己的終端機執行：
   ```
   pbpaste > ~/.vercel-token-tmp && chmod 600 ~/.vercel-token-tmp
   ```
   token 經由檔案交給 Claude，對話紀錄裡就不會留下它。

完成條件：`~/.vercel-token-tmp` 存在、權限 `-rw-------`、內容是 `vcp_` 開頭。檢查時只印前綴與長度。

## 2. 查詢

只發 `GET`。token 用 process substitution 帶進 header，它就不會出現在指令列或輸出：

```bash
t=$(tr -d '\n\r ' < ~/.vercel-token-tmp)
curl -sS -H @<(printf 'Authorization: Bearer %s\n' "$t") "https://api.vercel.com/<path>"
```

project-scoped token 必須帶團隊：`?slug=qoosupermans-projects`，或 `?teamId=<id>`（`teamId` 就是專案回應裡的 `accountId`）。

| 要查什麼 | 端點 |
| --- | --- |
| 專案設定（`nodeVersion`、`framework`）、目前 production deployment（`targets.production`） | `GET /v9/projects/<專案名>` |
| 某次 deployment 的細節，含當時的 `projectSettings.nodeVersion` | `GET /v13/deployments/<dpl_id>` |
| build log | `GET /v3/deployments/<dpl_id>/events?limit=-1&builds=1` |

**Node 版本**：build log 不會印出 Node 版本，要看 deployment 的 `projectSettings.nodeVersion`。`package.json` 有 `engines.node` 時它會蓋過專案設定；Vercel 不讀 `.nvmrc`。`build.env` 裡的 `VERCEL_ALLOW_NODEJS_26` 這類名稱是 Vercel 的 feature flag，跟實際版本無關。

## 3. 收回

查完立刻：

1. `rm ~/.vercel-token-tmp`，再確認檔案已不存在。
2. 請使用者到 https://vercel.com/account/tokens 刪掉 token。project-scoped token 碰不到 user-level 資源，Claude 沒辦法用它撤銷自己。

完成條件：本機檔案已刪，且使用者確認 token 已撤銷。
