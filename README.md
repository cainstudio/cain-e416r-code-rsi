# E416R — code RSI across hosts

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

Sealed evidence bundle: `e416r-code-rsi-crosshost-2026-11-27`.

- OMEGA seal: **OMEGA-000000562** (ALLOWED)
- Merkle root: `None`

## Verify

```bash
cd bundle
python3 -I verify_e416r_offline.py .
```

The verifier imports no CAIN code. A seal certifies re-verification at sealing time; it is not an
external review. See `bundle/LIMITATIONS.md` and `bundle/MANIFEST.json`.
