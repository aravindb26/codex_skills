# Crypto Training Exploit Pattern Stub: Pennysia — executeSyncAttempt calls attacker calldata and pays out someone else's USDC

Source:
- https://crypto.training/hacks/2026-11-pennysia/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Ethereum

Loss / impact summary:
- unknown

Tags:
- dependency/unsafe-external-call, access-control/missing-auth

Dedupe:
- id: `2026-11-pennysia`
- fingerprint: `904a156807c1ab6ca54ee4b205617483d3779a2691bbeb25c9204d6137183c93`

Core exploit idea:
- PennysiaSettlement is a swap router. Users approve it once so later swaps can pull the token they are selling. executeSwap tries caller-supplied routes. A SYNC route nam…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
