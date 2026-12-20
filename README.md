# Fusion Prime Core (archived first design)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Tests](https://github.com/akoita/fusion-prime-core/actions/workflows/test.yml/badge.svg)](https://github.com/akoita/fusion-prime-core/actions/workflows/test.yml)
[![Cross-chain](https://github.com/akoita/fusion-prime-core/actions/workflows/cross-chain.yml/badge.svg)](https://github.com/akoita/fusion-prime-core/actions/workflows/cross-chain.yml)
[![Security](https://github.com/akoita/fusion-prime-core/actions/workflows/security.yml/badge.svg)](https://github.com/akoita/fusion-prime-core/actions/workflows/security.yml)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.30-363636.svg)](https://soliditylang.org)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C.svg)](https://getfoundry.sh)
[![Status](https://img.shields.io/badge/Status-Archived%20design-lightgrey.svg)]()

> [!NOTE]
> **This is not the current Fusion Prime.** This repository is the project's **first design,
> archived** in December 2026 and no longer developed. Current development is the
> **Fusion Prime risk desk**, a read-only tool that checks onchain lending markets. Its code
> is private until an open-source release planned for April 2027.
> See [What changed, and why](#what-changed-and-why) and
> [Where the project is now](#where-the-project-is-now).

A broad Solidity reference implementation of a **cross-chain DeFi lending protocol**, built
with Foundry: collateralized lending with oracle pricing and liquidations, bridge-agnostic
messaging over Chainlink CCIP and Axelar, integrations with Aave, Compound and Morpho, and
escrow, onchain identity and governance modules around it.

![Platform overview: vaults on Ethereum and Base linked through a bridge-agnostic BridgeManager](./assets/fusion_prime_platform_overview.png)

> [!IMPORTANT]
> The contracts have known critical flaws, listed under [Self-review findings](#self-review-findings).
> They are not fixed here. Do not deploy them or use them with real funds. No external audit
> has been performed.

## What it covers

| Area | What is implemented |
|---|---|
| Lending | Collateral vault with health-factor borrowing and liquidation, utilization-based interest rate model, flash loans |
| Oracles | Chainlink price feeds with staleness and round checks, multi-token pricing |
| Cross-chain | `BridgeManager` routing across pluggable adapters: Chainlink CCIP first, Axelar as alternate; a liquidity router across chains |
| DeFi integrations | Liquidity-source adapters for Aave V3, Compound V3 and Morpho |
| Escrow | Multi-party conditional escrow, an identity-gated variant, a factory |
| Identity | ERC-734/735 keys and claims, a trusted claim-issuer registry, a verifier library |
| Governance | ERC-20 token, governor, vesting, fee distributor |
| Testing and analysis | Foundry unit, fuzz and invariant suites; Halmos symbolic tests; a Certora specification; Slither; a mutation-testing script; a three-chain Anvil deployment |

### Omnichain collateral

The headline design: collateral on several chains backs one borrowing position, with
cross-chain state carried by CCIP or Axelar adapters behind one `BridgeManager`.

![Omnichain collateral: Ethereum, Base and Arbitrum collateral feeding one credit line](./assets/omnichain_liquidity_architecture.png)

### Programmable escrow

Multi-party escrow that locks funds on-chain and releases them on approvals, on-chain
triggers or identity claims.

![Escrow flow: createEscrow, conditions, release](./assets/secure_escrow_settlement.png)

The figures show the design as intended. Their footers say what is built here and what
was not: the cross-chain borrow never ran end to end, and the off-chain services lived in
a separate repository that has been retired.

## What changed, and why

In late 2026 the project was narrowed. The reasons are engineering lessons, and they shaped
what came next:

- **Breadth hid the flaws.** A self-review of the vault found accounting and liquidation
  bugs that lose or lock funds under ordinary price moves. The tests did not catch them,
  because the invariants could not fail and the analyzers never blocked CI.
- **Depth shows more than surface area.** One lending market with sound share accounting,
  oracle checks and proofs demonstrates more than six modules that are each half-finished.
- **Checking real markets beats building another one.** The useful question for onchain
  credit is "is this market safe, and can I verify the answer myself", not "can we write
  another lending protocol".

Earlier versions of this page also described off-chain services, SDKs, a frontend and a
cloud setup. Those lived in a separate private repository and are not part of this code.

## Where the project is now

Fusion Prime is being rebuilt as an **open, evidence-first risk desk for onchain credit**.
For a lending market it answers three questions, with facts a reader can re-execute:

| Question | What the desk checks |
|---|---|
| **Price:** what is the price resting on? | Oracle source, fixed prices, bounds, heartbeat and liveness, the pool liquidity behind a price |
| **Control:** who can change it? | Admin keys, timelocks, mint authority. For each privileged role: signer type and threshold |
| **Exit:** can you get out? | Withdrawable liquidity, vault concentration, and whether liquidation still pays |

Every fact carries the chain, block, contract and call it came from. The desk is read-only,
holds no keys and gives no letter grades. Scope is Morpho markets and vaults on Ethereum and
Base. The lending contract survives only as a small, rebuilt **test range** with share
accounting, oracle checks and explicit bad debt; the cross-chain vault was not carried over.

The new code is not public yet. An open-source release is planned for **April 2027**, with
published reports and a command that re-verifies every fact in them. This page will link to
it when it exists. Until then, this repository is the only public code and stays as it was.

## Run it

Solidity 0.8.30 and Foundry. Sources are in `contracts/src/` by module (`lending/`,
`adapters/`, `escrow/`, `identity/`, `governance/`, `oracles/`), tests in `contracts/test/`.

```bash
git clone --recursive https://github.com/akoita/fusion-prime-core.git
cd fusion-prime-core
forge test
```

## What the checks actually prove

| Check | In CI | What it means |
|---|---|---|
| Unit, fuzz and invariant tests (Foundry) | Yes, blocking | They pass. They did **not** catch the flaws below: the invariants hold on broken accounting |
| Multi-chain test | Yes, blocking | The same tests run on three separate local Anvil chains; no message crosses between them |
| Slither | Yes, **advisory** | Findings never fail the build (`continue-on-error`), so a green "Security" run proves nothing |
| Aderyn | No longer | The CI job was removed in December 2026, when the `aderyn` crate it installed was yanked from crates.io; it had been advisory too |
| Halmos symbolic tests | Yes, **advisory** | Output is logged; a failure does not fail the build |
| Certora specification | No | The spec in `contracts/certora/` is not run anywhere |
| Mutation testing | No | The CI job only prints how to run the script locally |
| External audit | No | None has been performed |

## Self-review findings

Found by the author's own review in November 2026, before the rebuild. Each was reproduced
by a Foundry scenario test that passes while the flaw is present. They are **not fixed
here**; the rebuilt market fixes them.

| Finding | Severity | Effect |
|---|---|---|
| Borrow limit equals the liquidation threshold | High | A position opened at the limit is liquidatable after a 0.1% price move |
| Debt stored as a USD snapshot at borrow time | Critical | When the borrowed asset rises, real debt grows and recorded debt does not; bad positions cannot be liquidated |
| Suppliers earn no interest; pool accounting can underflow | High | Lenders lose the yield they are owed and withdrawals can revert |
| Native ETH collateral is lent out and cannot be liquidated | Critical | Collateral is not there when a liquidation needs it |
| `VaultFactory` wires a vault to the wrong contracts | Medium | Vaults from the factory do not work as deployed |
| `BridgeManager.sendMessage` is open to any caller, and the cross-chain path never connects end to end | Critical | Anyone can send messages as the protocol; the headline cross-chain borrow does not work |

The fixes in the rebuilt market: separate borrow and liquidation limits, debt held
in borrow shares, interest-bearing supply shares, one ERC-20 collateral per market that is
never lent, no factory, and no cross-chain path in the core.

## License

Released under the MIT License. See [LICENSE](LICENSE).
