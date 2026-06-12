---
name: dev-spec
description: Dev 規格的模板與產出流程。架構、API、第三方 API、DB schema/ERD、測試。
---

# Dev 規格 SOP

## 產出流程
把 IA + UI 轉成可開發的技術規格。具體到真實欄位/endpoint,不寫 TBD。

## 模板（定稿）
```
# Dev 規格 — {專案} / Surface {X}
1. 技術棧與理由（框架/SSR/部署目標）
2. 系統架構圖
3. 資料模型：DB Schema + ERD/Diagram（真實欄位）
4. API 設計（endpoint、方法、req/res 範例）
5. 第三方 API 串接說明（用途、認證、限制、錯誤處理）
6. SEO / 結構化資料技術落地（Schema.org 實作）
7. 測試策略
8. 開放項目
（附）練到的能力 → /ledger
```

## 鐵則
每個資料檔/介面給真實 schema 與範例值;可用 Bash 驗證(build/typecheck)。
