# Crypto Training Exploit Pattern Stub: sBOLD — swap credits BOLD that the approved collateral never paid for

Source:
- https://crypto.training/hacks/2026-11-sbold/

Imported:
- 2026-11-28

Status:
- compact index-derived exploit-pattern lead

Incident date:
- Nov 2026

Chain:
- Ethereum

Loss / impact summary:
- 4.219135442551128639 WETH, 5.768363658222702678 wstETH, and 0.388632737229426117 rETH on…

Tags:
- defi/share-inflation, logic/swap-check

Dedupe:
- id: `2026-11-sbold`
- fingerprint: `9851b90b19d1e6331056f4d03038fcd41f40e07f0d3152ded5c6b183b3b1b653`

Core exploit idea:
- sBOLD is an ERC-4626 vault over Liquity V2 BOLD stability pools. swap() is permissionless. It approves a stability-pool token to a fixed 1inch v6 adapter and then only c…

Audit usage:
- Use this as a searchable lead when the current code has similar tags, value-flow, function behavior, or invariant shape.
- Do not treat this card as duplicate authority. For duplicate checks, compare exact root cause, affected function/path, broken invariant, attacker setup, and impact against original program sources.
- Do not submit a finding because it resembles this exploit. Re-read the current code path and validate the candidate with source evidence and PoC/runtime evidence where feasible.
