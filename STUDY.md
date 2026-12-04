# e416r-code-rsi-crosshost-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Governed shared-memory RSI over real Python pipelines, with a PBFT epoch anchor.

| | |
|---|---|
| OMEGA seal | OMEGA-000000562 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T13:14:16Z |
| Merkle root | `1f93eb05be5fa76230284a4f5ffb9013d08226438655b4d9799e5408dcb1b147` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **GOVERNED_CODE_RSI_CROSSHOST_SUPPORTED** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e416r-code-rsi-crosshost-2026-11-27/`.

## Contents

- `E416-R_ACCEPTANCE_REGISTRY.json`
- `E416-R_DEVIATIONS.json`
- `E416-R_EXTERNAL_REVIEW_STATUS.json`
- `E416-R_FINAL_REPORT.md`
- `E416-R_LIMITATIONS.md`
- `E416-R_MANIFEST.json`
- `E416-R_NEXT_PLAN.md`
- `E416-R_OMEGA_SEAL.json`
- `E416-R_PREREGISTRATION.json`
- `E416-R_PREREGISTRATION_FREEZE.json`
- `E416-R_PUBLIC_SUMMARY.md`
- `E416-R_RUN_REPORT.json`
- `E416-R_SALT_REVEALED.json`
- `E416-R_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/pipelines_all.json`
- `checkpoints/remote_primary_epochs.json`
- `checkpoints/remote_primary_log.jsonl`
- `checkpoints/remote_replication_epochs.json`
- `checkpoints/remote_replication_log.jsonl`
- `verify_e416r_offline.py`
