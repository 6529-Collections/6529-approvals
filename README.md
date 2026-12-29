# 6529 Approvals

A Safe's owners can use their usual signing process to record an approval on Ethereum. Each call approves one action on one 6529 network. A Safe can batch several calls in one Ethereum transaction.

**Approvals are off on the 6529 testnet.** At [finalized block 127,815](https://gateway.6529.io/v1/approvals?height=127815) on 29 December 2026 the gateway reported Rule Set 19, `open` false and `approvalsContract` null. You can [test the Ethereum calls on Sepolia](TESTING.md). They do not trigger actions on the 6529 chain. Check [the latest status](https://gateway.6529.io/v1/approvals) before preparing a transaction.

## What a Safe can do with it

The validator has code to check a Safe's approval of a transaction and its exact signer list. Using it depends on the network enabling approvals. The [rules for wallet signatures](STUDY.md#what-it-is-for) describe what the code supports.

- **Sign one transaction.** Rule Set 18 listed five actions for the Safe's own address and separate operations for shared accounts. Rule Set 19 extends signing to more roles, including signing for an identity the Safe belongs to. Each action still has its own requirements.
- **Appoint a delegate.** Rule Set 19 lets a Safe approve one key to act for it on the 6529 chain. That key can move the Safe's entire balance there. Only the Safe can appoint a replacement. Either party can end the appointment.
- **Name validator keys or approve a network proposal directly.** The Ethereum contract records both kinds of approval. The validator accepts neither kind of proof. The [rules for those approvals](STUDY.md#proposed-rules-for-validator-keys-and-network-proposals) are proposals.

Ethereum finality alone does not execute the action. With approvals enabled, anyone with an eligible key wallet can [submit the proof](STUDY.md#how-a-safe-uses-it) and pay the 6529 chain fee. The transaction itself must also reach the chain while it is valid.

**Deployments.** Version 1 has run on Sepolia since 30 November 2026. Version 2 has run there since 10 December 2026 at [`0x9636A7BD8Fa653d9CB1A718B7CccEeb97215603e`](docs/deployments.md#sepolia-version-2). Neither runs on Ethereum mainnet. The [independent reviews](docs/security/reviews.md) include a summary of review 6 in place of its full report. The contract has had no external audit.

**The Apache 2.0 build has no deployment.** Its source differs from Sepolia v2 only in the license identifier. The compiler includes this change in its metadata, so the [predicted address and code hash](docs/deployments.md#where-the-current-build-goes) also change. The [validator source](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/approvals.rs#L181-L194) and the [Safe test files](TESTING.md) still name the MIT build of Sepolia v2. Deploying the Apache build alone cannot enable approvals for it.

For chain tests against Sepolia v2, use the pinned [event and storage vectors](https://github.com/6529-Collections/6529-approvals/blob/39f0cddef103be7d30fa92982cfefbcb76d502d1/test/fixtures/approvals-vectors.json) and [Anvil placement fixture](https://github.com/6529-Collections/6529-approvals/blob/39f0cddef103be7d30fa92982cfefbcb76d502d1/test/fixtures/approvals-placement.json). The copies on `main` use the Apache build's predicted emitter.

## The contract

`src/Approvals.sol` is about 130 lines. It has no owner, no admin, no upgrade path and no payable function, cannot send ether and makes no calls. So nobody can change its code once it is deployed. A new version is a separate deployment, as v1 and v2 are on Sepolia. The 6529 chain decides which actions an approved transaction or a delegate can authorize.

Each record carries what the caller was at the time of the call: the length of its code and its first three bytes. With them the chain can tell a contract from a key wallet, a contract still being built, or an EIP-7702 account. The facts do not show that the contract is a Safe ([SECURITY.md](SECURITY.md#what-the-callers-code-facts-show)). The 6529 chain decides which calls count.

On 10 December 2026 a mainnet node estimated a 1-of-1 Safe's approval at about 76,000 gas. In local Forge tests under the Cancun rules, a 2-of-3 Safe pays about 87,000, and about 17,000 more for its first transaction. Under the Glamsterdam rules that Sepolia already runs, a 1-of-1 Safe's approvals used about 166,000 gas each on 10 December 2026 ([docs/gas.md](docs/gas.md), [Safe integration tests](test/safe/README.md)).

## Documentation

Read [STUDY.md](STUDY.md) first.

- [STUDY.md](STUDY.md): what the contract does, who can call what, what the chain reads, how a Safe uses it, and its risks.
- [TESTING.md](TESTING.md): for testers on Sepolia.
- [REVIEWING.md](REVIEWING.md): an order for reviewing the code, the tests and the claims.
- [DESIGN-NOTES.md](DESIGN-NOTES.md): the choices made in the code, and how an earlier draft differs.
- [docs/](docs/README.md): testing, gas, deployment, the Safe app paths and the security triage.

## Build and test

You need [Foundry](https://getfoundry.sh) 1.7.1 and git.

```sh
git clone --recurse-submodules https://github.com/6529-Collections/6529-approvals
cd 6529-approvals
forge build
forge test
```

`forge test` runs the unit, fuzz, invariant, snapshot, vector, deploy and Safe integration tests. CI also runs the Halmos proofs, a Medusa campaign, coverage and Slither. It proves every path of the runtime bytecode, builds on macOS and Windows, and checks the lock files and the text. Each day it checks the deployment on Sepolia and the address on mainnet. Each night it runs the long fuzz, Halmos and mutation campaigns. [docs/testing.md](docs/testing.md) says what each layer catches, and [docs/development.md](docs/development.md) lists every check.

A change to `main` goes through a pull request that passes every check, with each commit signed off ([CONTRIBUTING.md](CONTRIBUTING.md)).

## Layout

| Path | What it holds |
| --- | --- |
| `src/Approvals.sol` | The contract |
| `test/` | Forge tests; `test/safe/` runs against Safe v1.4.1's own contracts, `test/symbolic/` holds the Halmos proofs, `test/medusa/` the Medusa harness, `test/fork/` the fork tests of the Sepolia deployment |
| `test/fixtures/approvals-vectors.json` | Event and storage bytes for the Apache build |
| `test/fixtures/approvals-runtime.hex` | Sepolia v2 runtime for the bytecode proof tests |
| `test/fixtures/approvals-placement.json` | Log positions and storage proofs for the Apache build in a local Anvil block |
| `test/snapshots/` | The current build's ABI, storage layout and code hashes |
| `script/Deploy.s.sol` | The CREATE2 deployment, with its checks |
| `testing/transaction-builder/` | Safe Transaction Builder files for testers |
| `tools/` | Python checkers and generators, standard library only |
| `lib/` | forge-std and Safe's `safe-smart-account`, as pinned git submodules |

## License

This project uses the [Apache License, Version 2.0](LICENSE). The [original MIT license and copyright notice](licenses/MIT.txt) still apply to material previously published under MIT.
