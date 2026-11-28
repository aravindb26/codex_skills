# Crypto Training Exploit Pattern Stub: Chain Games — ValidatorShare.restake mints a reward to a recipient whose baseline is still zero

Source:
- https://crypto.training/hacks/2026-11-chaingames/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Polygon

Loss / impact summary:
- unknown

Tags:
- logic/reward-calculation, logic/missing-check

Dedupe:
- id: `2026-11-chaingames`
- fingerprint: `1830111afa111896f98a5669d6976ad1f7dd53dcc77724130a28ca496ac0ff75`

Core exploit idea:
- Chain Games runs a fork of Polygon's ValidatorShare delegated staking for the CHAIN token. restake reinvests a delegator's accrued liquid rewards into new shares. The re…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
