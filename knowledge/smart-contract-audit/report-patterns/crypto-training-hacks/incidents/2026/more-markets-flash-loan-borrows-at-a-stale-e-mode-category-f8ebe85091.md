# Crypto Training Exploit Pattern Stub: MORE Markets — flash loan borrows at a stale e-mode category

Source:
- https://crypto.training/hacks/2026-11-more/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Other

Loss / impact summary:
- 4,547,469.353476318970231022 WFLOW to the attacker in this transaction. The aWFLOW reserv…

Tags:
- logic/stale-parameter, defi/liquidation

Dedupe:
- id: `2026-11-more`
- fingerprint: `f8ebe8509101af1bdefd0ca3f131929eb65c091712269aeb28e1f4294273a4aa`

Core exploit idea:
- MORE is an Aave V3 fork. Pool.flashLoan copies the borrower's e-mode category into the flash-loan parameters before it runs the callback. A flash loan opened with intere…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
