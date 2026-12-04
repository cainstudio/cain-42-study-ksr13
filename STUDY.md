# ksr13-true-bounded-rsi-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** True bounded RSI: bounded experiments, no unbounded claim.

| | |
|---|---|
| OMEGA seal | OMEGA-000001618 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T00:16:48Z |
| Merkle root | `5e9e03ba10853244e18f3e69d22cd42ad0997c749d3458d5ccdc646682b6c22d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PARTIAL** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr13-true-bounded-rsi-2026-12-01/`.

## Contents

- `KSR13_ADVERSARIAL_REPORT.json`
- `KSR13_AUDIT_MIRROR_READY.md`
- `KSR13_COMPOSITIONAL_RSI_RESULTS.json`
- `KSR13_COST_LEDGER.json`
- `KSR13_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR13_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR13_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR13_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr13.py`
- `KSR13_FAILURE_REGISTER.json`
- `KSR13_FREEZE.json`
- `KSR13_HYPOTHESIS_REGISTER.json`
- `KSR13_LIVE_TOURNAMENT_RESULTS.json`
- `KSR13_PREREGISTRATION.json`
- `KSR13_REPORT.json`
- `KSR13_REPORT.md`
- `KSR13_SELF_HOSTED_RSI_RESULTS.json`
- `KSR13_TAMPER_REPORT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr13_offline.py`
