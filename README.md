# Gaekju Contracts

Solidity contracts for Gaekju's proof-batched perpetual exchange design on Giwa Chain. This is a Foundry contract repository, not a complete exchange service. It is also separate from the [Gaekju RWA settlement demo](https://github.com/sskys18/gaekju-rwa-settlement-demo).

## Status and boundaries

This is an early, unaudited contract baseline. It is not approved for production use or real funds. The repository contains the on-chain modules, tests, and deployment scripts; it does not contain the Rust sequencer, an SP1 prover service, a frontend, production operator infrastructure, or end-to-end key management. No supported deployment addresses are published here.

The code targets the perpetual-exchange design. Its modules include a proof-aware `Settlement`, collateral `Vault`, `PositionManager`, margin and liquidation engines, oracle and market configuration contracts, and a `Router`. It is not an implementation of securities issuance, investor custody, or a regulated RWA workflow.

## Architecture

The project design moves order matching off-chain. Traders sign EIP-712 intents for a Rust sequencer; an SP1 prover is intended to re-execute the matching state machine and produce a proof for each batch. `Settlement` is the on-chain batch entry point: it calls an injected verifier, checks batch and state-root continuity, enforces force-inclusion rules, and dispatches accepted state changes to the Vault and position contracts.

```text
Trader --EIP-712 intent--> Rust sequencer --batch--> SP1 prover
                                                     |
                                                proof + batch
                                                     v
                                           Settlement.applyBatch
                                                |           |
                                                v           v
                                              Vault   PositionManager

Trader --deposit/withdraw--> Router --> Vault
Trader --forceInclude-----> Router --> Settlement
```

This diagram describes the intended system boundary. The off-chain services are not part of this repository, and the presence of a verifier interface does not mean a production prover/verifier deployment is included. Tests use mocks for external dependencies.

## Build and test

Requirements: Foundry, including `forge`. The repository uses Solidity 0.8.28, via-IR, and 200 optimizer runs. Dependencies are vendored under `lib/`.

```sh
git clone https://github.com/sskys18/gaekju-contracts.git
cd gaekju-contracts
forge build
forge test -vvv
```

These commands compile and test the local contracts. Passing local tests is not an audit, a security guarantee, or proof that the off-chain exchange architecture is operational.

## Repository layout

```text
src/          Solidity contracts, interfaces, and fixed-point math
script/       Foundry deployment scripts
test/         Unit, integration, and fuzz tests
lib/          Vendored Solidity dependencies
```

The contract tests cover modules such as settlement, vault accounting, positions, margin, routing, and liquidation. Review the corresponding tests and source before using or modifying a contract.

## Related architecture documents

The detailed system design is maintained in the main [Gaekju repository](https://github.com/sskys18/gaekju):

- [Smart contract architecture](https://github.com/sskys18/gaekju/blob/main/docs/architecture/contracts.md)
- [Rust backend architecture](https://github.com/sskys18/gaekju/blob/main/docs/architecture/rust-backend.md)
- [ADR-0012: zkVM-proven off-chain matcher](https://github.com/sskys18/gaekju/blob/main/docs/adr/0012-zkvm-matcher-pivot.md)

For a separate RWA-focused prototype, see the [RWA settlement demo](https://github.com/sskys18/gaekju-rwa-settlement-demo). Its mock-verifier trust model and contracts should not be confused with this repository's perpetual-exchange contracts.

## License

MIT. See [LICENSE](LICENSE).
