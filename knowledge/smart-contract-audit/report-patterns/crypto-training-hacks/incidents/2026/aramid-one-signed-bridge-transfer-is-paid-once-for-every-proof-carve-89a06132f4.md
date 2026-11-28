# Crypto Training Exploit Pattern Stub: Aramid — one signed bridge transfer is paid once for every proof carve

Source:
- https://crypto.training/hacks/2026-11-aramid/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Base

Loss / impact summary:
- 1,596,801,600 aVOI released by claiming one authorized transfer 16 times. The signed reci…

Tags:
- bridge/claim-replay, auth/unsigned-field

Dedupe:
- id: `2026-11-aramid`
- fingerprint: `89a06132f4793be86535e9f33bfa9620cfde28240f36ed6336aaa661874d86f2`

Core exploit idea:
- claim takes a transfer id, the source transaction, a proof tuple, the chain id, the token, the amount, the recipient, a note, and the validator signatures. The two signa…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
