# SPEC-460 Evolver Upstream Promotion Flow

Spec-ID: 460  
Stable: draft  
Token-Priority: medium

## Purpose
定義 Evolver upstream 每日同步、安全檢查、二次查證、複核與正式部署流程。

## Scope
適用於 Evolver upstream snapshot 的同步、隔離、驗證、複核與正式部署。

不適用於：
- snapshot safety rule 細項定義
- 工作版驗證觀察與操作備忘

## Rules
- upstream snapshot 預設先進隔離區，不直接部署到 active path。
- promotion 前必須先完成 snapshot safety 檢查。
- 命中 `critical` 時不得部署；應先修正再驗證。
- 命中 `warn` 時必須先完成二次查證，確認 `no-issue` 或 `needs-fix`。
- 只有在 safety gate 通過且複核完成後，才可正式部署。
- 隔離區是預設；部署是最後一步，不得反過來。

## Flow
1. 檢查 `EvoMap/evolver` 是否有遠端更新；有則同步，沒有就維持現況。
2. 對 snapshot 執行安全檢查。
3. 若發現 `critical`，維持或移入隔離區，修正後再驗證。
4. 若發現 `warn`，執行二次查證；必要時先修正再複核。
5. 再次複核。
6. 只有在通過 safety gate 後，才正式部署到 active path。

## Interface
- `scripts/100-ops/evolver_repo_watch.sh`
- `scripts/100-ops/evolver_snapshot_rules.json`
- `scripts/100-ops/sanitize_evolver_snapshot.py`
- `scripts/100-ops/check_evolver_snapshot_safety.py`
- `scripts/100-ops/verify_evolver_snapshot.sh`
- `scripts/100-ops/verify_evolver_warns.py`
- `scripts/100-ops/deploy_evolver_snapshot.sh`
- `scripts/100-ops/evolver_repo_promote.sh`
- `openclaw-gov-plans/spec/policies/465-evolver-snapshot-safety-rules.md`

## References
- `openclaw-gov-plans/spec/policies/465-evolver-snapshot-safety-rules.md`
