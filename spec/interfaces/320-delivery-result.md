# SPEC-320 Delivery Result

Spec-ID: 320  
Stable: true  
Token-Priority: medium

## Purpose
定義 delivery plan 執行後的標準結果格式，供 workflow / fallback / audit 使用。

## Scope
適用於 Discord / Telegram / Web / future platforms 的訊息發送結果回寫。

## Result Schema
```json
{
  "delivery_mode": "reply-local|broadcast",
  "source_platform": "discord|telegram|web|future|",
  "results": [
    {
      "channel": "discord",
      "target": "147...",
      "ok": true,
      "messageId": "123",
      "error": ""
    }
  ]
}
```

## Rules
- 每個渠道都必須回寫一筆 result。
- 成功時記錄 `ok=true` 與 `messageId`（若有）。
- 失敗時記錄 `ok=false` 與 `error`。
- `reply-local` 只應出現來源平台結果。
- `broadcast` 可出現多平台結果。

## References
- See SPEC-410
