# Spark Program | CellSweep — Cell Hygiene & Safe Reclaim for CKB

## 0. Title & Tags

**Title:** Spark Program | CellSweep — Cell Hygiene & Safe Reclaim for CKB

**Tags:** Spark Program

## 1. Project Overview

CellSweep is a non-custodial CKB cell-hygiene and safe-reclaim console that helps users recover capacity from spam Spores and empty token cells without burning valuable assets.

**Project type:** Developer tool / wallet safety / CKB protocol tooling.

**Live product:** https://cellsweep.vercel.app/

**Core functions:**

- X-ray dashboard for capacity and cell categories.
- Cell-level explorer with quarantine and policy import/export.
- Melt & Reclaim for eligible Spores and empty xUDT/sUDT cells.
- Pure-CKB consolidation for safe cells (secondary; reduces cell count, not capacity).
- Burn Guard that checks the completed transaction before the wallet signs.

## 2. Team Profile

**Core member:** Carl — solo developer, project lead, and sole contributor. No collaborators on this application.

**Contact:** oxdev6 (Oxdev) · GitHub

- Discord: carlcn6
- Email: carll67788@gmail.com
- Telegram: carl6
- GitHub: [@oxdev6](https://github.com/oxdev6)
- Repository: https://github.com/oxdev6/CellSweep

**Background:** TypeScript, React/Next.js, and CCC-based CKB wallet integration. The current CellSweep MVP includes wallet connections, cell classification, quarantine, planning, and a Burn Guard package.

## 3. Project Background

### 3.1 The scenario

A CKB user opens their wallet and sees a total balance, but not the structure behind it. The wallet may contain:

- dozens of spam Spores from airdrops;
- empty xUDT/sUDT cells that still occupy capacity;
- many small pure-CKB cells from regular transactions;
- a Nervos DAO deposit;
- an RGB++ cell bound to Bitcoin;
- one valuable Spore or token cell mixed in with the rest.

The user wants to clean up the wallet and recover capacity, but a generic “send” or “consolidate” action can destroy a digital object or token balance. The wallet rarely explains which cell is safe to touch. The result is paralysis: the user does nothing, and the capacity stays locked.

### 3.2 Why this matters to CKB

CKB's cell model makes assets first-class, but it also makes wallet hygiene a safety problem. Every cell has a lock, an optional type script, data, and a capacity floor. Spore, xUDT/sUDT, Nervos DAO, and RGB++ each add their own spending rules. A tool that classifies cells and builds exact transactions is therefore directly useful to the CKB ecosystem, not a generic wallet feature copied from another chain.

### 3.3 Why existing tools are not enough

CCC provides transaction and signer primitives. Spore SDK provides Spore operations. xUDT tooling provides token operations. Wallets show balances. None of them provides a portfolio-level safety console that answers: *which cells should I touch, what will happen if I do, and what must never be touched?* A self-send can consolidate pure-CKB cells, but it cannot tell the user which cells are Spores, empty tokens, DAO deposits, RGB++ assets, or unknown scripts. CellSweep's job is to make that distinction and guard the result.

## 4. Solution

### 4.1 Core solution

CellSweep sits above CCC and protocol SDKs and provides a non-custodial safety layer:

1. **Discover** cells from the user's wallet.
2. **Classify** each cell as Spore, xUDT/sUDT, DAO, RGB++, pure CKB, or unknown.
3. **Quarantine** cells the user wants to protect.
4. **Plan** only eligible actions: Spore melt, empty token close, or pure-CKB consolidation.
5. **Build** an exact transaction with the right cell deps, witnesses, fee, and change.
6. **Guard** the completed transaction against asset loss and policy violations.
7. **Sign** in the user's wallet and broadcast.

### 4.2 User perspective

A user can open CellSweep, see that 40 Spores are meltable, 30 empty xUDT cells are safe to close, and 100 pure-CKB cells can be consolidated to reduce cell count. They can quarantine the one valuable Spore, review a human-readable manifest, and sign only the safe actions. If a transaction would burn an immortal Spore, consume a DAO cell, reduce a UDT amount, or use a wrong-network cell dep, Burn Guard stops it before the wallet sees it.

### 4.3 Differentiation

- **Not a wallet:** CellSweep never holds keys or funds.
- **Not a protocol SDK:** it composes CCC, Spore, and xUDT primitives into a safety workflow.
- **Not a generic dashboard:** it operates on exact cells, not aggregate balances.
- **Bitcoin hint:** Bitcoin wallets solved a similar UX problem with coin control, PSBT review, and isolation of inscription- or Rune-bearing UTXOs. CellSweep adapts that *product pattern* to CKB's richer cell model; this is a reference point, not the focus of the proposal.

**Positioning.** CellSweep is not a sponsored consolidation service or a self-send wrapper. CKB already supports pure-CKB consolidation by sending to yourself, and fees are tiny; the minimum cell is 61/62 CKB. Pure-CKB consolidation reduces cell count, not total capacity. CellSweep's value is classification and safety: it identifies Spore, xUDT/sUDT, DAO, RGB++, and unknown cells, plans only eligible actions, and guards the completed transaction. The real capacity recovery comes from destroying spam Spores and empty token cells. There is no sponsor pool, no subsidy, and no backend custody.

### 4.4 Product preview

| Dashboard | Cell Explorer |
| --- | --- |
| ![CellSweep dashboard](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/dashboard.jpg?v=20261202) | ![CellSweep Cell Explorer](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/cells.jpg?v=20261202) |

| Melt & Reclaim | Burn Guard |
| --- | --- |
| ![CellSweep Melt & Reclaim](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/sweep.jpg?v=20261202) | ![CellSweep Burn Guard](https://raw.githubusercontent.com/oxdev6/CellSweep/refs/heads/master/docs/screenshots/forum/guard.jpg?v=20261202) |

**Live product:** https://cellsweep.vercel.app/ · **More screenshots:** [README](https://github.com/oxdev6/CellSweep#product-preview)

## 5. Technical Approach

### 5.1 Stack

- TypeScript monorepo: `apps/web` (Next.js 16 / React 19), `packages/core`, `packages/guard`.
- CCC `@ckb-ccc/core` for cells, transactions, signers, and wallet connections.
- JoyID, UTXO Global, EIP-6963 MetaMask path, and watch-only mode.
- Vitest for unit tests; OffCKB/devnet for transaction dry-runs.
- No new CKB script, no sponsor pool, no backend custody, and no server-side signing.

### 5.2 Architecture

```text
Browser UI
  → cell discovery (CCC / indexer)
  → network-scoped protocol registry
  → classifiers and Spore/xUDT parsers
  → action planners
  → exact transaction builder (deps, witnesses, fee, change)
  → transaction manifest
  → Burn Guard v2
  → wallet signer
  → CKB
```

### 5.3 Key technical points

**Network-scoped registry.** Mainnet and testnet have different cell deps. The current code adds every known dep to every transaction; on testnet this includes mainnet-only Spore and Cluster outpoints, so the transaction is invalid. The fix is a registry keyed by network, with code hash, hash type, cell dep, dep type, capabilities, source, and verification date.

**Capacity and fee.** A cell must satisfy `capacity >= 8 + occupied(lock) + occupied(type) + len(data)`. For a standard secp256k1 cell the minimum is 61 CKB; CKB docs recommend 62 CKB in practice. The implementation will use CCC's actual `occupiedSize`, not a hardcoded value. Fees will be calculated from the completed transaction's serialized size in shannons/KB, with cycle weight for complex scripts. The current virtual-byte formula overpays by orders of magnitude and can break minimum capacity.

**Spore melt.** A melt consumes the Spore and creates no Spore output. Immortal Spores (`content-type` includes `immortal=true`) and Spore Clusters cannot be melted; cluster proxy/agent cells have separate rules. The implementation will parse SporeData, use tested Spore/CCC primitives, load the correct Spore cell dep, and fail closed on unknown deployments.

**xUDT/sUDT close.** The first 16 bytes of data are a little-endian uint128 amount. A zero-balance cell can be consumed with no token output. xUDT adds flags, extension scripts, owner mode, and optional witness data; unsupported extensions will be read-only. The transaction must load the xUDT/sUDT code through the correct cell dep.

**Burn Guard v2.** The current guard runs before the final transaction exists. By the time CCC adds fee inputs, change, deps, and witnesses, the transaction may be different. Burn Guard v2 will run on the completed transaction and check frozen inputs, read-only assets, per-type UDT conservation, exact Spore ID/data, pure-CKB consolidation, occupied capacity, network-correct deps, fee limits, output ownership, and scoped overrides.

**Data refresh.** Live discovery is currently capped at 500 cells. The funded work will add pagination and a pre-sign refresh so spent or missing cells are caught before signing.

## 6. Execution Plan / To-Do List

The plan is 8 weeks, testnet-first, with a small pure-CKB mainnet canary at the end. The canary proves the signing and broadcast path; it is not a capacity-recovery claim. Capacity recovery is demonstrated by the testnet Spore melt and token close.

| Week | Work | Milestone |
| --- | --- | --- |
| 1 | Network-scoped protocol registry for Spore, Cluster, xUDT, sUDT, and DAO; test vectors; remove mainnet deps from testnet transactions. | Registry + tests. |
| 2 | Transaction kernel: occupied capacity, actual fee, change, cell deps, safe fee-input filter. | Devnet pure-CKB consolidation dry-run. |
| 3 | SporeData parser; immortal/cluster/proxy handling; Spore melt builder with correct dep. | Testnet Spore melt evidence. |
| 4 | xUDT/sUDT parser; zero-balance close; unsupported extension fail-closed; correct xUDT/sUDT deps. | Testnet token close evidence. |
| 5 | Burn Guard v2 on the completed transaction; per-type UDT conservation; scoped overrides; adversarial tests. | Guard test report. |
| 6 | Consolidation allowlist; testnet end-to-end; transaction manifest UI; fix failures. | Testnet demo. |
| 7 | 3–5 user test sessions on testnet; one low-value pure-CKB mainnet canary; fix issues. | User feedback + canary hash. |
| 8 | Documentation, demo video, CI, license, completion report, public post. | Public beta + final report. |

### To-do list

- [ ] Add network-scoped protocol registry and correct mainnet/testnet cell deps.
- [ ] Replace virtual-byte fee estimate with completed-transaction fee.
- [ ] Enforce occupied capacity and safe change.
- [ ] Parse SporeData and block immortal/cluster/proxy melts.
- [ ] Close only plain zero-balance xUDT/sUDT cells.
- [ ] Run Burn Guard on the completed transaction.
- [ ] Add UDT amount conservation and exact data checks.
- [ ] Restrict consolidation to pure-CKB, allowlisted locks.
- [ ] Add pagination and pre-sign refresh.
- [ ] Build the transaction manifest UI.
- [ ] Run testnet Spore melt, token close, and consolidation transactions.
- [ ] Run 3–5 user sessions and publish the report.
- [ ] Run one low-value pure-CKB mainnet canary.
- [ ] Add CI, license, docs, and demo video.

## 7. Required Funding & Funding Breakdown

### 7.1 Request

**$1,000 USD, paid in CKB only.**

The budget is denominated in USD for review; all payments are requested in CKB. The CKB amount will be calculated at the disbursement date. No USDI is requested.

### 7.2 Breakdown

| Category | Work | Hours | Cost at $20/h |
| --- | --- | ---: | ---: |
| Technical | Protocol registry, network scoping, capacity/fee kernel | 16 | $320 |
| Technical | Spore melt and xUDT/sUDT close engines | 15 | $300 |
| Technical | Burn Guard v2, consolidation, adversarial tests | 9 | $180 |
| Community | 3–5 user test sessions, feedback analysis, testnet demo | 5 | $100 |
| Documentation | CI, license, docs, demo video, completion/funding report | 5 | $100 |
| **Total** |  | **50** | **$1,000** |

This is a focused prototype budget: it covers the protocol-correct testnet reclaim core and a small pure-CKB mainnet canary that proves the signing/broadcast path, not full mainnet GA. Asset-bearing mainnet canaries, a full wallet matrix, and a third-party audit are follow-on work.

### 7.3 Payment

20% at kickoff and 80% against milestones and the final report, following the Spark Program's standard multi-signature process. A public funding-usage report will be included in the completion report.

## 8. Deliverables + How to Verify

| Deliverable | Completion standard | How to verify |
| --- | --- | --- |
| Open-source repository | Public repo with MIT or Apache-2.0 license; CI passes. | Open the repo, inspect the license, run `npm install`, `npm test`, `npm run typecheck`, `npm run build`. |
| Network-scoped protocol registry | Mainnet/testnet Spore, Cluster, xUDT, sUDT, DAO entries with source and verification date. | Read the registry and its tests; confirm a testnet transaction cannot include a mainnet-only dep. |
| Exact transaction kernel | Occupied capacity, fee, change, and cell deps are computed from the completed transaction. | Run the devnet/testnet tests; inspect the fee and capacity assertions. |
| Spore melt | At least 3 testnet Spore melts with correct deps; immortal/cluster/proxy excluded. | Open the explorer links and the exclusion test report. |
| xUDT/sUDT close | At least 3 testnet zero-balance closes with correct deps; unsupported extensions fail closed. | Open the explorer links and the failure-case tests. |
| Burn Guard v2 | Blocks immortal Spore, cluster, DAO, RGB++, wrong-network dep, reduced UDT amount, frozen input, and unsafe output. | Run the guard test suite; read the adversarial report. |
| Testnet demo | Public URL; user can connect a wallet, inspect cells, quarantine, plan, and review a manifest. | Open the demo, follow the 3-minute walkthrough, check the testnet transaction hashes. |
| User testing | 3–5 sessions; task results and feedback published. | Read the user-testing report and the linked demo. |
| Mainnet canary | One low-value pure-CKB consolidation confirmed on mainnet to prove the signing/broadcast path. | Check the transaction hash on a CKB explorer. |
| Demo video | 3–5 minutes showing discovery, quarantine, reclaim, guard, and testnet evidence. | Watch the linked video. |
| Completion report | Original plan vs actual, key decisions, funding usage, remaining work. | Read the public Talk post. |

## 9. Current State vs. Funded Work

| Area | Current state | Funded in this Spark phase |
| --- | --- | --- |
| Dashboard and cell explorer | Working MVP with demo/live modes, filters, selection, freeze. | Keep; improve transaction manifest and warnings. |
| Quarantine | Local policy with persistence and JSON import/export. | Keep; clarify that it is wallet-local. |
| Reclaim planner | Identifies Spore and empty-token candidates. | Action-specific Spore melt and token close builders. |
| Transaction correctness | Generic one-output transaction; missing xUDT/sUDT deps; wrong fee formula; all deps added to every tx. | Network-scoped deps, exact fee/capacity/change, action-specific builders. |
| Spore handling | Metadata/cluster heuristic; no `immortal` parsing. | Parse SporeData; block immortal/cluster/proxy; testnet melts. |
| xUDT/sUDT handling | Classification only; no close transaction. | Zero-balance close with correct dep; unsupported extensions read-only. |
| Burn Guard | Pre-plan checks; data length only. | Completed-transaction guard; amount/content conservation. |
| Testing | 24 unit tests. | Protocol tests, devnet dry-runs, testnet evidence, adversarial guard tests. |
| User validation | None. | 3–5 testnet sessions and a published report. |
| Mainnet | Not proven. | One low-value pure-CKB consolidation canary to prove the end-to-end path. |

**Not funded here:** asset-bearing mainnet canaries, full wallet matrix (WalletConnect/hardware/mobile), DAO/RGB++ execution, full third-party audit, and mainnet GA.

## 10. CKB Alignment

- **Cell Model:** the product is built around cell-level assets, locks, type scripts, data, and capacity. This is not a generic account-based tool with CKB added on.
- **Spore/DOB:** Spore melt is a first-class action, with immortal, cluster, and proxy/agent handling.
- **xUDT/sUDT:** zero-balance closes are a concrete state-hygiene operation, with type-script and cell-dep correctness.
- **CCC:** CellSweep composes CCC primitives rather than inventing a parallel transaction stack.
- **State hygiene:** recovering capacity from spam and empty cells reduces state bloat and returns CKB to productive use.
- **Open primitives:** the registry, classifiers, transaction builders, and Burn Guard can be reused by wallets and dApps.
- **Web5 / user ownership:** non-custodial by design; quarantine policy stays local; the user reviews a human-readable manifest before signing. No identity or data custody. The open registry and guard can be reused by DID/Web5 wallets.
- **CKB-specific:** CellSweep is not a new chain or token. Its value depends directly on CKB's cell model, Spore, and xUDT/sUDT.
