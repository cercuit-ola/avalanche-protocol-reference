# Avalanche Protocol Glossary

> A reference guide for engineers deploying on Avalanche — covering consensus internals, node architecture, cross-chain messaging, validator operations, and institutional infrastructure patterns.

**Author:** Samuel Olaide Okédiji  
**GitHub:** [github.com/cercuit-ola](https://github.com/cercuit-ola)  
**Medium:** [samuelokediji.medium.com](https://samuelokediji.medium.com)  
**Last updated:** June 2026

---

## Table of Contents

1. [What Is This Document](#1-what-is-this-document)
2. [How Engineers Can Use It](#2-how-engineers-can-use-it)
3. [Core Architecture](#3-core-architecture)
4. [Consensus Layer](#4-consensus-layer)
5. [The Three Chains](#5-the-three-chains)
6. [Validator Infrastructure](#6-validator-infrastructure)
7. [L1s and Subnets](#7-l1s-and-subnets)
8. [Interchain Messaging (ICM)](#8-interchain-messaging-icm)
9. [Key Management and Security](#9-key-management-and-security)
10. [Node Operations and Maintenance](#10-node-operations-and-maintenance)
11. [Developer Tooling and APIs](#11-developer-tooling-and-apis)
12. [Network Upgrades and ACPs](#12-network-upgrades-and-acps)
13. [AVAX Token Mechanics](#13-avax-token-mechanics)
14. [Quick Deployment Reference](#14-quick-deployment-reference)

---

## 1. What Is This Document

This glossary is a structured technical reference for engineers working with the Avalanche protocol stack. It is written for:

- **Protocol engineers** onboarding to Avalanche L1 or Primary Network deployments
- **DevOps and SRE engineers** operating validator nodes and infrastructure
- **Enterprise integrators** deploying regulated or permissioned blockchain environments on Avalanche
- **Developer relations and technical writers** producing documentation for the ecosystem

It covers terminology from the official Avalanche documentation, community proposals (ACPs), and practical deployment patterns observed in production environments.

---

## 2. How Engineers Can Deploy It

This document is intended to live in a GitHub repository as a `README.md` or `GLOSSARY.md` at the root or inside a `/docs` folder. Suggested repo structures:

```
avalanche-protocol-reference/
├── README.md                  ← this file
├── docs/
│   ├── node-setup.md
│   ├── validator-runbook.md
│   └── icm-integration.md
└── scripts/
    ├── bootstrap-node.sh
    └── health-check.sh
```

To render locally with full Markdown support:

```bash
# Preview with a Markdown viewer
npx serve .

# Or use the GitHub web UI — all sections link via anchor navigation
```

Engineers can fork this repository, extend any section, and submit pull requests. Definitions are intentionally kept implementation-agnostic enough to remain stable across minor AvalancheGo version bumps.

---

## 3. Core Architecture

### AvalancheGo

The official Go implementation of an Avalanche node. AvalancheGo is the client software that powers both the Primary Network (P-Chain, C-Chain, X-Chain) and any custom Avalanche L1s you deploy. It is modular by design — consensus is decoupled from VM logic, and custom virtual machines can be loaded as plugins.

Key responsibilities of an AvalancheGo node:
- Validates transactions across all chains it tracks
- Participates in Snowman consensus
- Serves JSON-RPC API requests from wallets, dApps, and monitoring tools
- Maintains peer connections via a custom P2P stack with mutual TLS

**Source:** [github.com/ava-labs/avalanchego](https://github.com/ava-labs/avalanchego)

---

### Primary Network

The set of three built-in chains that every Avalanche validator must validate: the P-Chain, C-Chain, and X-Chain. Every validator on any Avalanche L1 is also a validator of the Primary Network — this shared security model is what binds the ecosystem together.

---

### Chain Manager

The internal AvalancheGo component that orchestrates the lifecycle of all chains: bootstrapping, state synchronization, consensus routing, and chain creation. When a new L1 is launched via the P-Chain, the Chain Manager is what initialises its consensus engine and VM.

---

### Virtual Machine (VM)

A VM defines the logic of a blockchain — how blocks are built, what transactions are valid, and how state transitions. AvalancheGo ships with three built-in VMs:

| VM | Chain | Description |
|----|-------|-------------|
| `PlatformVM` | P-Chain | Manages validators, staking, and L1 creation |
| `Coreth` | C-Chain | A fork of go-ethereum (Geth); EVM-compatible |
| `AVM` | X-Chain | UTXO-based asset transfer VM |

Custom VMs can be built in Go (native plugin) or any language via `rpcchainvm`, which exposes the VM interface over gRPC.

---

### rpcchainvm

A plugin protocol that lets developers implement a custom VM in any language and connect it to AvalancheGo via gRPC. This is the extension point for custom L1 logic. The VM binary runs as a separate process; AvalancheGo spawns it on startup and communicates over a local socket.

---

### Coreth

The C-Chain's VM. Coreth is a fork of go-ethereum grafted onto Snowman++ consensus instead of Ethereum's original proof-of-work engine. It is EVM-compatible, meaning any Solidity contract, Hardhat workflow, or Ethers.js integration works on C-Chain without modification.

---

### Firewood

An experimental next-generation database backend for AvalancheGo, designed to replace LevelDB/PebbleDB for state storage. Firewood is optimised for Avalanche's access patterns — particularly the random writes and merkle-proof queries that chain state requires. As of 2026 it is in testing on Fuji Testnet.

---

### Streaming Asynchronous Execution

An experimental execution model that decouples consensus from state execution. In the standard model, a block cannot be accepted by consensus until execution completes. Streaming async execution allows consensus to proceed ahead of execution, increasing throughput under high load. Activating this requires explicit configuration in AvalancheGo.

---

## 4. Consensus Layer

### Snowman Consensus

The consensus protocol used by all three Primary Network chains and most Avalanche L1s. Snowman is a linearised (chain-based) variant of the Snow family of protocols, meaning it reaches agreement on a sequence of blocks rather than a DAG. It achieves sub-second probabilistic finality.

Key properties:
- **Speed:** Transactions confirm in under one second under normal conditions
- **Scalability:** Consensus message volume is constant regardless of network size
- **Energy efficiency:** No mining; validators query each other, not a puzzle
- **Adaptive security:** Resistant to Sybil attacks, DDoS, and collusion

---

### Snow Family Protocols

The lineage of consensus algorithms underlying Avalanche. Each builds on the last:

| Protocol | Description |
|----------|-------------|
| **Slush** | The simplest version: each node polls a sample and adopts the majority preference |
| **Snowflake** | Adds a counter: a node switches only after enough consecutive rounds of the same majority |
| **Snowball** | Adds confidence tracking: preference is stored separately from the counter, making the protocol more robust |
| **Avalanche / Snowman** | Full production protocol with conflict resolution, block structure, and the optimisations in AvalancheGo |

---

### Snowman++

The production variant of Snowman with two key optimisations: **proposer windows** and **block pipelining**. Proposer windows assign a specific validator as the preferred block proposer for a time slot, reducing contention. Block pipelining allows multiple blocks to be in flight through consensus simultaneously, improving throughput. All Primary Network chains run Snowman++.

---

### Sub-sampled Voting

The mechanism at the heart of Snow consensus. Rather than asking every validator in the network for their opinion, each node queries a small random sample (k = 20 by default). If a sufficient majority of that sample (alpha, α = 14 by default) agree on the same preference, the querying node adopts that preference. This makes consensus message complexity O(k) rather than O(n).

---

### Alpha (α)

The quorum size in Snow consensus. The minimum number of sampled validators that must agree on a preference for it to be adopted. Default on mainnet: 14 out of 20 sampled.

---

### Beta (β)

The decision threshold in Snow consensus. The number of consecutive rounds a node must observe quorum agreement before it considers a decision final. Default on mainnet: 20 consecutive rounds.

---

### Confidence Threshold

Synonym for Beta (β). Once a node accumulates β consecutive successful quorum rounds for the same preference, it finalises (accepts or rejects) the transaction or block.

---

### Finality

In Avalanche, finality is **probabilistic but practically immediate**. Once a transaction has passed the confidence threshold, the probability of it being reversed is cryptographically negligible. There is no concept of "waiting for confirmations" as there is on Bitcoin or pre-Merge Ethereum. Engineers building on Avalanche can treat acceptance as final for application logic.

---

### DAG vs. Chain

The original Avalanche whitepaper describes a DAG (directed acyclic graph) structure for consensus. In practice, the P-Chain, C-Chain, and X-Chain all use the linearised **Snowman** variant which imposes a single chain. The legacy Avalanche DAG engine exists in AvalancheGo code but is unused in production.

---

## 5. The Three Chains

### P-Chain (Platform Chain)

The coordination layer of the Avalanche network. The P-Chain manages:
- Validator registration and staking
- L1 (Subnet) creation and tracking
- Cross-chain atomic operations
- Dynamic fee calculation (post-ACP-103)

The P-Chain uses PlatformVM and runs Snowman++. It is the only chain that can add or remove validators. When deploying a new L1, the P-Chain issues the genesis transaction and records the L1's validator set.

**API base path:** `/ext/P`

---

### C-Chain (Contract Chain)

The EVM-compatible smart contract chain. The C-Chain is where Solidity contracts, DeFi protocols, NFT platforms, and most dApps live. It uses Coreth (go-ethereum fork) and runs Snowman++.

Key facts for engineers:
- Supports all Ethereum tooling: Hardhat, Foundry, Ethers.js, Wagmi, MetaMask
- Chain ID: 43114 (mainnet), 43113 (Fuji Testnet)
- Base fee reduced to 1 nAVAX minimum after ACP-125 (Etna upgrade)
- Supports Cancun EIPs (blobs, transient storage) after ACP-131

**API base path:** `/ext/bc/C/rpc`

---

### X-Chain (Exchange Chain)

A UTXO-based chain optimised for high-throughput asset transfers. The X-Chain uses AVM (Asset Virtual Machine) and was linearised from a DAG to a chain in the Cortina upgrade. The X-Chain is primarily used for AVAX transfers and atomic swaps between chains.

**API base path:** `/ext/bc/X`

---

### Atomic Transactions

Operations that move assets between the X-Chain, C-Chain, and P-Chain atomically (all-or-nothing). The shared atomic UTXO memory in AvalancheGo coordinates these cross-chain transfers without a bridging protocol. Most engineers only interact with atomic transactions when moving AVAX between chains for staking or gas.

---

## 6. Validator Infrastructure

### Validator Node

A node that participates in Avalanche consensus. Validators are responsible for proposing and voting on blocks. To become a validator on the Primary Network, a node must stake a minimum of 2,000 AVAX (for validators added before the Etna upgrade). Post-Etna (ACP-77), new L1 validators no longer need to validate the Primary Network and use a continuous fee model instead of upfront stake.

---

### Staking

The process by which a validator commits AVAX as collateral to participate in consensus. Staking parameters on the Primary Network:
- Minimum stake: 2,000 AVAX (Primary Network validators)
- Minimum staking period: 2 weeks
- Maximum staking period: 1 year
- Uptime requirement: 90% (raised from 80% by ACP-267)
- Rewards are distributed proportionally to stake weight and uptime

---

### Delegator

A participant who adds stake to an existing validator rather than running their own node. Delegators earn a share of the validator's staking rewards, minus the validator's fee. Minimum delegation: 25 AVAX.

---

### Validator Manager Contract (VMC)

A smart contract that controls the validator set of a custom Avalanche L1. Introduced by ACP-77 (Etna upgrade). A VMC can implement either Proof-of-Authority (PoA) or Proof-of-Stake (PoS) logic. When a validator is added or removed from an L1, the VMC communicates with the P-Chain via Interchain Messaging (ICM) to register the change.

The Ava Labs ICM-Contracts repository provides reference implementations:
- `PoAValidatorManager` — a simple allowlist-based validator controller
- `PoSValidatorManager` — stake-weighted validator management with reward distribution

**Source:** [github.com/ava-labs/icm-contracts](https://github.com/ava-labs/icm-contracts)

---

### BLS Key

A BLS12-381 cryptographic key pair held by each validator. BLS keys are used by ICM to produce aggregated multi-signatures over cross-chain messages. Every validator on the network registers its BLS public key on the P-Chain. The P-Chain serves as the authoritative index of all validators' BLS public keys and stake weights, which is what makes ICM trustless.

---

### CubeSigner (Remote BLS Signing)

A remote signing service integration for AvalancheGo that lets validators store their BLS signing keys in a hardware security module (HSM) or cloud KMS rather than on the node itself. This is the production pattern for institutional validators — it means a compromised node cannot exfiltrate the signing key. AvalancheGo supports CubeSigner via a sidecar process.

---

### Node ID

A unique identifier for an AvalancheGo node, derived from its TLS staking certificate. The Node ID is used in P-Chain transactions to register as a validator. It takes the form `NodeID-` followed by a base58-encoded hash (e.g., `NodeID-7Xhw2mDxuDS44j42TCB6U5579esbSt3Lg`).

---

### Staking Certificate

A TLS certificate generated when a node is first started. AvalancheGo uses mutual TLS for all peer-to-peer connections, using the staking certificate as the node's identity. The certificate must be backed up — losing it means losing the Node ID and requires re-registration as a validator.

---

### Bootstrap

The process by which a new or restarted node replays blockchain history from peers to reach the current chain tip. Bootstrapping can take hours to days depending on chain length and network conditions. AvalancheGo supports state sync to dramatically shorten bootstrap time by downloading a recent state snapshot instead of replaying all history.

---

### State Sync

A bootstrapping optimisation that lets a node download a recent snapshot of chain state instead of replaying every block from genesis. Significantly reduces the time to get a new validator online. Supported on C-Chain and Subnet-EVM chains. After state sync, the node still replays recent blocks from the sync point to the current tip.

---

### Uptime Tracking

AvalancheGo validators track the uptime of their peers by recording whether a peer was online (responding to queries) during each consensus round. Uptime data is used by the P-Chain to determine validator reward eligibility. As of ACP-267, validators must maintain 90% uptime to receive staking rewards.

---

### Failover Procedure

The operational process for handling a validator node failure without missing sufficient uptime to lose rewards. A recommended pattern:

1. Run a secondary (standby) node synced to the same chains but not registered as a validator
2. Monitor primary node uptime via Prometheus/Grafana
3. On failure, promote the secondary by updating DNS or load balancer routing
4. Transfer staking cert and Node ID credentials to the secondary (or use remote signing so credentials never leave the HSM)

---

## 7. L1s and Subnets

### Subnet

The pre-Etna term for a group of validators that validate a subset of Avalanche chains. After the Etna upgrade (December 2024), Subnets were formally renamed to **L1s** (Layer 1 blockchains). The terminology shift reflects that each is now a fully sovereign chain rather than a sub-unit of the Primary Network.

---

### Avalanche L1

A sovereign blockchain deployed on the Avalanche network. An L1 has its own:
- Validator set (managed independently via a VMC)
- Consensus rules (via a custom VM)
- Gas token and fee structure
- Permissioning rules (public or permissioned access)

L1s communicate with each other and with the Primary Network via ICM. Post-Etna (ACP-77), launching an L1 no longer requires validators to also validate the Primary Network, and uses a continuous payment model rather than upfront staking.

---

### Sovereign L1

An L1 that manages its own validator set independently of the Primary Network validators. Enabled by ACP-77. A sovereign L1 specifies an address (the VMC address) that controls validator membership via ICM messages to the P-Chain. This allows L1s to implement jurisdiction-specific validator requirements, KYC gating, or custom staking logic.

---

### Subnet-EVM

The standard VM for deploying an EVM-compatible Avalanche L1. Subnet-EVM is a fork of Coreth with additional configurability: custom chain ID, custom gas token, precompile contracts (for native minting, fee managers, allow lists, etc.), and independent genesis. Most enterprise and regulated Avalanche L1s use Subnet-EVM.

---

### AvalancheGo Plugin

A compiled binary implementing the `rpcchainvm` interface that AvalancheGo loads to run a custom VM. To deploy an L1 with a non-EVM VM, you compile the VM as a plugin binary, place it in AvalancheGo's `plugins/` directory, and register its VM ID on the P-Chain.

---

### Genesis Block

The first block of a chain, containing the initial state. For a custom L1, the genesis configuration defines: initial token allocations, gas parameters, enabled precompiles, chain ID, and any custom state. The genesis JSON is hashed and stored on the P-Chain when the chain is created.

---

### Precompile

A smart contract with a fixed address that is implemented in Go (inside the VM) rather than in Solidity. Precompiles are used to expose chain-level functionality to EVM transactions. Subnet-EVM ships with precompiles for:

| Precompile | Address | Purpose |
|------------|---------|---------|
| `ContractNativeMinter` | `0x0200...0001` | Mint native gas tokens from Solidity |
| `FeeConfigManager` | `0x0200...0003` | Change gas parameters from Solidity |
| `AllowList` | various | Whitelist addresses for contract deployment or TX submission |
| `RewardManager` | `0x0200...0004` | Configure fee reward distribution |
| `WarpMessenger` | `0x0200...0005` | Send and receive ICM (Warp) messages |

---

### Restricted-Peer Networking

A network configuration for permissioned Avalanche L1s where validator nodes only connect to approved peers. Implemented via AvalancheGo config flags (`--network-peer-list-validator-gossip-size`, IP allowlists, and firewall rules). Required for regulated deployments where validators must be known, permissioned entities.

---

## 8. Interchain Messaging (ICM)

### ICM (Interchain Messaging)

The native cross-chain communication protocol of the Avalanche network, formerly called Avalanche Warp Messaging (AWM). ICM enables any two Avalanche L1s to send and receive arbitrary messages without a trusted third-party bridge. The protocol uses BLS multi-signature aggregation for trustless message verification.

**How it works:**
1. A message is defined on the source L1 (e.g., "burn 100 USDC on Chain A")
2. The source chain's validators produce BLS signatures over the message hash
3. An off-chain relayer aggregates the signatures into a compact BLS multi-signature
4. The destination chain verifies the aggregated signature against the source chain's validator set (fetched from P-Chain)
5. If the signature represents a sufficient stake-weighted threshold, the message is executed

---

### Teleporter

A higher-level smart contract framework built on top of ICM. Teleporter wraps the low-level ICM primitives with developer-friendly Solidity APIs: send a message with `sendCrossChainMessage()`, receive it with a registered handler. Teleporter also handles message retries, receipt tracking, and fee payment to relayers.

**Source:** [github.com/ava-labs/icm-contracts](https://github.com/ava-labs/icm-contracts)

---

### BLS Multi-Signature

A cryptographic signature scheme where multiple validators' signatures over the same message can be aggregated into a single compact signature. The aggregated signature is the same size regardless of how many validators signed. The destination chain verifies the aggregated signature in a single operation, making cross-chain message verification efficient even with large validator sets.

---

### Relayer

An off-chain process that monitors one chain for ICM messages, aggregates BLS signatures from the source chain's validators, and submits the aggregated signature to the destination chain. Relayers are economically incentivised via fees paid by message senders. The ICM Relayer is an open-source Go binary maintained by Ava Labs.

**Source:** [github.com/ava-labs/icm-services](https://github.com/ava-labs/icm-services)

---

### Stake-Weighted Threshold

The minimum proportion of the source chain's total staked AVAX that must have signed an ICM message for it to be accepted by the destination chain. Each L1 can configure its own threshold per source chain — for example, accept messages from Chain B only if validators representing 70% of Chain B's stake have signed.

---

### ICTT (Interchain Token Transfer)

A set of smart contracts built on Teleporter that enables ERC-20 and native tokens to be transferred between Avalanche L1s. ICTT uses a lock-and-mint model: tokens are locked in a `TokenHome` contract on the source chain and minted by a `TokenRemote` contract on the destination chain.

---

### ACP-118 (Warp Signature Interface Standard)

An Avalanche Community Proposal (activated in the Etna upgrade) that standardises the payload format for requesting BLS signatures from validators for ICM messages. Before ACP-118, different VMs used different signature request formats, making it difficult to build generic relayers.

---

## 9. Key Management and Security

### KMS (Key Management Service)

A cloud or hardware service for storing and using cryptographic keys without exposing the raw key material. For Avalanche validators, KMS is used to protect:
- The BLS signing key (used to sign ICM messages)
- The staking TLS certificate private key
- Smart contract deployer keys

AWS KMS, GCP Cloud KMS, and Azure Key Vault are all supported via integration patterns. CubeSigner is the Ava Labs-recommended solution for HSM-backed BLS signing.

---

### HSM (Hardware Security Module)

A physical device that generates and stores cryptographic keys and performs signing operations inside tamper-evident hardware. The key material never leaves the HSM. For institutional Avalanche deployments, using an HSM for the BLS validator key and transaction signing keys is a regulatory requirement in most jurisdictions.

---

### OIDC (OpenID Connect) for Infrastructure

A token-based authentication standard used to allow CI/CD systems and infrastructure tools to authenticate to cloud providers without storing long-lived credentials. In an Avalanche DevSecOps pipeline, OIDC is used to authenticate GitHub Actions to AWS (for ECS deployments, Secrets Manager access, ECR pushes) using short-lived JWT tokens rather than hardcoded access keys.

---

### Staking Key

The private key corresponding to the BLS public key registered on the P-Chain. This key is used to produce BLS signatures for ICM messages. It is distinct from the node's TLS staking certificate. For institutional validators, the staking key should be stored in an HSM and accessed only via a remote signing sidecar.

---

### Audit Trail

A tamper-evident log of all validator actions, key usage events, and node state changes. Required by regulated financial institutions deploying on Avalanche. An audit trail implementation typically captures:
- All P-Chain transactions (validator additions/removals, L1 creation)
- All ICM messages sent and received
- All signing operations on the staking key
- Node uptime and version history

CloudWatch Logs (with log integrity enabled), or a dedicated SIEM, is the standard approach.

---

### Firewall Topology

The network access control configuration for an Avalanche validator deployment. A recommended production topology:

```
Internet
    |
   ALB (port 443 only, TLS termination)
    |
Private Subnet
    |
Validator Node (port 9651 for P2P, port 9650 for API — internal only)
    |
HSM / Secrets Manager (VPC endpoint, no internet access)
```

P2P port 9651 should only accept connections from known validator peers when operating a permissioned L1. The API port 9650 should never be exposed to the public internet in a production deployment.

---

## 10. Node Operations and Maintenance

### JSON-RPC

The primary API interface for AvalancheGo. Each chain exposes its API over HTTP at a specific path. All requests use JSON-RPC 2.0 format. Example:

```bash
# Check C-Chain block number
curl -X POST \
  -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  http://localhost:9650/ext/bc/C/rpc
```

Key API endpoints:

| Endpoint | Description |
|----------|-------------|
| `/ext/P` | P-Chain API (validators, staking, L1s) |
| `/ext/bc/C/rpc` | C-Chain EVM RPC |
| `/ext/bc/X` | X-Chain API |
| `/ext/health` | Node health check |
| `/ext/metrics` | Prometheus metrics |
| `/ext/info` | Node info (Node ID, version, network) |
| `/ext/admin` | Admin operations (requires auth) |

---

### Health Check

A built-in AvalancheGo endpoint that returns the health status of the node and all its chains. Returns HTTP 200 if healthy, 503 if not. Essential for load balancer integration and automated monitoring.

```bash
curl http://localhost:9650/ext/health
```

A healthy response includes `"healthy": true` for each tracked chain.

---

### Prometheus Metrics

AvalancheGo exposes Prometheus-format metrics at `/ext/metrics`. Key metrics for production monitoring:

| Metric | Description |
|--------|-------------|
| `avalanche_network_peers` | Current peer count |
| `avalanche_C_blks_accepted_count` | C-Chain blocks accepted |
| `avalanche_P_vm_validators_count` | Registered validators |
| `avalanche_network_send_queue_failed_to_push_msgs_sum` | Send queue failures |
| `avalanche_C_handler_chits_sum` | Consensus chit messages (activity indicator) |

---

### SLO (Service Level Objective)

A target for validator availability or API response time, expressed as a percentage over a time window. Example: "The validator node will be reachable and participating in consensus 99.5% of the time over any 30-day window." SLOs are the basis for reward eligibility tracking and institutional SLA commitments.

---

### SLI (Service Level Indicator)

The actual measured metric used to evaluate an SLO. For an Avalanche validator, the primary SLI is uptime as measured by peer polling. Secondary SLIs include API response time, block acceptance rate, and consensus participation rate.

---

### Backup and Restore

The set of files that must be backed up to recover a validator node:

| File | Location | Description |
|------|----------|-------------|
| `staker.crt` | `~/.avalanchego/staking/` | TLS staking certificate (Node ID) |
| `staker.key` | `~/.avalanchego/staking/` | TLS staking private key |
| `signer.key` | `~/.avalanchego/staking/` | BLS signing key (if not using HSM) |

The chain databases do not need to be backed up — they can be rebuilt via bootstrapping or state sync. The staking keys are the only irreplaceable files.

---

### Upgrade Procedure

To upgrade an AvalancheGo node:

```bash
# 1. Download the new version
wget https://github.com/ava-labs/avalanchego/releases/download/v1.14.0/avalanchego-linux-amd64-v1.14.0.tar.gz

# 2. Stop the node gracefully
sudo systemctl stop avalanchego

# 3. Replace the binary
tar xzf avalanchego-linux-amd64-v1.14.0.tar.gz
sudo cp avalanchego /usr/local/bin/avalanchego

# 4. Restart
sudo systemctl start avalanchego

# 5. Verify version
curl -X POST http://localhost:9650/ext/info \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"info.getNodeVersion"}'
```

Network upgrades (like Etna or Granite) require all validators to upgrade before the activation timestamp or risk being disconnected from the network.

---

## 11. Developer Tooling and APIs

### Avalanche CLI

The primary developer tool for launching local Avalanche networks, creating L1s, and managing deployments. Wraps AvalancheGo setup into a simpler interface.

```bash
# Install
curl -sSfL https://raw.githubusercontent.com/ava-labs/avalanche-cli/main/scripts/install.sh | sh

# Start a local network
avalanche network start

# Create a new L1
avalanche blockchain create myL1

# Deploy the L1 locally
avalanche blockchain deploy myL1 --local
```

---

### Avalanche SDK (TypeScript)

The official TypeScript SDK for interacting with Avalanche chains. Wraps JSON-RPC calls for P-Chain, C-Chain, and X-Chain operations.

```bash
npm install @avalabs/avalanche-sdk
```

---

### Teleporter CLI

A command-line tool for deploying and managing Teleporter contracts across Avalanche L1s.

```bash
# Deploy Teleporter to a local network
teleporter deploy --network local
```

---

### Snowtrace

The block explorer for Avalanche C-Chain. Analogous to Etherscan. Supports contract verification, transaction inspection, and token tracking.

**Mainnet:** [snowtrace.io](https://snowtrace.io)  
**Testnet:** [testnet.snowtrace.io](https://testnet.snowtrace.io)

---

### Fuji Testnet

The public Avalanche test network. Mirrors mainnet's architecture (P/C/X-Chain + L1 support) but uses test AVAX with no real value. The recommended environment for L1 deployment testing before mainnet.

**Chain IDs:**
- C-Chain: 43113
- P-Chain: fuji

**Faucet:** [core.app/tools/testnet-faucet](https://core.app/tools/testnet-faucet)

---

## 12. Network Upgrades and ACPs

### ACP (Avalanche Community Proposal)

The governance mechanism for proposing and ratifying changes to the Avalanche protocol. ACPs are numbered sequentially and go through a community review process before being bundled into network upgrades. Key ACPs for engineers:

| ACP | Name | What It Does |
|-----|------|-------------|
| ACP-77 | Reinventing Subnets | Enables sovereign L1s; separates L1 validators from Primary Network validators; introduces continuous fee model |
| ACP-103 | Dynamic P-Chain Fees | Adds dynamic fee calculation to P-Chain transactions (previously static) |
| ACP-118 | Warp Signature Interface | Standardises ICM signature request format across all VMs |
| ACP-125 | Reduce C-Chain Base Fee | Lowers minimum base fee from 25 nAVAX to 1 nAVAX |
| ACP-131 | Cancun EIPs on C-Chain | Activates Ethereum Cancun EIPs (blobs, transient storage) on C-Chain and Subnet-EVM |
| ACP-181 | ICM P-Chain Epoch Views | Fixes ICM verification cost and robustness by using epoched P-Chain state (Granite upgrade) |
| ACP-267 | Increase Validator Uptime | Raises required uptime from 80% to 90% for reward eligibility |

---

### Etna Upgrade

Activated on Avalanche Mainnet on December 16, 2024. The most significant protocol upgrade to date, introducing sovereign L1s (ACP-77), dynamic P-Chain fees (ACP-103), standardised ICM signatures (ACP-118), reduced C-Chain base fees (ACP-125), and Cancun EIP support (ACP-131).

---

### Granite Upgrade

Activated on Avalanche Mainnet on November 19, 2025. Introduced P-Chain epoch views for ICM (ACP-181), improving the cost and reliability of cross-chain message verification. Also introduced secp256r1 (P-256) curve support for biometric authentication and dynamic minimum block times.

---

### Plugin Version

A version number tracked separately from AvalancheGo's main version, used to coordinate compatibility between the node and its VM plugins. When upgrading AvalancheGo, custom VM plugins must also be recompiled against the matching plugin version to remain compatible.

---

## 13. AVAX Token Mechanics

### AVAX

The native token of the Avalanche Primary Network. Three roles:
1. **Gas payment** on C-Chain and P-Chain transactions
2. **Staking collateral** for Primary Network validators and delegators
3. **Fee burning** — a portion of every transaction's base fee is permanently burned, reducing supply over time

Maximum supply: 720 million AVAX. As of Q1 2026, circulating supply is approximately 415 million.

---

### nAVAX

The smallest unit of AVAX. 1 AVAX = 1,000,000,000 nAVAX (one billion nAVAX). Gas prices on C-Chain are denominated in nAVAX (equivalent to gwei on Ethereum). After ACP-125, the minimum C-Chain base fee is 1 nAVAX.

---

### Gas Token

The native token of an Avalanche L1 used to pay transaction fees. For a custom L1 using Subnet-EVM, the gas token can be any ERC-20 token or a new native token — it does not have to be AVAX. The `ContractNativeMinter` precompile allows the gas token to be minted programmatically.

---

### Staking Rewards

AVAX earned by validators and delegators for participating in consensus. Rewards are calculated based on:
- Stake amount
- Staking duration
- Uptime (must exceed 90% to receive any reward)
- A configurable reward formula that creates an annual percentage yield declining over time

---

## 14. Quick Deployment Reference

### Run a Local Avalanche Network

```bash
# Install Avalanche CLI
curl -sSfL https://raw.githubusercontent.com/ava-labs/avalanche-cli/main/scripts/install.sh | sh

# Start local network (5-node)
avalanche network start

# Check status
avalanche network status
```

### Run AvalancheGo with Docker

```bash
docker run -ti \
  -p 9650:9650 \
  -p 9651:9651 \
  -v $HOME/.avalanchego:/root/.avalanchego \
  avaplatform/avalanchego:v1.14.0 \
  /avalanchego/build/avalanchego \
  --network-id=fuji \
  --http-host=0.0.0.0
```

### Deploy a Custom L1

```bash
# Create L1 config
avalanche blockchain create myL1 \
  --vm subnet-evm \
  --chain-id 12345 \
  --token-name MyToken \
  --token-symbol MTK

# Deploy to Fuji Testnet
avalanche blockchain deploy myL1 --fuji

# Deploy to Mainnet
avalanche blockchain deploy myL1 --mainnet
```

### Register as a Validator (P-Chain API)

```bash
curl -X POST http://localhost:9650/ext/P \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "platform.addValidator",
    "params": {
      "nodeID": "NodeID-YOUR_NODE_ID",
      "startTime": 1700000000,
      "endTime": 1731536000,
      "stakeAmount": 2000000000000,
      "rewardAddress": "P-avax1...",
      "delegationFeeRate": 10
    },
    "id": 1
  }'
```

### Check Node Health

```bash
# Basic health
curl http://localhost:9650/ext/health | jq .

# Node info
curl -X POST http://localhost:9650/ext/info \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"info.getNodeID","params":{},"id":1}'

# Peer count
curl -X POST http://localhost:9650/ext/info \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"info.peers","params":{},"id":1}' | jq '.result.numPeers'
```

---

## References

- [Avalanche Builder Hub](https://build.avax.network/docs) — Official developer documentation
- [AvalancheGo Source](https://github.com/ava-labs/avalanchego) — Node implementation
- [ICM Contracts](https://github.com/ava-labs/icm-contracts) — Teleporter and validator manager contracts
- [Avalanche Whitepaper](https://assets-global.website-files.com/5d80307810123f5ffbb34d6e/6009805681b416f34dcae012_Avalanche%20Consensus%20Whitepaper.pdf) — Original Snow consensus paper
- [ACP Index](https://github.com/avalanche-foundation/ACPs) — All Avalanche Community Proposals

---

## Contributing

Found an error or want to add a term? Open a pull request or file an issue. All contributions should include a reference to the official Avalanche documentation or an ACP where applicable.

---

*This glossary is maintained by Samuel Olaide Okédiji and is not officially affiliated with Ava Labs. Always cross-reference with the [official Avalanche documentation](https://build.avax.network/docs) for production deployments.*