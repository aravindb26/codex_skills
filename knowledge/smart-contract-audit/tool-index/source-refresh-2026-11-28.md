# Upstream Skills And Report-Feed Refresh: 2026-11-28

Reviewed the Windows audit resource root, `C:\Users\banav\.codex`, and the tracked sources in [`tracked-upstream-sources.md`](tracked-upstream-sources.md). Upstream heads and public feeds were checked on 2026-11-28. Content was compared before deciding whether to merge; no skill package was wholesale synchronized.

## Changed Content And Decisions

| Source | Checked head | Content review and decision |
|---|---|---|
| [`OpenZeppelin/openzeppelin-skills`](https://github.com/OpenZeppelin/openzeppelin-skills) | `f82d2d95880076cac83b8d3ee1bfe48defec0aff` | Stylus setup now verifies with `cargo stylus check` and clarifies the CLI. The Windows `setup-stylus-contracts` skill already contains this guidance; no edit. |
| [`trailofbits/skills`](https://github.com/trailofbits/skills) | `149d7b21f4067765b82e67029730b42d228ef4b4` | Added Trailmark graph-calibrated taint tracing and supporting references/tests. The local `trailmark` command is unavailable, so this is not useful in the active stack yet; no install. |
| [`openai/codex-security`](https://github.com/openai/codex-security) | `256cddf5eb503a8e34b991c86265ec85776a9b07` | CLI/MCP and runtime workflow selection changed substantially, including dependency tracing. Kept the existing reference snapshot unchanged; this is a Web2/source-code lead tool, not default Web3 audit context. |
| [`forefy/.context`](https://github.com/forefy/.context) | `4ca2dfe6678b4300a35d53c614910e89c225ca87` | Eleven paths changed upstream; the locally installed `dimensional-analysis` skill was not among them and remains present with its local Solodit addendum. No merge. |
| [`Auditware/AuditVault`](https://github.com/Auditware/AuditVault) | `a3352ffab07a52bcaed377975c53f2ea896de0ee` | Generated checklist content/counts changed. Of eleven relevant Web3 sector checklists, the only newly surfaced category was unbounded-loop DoS in staking-pool; the local general DoS material already covers it. The sector files are generated and say not to edit by hand; no manual rewrite. |
| [`pashov/ai-web3-security`](https://github.com/pashov/ai-web3-security) | `ecd8a9b3d9f615265b366127ce96ecdcbd179d93` | Discovery hub added a community Solana skill port and an API-keyed eight-agent runner. Reviewed descriptions and READMEs; both add overlapping orchestration/dependencies, and the runner stores API credentials and marks its PoC reproducer WIP. No install. |
| [`pashov/audits`](https://github.com/pashov/audits) | `481e046221e18984d242ac11fd18231f69f22181` | Markdown dry run found no new High/Medium report. A new SlotShark PDF is a black-box Web2 pentest, so it stays outside the Web3 report-pattern feed. |
| [`shuvonsec/claude-bug-bounty`](https://github.com/shuvonsec/claude-bug-bounty) | `82f4512ec432765297c36e6b3ef7dc3fe5a58be2` | Added bug-chaining/reporting and large JS recon, PII, and offensive kill-chain material. The material includes broad mandatory recon/execution recipes and overlaps existing filtered Web2 references; it is not copied into the default toolbox. |
| [`SnailSploit/Claude-Red`](https://github.com/SnailSploit/Claude-Red) | `6196ba7464662de34e8744d359f175d1a7bca530` | Large update to offensive Web2 exploit/recon skills and index. The existing source policy is reference-only; no bulk sync or default Web3 import. |
| [`quillai-network/qs_skills`](https://github.com/quillai-network/qs_skills) | `0cd0057d3b6b0e50e4a0e04807773d7fae0f1aaf` | README adds a QuillShield link; installed audit-skill content did not change. No merge. |
| [`Archethect/sc-auditor`](https://github.com/Archethect/sc-auditor) | `942cc13111cf5b0617d9de8fa4fe9bc20f1d8cc8` | Unchanged from the previous reviewed head. Remains monitor-only because its user-gated orchestrator conflicts with the local autonomous audit workflow. |

The Forefy skills registry now redirects to its AI Security Registry listing. It remains a discovery source; no candidate was installed based on the listing alone. Forefy benchmark scores remain leads, not proof of workflow quality.

## Other Checked Git Sources

| Source | Checked head / reference | Result |
|---|---|---|
| `0xCyrildev/Chase` | `c8c4f18999024119ddb6cbf7f29dbf9e996f9016` | No relevant change; conditional Sui/Move tool. |
| `0xfirefistt/solidity-auditor-private` | Unavailable through configured remote | Local private V3 preserved; upstream could not be verified. |
| `0xiehnnkta/nemesis-auditor` | `75cecc6dbd798f82ed8928d1a906078be9c575de` | No content update requiring merge. |
| `0xsimao/0xsimao-ai` | pinned `3f81e5803174182a7db07eca87849d2b3d571113` | Pinned attack-lens reference retained. |
| `aravindb26/codex_skills` | remote head before sync `b7ddd0d136b950475d5cd1dcd2cb7f59f45c2ba1` | Private backup target; pre-sync remote head recorded. |
| `auditmos/skills` | `c958b3abb0ce189d9f39a05caf94b5a5da655010` | Unchanged. |
| `cholakovvv/foundry-poc-mainnet-fork` | `e02ebcb75d41575eb69127039da3de85a7b72da5` | Unchanged. |
| `Cyfrin/solskill` | `d17bda028df073c61711a1fe156b5ca5dea91642` | Unchanged. |
| `d-xo/weird-erc20` | `781c8f039c106eb2d5c6071046b0dbb2f72c9870` | Unchanged; local token-integration addendum remains. |
| `DarkNavySecurity/web3-skills` | `2d00159558dd921d67fc90106a83557e963adf33` | Unchanged; reviewed local snapshot/addenda retained. |
| `hackenproof-public/skills` | `6b7bed4851857df8d6a4e433d062696a2d9d33df` | Unchanged. |
| `heavyw8t/The-Judge` | `20703caee08ffdb2736866e7d21d1df2b3e21968` | Unchanged. |
| `J4X-Security/K.I.T` | `1e18ece9cf0e7e9b73f8579e1b706a084586f47e` | Unchanged. |
| `kadenzipfel/scv-scan` | `114985581450cfed35c277831a065c6478e2c328` | Unchanged. |
| `melanke/defi-builder-skills` | `fa24571dba27768d73f9c52a95ebfbf26acb894c` | Unchanged. |
| `mukul975/Anthropic-Cybersecurity-Skills` | `54a798831d2266a3ca61ce68a7acb80b81160d57` | Unchanged; filtered Web2 reference retained. |
| `NVN404/rust-recon` | pinned `caaaa1f42039850fe0cbfd709202e3e08baf757f` | Pinned reviewed snapshot retained. |
| `NVN404/rust-recon-tool` | pinned `eeea39ffc9c26de803e6f7eecb0ad95b837ed617` | Pinned reviewed snapshot retained. |
| `OpenZeppelin/openzeppelin-skills` | see changed-content table | Only Stylus clarification; already present locally. |
| `pantheraudits/move-auditor` | repo head `21610f0db7982dc991b356e09d38e06e149f7331`; registry pin `6e61bdbba66bbc46b00ae0c0d3cba67dfbb7d519` | Conditional Move reference remains pinned. |
| `pashov/SCSVS` | `a0de46c9e1c37c3ee3b8bd60cb46e816c7084e03` | Unchanged reference checklist. |
| `pashov/skills` | `eacfc09b365d2697b83355909d0300607e596ffc` | Unchanged from the installed/reviewed skill head. |
| `rafael-abuawad/skills` (`fyzz`) | pinned `c98990cc5882c9f8c4f78a4a62636da4da9f090e` | Pinned Vyper-only skill retained. |
| `uphiago/recon-skills` | `fd7e2e8105e8c83c5a3820bfd67082a754a69ac0` | No distinct low-noise update; filtered Web2 reference retained. |
| `zksecurity/zk-skills` | `f56ed630f15b7782885342cc55dacbe5692a7b9` | Unchanged; conditional ZK reference. |
| `zzzuhaibmohd/solana-token-extensions-security` | `3e56671dd55c15465cbb55c91675597bf6fd54de` | Unchanged. |

The Snyk product page remains tracked as a Web2 lead tool, but neither `snyk` nor `trailmark` resolves to an installed Windows command. Neither was installed in this refresh. Pinned reference paths remain pinned; current repository heads do not silently replace the reviewed snapshots.

## Report-Feed Results

- **Solodit:** the public page/API retrieval path returned HTTP 429 challenge. No API key was available in the Windows environment, so this feed could not be refreshed; no protected API was used.
- **Code4rena:** checked the sitemap (412 report URLs) and dry-ran the 30 latest-modified reports: `reports=30`, `failures=0`, `unseen=0`, `new_high=0`, `new_medium=0`. The latest sitemap modification pointed to an older Putty report; no eligible new report was found.
- **Pashov audits:** 1,289 Markdown reports checked; `new_high=0`, `new_medium=0`. The new [`SlotShark security review`](https://github.com/pashov/audits/blob/481e046221e18984d242ac11fd18231f69f22181/team/pdf/SlotShark-security-review_2026-11-16.pdf) is a Web2 black-box test and was not routed into smart-contract audit memory.
- **Crypto Training Hacks:** 48 feed entries parsed; 16 were unseen by the exact importer index, of which six October entries had already been reviewed during the 2026-11-07 refresh and ten November incident entries were new. The ten selected entries had zero exact ID, fingerprint, or canonical URL overlap and absent output paths. Imported ten compact stubs under `report-patterns/crypto-training-hacks/incidents/2026/`; the index records Windows paths for these new entries.

### New incident cards imported

| Incident | Exact-root comparison notes |
|---|---|
| Aramid | Distinct from the local validator-proof duplication card: the bridge's claim guard is keyed by an unsigned proof partition while signatures cover the transfer fields. |
| Chain Games | New `ValidatorShare.restake` reward-baseline failure. |
| CoreVault | New empty-observation-window fallback to a manipulable Pancake spot price. |
| GDC | Different from the September GDC sell-tax mismatch/over-burn card: referral callbacks rewrite pair reserves before a separate floor burn sync. |
| MORE Markets | New stale e-mode snapshot across flash-loan callback and borrow. |
| Pennysia | Related to arbitrary-call/standing-approval cards, but adds the caller-chosen fake `spendAs.balanceOf` delta check and payout path. |
| Premia | New underwriter collateral write into an arbitrary factory-deployed pool. |
| sBOLD | Related to generic executor/approval cards, but the root adds an unspent collateral approval, output-only BOLD check, and ERC-4626 share-accounting cycle. |
| TENDRIL | Related symptom to reserve-burn/sync cards; this path calls the external controller's `sellToken`, which burns pair inventory before the current seller input arrives, then executes the taxed sell against changed reserves. |
| Unifund | Separate from the Bunni V2 reverse-swap math card: same-token cyclic group-swap deltas are double-counted in Unifund's WETH ledger and later paid from core. |

The imported cards are compact searchable leads, not duplicate authority. Their source pages contain the full reproduced PoCs; none of those PoCs was run locally in this refresh.

## Files Changed

- Added ten incident stubs and ten matching rows in `report-patterns/crypto-training-hacks/indexes/crypto-training-hacks-index.jsonl`.
- Added this dated refresh report.
- Updated `tracked-upstream-sources.md` to point to this report and set the review date to 2026-11-28.
- No skill, `AGENTS.md`, private Solidity Auditor V3, or source importer was modified.

## Validation

- Feed parsing and exact-dedupe preflight ran against the saved public index page. No tests were run.
- No skill tests or audit PoCs were run; this task was an upstream-content and feed refresh.
- Temporary comparison downloads were kept under `work/source-refresh-2026-11-28/` and removed after review.