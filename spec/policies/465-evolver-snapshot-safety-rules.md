# SPEC-465 Evolver Snapshot Safety Rules

Spec-ID: 465  
Status: draft  
Token-Priority: medium

## Purpose
定義 Evolver upstream snapshot 在 promotion 前的安全檢查基線。

## Scope
適用於：
- snapshot promotion 前的裁剪
- 危險模式阻擋
- warn 二次查證
- 部署門檻

## Rules
- snapshot promotion 前應先移除 denylist 內容。
- 若 snapshot 命中 critical safety rule，不得部署。
- warn 類命中需經二次查證後，才可視為 `no-issue` 或 `needs-fix`。
- 涉及敏感 env 名稱的 warn，預設視為高風險。
- 只有通過 safety gate 且存在最新 promotion flow report，才可正式部署。

## Safety Gate
### Denylist
promotion 前預設移除：
- 可直接執行或改變部署行為的入口檔
- 測試與發布輔助腳本
- 自動修復、自我演化、外部橋接與高風險 runtime 模組

### Critical Rules
- `dangerous-exec`
- `env-network-combo`

### Warn Rules
- `env-read`
- `network-usage`

## Deployment Gate
- `critical_count = 0`
- `warn_count = 0`，或所有 warn 已完成二次查證且確認 `no-issue`
- 最新 promotion flow report 存在

## Interface
- `scripts/100-ops/sanitize_evolver_snapshot.py`
- `scripts/100-ops/check_evolver_snapshot_safety.py`
- `scripts/100-ops/verify_evolver_warns.py`
- `scripts/100-ops/deploy_evolver_snapshot.sh`

## References
- `openclaw-gov-plans/spec/workflows/460-evolver-upstream-promotion.md`
