# Crypto Training Exploit Pattern Stub: TENDRIL — the 30% sell tax calls sellToken, which burns the pair before the seller's input arrives

Source:
- https://crypto.training/hacks/2026-11-tendril/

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
- defi/fee-manipulation, oracle/spot-price, logic/missing-check

Dedupe:
- id: `2026-11-tendril`
- fingerprint: `86135e0a4d5ea0854d2912efdf988f03da4edca5fb3e69914cbedb73ed6532ea`

Core exploit idea:
- TENDRIL taxes a non-privileged sell into its pair 30%. The tax is not only a fee. On every such transfer the token calls the pool controller's sellToken, and sellToken s…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
