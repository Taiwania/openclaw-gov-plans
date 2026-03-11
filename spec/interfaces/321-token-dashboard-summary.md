# SPEC-321 Token Dashboard Summary Contract

Spec-ID: 321  
Stable: true  
Token-Priority: medium

## Purpose
定義 `token-dashboard-summary` artifact 的固定欄位，供 dashboard、cron、watchdog 與人工巡檢共用。

## Scope
適用於：
- `memory/context-checkpoints/token-dashboard-summary.md`
- `memory/context-checkpoints/token-dashboard-summary.json`
- 任何需要快速讀取 token 健康度與 Discord visibility 的流程

## JSON Schema
```json
{
  "generated_at": "2026-03-10T23:23:58+08:00",
  "watchdog_report": "memory/context-checkpoints/<file>.json",
  "discord_visibility_report": "memory/context-checkpoints/<file>.json",
  "level": "healthy|warn|brief|retire",
  "highest_known_session": {
    "key": "agent:main:main",
    "pct": 53
  },
  "discord_known_count": 1,
  "discord_unknown_count": 1,
  "discord_unknown_diagnosis": [
    {
      "key": "agent:main:discord:direct:...",
      "classification": "stale-direct-placeholder|unknown-visibility",
      "note": "..."
    }
  ],
  "suppression_focus": [
    "tool output replay",
    "long history replay",
    "spec fanout",
    "heavy work on bloated sessions"
  ]
}
```

## Rules
- `generated_at` 必填。
- `level` 必填，使用與 watchdog 相同等級。
- `watchdog_report` 與 `discord_visibility_report` 應指向最近一次可回讀 artifact。
- `highest_known_session` 可包含完整 watchdog session 物件，至少應有 `key`。
- `discord_known_count` / `discord_unknown_count` 應反映最近一次 visibility probe。
- `discord_unknown_diagnosis` 用於區分真正的可視性缺口與可忽略的陳舊占位 entry。
- `suppression_focus` 應保持短小固定，方便面板與巡檢摘要直接顯示。
- 若 `level = healthy` 且沒有新的 visibility / diagnosis 異常，dashboard summary 應作為檔案型巡檢 artifact 保留，不應自動視為需要推播的訊號。

## Markdown Minimum Sections
- Overall
- Discord Visibility
- Discord Unknown Diagnosis
- Suppression Focus

## References
- `openclaw-gov-plans/spec/modules/250-token-governance.md`
- `openclaw-gov-plans/spec/workflows/450-token-storage-operations.md`
