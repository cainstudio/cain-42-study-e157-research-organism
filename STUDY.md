# e157-research-organism-2026-11-23

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000088 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:15:44Z |
| Merkle root | `ad34e32f77c51edab7c5e403a66ccb10eca4c1c0d036bdbad56878b0e78ddedf` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **REJECTED** |
| Files | 64 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e157-research-organism-2026-11-23/`.

## Contents

- `E157_EXECUTIVE_SUMMARY.md`
- `E157_FINAL_REPORT.md`
- `E157_GATE_MATRIX.json`
- `E157_PREREGISTRATION.md`
- `E157_RESULTS.json`
- `FORENSIC_BASELINE.md`
- `MANIFEST.json`
- `MANIFEST_V1_ORIGINAL.json`
- `MERKLE_ROOT.txt`
- `MERKLE_ROOT_V1_ORIGINAL.txt`
- `PREREGISTRATION.sha256`
- `REPRODUCE.md`
- `SEALED_SALT_REVEALED.txt`
- `WITHDRAWN_SOURCE.json`
- `agent_contributions.jsonl`
- `algorithm_candidates.json`
- `anthropic_request_ledger.jsonl`
- `capability_inventory.json`
- `capability_retention.json`
- `cross_domain_transfer_report.json`
- `director_memo.json`
- `durability.json`
- `e154_e155_e156_audit.json`
- `e157-snapshot.json`
- `evidence_reconciliation.json`
- `experiment_registry.json`
- `experiment_results.jsonl`
- `governance_report.json`
- `hf_push.json`
- `hypothesis_preregistration.json`
- `independent_evaluation.json`
- `logs/B.log`
- `logs/D.log`
- `logs/collective2.log`
- `logs/rest.log`
- `logs/rsi_record.log`
- `model_prior.json`
- `negative_results.json`
- `prereg_review.json`
- `public_publication_audit.json`
- …
