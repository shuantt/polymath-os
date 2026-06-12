# polymath-os

一套 Claude Code 設定,把「規格驅動(spec-first)、多角色、能力可追蹤」的專案工作法,變成可重複執行的指令、子代理與技能。

每個專案以五個角色 — UX、UI、PM、Dev、DevOps — 的標準流程推進。每完成一份文件,既是專案交付物,也是一次角色能力的養成與紀錄。

## 運作流程

```
new-project  →  spec  →  distill  →  breakdown  →  ledger
（PRD/範圍）  （角色共筆）（蒸餾定稿）（拆解任務） （回填能力）
```

1. **new-project** — 訪談、產出專案層 PRD、切分範圍(surface)。
2. **spec** — 對某個範圍、某個角色做教練式共筆,產出該角色文件。
3. **distill** — 把過程對話蒸餾成乾淨、可交付的定稿。
4. **breakdown** — 從定稿生出「下一個可動層」的任務。
5. **ledger** — 把完成的文件回填能力帳本,累積成證據。

## 儲存庫結構

```
polymath-os/
├── agents/      五個角色子代理(subagents)
├── commands/    斜線指令(工作流入口)
├── skills/      各文件的模板與產出流程
├── hooks/       事件觸發設定(極簡)
├── prompts/     可重用 prompt 片段
└── README.md
```

## 安裝(Claude Code)

把對應內容放進 `.claude/`(專案層)或 `~/.claude/`(全域):

| 來源 | 目標 |
| --- | --- |
| `commands/*.md` | `.claude/commands/` |
| `agents/*.md` | `.claude/agents/` |
| `skills/<name>/SKILL.md` | `.claude/skills/<name>/` |
| `hooks/hooks.md` 內的 JSON | 併入 `.claude/settings.json` |
| `prompts/` | 自存,供指令引用 |

驗證:在 Claude Code 輸入 `/` 應看到指令;子代理列表應有五個角色。

## 指令

| 指令 | 用途 |
| --- | --- |
| `/new-project [描述]` | 訪談 → 專案層 PRD → 切分範圍 |
| `/spec [role] [surface]` | 對某範圍跑某角色的教練式共筆 |
| `/distill [role] [surface]` | 把過程對話蒸餾成乾淨定稿 |
| `/breakdown [定稿]` | 從定稿生出下一層任務 |
| `/ledger [role]` | 把完成的文件回填能力帳本 |
| `/standup` | 讀專案/任務,回報進度(選配) |

## 子代理

| 角色 | 名稱 | 產出 |
| --- | --- | --- |
| PM | `pm-strategist` | 專案層 PRD、範圍切分 |
| UX | `ux-coach` | UX 文件 |
| UI | `ui-designer` | UI 文件 |
| Dev | `dev-architect` | 技術規格 |
| DevOps | `ops-engineer` | 部署 / 維運文件 |

## 設計原則

- **規格優先**:動工前先有文件並取得確認。
- **過程與產品分離**:教練對話是訓練底稿;蒸餾後的定稿才是交付物。
- **能力可追蹤**:每份文件回填能力帳本,累積成可佐證的能力資產。
- **不過度設計**:任務只生「下一個可動層」;hooks 保持極小。

## 資料後端

工作流的狀態(專案 / 任務 / 能力)可儲存於 Notion 或其他資料庫,讀寫慣例見 `skills/notion-sync`。
