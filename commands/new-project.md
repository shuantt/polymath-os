---
description: 開一個新專案:PM 訪談 → 專案層 PRD → 切 surface → 建 Notion 專案
argument-hint: [專案一句話描述]
---

開新專案:**$ARGUMENTS**

用 **pm-strategist** subagent 跑:
1. 教練式訪談我(目標/使用者/成功標準/限制),一次一兩題。
2. 切分 surface 並排優先序,明確非目標(擋過度開發)。
3. 產出**專案層 PRD**,給我簽核。
4. 簽核後:在 Notion 📋 Projects 建立此專案(Status=Plan),把 PRD 定稿放進專案頁(產品層)。
5. 提示我下一步:對哪個 surface 跑 `/spec`。

鐵則:PRD 只在專案層;不塞設計細節。改 Notion 前先說明。
