# Crypto Training Exploit Pattern Stub: CoreVault — redemption pays the Pancake spot when the WBNB window is empty

Source:
- https://crypto.training/hacks/2026-11-corevault/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- BNB Chain

Loss / impact summary:
- 259.092783959966824034 BNB leaves InsurancePool. The attacker keeps 160.25789862971016299…

Tags:
- oracle/spot-price, defi/price-manipulation

Dedupe:
- id: `2026-11-corevault`
- fingerprint: `04ec64a099d74abd3f6d5935f2c483961ed3ecc64d3ae8d5857b109f9c7d05bc`

Core exploit idea:
- The incident transaction is a contract creation. The constructor flash-borrows WBNB, sells it into the Pancake WBNB/USDT pair, and redeems a CoreVault position in the sa…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
