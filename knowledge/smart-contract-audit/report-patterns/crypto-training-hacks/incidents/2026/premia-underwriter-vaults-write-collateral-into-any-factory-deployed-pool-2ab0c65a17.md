# Crypto Training Exploit Pattern Stub: Premia — underwriter vaults write collateral into any factory-deployed pool

Source:
- https://crypto.training/hacks/2026-11-premia/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Arbitrum

Loss / impact summary:
- WBTC call vault 3.64410382 WBTC, WETH call vault 43.472545677315167985 WETH, ARB call vau…

Tags:
- logic/missing-validation, defi/option-settlement

Dedupe:
- id: `2026-11-premia`
- fingerprint: `2ab0c65a17ed3e39dacdec1cb93f665c42c5b8ab3342f1a39fd43e3478d8b62e`

Core exploit idea:
- A Premia underwriter vault sells options and posts the collateral with IPool.writeFrom. The only check on the pool is that Premia's factory has deployed a contract for t…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
