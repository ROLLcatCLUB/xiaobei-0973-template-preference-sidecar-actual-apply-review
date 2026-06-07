# Xiaobei 0973 Template Preference Sidecar Actual Apply Review Package

This repository is an isolated GitHub review area for `0973A-0973F`.

## Scope

0973 creates exactly one synthetic readonly preference sidecar file:

`platform_core/template_preference_store_sidecar/template_preferences.v0.synthetic.json`

The file contains synthetic template preference records only. It is not a backend database, not a real registry store, not a memory store, and it is not connected to provider/runtime/workbench/frontend/backend/endpoint/server.

## Review focus

- `0973A=CONTRACT_PASS`
- `0973B=PASS`
- `0973C=PASS`
- `0973D=PASS`
- `0973E=PASS`
- `0973F=SEALED`
- `next_stage=0974A_TEMPLATE_PREFERENCE_STORE_SIDECAR_READONLY_RUNTIME_CONSUMPTION_GATE`

## Useful raw links

After GitHub push, use these raw links:

- 0973F result: `https://raw.githubusercontent.com/ROLLcatCLUB/xiaobei-0973-template-preference-sidecar-actual-apply-review/master/reports/0973F_TEMPLATE_PREFERENCE_STORE_SIDECAR_ACTUAL_APPLY_V0_SEAL_20260607_090724/template_preference_store_sidecar_actual_apply_v0_seal_0973F_result.json`
- Synthetic sidecar: `https://raw.githubusercontent.com/ROLLcatCLUB/xiaobei-0973-template-preference-sidecar-actual-apply-review/master/platform_core/template_preference_store_sidecar/template_preferences.v0.synthetic.json`

## Validation

Run from repo root:

```powershell
python -m py_compile scripts/validate_template_preference_store_sidecar_*0973*.py
python scripts/validate_template_preference_store_sidecar_actual_apply_v0_seal_0973F.py --root . --external-dir reports/0973F_TEMPLATE_PREFERENCE_STORE_SIDECAR_ACTUAL_APPLY_V0_SEAL_20260607_090724
```

Each stage validator also supports `--root . --external-dir reports/<stage_report_dir>`.

## Safety

Do not upload `.env`, token, secret, real student data, Feishu data, provider raw prompts/responses, classroom logs, or local absolute path evidence. This package is synthetic review material only.
