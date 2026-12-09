# Crypto Training Exploit Pattern Stub: GDC — referral callbacks rewrite the pair reserves before the floor burn syncs them

Source:
- https://crypto.training/hacks/2026-11-gdc/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- BNB Chain

Loss / impact summary:
- unknown

Tags:
- reentrancy/cross-contract, oracle/spot-price, logic/price-calculation

Dedupe:
- id: `2026-11-gdc`
- fingerprint: `912e22e9b2abd40cccf888d27655e31fd552fc99b35e0c3ff988b1ec3207d49b`

Core exploit idea:
- Selling GDC into its Pancake pair pays referral rewards in the middle of the sell. The token looks up the seller's uplines and calls each of them with empty calldata and…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
