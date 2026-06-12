---
description: 對某個 surface 跑某個角色的教練式共筆,產出該角色文件
argument-hint: [role] [surface]  例:ux A
---

對 **$ARGUMENTS**(role + surface)跑教練式共筆。

1. 依 role 叫對應 subagent:ux→ux-coach、ui→ui-designer、pm→pm-strategist、dev→dev-architect、devops→ops-engineer。
2. 讀該專案已有的上游定稿(UX 接 PRD;UI 接 UX;Dev 接 UI…)。
3. agent 用對應 `skills/{role}-doc` 模板,做訪談→我答→批改→迭代。
4. **過程對話寫在該角色的 task 頁**(過程層),先不要當定稿。
5. 收斂後提示我跑 `/distill` 產出乾淨定稿。

握筆隨我的能力帳本移動:我弱就多帶,我強就只 review。
