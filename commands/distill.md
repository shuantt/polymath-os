---
description: 把某角色 task 頁的教練對話,蒸餾成乾淨專業定稿(產品層)
argument-hint: [role] [surface]
---

蒸餾 **$ARGUMENTS** 的定稿。

1. 讀該角色 task 頁的教練對話(過程層)。
2. 抽出**已收斂**的判斷,依 `skills/distill-doc` + 對應 `skills/{role}-doc` 模板,產出**乾淨定稿**:
   - 無評分/版本字眼、無「太泛、重寫」這類教練語。
   - **未收斂的項目標成「建議版・待確認」**,不要替我做我還沒做的判斷。
3. 把定稿放到**專案層**(獨立子頁),標題含 surface,頂部指回專案層 PRD。
4. 提示我:跑 `/breakdown` 生 task、`/ledger` 回填能力。
