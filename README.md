<div align="center">

<img src="assets/logo.jpg" alt="Voxy Logo" width="140" style="border-radius: 20px;" />

# VOXY

**Identity-based, add-only social recovery for existing EOAs. Voxy uses EIP-7702 and ENSv2.**

[Live Console](https://voxy.v0id.in/) &bull; [Protocol Architecture](#03-the-protocol-model) &bull; [GitHub Repository](https://github.com/kartikeywastaken/voxy)

</div>

## 01. Executive Summary

Voxy lets an existing Externally Owned Account (EOA) set up social recovery across chains. The user does not move assets. Guardian lists refer to human-readable ENSv2 names, not to fixed cryptographic keys. Approvals use temporary records on Arkiv. Policy rules run on an alternative mempool chain.

Voxy uses EIP-7702 code delegation on Ethereum Sepolia. It enforces policy during the validation phase on an alternative mempool chain. Guardian management thus follows the current identity state, not a frozen key list. Recovery is add-only. A verified guardian quorum adds a new co-signer and keeps the existing key. The contract cannot remove assets.

## 02. The Problem: Static Trust Fails

Most smart-account recovery systems use assumptions that make operation fragile:

1. **Static hexadecimal addresses.** Guardians are raw `0x` addresses. If a guardian changes a key, moves to a new device, or loses control of a key, the guardian status becomes invalid or frozen. The wallet owner must send an on-chain transaction to replace the guardian.
2. **Account replacement and asset migration.** Most recovery methods deploy a new contract account and move the assets. This action breaks DeFi collateral positions, invalidates soulbound tokens, resets on-chain credit history, and can cause a taxable disposal.
3. **Fragmented cross-chain state.** A user on several Layer-2 networks must deploy, fund, and maintain guardian settings on each network.

| Item | Legacy Social Recovery | Voxy Protocol |
| :--- | :--- | :--- |
| **Guardian Addressing** | Static hexadecimal addresses (`0x...`) | ENSv2 namespace subnames (`alice.eth`) |
| **Account Continuity** | Deploy a new wallet and move the balance | Keep the existing EOA address and balance with EIP-7702 |
| **Execution Permission** | Often replaces ownership or moves assets | Add-only co-signer authorization |
| **Cross-Chain Policy** | Separate configuration on each network | One identity anchor on Sepolia, synced by attestation |
| **Mempool Execution** | Canonical mempool (storage isolation applies) | EIP-8141 frame transactions on an alternative mempool |
| **Approval Coordination** | Central relayer or off-chain database | Temporary entities on Arkiv that expire automatically |

## 03. The Protocol Model

Voxy divides identity truth, cross-chain attestation, approval coordination, and on-chain enforcement into three network layers.

```mermaid
flowchart TD
    subgraph L1["ETHEREUM SEPOLIA: Identity Anchor"]
        direction TB
        ENS["ENSv2 UserRegistry<br/>(Subnames: g1, g2, g3)"]
        PUB["contracts/sepolia/RosterPublisher.sol"]
        DEL["contracts/sepolia/VoxyDelegate.sol<br/>(EIP-7702 Implementation)"]
        EOA["Existing EOA / MetaMask<br/>(Delegated to VoxyDelegate)"]
        
        ENS -->|Reads slot state| PUB
        PUB -.->|Emits RosterChanged| ATT
        EOA -->|Delegates execution| DEL
        DEL -->|Queries live roster| PUB
    end

    subgraph OFFCHAIN["ATTESTATION & COORDINATION"]
        direction TB
        ATT["Off-Chain Attester Quorum<br/>(2-of-3 Independent Signers)"]
        ARKIV["Arkiv (Rabdi Chain 7794095)<br/>voxy_recovery_request_v1<br/>voxy_guardian_approval_v1"]
        API["apps/api (Node.js Gateway)<br/>ENS Resolution & State Aggregation"]
        ASM["packages/orchestrator<br/>(Permissionless Assembler)"]
        
        ATT -->|Signs RosterAttestation| REG
        ARKIV <-->|Reads & writes approvals| ASM
        API -->|Queries state| L1
        API -->|Queries state| L2
    end

    subgraph L2["ALT-MEMPOOL DEVNET: Execution & Enforcement"]
        direction TB
        REG["contracts/devnet/RosterRegistry.sol<br/>(Enforces Asymmetric Delays)"]
        WAL["contracts/devnet/VoxyWallet.sol<br/>(Add-Only Recovery Wallet)"]
        FRM["VoxyWalletFrame<br/>(EIP-8141 VERIFY Frame)"]
        
        REG -->|Provides roster truth| WAL
        REG -->|Foreign storage read| FRM
        ASM -->|Submits verified quorum| WAL
        ASM -->|Submits FrameTx| FRM
    end

    subgraph CLIENT["INTERFACE LAYER"]
        WEB["apps/web<br/>(Recovery Console & Management UI)"]
        WEB <--> API
    end
```

### Layer Responsibilities and Trust Boundaries

* **Sepolia identity anchor:** Holds the authoritative ENSv2 `UserRegistry`. Guardian slots (`g1`, `g2`, `g3`) and quorum thresholds are native subname records. `RosterPublisher.sol` reads this state and emits monotonic epoch updates.
* **Cross-chain attestation layer:** Sends Sepolia roster changes to the execution networks. A fixed set of three attesters observes `RosterChanged` events. The set recomputes the cryptographic hash, signs an EIP-712 `RosterAttestation`, and submits it to `RosterRegistry.sol`. Two of the three signatures are sufficient.
* **Arkiv coordination layer:** A queryable, decentralized database chain (Rabdi). It stores recovery requests and guardian approvals. Each entity has a native block-height expiry that matches the request deadline. Arkiv only distributes data. The contracts verify all signatures independently.
* **Devnet execution layer:** Enforces guardian recovery policy. `VoxyWallet.sol` executes standard recovery transactions. `VoxyWalletFrame` executes through EIP-8141 validation frames. The staked alternative mempool accepts these frames.

## 04. Four Architectural Pillars

### A. Mutable Guardian Identity (ENSv2)

Most social recovery systems bind security to temporary keypairs. Voxy binds security to identity records.

Each user has a dedicated ENSv2 `UserRegistry` that a factory deploys. Guardians occupy fixed subname slots:
* `g1.user.eth`
* `g2.user.eth`
* `g3.user.eth`

When a guardian changes the wallet behind the name, the guardian updates the ENS name resolution on Sepolia. `RosterPublisher.sol` reads the slot owners from the registry at call time (`getState`). It evaluates expiration timestamps and token status dynamically. The wallet owner does not send a transaction to update the guardian set. The identity layer applies key changes at resolution time.

### B. Add-Only Recovery

The contract design prevents account confiscation.

When a recovery request satisfies the guardian quorum, `VoxyWallet.sol` executes:
```solidity
function executeRecovery() external {
    require(!frozen, "frozen");
    require(pending.key != address(0), "no pending recovery");
    require(block.timestamp >= pending.readyAt, "delay not passed");

    address newOwner = pending.key;
    delete pending;
    _addOwner(newOwner);
    emit RecoveryExecuted(address(this), newOwner);
}
```

The contract has no internal function to delete an existing owner, move token balances, transfer native currency, or change the guardian registry pointer. Recovery only adds an authorization. The recovered key becomes an authorized co-signer together with the original owner.

### C. EOA Continuity via EIP-7702

Voxy removes the need to move assets. It uses EIP-7702 code delegation.

An existing Externally Owned Account signs an authorization that names `VoxyDelegate.sol` as its implementation. The account keeps its original address, token holdings, transaction history, and self-custody authority:
* If the original EOA key signs a call, `VoxyDelegate.sol` detects `msg.sender == address(this)` and permits execution.
* If the primary key is lost, a quorum of two guardians out of three approves the addition of a `newController` to the internal mapping of the delegate.
* The recovered key operates the existing account through `execute(Call[] calldata calls)`. Assets do not leave the original address.

### D. Asymmetric Cross-Chain Security

Cross-chain synchronization uses asymmetric time locks. This design removes the risk from colluding bridge attesters:

* **Security strengthening (instant):** Revoking a guardian or raising the quorum threshold on Sepolia takes effect immediately after the attestation reaches the execution chain.
* **Security weakening (delayed):** Adding a guardian or lowering the quorum threshold on Sepolia starts an on-chain delay (`addDelay`, for example 48 hours) in `RosterRegistry.sol`. The new guardian stays inactive:
  $$\text{activeAt}[i] = \text{block.timestamp} + \text{addDelay}$$

```mermaid
flowchart LR
    subgraph REV["Guardian Revocation (Instant Policy: t = 0)"]
        direction TB
        R1["Sepolia event emitted"] --> R2["2-of-3 attestation signed"]
        R2 --> R3["Guardian removed immediately<br/>Neutralizes compromised devices"]
    end

    subgraph ADD["Guardian Addition (Defensive Delay: t + addDelay)"]
        direction TB
        A1["Sepolia event emitted"] --> A2["2-of-3 attestation signed"]
        A2 --> A3["Observation window armed<br/>activeAt = now + addDelay"]
        A3 -->|Owner detects rogue addition| A4["freeze() permanently halts wallet"]
        A3 -->|Window elapses cleanly| A5["Guardian becomes active"]
    end

    subgraph REC["Recovery Execution (Veto Window: t + recoveryDelay)"]
        direction TB
        C1["Quorum verified on-chain"] --> C2["Recovery timelock armed<br/>readyAt = now + recoveryDelay"]
        C2 -->|Primary keyholder cancels| C3["freeze() permanently halts wallet"]
        C2 -->|Delay window elapses| C4["_addOwner(newKey) installs co-signer"]
    end
```

| Operation | Latency Policy | Effective Timestamp | Security Objective |
| :--- | :--- | :--- | :--- |
| **Guardian Revocation** | Immediate | $t = 0$ | Stop a compromised guardian device quickly |
| **Threshold Increase** | Immediate | $t = 0$ | Strengthen policy at once, without a timelock |
| **Guardian Addition** | Delayed | $t + \text{addDelay}$ | Give the owner time to find and freeze a rogue addition |
| **Threshold Decrease** | Delayed | $t + \text{addDelay}$ | Prevent attesters from lowering the quorum suddenly |
| **Recovery Execution** | Delayed | $t + \text{recoveryDelay}$ | Give the primary keyholder time to cancel an unauthorized recovery |

Suppose the attesters try to add a fraudulent guardian. The addition stays in an observation window. The watcher of the wallet owner detects the pending addition. The owner can then call `freeze()` from the cold key and permanently block the recovery pipeline.

## 05. Recovery: State Transitions

```mermaid
stateDiagram-v2
    direction TB
    [*] --> Active: EOA delegated to VoxyDelegate
    Active --> QuorumPending: Primary key lost, recovery request published to Arkiv
    QuorumPending --> TimelockArmed: Threshold met, requestRecovery verified on-chain
    TimelockArmed --> Frozen: Owner detects rogue recovery and invokes freeze
    TimelockArmed --> Finalized: Delay elapses, executeRecovery adds co-signer
    Frozen --> [*]: Wallet permanently halted
    Finalized --> Active: Recovered co-signer operates account
```

### Stage 01: Provisioning and Identity Anchoring
* The owner sets the guardian subnames (`g1`, `g2`, `g3`) in the ENSv2 `UserRegistry`.
* The owner sets the quorum threshold policy as an ENS text record (`voxy.threshold`).
* `RosterPublisher.sol` computes the canonical roster hash and emits `RosterChanged`.
* Two of the three attesters sign a `RosterAttestation`. `RosterRegistry.sol` then initializes the roster on the execution chain.
* The user delegates the EOA to `VoxyDelegate.sol` through EIP-7702.

### Stage 02: Key Loss and Intent Broadcast
* The owner loses the primary signing device and makes a new replacement address (`newKey`).
* The owner builds a `RecoveryDigest`. The digest contains the wallet address, `newKey`, the current `ownerEpoch`, the current `rosterEpoch`, and a unique 32-byte `requestId` for one use.
* The owner publishes the request to Arkiv with the schema `voxy_recovery_request_v1`.

### Stage 03: Quorum Attestation on Arkiv
* The guardians connect to the Arkiv network and get the pending requests for their account.
* The guardians check the fixed parameters (`wallet`, `newKey`, `epoch`) and sign the EIP-712 `RecoveryDigest`.
* The guardians submit the signatures as `voxy_guardian_approval_v1` entities on Arkiv. Each entity has a native block-height expiry equal to the request deadline.
* The permissionless assembler collects the approvals, checks the signatures against `RosterRegistry.isActiveGuardian()`, and removes duplicate signers.

### Stage 04: Timelocked Co-Signer Activation
* The assembler sends `VoxyWallet.requestRecovery(digest, signatures)`.
* The contract checks these conditions:
  1. `digest.deadline >= block.timestamp`
  2. `!usedRequestId[digest.requestId]`
  3. `digest.rosterHash == registry.rosterOf(wallet).hash`
  4. Distinct valid guardian approvals $\ge \text{threshold}$.
* The contract sets `pending = Pending({ key: newKey, readyAt: block.timestamp + recoveryDelay, requestId })`.
* When the delay window ends, any account can call `executeRecovery()`. The contract runs `_addOwner(newKey)` and clears the pending state.

## 06. Security Model & Trust Assumptions

### Cryptographic Quorum Integrity
The contract checks guardian authorization only against the EIP-712 structured data hash:
$$\text{DigestHash} = \text{keccak256}(\text{"\textbackslash x19\textbackslash x01"} \ || \ \text{DOMAIN}\_\text{SEPARATOR} \ || \ \text{hashStruct}(\text{RecoveryDigest}))$$

The contract verifies each signature with `ecrecover`. Each signature must come from a different address that `RosterRegistry.sol` currently marks as active. Two signatures from the same key count as one approval.

### Separation of Coordination and Enforcement
Voxy treats Arkiv as an untrusted message layer. If an Arkiv node is compromised or hostile, it cannot:
* Forge guardian signatures (ECDSA cryptography prevents this).
* Inject arbitrary keys (on-chain quorum validation prevents this).
* Execute a recovery too early (on-chain timelock checks prevent this).

If Arkiv is not available, recovery can continue off-band. Collect the signatures as portable CLI strings (`voxy1:...`) and send them directly to the contract.

### EIP-7702 Scope Limitations
EIP-7702 delegation operates in the execution context of the account. The private key behind the EOA keeps authoritative cryptographic control. Therefore, **Voxy recovers from key loss, not from active key theft**. If an attacker has the raw EOA private key, the attacker can sign transactions directly or revoke the delegation. Voxy guarantees recovery when a key is lost, forgotten, or destroyed.

### Alt-Mempool DoS & Staking Economics
`VoxyWalletFrame` reads foreign storage (`RosterRegistry.rosterOf`) in its EIP-8141 `VERIFY` frame. Under canonical mempool rules, this read violates storage isolation. The mempool then drops the transaction immediately (`canonicalRejected: true`).

To get inclusion, the wallet deposits an economic bond of 0.012 ETH in the devnet `stakingRegistry`. The alternative mempool bundler accepts the transaction because of this stake. The stake is slashable if the validation frame is misused to send state-invalidation spam.

## 07. Repository Topology

```text
voxy/
├── apps/
│   ├── api/                           # On-chain orchestration & state gateway
│   │   └── src/
│   │       ├── actions.ts             # Recovery digest building & execution dispatch
│   │       ├── coordinator.ts         # Guardian coordination hub & live status cache
│   │       ├── guardians.ts           # ENSv2 resolution & minimal-diff Sepolia writes
│   │       ├── server.ts              # Native HTTP engine & endpoint routing
│   │       └── state.ts               # Live multi-chain state & verification aggregator
│   └── web/                           # Client interface & live recovery console
│       └── src/
│           ├── api.js                 # API client wrapper
│           ├── console.css            # Scoped styles for recovery console & coordinator
│           ├── console.js             # Recovery console DOM controller & tab engine
│           ├── main.js                # Landing page & scroll orchestration
│           └── style.css              # Typography & layout stylesheets
├── assets/                            # Brand assets & documentation media
│   └── logo.jpg                       # Official Voxy brand mark
├── contracts/
│   ├── devnet/                        # Execution layer smart contracts
│   │   └── src/
│   │       ├── RosterRegistry.sol     # Cross-chain roster storage & asymmetric delay
│   │       └── VoxyWallet.sol         # Add-only guardian recovery wallet
│   └── sepolia/                       # Identity anchor smart contracts
│       └── src/
│           ├── RosterPublisher.sol    # ENSv2 live roster observer & epoch publisher
│           └── VoxyDelegate.sol       # EIP-7702 EOA delegation implementation
├── packages/
│   ├── arkiv/                         # Arkiv decentralized database integration
│   │   └── src/
│   │       ├── coordination.ts        # Ephemeral request/approval state machine
│   │       └── schema.ts              # Rabdi entity schemas & validation bounds
│   ├── attester/                      # Cross-chain roster attestation engine
│   │   └── src/
│   │       ├── attest.ts              # EIP-712 RosterAttestation builder & signer
│   │       └── verify-sync.ts         # Cross-chain cryptographic hash auditor
│   ├── chain/                         # Shared chain configuration, ABIs & RPC clients
│   ├── frame-tx/                      # EIP-8141 Frame Transaction serialization
│   └── orchestrator/                  # Permissionless assembly & signature verification
├── deployments.json                   # Verified on-chain contract addresses & tx hashes
├── package.json                       # Root workspace manifest (pnpm 10.30.2)
└── pnpm-workspace.yaml                # Monorepo package declarations
```

## 08. Local Development

### Prerequisites
* **Node.js:** `>= 24.0.0`
* **Package Manager:** `pnpm@10.30.2`
* **Compiler:** `foundry` (for contract compilation)

### Clone & Installation
```bash
git clone https://github.com/kartikeywastaken/voxy.git
cd voxy
pnpm install --frozen-lockfile
```

### Environment Configuration
Copy the root `.env.example` file. Set the RPC and signer credentials:
```bash
cp .env.example .env
```

Important environment variables:
```bash
# Sepolia (ENSv2 Identity Anchor)
SEPOLIA_RPC_URL="https://ethereum-sepolia.publicnode.com"
SEPOLIA_DEPLOYER_PK="0x..."

# Devnet (EIP-8141 Alt-Mempool Execution)
DEVNET_RPC_URL="https://altmempoolgateway.forshtat.com/rpc"
DEVNET_CHAIN_ID=1337
DEVNET_DEPLOYER_PK="0x..."

# Attestation Quorum (2-of-3 Cross-Chain Sync)
ATTESTER_1_PK="0x..."
ATTESTER_2_PK="0x..."
ATTESTER_3_PK="0x..."

# Arkiv (Rabdi Testnet)
ARKIV_RPC_URL="https://rpc.rabdi.db-chain.testnet.arkiv.network"
ARKIV_CHAIN_ID=7794095
ARKIV_WRITER_PK="0x..."

# Protocol Timing Parameters
RECOVERY_DELAY_SECONDS=180
ADD_DELAY_SECONDS=120
ROSTER_THRESHOLD=2
```

### Testnet Faucets
* **Rabdi tGLM:** [Arkiv Hub Faucet](https://hub.arkiv.network/faucet)
* **Sepolia ETH:** [Google Cloud Faucet](https://cloud.google.com/application/web3/faucet/ethereum/sepolia) or [Chainlink Faucet](https://faucets.chain.link/sepolia)
* **Alt-Mempool Devnet ETH (1337):** Faucet available directly on the [Alt-Mempool Explorer](https://explorer.altmempool.wtf/)

### Running the Local Stack
Start the API gateway and the frontend recovery console in two terminals:

```bash
# Terminal 1: Run the Backend API Gateway (Port 8787)
pnpm --filter @voxy/api start

# Terminal 2: Run the Web Interface (Port 5173)
pnpm --filter @voxy/web dev
```

Open `http://localhost:5173` to use the local recovery console.

## 09. Verified Deployments & On-Chain Artifacts

All contracts below are deployed and verified on public testnets. They are in operation.

### Ethereum Sepolia (Chain ID: `11155111`)
* **RosterPublisher:** [`0xc133Bd3db6EfafDbbc3c5bdd87c30FF1E6E817cA`](https://sepolia.etherscan.io/address/0xc133Bd3db6EfafDbbc3c5bdd87c30FF1E6E817cA)
  * *Deployment Tx:* `0xb4ca2e4e575f1476e0fb0d57f923f3c2d2dc27fa466967323da4ea25d17e2be7`
* **VoxyDelegate (EIP-7702 Implementation):** [`0x7E4C98C97FEb486A94686775961124A580606feB`](https://sepolia.etherscan.io/address/0x7E4C98C97FEb486A94686775961124A580606feB)
  * *Deployment Tx:* `0x1dade38df1989c8aff358b9f4654ceb7b8f18eae27ebe27f7f26d2aa8cc4452c`
* **Verified EIP-7702 EOA Recovery Run:**
  * *Delegated EOA Account:* `0xBFb354B706Cc37D9F5ee0C631f4496A3BA54d60c`
  * *Delegation Tx:* `0x6b82d63ab2d7ddcdc1ba95a78f6c7b608fb649c93b23b0d428c9f2228e8f11f9`
  * *Executed Recovery Tx:* `0x379fe14ebb23cdf68aa3112795584e9b13a95c6186d274aecdf00f374535e76a`
  * *Recovered Key Spend Tx:* `0x843d29a04f816ca91393d7ee9d8b175e65a5bf090c2a45fd1cf0c80d5f793ab0`

### Alt-Mempool Devnet (Chain ID: `1337`)
* **Explorer:** [explorer.altmempool.wtf](https://explorer.altmempool.wtf)
* **RosterRegistry:** `0xEa974EfA1aE7D89f7624E144dA1a444C8250f31C`
* **VoxyWallet (Standard Execution):** `0xb7d81A26FC1293f638B3CDEF650cb84f80e9807E`
* **VoxyWalletFrame (EIP-8141 Staked Frame Account):** `0x537a4409cC943DE3FEc5605D1923eEDf938A9fD4`
  * *Admitted Staked Recovery Frame Tx:* `0x70cdf88e0b96fdab5b5c8700b73148762cbdbd9a24a40261c40a0bf24fa2fe21`
  * *Finalize Recovery Tx:* `0x9cd19bc3c9929977b16e37442e78feaaeb10dc3ce8461c2f803fecb6b183fb71`

### Arkiv Database (Rabdi Testnet, Chain ID: `7794095`)
* **Explorer:** [rabdi.explorer.arkiv.network](https://rabdi.explorer.arkiv.network)
* **Configured Writer Account:** `0x3915753836031a63B6462310f511B4F0E660Ff47`
* **Verified Coordination Lifecycle Tx:** `0x4c13b921b71295c58f2eb9c0cc536c98a414f9f4f57a2c4eef5d8d5de4bfe653`

## 10. Limitations & Technical Roadmap

This section lists the current limits of the implementation.

### Production-Ready Components
* **Add-only contract invariants:** Solidity assertions in `VoxyWallet.sol` that prove there is no path to drain the balance or delete an owner.
* **ENSv2 resolution pipeline:** On-chain resolution of identity subnames and dynamic text record threshold policy.
* **EIP-712 signature verification:** Strict mathematical parameter binding across chains, wallets, nonces, and epochs.

### Infrastructure Dependencies
* **Alt-mempool availability:** The EIP-8141 frame transaction flow needs nodes that parse type `0x06` frames. On chains without alt-mempool infrastructure, Voxy uses standard on-chain transactions (`VoxyWallet.sol`).
* **2-of-3 attestation bridge:** Cross-chain roster synchronization uses a designated attester set. Asymmetric time locks prevent malicious guardian additions. But true trust minimization needs zero-knowledge state-root proofs. This change can come when L2 rollup bridge standards mature.

### Experimental Scope & Honest Boundaries
* **EIP-7702 tooling maturity:** The EIP-7702 delegation flows run live on Sepolia with Foundry test harnesses and pre-signed delegation tuples. Mainstream wallet UI support (for example, standard MetaMask delegation prompts) depends on wider adoption of the specification by wallets and client libraries.
* **Singleton testnet contention:** The public devnet demo uses a shared singleton contract (`0xb7d8...807E`). An active recovery locks the initiation interface until the time-lock window ends. The production deployment uses deterministic factory deployments (`CREATE2`) to make an isolated smart account for each user.
* **Protocol disclaimers:** Voxy is an experimental hackathon implementation. Guardian data on Arkiv is public on-chain. Expiration does not remove off-chain copies. Testnet states can reset at intervals. ENSv2 is a design benchmark only. All contracts and packages in this repository are original work.
