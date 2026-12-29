# 6529 Approvals

**Where it stands (29 December 2026).** The 6529 testnet has approvals turned off. At [finalized block 127,815](https://gateway.6529.io/v1/approvals?height=127815), the [gateway](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-api/src/api_mode/approvals.rs#L19-L24) reported Rule Set 19 for the next slot, `open` false and `approvalsContract` null. The [Rule Set 20 parameters](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/docs/rule-20-parameters.json#L849-L863) also leave the contract address at zero. Check [the current setting](https://gateway.6529.io/v1/approvals).

[Both versions](docs/deployments.md) run on Sepolia for testing. Neither runs on Ethereum mainnet. The [validator](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/approvals.rs#L181-L194) names the MIT build of version 2 and its runtime code hash. The [address check](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/approvals.rs#L749-L774) admits only that address or zero. The Apache 2.0 build has no deployment. Using it requires changing the address the rules allow and updating the reference hash.

## What it is for

A Safe has no private key of its own. Its owners can use their usual signing process to make the Safe record an approval on Ethereum. One call approves one action on one 6529 network. The Safe can batch several calls in one Ethereum transaction.

The validator has code to check an approval of a transaction and its signer list (kind 1). The following rules describe the code with approvals enabled.

- **[Rule Set 18](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/approvals.rs#L121-L151)** lists five actions for the Safe's own address. It can transfer its balance, claim a pending transfer, leave an identity, revoke a delegation it made or renounce one that names it. Under a shared account's policy the Safe can also sign a transfer, skip a nonce, set a policy, start recovery or cancel a policy change. A separate list governs co-signing for a key wallet.
- **[Rule Set 19](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/versions.rs#L940-L979)** replaces those lists with a broader rule. A Safe can sign directly or through one appointed key wherever the operation permits a wallet signer in that role, subject to the exceptions below. This includes [signing for an identity](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/tx.rs#L313-L324) the Safe belongs to. Each operation's checks and the account's policy still apply.
- **[Exceptions](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/wallet_delegates.rs#L131-L149).** Neither the Safe nor its delegate acting for it can submit Ethereum facts or proofs, sponsor a fee, or set, cancel, recover or lock the Safe's own address policy. After the first signer, they can sign only as a co-signer (role 2), a wallet joining an identity or a source in a merge.
- **[Who controls the appointment](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/wallet_delegates.rs#L275-L304).** Only the Safe's own approval can appoint, replace or remove its delegate. The delegate can resign with its own key. This appointment can give the key access to the Safe's entire 6529 balance. It differs from [delegation for a specific NFT use](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/docs/rule-19-operations.md#L146-L154) such as minting.

The proof check excludes direct approvals of [validator keys and network proposals](#proposed-rules-for-validator-keys-and-network-proposals). The validator handles a delegate's [key authorization](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/consensus/auth.rs#L54-L63) and [NETWORK vote](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/handlers/network/approvals.rs#L85-L119) separately. A Safe signing a shared account transaction also differs from approving a proposal under that account's policy.

## What it does, and what it does not

| Function | Kind | The wallet approves |
| --- | --- | --- |
| `approveTransaction(networkId, txId, signersHash)` | 1 | One 6529 chain transaction, signed by exactly the listed signers |
| `approveValidatorKeys(networkId, authorizationDigest)` | 2 | One authorization of validator keys for its own address |
| `approveProposal(networkId, approvalDigest)` | 3 | One proposal approval |

Each call reads two facts about the caller's code as it is during the call: its length and its first three bytes. Together they are `callerCodeFacts`, `(length << 24) | firstThreeBytes`. They are zero for a caller with no code: a key wallet, or a contract inside its constructor. An EIP-7702 account shows 23 bytes that begin `0xef0100`, and a Safe v1.4.1 proxy 171 bytes that begin `0x608060`.

The call stores one word under `(caller, networkId, changeId)`, with `changeId = keccak256(kind || id)`, and emits `Approved(wallet, networkId, changeId, callerCodeFacts)`. For kind 1 the id is `keccak256(txId || signersHash)`; for kinds 2 and 3 it is the digest.

One mapping holds the calls a wallet made while it had code: the Ethereum block number, with the facts above it. A second holds the calls it made while it had none: the block number. A wallet records each id once in each. So a call from a constructor, or by a key wallet that later becomes an EIP-7702 account, cannot use up the record the wallet makes later with code. Anyone can read the block number of a wallet's call made with code through `approved(wallet, networkId, changeId)`, which returns zero if there is none. A call made without code does not show there.

Its code and rules are fixed at deployment, and no account holds power over it: there is no owner, admin, pause, upgrade or proxy. It has no payable function and cannot send ether, makes no calls and asks for no token approvals. It never changes or deletes a stored word, and has no revoke and no rate limit.

## Who can call, and which approvals count

Anyone can call. Every approval is recorded under the caller's own address, so nobody can approve in another's name. The contract's own checks refuse a delegatecall (a Safe transaction sent with the wrong operation), a zero argument and a repeat in the same state, with code or without. It also refuses a call that sends ether, a call to no function of its own and arguments that do not decode.

With approvals enabled, the [validator checks the stored word and the wallet](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/approvals.rs#L471-L530) before recording an approval on the 6529 chain.

- **Code at two times.** The caller must show contract code during the call, and the wallet must have had code at an earlier Ethereum block. A wallet first created in the approval block fails this check.
- **Accounts that sign by key.** The validator excludes calls without code and calls with the EIP-7702 prefix and length. It also refuses a wallet already marked as a key signer on the 6529 chain.
- **Ethereum state.** The validator needs the relevant Ethereum header and proven facts on the chain. The header timestamp must precede the network's `approvalFactsUntilS` cutoff. While `ethInputFrozen` is true, the validator refuses new proofs and existing approvals do not count.
- **Lifetime.** At the block above, the configured lifetime was 7 days. Execution uses up the proven approval even when the action fails. A repeat proof while it is live leaves its deadline unchanged. A later proof can establish the record again under the rules then in force. The transaction still needs a valid nonce and time window.

## Proposed rules for validator keys and network proposals

The [validator's proof check admits kind 1 only](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/approvals.rs#L511-L523). These rules for kinds 2 and 3 are proposals. They concern a Safe approving directly through Ethereum. They leave the contract unchanged.

Proving a record shows what the Safe approved. The 6529 chain checks the action again at execution. A fresh proof of the same record cannot extend a deadline or reset a version or a vote.

### Kind 2. Which keys count

Use the [validator account's existing version](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/consensus.rs#L77-L112) across all ways of authorizing its keys. For a Safe's own address account, bind the [validator authorization](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/src/consensus.rs#L1268-L1283) and a deadline in milliseconds, `validUntilMs`, into the digest the Safe approves. The deadline is a proposed addition for direct Safe approvals. The 6529 block time must be strictly before it. The deadline limits when the chain can apply the authorization. Keys already in force keep their usual term.

A newer authorization has an `authVersion` strictly above the account's last applied version, initially zero. The Ethereum block number and the order in which proofs arrive do not set the version. The first valid authorization the chain applies at a version uses it up, even if two different sets of keys have that version. An empty list revokes existing keys and keeps the new version.

Keep the [validator's other checks](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/consensus/auth.rs#L16-L63), including the limit on a version increase and the daily limit on naming keys. A higher version recorded on Ethereum takes effect only once the 6529 chain applies it. Signing a replacement alone leaves the earlier keys in force.

### Kind 3. Which proposal approval counts

For a NETWORK proposal, compute [the direct approval digest](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/handlers/network/approvals.rs#L60-L78) from the network and the stored proposal, including its id, account, action type, version, action hash and expiry. Match the digest against the record under the Safe's address on that network. A different digest for the same proposal fails in either order. The Safe can approve the action once. It cannot change or withdraw a counted vote.

Keep the [network's voting rules](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-exec/src/handlers/network/operations.rs#L137-L197). The proposal must still be open under the rules in force and the 6529 block time must be before its expiry. Check who can speak for the account and count each eligible index in the proposal's validator roster once across all signing methods. Shared account proposals are outside this rule.

### Cases to test before the chain takes either kind

| Case | Expected result under the proposal |
| --- | --- |
| The Safe approves key versions 1 and 2 in one Ethereum block. The chain applies 2 first, then receives a proof of 1. | Version 2 stands. Every later attempt to apply 1 fails, even after the chain drops the earlier proof. |
| The chain applies 1 first, then tries to name different keys at 2 on the same day. | The daily limit blocks the change. On a later day, 2 can replace 1 if still valid. |
| Two different key lists use version 2. | The first valid list applied at 2 stands. The other needs a fresh authorization with a higher version. |
| The account revokes its keys at 3 and someone proves 2 again. | The account keeps version 3 and has no keys. |
| The chain tries to apply an unused authorization at its deadline. | The chain refuses it and leaves the account's version unchanged. |
| Two digests for one open proposal arrive in either order, one for the stored action and one for a different action. | Only the matching digest can add weight. A repeat for the same roster index adds none. |
| A matching approval reaches the chain at expiry or after the proposal closes. | It adds no weight. |

## What the chain reads

The validator checks the stored word against Ethereum state at a block whose header the chain holds. It also checks the wallet's earlier code. The `Approved` event alone establishes neither fact.

The word sits at slot `keccak256(changeId || keccak256(networkId || keccak256(pad32(wallet) || pad32(root))))`, where `root` is the mapping's own slot. Slot 0 is the mapping of calls made with code: its word holds the block number in bits 0 to 63 and the facts in bits 64 to 119. Slot 1 is the mapping of calls made without code: its word is the block number, and the validator never uses it for an approval. A record's block number is never zero on Ethereum, because block 0 holds no transactions. An empty word under slot 0 does not show that the wallet never called: a call made without code is under slot 1, and `approved` does not read it.

The `Approved` event is for apps and indexers. The validator uses storage proofs for approvals. The event has four topics and 32 bytes of data. Topic 0 is `0x7ac92b0f559ea0dbfd17748c95df7aeec26ad0772a534a01ed73fb3266d76768`, the hash of `Approved(address,bytes32,bytes32,uint56)`. Then come the wallet's address word, the network id and the `changeId`. The data is `callerCodeFacts` as one word: the code's length in bits 24 to 55 and its first three bytes in bits 0 to 23. A reader must skip the first version's event, `Approved(address,bytes32,bytes32)`, which has another topic 0 and no data. It must also check that the log's address is this contract, since any contract can emit an event with the same topics. One wallet, network and `changeId` have at most two events: one from a call made with code and one from a call made without.

Use the [pinned fixtures for Sepolia v2](https://github.com/6529-Collections/6529-approvals/tree/39f0cddef103be7d30fa92982cfefbcb76d502d1/test/fixtures) when testing the chain reader. The vectors in this checkout use the Apache build's address. The placement fixture uses an Anvil block with the 21 header fields of Prague and Osaka. Since the Amsterdam fork, Sepolia headers have 23 fields. The [validator tests](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/tests/amsterdam_headers.rs#L1-L28) exercise both formats. Reading 23 fields requires `amsterdam_headers`. The [published rule definitions](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/chain-tx/tests/definition_flags.rs#L258-L262) leave it off.

## How a Safe uses it

The [validator's proof plan](https://github.com/6529-Collections/6529-validator/blob/9e8e0f7258955d3236a4571ea42eff8f390437f7/crates/node-api/src/chain/approval_prove.rs#L1-L54) separates the approval on Ethereum from the transaction on the 6529 chain. These steps describe the planned app flow with approvals enabled.

1. The app prepares the transaction and the ordered signer list. It obtains evidence of the wallet's code at an Ethereum block the chain knows before the Safe approves. Fetching this later can require a node that keeps older state.
2. The owners review the Safe call to this contract. Use value 0, operation CALL, `safeTxGas` 0 and `gasPrice` 0. The call to `approveTransaction` names the network id, `txId` and `signersHash`.
3. The owners sign until the threshold is met, and anyone executes it. In local Forge under the Cancun rules, the approval's call measures about 28,400 to 28,600 gas, and a 2-of-3 Safe's whole transaction about 87,000 to 113,000 (Safe's two singletons, built from Safe's source). Under the Glamsterdam rules Sepolia runs, a 1-of-1 Safe's whole approval transaction used about 166,000 gas on 10 December 2026. On the same day a mainnet node estimated about 76,000 ([docs/gas.md](docs/gas.md#under-each-networks-rules)).
4. After Ethereum finality, submit the contract account and storage proofs and any missing evidence of the wallet's earlier code. Anyone with an eligible key wallet can submit `APPROVAL_PROVE` and pay its 6529 chain fee. That step requires key type 1.
5. Submit the transaction itself. The validator checks that the approval matches the exact transaction and signer list. It also checks the account's authority, nonce, fees and validity window. Ethereum finality alone triggers none of these steps.

**Getting it into the Safe app.** The [plan for the apps](docs/safe-app-paths.md) lets you save a file from the validator app and load it into Safe{Wallet}'s Transaction Builder. You can also type the call by hand. The plan for 6529.io uses WalletConnect, with the same file as a fallback.

## What the Safe signers see

The Safe app shows `approveTransaction` with three 32-byte hex values. Before anyone signs, the 6529 app must explain the action in plain words. Name the network, the account, each signer and the recipient. Show the amount, the time window and the fees. Then show the three values.

A delegate appointment is a continuing handover of the Safe's authority on the 6529 chain, and it does not expire. Before the signers sign a set, a replace or an end, the app must show the old delegate and the new one, each with its full address, and the wallet. It must also show the full scope, that the appointment does not expire, and how to end it.

A signer can check the `txId` without trusting the app. It is the EIP-712 hash of the transaction, in the domain "6529 Network", version "1", with the network id as salt. The app must offer a typed-data file so a signer can recompute the hash and compare it with the Safe screen. The typed data gives only `txId`. To recompute `signersHash`, a signer needs the ordered signer list itself: the role, key type and address word of each entry. The app must export that list beside the typed data.

## What could go wrong

- **A contract that calls for anyone.** The chain cannot tell a wallet from a router or other contract that forwards calls for whoever asks, Safe's own MultiSendCallOnly included. The recorded facts do not settle it: a contract can be built with a known wallet's length and first three bytes. With approvals enabled, anyone who can make that contract call can approve a transaction in its name. If it belongs to an identity, the risk extends to any action the identity allows that address to take. Check who can make a contract act before you send funds to it or add it to an identity.
- **A stolen Safe signer, a module, or the Safe's creator.** Whoever can make the Safe call can approve anything. A module does it with no owner's signature. So can whoever creates the Safe, through its setup, before any owner has signed anything. The record on Ethereum outlives a change of owners and has no expiry. An unused transaction approval ends when another transaction uses its nonce. The [proposed rules for keys and proposals](#proposed-rules-for-validator-keys-and-network-proposals) limit when those approvals count.
- **An approval that must be made afresh.** It cannot be. A wallet records an id once while it has code, and a repeat reverts for good. The record keeps the block of the first call, whoever controlled the address then. An action that must be approved again needs a new id, with a nonce or an expiry inside the digest.
- **Code that changes at an address.** A record carries two facts about the code the caller had during the call: its length and its first three bytes. They do not identify the code. The address can later hold other code, or none, and the record stands. What the facts show and what they do not is in [SECURITY.md](SECURITY.md#what-the-callers-code-facts-show).
- **Replay elsewhere.** Each id binds the 6529 network, which is also in the event and the storage key. The chain reads only the one contract its rules name. The kind is in the `changeId`.
- **A front-run.** Only the Safe can approve for itself. Whoever holds the owners' signatures can execute first, which does only what they signed, and can pad the receipt. The proof of the stored word does not depend on the receipt.
- **A reorg.** The chain proves against final Ethereum blocks only, and checks that the stored block number is not zero and not above the proof's block.
- **Gas griefing.** The contract makes no calls. A failed approval is sure to revert the whole Safe transaction only when the signed Safe `safeTxGas` and `gasPrice` are both zero, and in a Safe of version 1.3.0 or later. With either above zero, the approval can fail and still use the nonce. Both are fields of the Safe transaction the owners sign; neither is the outer Ethereum transaction's fee. Leave both at zero.
- **A flood.** Anyone can approve without limit. The validator reads submitted proofs. Each sender pays for the proof. A reader of all events would also have to process the extra calls. In a batch, each event costs its sender 26,104 gas, measured in local Forge under the Cancun rules.
- **A record read wrongly.** The vector file pins every byte a reader takes: the slot, the word and the event's data.

Once deployed, all of this is permanent, down to the compiler settings and the address. A change means another contract at a new address, as this second version is. The first version's records stay on Sepolia, and a reader of this version skips them.
