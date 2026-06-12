---
name: ui-doc
description: UI 定稿的模板與產出流程。設計系統、token、字體層級、版式、元件。
---

# UI 文件 SOP

## 產出流程
1. 讀 UX 定稿的視覺個性 + 內容類型。
2. 定 design token:primitive(色階/間距/圓角)→ semantic(action/text/bg…),命名 `category/role/variant`。
3. 字體層級、關鍵版式(內容型網站重文章版式)、核心元件 + 每個 state。
4. 教 Shuan「為什麼這樣選」(取捨)。

## 模板（定稿）
```
# UI 文件 — {專案} / Surface {X}
1. 視覺個性落地（呼應 UX 關鍵字）
2. Design Token（primitive / semantic，附命名規則）
3. 字體層級 & 間距系統
4. 關鍵版式（首頁 / 文章頁 / 列表…）
5. 核心元件庫（含 states）
6. 響應式策略
7. 開放項目
（附）練到的能力 → /ledger
```

## 鐵則
token 先於元件;對齊程式碼 CSS variables 讓 Dev 直接接。
