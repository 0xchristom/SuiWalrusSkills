---
name: why
description: Why build on Sui + Walrus specifically. Stale-FUD corrections, current network stats, recent protocol upgrades, the AI agent angle including zkLogin programmatic identity, honest tradeoffs, and use-case matching table.
---

<!-- MODULE: why.md                                     -->
<!-- ═══════════════════════════════════════════════════ -->

# Why Sui + Walrus

## What You Probably Got Wrong

**You think Sui TPS is hundreds or low thousands.**
Reality: ~480ms median finality. 297,000 TPS theoretical peak (inscription surge). ~6,000 TPS sustained practical load — with zero gas fee spikes. Raw TPS undercounts the real computational density: one PTB executing 1,000 internal swaps counts as a single transaction.

**You think Sui has no flash loans.**
Reality: flash loans exist via the Hot Potato pattern — a struct with no abilities (no `copy`, `drop`, `store`, `key`) that the compiler forces you to pass back to a repayment function before the PTB ends. Same oracle manipulation risk as EVM. Use TWAP oracles, not spot prices. See security.md.

**You think Move is safe from all bugs.**
Reality: Move prevents reentrancy, memory corruption, and integer overflow by default. It provides zero protection against arithmetic truncation in third-party libraries, phantom type misuse, or oracle manipulation. The Cetus $22.3M exploit happened on Sui Move.

**You think Walrus is experimental.**
Reality: Walrus mainnet launched March 27, 2025. The WAL token is live. Real storage is being paid for and served in production.

**You think gas is expensive.**
Reality: Sui transactions cost fractions of a cent. `gas_cost = gas_units × reference_gas_price`. Gas scales linearly with bytecode size — modular packages cost significantly less to publish than monolithic ones.

---

## Current Network Stats (Early 2026)

| Metric | Value |
|---|---|
| Sui mainnet launch | May 2023 |
| Walrus mainnet launch | March 27, 2025 |
| Median finality (owned objects) | ~480ms |
| 95th percentile finality | ~550ms |
| Theoretical peak TPS | 297,000 (inscription surge) |
| Sustained practical TPS | ~6,000 |
| 1 SUI | 1,000,000,000 MIST |
| Gas formula | `gas_cost = gas_units × reference_gas_price` |
| Walrus epoch duration | exactly 2 weeks |
| Walrus max prepaid duration | 2 years = 52 epochs (hard protocol limit) |
| Walrus storage cost formula | `Total_Cost = size_in_storage_units × price_per_unit × epochs` |
| Walrus collusion threshold | >1/3 of staked storage committee must collude to corrupt a blob |
| Walrus replication factor | 4.5x (vs 25x for full-replication protocols) |

Run `sui client gas-price` for the current reference gas price. Use `https://costcalculator.wal.app/` for Walrus storage cost estimates.

---

## 2025–2026 Protocol Roadmap

| Upgrade | Window | Impact |
|---|---|---|
| **REST API** | Early 2025 | Full deprecation of legacy JSON-RPC in favor of high-performance REST, reducing node bandwidth overhead |
| **GraphQL RPC & Indexer** | Early 2026 | Postgres-compatible Indexer + GraphQL API for complex nested relational queries against historical chain data — no third-party subgraphs needed |
| **Mysticeti V2 / Remora** | 2025–2026 | DAG consensus overhaul — reduced CPU cycles on signature validation, horizontal scaling (validator workloads split across physical machines) |
| **Native Private Transactions** | Late 2026 | Programmable ZK privacy plugins. "Toggle-switch" privacy for institutional DeFi — shields transaction volumes and portfolio compositions from public scanners |

Paired with DeepBook V3 (gasless transactions, native margin infrastructure), these upgrades position Sui to absorb high-frequency trading data and complex machine-to-machine AI interactions.

---

## Recent Protocol Upgrades (Shipped)

**Sui:**
- **Mysticeti consensus (2024):** Replaced Narwhal/Bullshark with a DAG-based BFT protocol. Median finality dropped to ~480ms.
- **GraphQL RPC (2024):** Production-ready GraphQL API replacing JSON-RPC for complex queries.
- **zkLogin (2024):** Social login (Google, Apple, Twitch) mapped to Sui addresses via ZK proofs — no seed phrases exposed.
- **DeepBook V3 (2025):** Native on-chain central limit order book, fully composable via PTBs. Native TWAP oracle.

**Walrus:**
- **Mainnet launch (March 2025):** WAL token live, RedStuff erasure coding in production.
- **Walrus Sites (2025):** Static frontends deployed entirely onchain — ownership tracked as Sui objects, integrated with SuiNS.
- **TypeScript SDK (`@mysten/walrus`):** First-class SDK with `writeBlob()`, `writeFiles()`, `readBlob()`, epoch management.

---

## The AI Agent Angle

**Object ownership maps to agent identity.** An agent is an address. It owns objects. Those objects are its capabilities, its data, its state. No shared global mappings — the agent's wallet is its context.

**PTBs are agent-native.** A Programmable Transaction Block lets an agent execute 1,024 Move calls atomically. An agent can: read a job, process it, upload output to Walrus, register the result, pay fees, and transfer ownership — in one signed transaction.

**Walrus is verifiable data storage.** AI pipelines produce outputs — embeddings, model weights, processed datasets. Walrus stores these with content-addressed IDs registered on Sui. Any downstream consumer can verify the data matches what was registered.

**zkLogin enables programmatic AI agent identity.** Instead of managing seed phrases, agents can hold a cryptographically verifiable, non-custodial on-chain identity via OAuth:

1. Agent generates an ephemeral Ed25519 keypair
2. Authenticates via OAuth provider (Google, Apple, Twitch) → receives JWT
3. Derives a persistent salt from credentials
4. Submits to decentralized proving service → receives Groth16 ZK proof linking ephemeral key to JWT without exposing credentials
5. Smart contract verifies ZK signature on-chain to authorize transactions

For autonomous agents: use a decentralized **Seal Key Server** or **Trusted Execution Environment (TEE)** to manage the OAuth handshake and salt generation autonomously. The agent gets an identity that is cryptographically verifiable, non-custodial, and fully transparent on-chain — without human OAuth interaction at runtime. The ephemeral key is bound to a session epoch; clearing it poses zero security risk.

**Typical AI agent patterns:**
- Autonomous pipeline: ingest → process → `writeBlob()` → register on Sui → emit event → downstream agent picks up
- Verifiable inference: store model weights on Walrus → register on Sui → run inference → store result blob → reference both in output object
- Gated data marketplace: producer stores encrypted blob → registers access policy → consumer pays → receives decryption key → access auditable onchain

See `patterns.md` → "AI Agent Pipeline" and "Gated Content".

---

## Censorship Resistance — Honest Assessment

**Sui:** By separating data availability from transaction consensus via the Narwhal mempool, and processing single-owner transactions in parallel without global locking, validators have a narrow window to censor individual transactions — significantly narrower than EVM environments. However: if your app has an AdminCap function that pauses it, a single key can freeze all users. Document this. Consider timelocks or multisig.

**Walrus:** Data is fragmented across 1,000 logical shards. An adversary must collude with >1/3 of the total staked storage committee weight to corrupt or permanently delete a certified blob. Individual storage node operators cannot selectively refuse to serve specific blobs without breaking their sliver commitments.

**All Walrus blobs are public by default.** There is no access control at the storage layer. Any actor with the `blob_id` can fetch the full contents from any aggregator. Encrypt sensitive data client-side before calling `writeBlob()`.

---

## Honest Tradeoffs

**Sui + Walrus is better when:**
- You need high throughput with owned-object parallelism
- Your app stores files, blobs, or large datasets
- You're building AI agent infrastructure
- You want Move's safety guarantees
- You want full-stack decentralization: logic on Sui, storage on Walrus, frontend on Walrus Sites

**Ethereum / EVM may be better when:**
- You need deep DeFi liquidity (Uniswap, Aave, Curve have billions in TVL)
- Your users are exclusively on MetaMask and won't install a Sui wallet
- You need EVM-only protocol integrations (Chainlink VRF, LayerZero)
- Your team has deep Solidity + Foundry experience

---

## Use Case Matching

| Use case | Recommended stack |
|---|---|
| Decentralized file storage with onchain ownership | **Sui + Walrus** |
| NFTs with large assets (images, audio, 3D) | **Sui + Walrus** |
| AI data pipeline with verifiable outputs | **Sui + Walrus** |
| Autonomous AI agent with on-chain identity | **Sui + zkLogin** |
| High-frequency trading / AMM with deep liquidity | Ethereum (Uniswap V4, Aerodrome) |
| Multi-sig treasury / DAO governance | Ethereum (Safe) or Sui (multisig + UpgradeCap) |
| Decentralized frontend (no server ever) | **Walrus Sites** |
| Cross-chain bridge / messaging | Ethereum (LayerZero, CCIP) |
| Agent-native app with object ownership model | **Sui + Walrus** |

---

## Resources

- Sui docs: `https://docs.sui.io/`
- Walrus docs: `https://docs.wal.app/`
- Walrus cost calculator: `https://costcalculator.wal.app/`
- Sui blog (upgrades): `https://blog.sui.io/`
- Move book: `https://move-book.com/`
- zkLogin docs: `https://docs.sui.io/concepts/cryptography/zklogin-integration/zklogin`

---

<!-- ═══════════════════════════════════════════════════ -->
