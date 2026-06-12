# Hooks（刻意極簡）

> 為什麼少:你系統的規則大多是**判斷型 + 跨 Notion 狀態**,該活在 operating 說明 + agent prompt,不是 hooks。hooks 只做**確定性本機自動化**。這裡只留兩個真有用的。

## 1. SessionStart — 載入脈絡
每次開 session 提醒 Claude 先讀工作總部規則(對應 Fortywinks 頁「每次 session 啟動先讀此頁」)。

## 2. Stop — 提醒寫 Daily Log
session 結束時提醒在 📝 Daily Log 補一筆。

## settings.json 片段
放進 `.claude/settings.json`(與既有設定合併):

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          { "type": "command", "command": "echo '📋 Fortywinks：先讀 CLAUDE.md / Notion 工作總部規則，再開始。專案一律 PRD-first。'" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "echo '📝 別忘了在 Notion Daily Log 補一筆（Actions / Updated DB / Roles Practiced / Pending）。'" }
        ]
      }
    ]
  }
}
```

## 想再加(選配,確定性才值得)
- PostToolUse(Write/Edit `*.ts,*.tsx`)→ 自動跑 formatter / lint。
- PreToolUse(Bash)→ 擋危險指令(rm -rf 等)。
> 這些是純本機、確定性的,適合 hooks;PRD-first 閘門那種判斷規則別塞這。
