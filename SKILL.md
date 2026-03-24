---
name: SuiWalrusSkills
description: Master router for Sui + Walrus AI agent skills. Identity-first setup, quick routing table, mental model corrections, and index of all modules. Read this first.
---

<!-- MODULE: SKILL.md                                   -->
<!-- ═══════════════════════════════════════════════════ -->

# SUIWALRUSSKILLS — Sui + Walrus Knowledge for AI Agents

```
███████╗██╗   ██╗██╗██╗    ██╗ █████╗ ██╗     ██████╗ ██╗   ██╗███████╗███████╗██╗  ██╗██╗██╗     ██╗     ███████╗
██╔════╝██║   ██║██║██║    ██║██╔══██╗██║     ██╔══██╗██║   ██║██╔════╝██╔════╝██║ ██╔╝██║██║     ██║     ██╔════╝
███████╗██║   ██║██║██║ █╗ ██║███████║██║     ██████╔╝██║   ██║███████╗███████╗█████╔╝ ██║██║     ██║     ███████╗
╚════██║██║   ██║██║██║███╗██║██╔══██║██║     ██╔══██╗██║   ██║╚════██║╚════██║██╔═██╗ ██║██║     ██║     ╚════██║
███████║╚██████╔╝██║╚███╔███╔╝██║  ██║███████╗██║  ██║╚██████╔╝███████║███████║██║  ██╗██║███████╗███████╗███████║
╚══════╝ ╚═════╝ ╚═╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚══════╝╚═╝  ╚═╝╚═╝╚══════╝╚══════╝╚══════╝
```

**The missing knowledge between AI agents and production Sui + Walrus.**

You are probably wrong about Sui and Walrus. Your training data is stale or Ethereum-biased.
This skill set corrects what you're likely wrong about — and routes you to exactly what you need.

---

## Quick Routing

> **⚠️ Tools first. Identity second. Always.** Before any command: verify `sui --version`, `walrus --version`, `site-builder --version`. Then verify your Sui Address, network, and token balances. See [`deploy.md`](deploy.md) → "Agent Pre-Flight Check".

**Just starting?** → Read [`concepts.md`](concepts.md) first. It corrects the most common misconceptions — including the incentive design thinking that prevents broken architectures.

**Why build on Sui + Walrus?** → [`why.md`](why.md) — current stats, upgrade history, the AI agent angle, honest tradeoffs.

**First time on this machine? Tools not installed?** → [`deploy.md`](deploy.md) → "Agent Pre-Flight Check" — Windows source build, verify tools, faucets, WAL exchange.

**Setting up a funded testnet Sui Address?** → [`deploy.md`](deploy.md) → "Requirement 0" — address, SUI faucet, WAL exchange, balance verification.

**How should the agent handle wallet + transactions?** → [`deploy.md`](deploy.md) → "Deployment Scenarios" — 3-option consent model, Option 1 recommended.

**Building a dApp end-to-end?** → [`ship.md`](ship.md) — full build guide from idea to deployed app.

**Writing Move code?** → [`move.md`](move.md)

**Deploying a package?** → [`deploy.md`](deploy.md)

**Storing blobs on Walrus?** → [`walrus.md`](walrus.md)

**Building a complete upload → register → verify flow?** → [`e2e.md`](e2e.md)

**Chaining multiple calls atomically?** → [`ptb.md`](ptb.md)

**Handling blob expiry and renewal?** → [`renewal.md`](renewal.md)

**Access control and capabilities?** → [`capabilities.md`](capabilities.md)

**Security checklist before deploy?** → [`security.md`](security.md)

**Deep Move audit of contracts you didn't write?** → [`audit.md`](audit.md)

**Architecture patterns (NFT, dataset, AI pipeline...)?** → [`patterns.md`](patterns.md)

**Indexing and querying onchain data?** → [`indexing.md`](indexing.md)

**Testing Move contracts?** → [`testing.md`](testing.md)

**Canonical data schemas and blob object model?** → [`schemas.md`](schemas.md)

**Error codes and operational limits?** → [`errors.md`](errors.md)

**Contract addresses and actual costs?** → [`addresses.md`](addresses.md)

**Sui ecosystem — DeFi legos, composability, protocol primitives?** → [`ecosystem.md`](ecosystem.md)

**Frontend UX — buttons, loading states, errors, epochs, upload?** → [`frontend-ux.md`](frontend-ux.md)

**QA — pre-ship audit checklist after build is complete?** → [`qa.md`](qa.md)

**Operations — renewal watchdog, monitoring, upgrade, failure playbook?** → [`ops.md`](ops.md)

**Monorepo structure, Vercel, Walrus Sites, CI/CD, env vars?** → [`monorepo.md`](monorepo.md)

---

## What to Fetch by Task

| I'm doing... | Fetch these skills |
|---|---|
| Evaluating whether to build on Sui + Walrus | `why.md`, `concepts.md` |
| Planning a new dApp | `ship.md`, `concepts.md`, `patterns.md` |
| Setting up tools and identity for the first time | `deploy.md` |
| Writing Move contracts | `move.md`, `schemas.md`, `errors.md`, `capabilities.md` |
| Integrating Walrus blob storage | `walrus.md`, `e2e.md`, `ptb.md` |
| Testing contracts | `testing.md` |
| Building frontend | `frontend-ux.md`, `monorepo.md` |
| Deploying to production | `deploy.md`, `addresses.md`, `security.md` |
| Post-deploy review / QA | `qa.md` |
| Auditing contracts you didn't write | `audit.md` |
| Setting up production monitoring | `ops.md`, `renewal.md` |
| Indexing / querying onchain state | `indexing.md` |
| Building on Sui DeFi protocols | `ecosystem.md` |
| Building AI agent infrastructure | `why.md`, `patterns.md`, `capabilities.md` |

---

## The Two-Layer Mental Model

You are always building on two layers:

```
┌──────────────────────────────────────────┐
│  SUI LAYER  — logic, ownership, code     │
│  Move packages · Sui objects · PTBs      │
│  Events · Clock (0x6) · Gas in MIST      │
└─────────────────────┬────────────────────┘
                      │ blob_id references
┌─────────────────────▼────────────────────┐
│  WALRUS LAYER  — blob storage            │
│  Any binary data · content-addressed     │
│  Epoch-based storage · WAL token         │
└──────────────────────────────────────────┘
```

**Sui** handles your *logic and ownership*.
**Walrus** handles your *data*.
Your Move contracts live on Sui. They reference Walrus blobs by ID — they do not store data.

---

## Seven Things You Are Probably Wrong About

1. **Walrus is not a file server.** Every `walrus store`, `site-builder publish`, and `walrus extend` is a **Sui transaction**. You need a funded Sui Address. No address = nothing works. See [`deploy.md`](deploy.md) → "Requirement 0".
2. **The tools must be physically installed.** `sui`, `walrus`, and `site-builder` are separate binaries. Run `sui --version`, `walrus --version`, `site-builder --version` first. If any fails → install before proceeding. On Windows: source build only, no binary searching. See [`deploy.md`](deploy.md) → "Agent Pre-Flight Check".
3. **There is no Solidity.** Sui uses Move — a resource-oriented language. Forget `mapping`, `msg.sender`, `require`. See [`move.md`](move.md).
4. **There is no global state.** Everything is an owned object. You cannot enumerate all objects of a type. See [`concepts.md`](concepts.md).
5. **Walrus storage expires.** You pay per epoch (~2 weeks). Blobs are not permanent. See [`renewal.md`](renewal.md).
6. **Packages are immutable by default.** Plan your `UpgradeCap` strategy before publishing. See [`deploy.md`](deploy.md).
7. **`clock::timestamp_ms()` is NOT a Walrus epoch.** They are different clocks. See [`schemas.md`](schemas.md).

---

## Skill Index

| Skill | File | What it covers |
|---|---|---|
| Why Sui + Walrus | `why.md` | Current stats, upgrade history, AI agent angle, honest tradeoffs |
| Ship | `ship.md` | End-to-end build guide from idea to production |
| Concepts | `concepts.md` | Mental model corrections, incentive design, hard constraints, EVM differences |
| Move | `move.md` | Objects, ownership, abilities, entry/public functions, init |
| Deploy | `deploy.md` | **Pre-flight check** · Requirement 0: identity/faucets/WAL · CLI setup · Move.toml · UpgradeCap · **Deployment scenarios (3-option wallet consent)** |
| Walrus | `walrus.md` | Blobs, CLI, HTTP API, epochs, cost estimation, Walrus Sites |
| E2E | `e2e.md` | Full upload → register → verify → access example |
| PTB | `ptb.md` | Programmable Transaction Blocks, atomic multi-call patterns |
| Renewal | `renewal.md` | Blob lifecycle, expiration, renewal strategies, status tracking |
| Capabilities | `capabilities.md` | AdminCap, ModCap, AgentCap, access control patterns |
| Security | `security.md` | Checklists, attack surface, Walrus-specific guards |
| Audit | `audit.md` | Deep Move contract audit — parallel specialist methodology, 300+ checklist items |
| Patterns | `patterns.md` | Content registry, NFT, dataset, AI pipeline, gated content, Walrus Sites |
| Indexing | `indexing.md` | Events, queryEvents, GraphQL, off-chain indexers, shared registry |
| Testing | `testing.md` | sui move test, test_scenario, what to test and not to test |
| Schemas | `schemas.md` | Canonical Move structs, blob object model, epoch vs timestamp |
| Errors | `errors.md` | Error code constants, operational limits, integration boundary |
| Addresses | `addresses.md` | Mainnet contract addresses, network config table, real cost benchmarks |
| Ecosystem | `ecosystem.md` | Sui DeFi legos: DeepBook, Scallop, Cetus, Aftermath, composability patterns |
| Frontend UX | `frontend-ux.md` | On-chain button states, loading, errors, epochs, addresses, upload |
| QA | `qa.md` | Pre-ship audit checklist — give to a fresh agent after build is complete |
| Operations | `ops.md` | Renewal watchdog, balance monitoring, contract upgrade, failure playbook |
| Monorepo | `monorepo.md` | Project structure, Vercel, Walrus Sites, CI/CD, env vars |

---

## Base Resources

- Sui docs: `https://docs.sui.io/`
- Walrus docs: `https://docs.wal.app/`
- Move book: `https://move-book.com/`
- Sui TypeScript SDK: `https://sdk.mystenlabs.com/typescript`
- Cost calculator: `https://costcalculator.wal.app/`
- Sui Explorer: `https://suiexplorer.com`
- SuiNS (naming): `https://suins.io`
- DeepBook docs: `https://docs.deepbook.tech/`

---

<!-- ═══════════════════════════════════════════════════ -->
