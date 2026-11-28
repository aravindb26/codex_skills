# Crypto Training Exploit Pattern Stub: Unifund — a cyclic swap path double-counts WETH, and withdraw pays the phantom from the core

Source:
- https://crypto.training/hacks/2026-11-unifund/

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
- logic/missing-validation, logic/state-update

Dedupe:
- id: `2026-11-unifund`
- fingerprint: `6dc9cb80000bca18b57264073321e5034d25fc79621a8f5c6885fc2eb4016db8`

Core exploit idea:
- Unifund lets a group swap its pooled funds along an arbitrary Uniswap V2 path. A path that starts and ends on WETH should net about zero WETH. The swap facet instead acc…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
