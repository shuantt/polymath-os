---
name: notion-sync
description: 與 Fortywinks Notion 互動的一致規範:Projects / Tasks / Capabilities 的欄位與寫入慣例。
---

# Notion 同步 SOP

## 資料庫
- 📋 **Projects**:Status(Plan/InProgress/Review/Production)、Local Path、Repo、Tasks、Capabilities(反向)。專案層 PRD + 各 surface 定稿放在專案頁底下。
- ✅ **Tasks**:`Role`(multi:UX/UI/PM/Dev/DevOps)、`Surface`(A/B/共用)、`Status`(Todo/Doing/Done)、`Assigned To`(Shuan/Claude/Both)、`Project`(關聯)。視圖:By Status / By Role / By Surface。
- 🧠 **Capabilities**:`Role`、`Level`(🔴🟡🟢⭐)、`Evidence`(關聯 Projects)、`Next step`。

## 寫入慣例
- 卡片 = 一件可完成的工作,標 Role+Surface;不要卡片=整個角色。
- Task「Done」= 對應定稿已存在。
- 改任何 DB 前先說明再執行;破壞性動作先確認。
- 多 select(Role)值用 JSON 陣列;關聯值用頁面 URL 陣列。
