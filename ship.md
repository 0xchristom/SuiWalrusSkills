---
name: ship
description: End-to-end build guide for Sui + Walrus dApps. How much to build (archetype table with module/function counts, hard limits), four phases: Design, Build, Pre-Deploy, Production. Read this before writing any code.
---

<!-- MODULE: ship.md                                    -->
<!-- ═══════════════════════════════════════════════════ -->

# Ship — End-to-End Build Guide for Sui + Walrus

Full pipeline from idea to deployed production app. Read this first, then pull the specific skill you need.

---

## How Much to Build

Sui + Walrus apps have a strong tendency toward over-engineering. Most apps need **1 package with 2–3 modules**. If you're writing more than that for an MVP, you're over-building — ship the minimal version and upgrade later with UpgradeCap.

**Archetype reference:**

| What you're building | Modules | Key entry functions |
|---|---|---|
| Content registry (files + ownership) | 2 (`content`, `errors`) | `register`, `delete`, `admin_delete` |
| NFT + Walrus metadata | 2 (`nft`, `errors`) | `mint`, `burn`, `update_metadata` |
| AI data pipeline (jobs + results) | 3 (`job`, `result`, `errors`) | `submit_job`, `complete_job`, `claim_result` |
| Gated content (access control) | 3 (`content`, `access`, `errors`) | `publish`, `grant_access`, `revoke_access` |
| Walrus Site only | **0 Move modules** | `site-builder` only — no contracts needed |
| Dataset / manifest | 2 (`dataset`, `errors`) | `create_dataset`, `add_blob`, `finalize` |

**Hard limits to design around:**
- Max transaction size: **128KB** (bytecode + data combined)
- Max objects per transaction: **2,048**
- Gas scales linearly with compiled bytecode size — monolithic packages cost significantly more to publish
- One primary struct per module (Mysten Labs convention) — keeps upgrade complexity low

**One primary struct per module.** This is the Mysten Labs canonical pattern. `content.move` contains `Content`. `registry.move` contains `ContentRegistry`. Don't put multiple top-level data types in the same module — it makes upgrades harder and violates single-responsibility.

**Use Move Registry (mvr) for external dependencies** instead of copy-pasting code:

```toml
[dependencies]
SomeLib = { mvr = "@organization/module" }
```

Linking to verified pre-deployed packages reduces your bytecode payload, isolates upgrade domains, and eliminates inheriting unnecessary structural mass.

---

## Before You Write Any Code

Read `concepts.md`. It corrects the most common misconceptions that cause you to design the wrong thing — especially the "who calls this function and why?" incentive design thinking that prevents dead code.

**Key question: do you need Walrus?**

| You need Walrus if... | You don't need Walrus if... |
|---|---|
| Storing files, images, JSON datasets, model weights | Storing small metadata (strings, numbers, addresses) |
| Data > a few KB | Data fits inside a Sui object field |
| Users upload arbitrary content | Fixed schema with predictable, small fields |
| You need content-addressed storage | You need mutable, indexed, queryable records |

---

## Phase 1 — Design

### Define your two layers

Before writing a single line of Move, answer these questions:

```
WALRUS layer — what data lives here?
  □ What file types / content does your app store?
  □ What is the expected blob size range?
  □ How long must data persist? (compute epochs needed — max 52)
  □ Who pays for storage — user or protocol?
  □ Is renewal automated or manual? Who calls it and why?
  □ deletable: true or false? (irrevocable at upload time)

SUI layer — what logic lives here?
  □ What objects does your app create?
  □ Who owns each object?
  □ What state transitions exist? (ACTIVE → EXPIRED → DELETED)
  □ What privileged functions exist? Which cap gates each?
  □ What events must be emitted for off-chain indexing?
  □ Do you need a shared Registry for discoverability?
  □ Is any object upgradeable? (UpgradeCap strategy — decide before publish)
  □ If UpgradeCap kept: is the Versioned Shared Object pattern in place?
```

### Choose an architecture pattern

Pick the closest match from `patterns.md`:

- **Content Registry** — files/documents with global discovery
- **NFT with Walrus metadata** — on-chain NFTs, Walrus-stored assets
- **AI Dataset / Manifest** — multi-file grouped dataset with versioning
- **AI Agent Pipeline** — autonomous ingest → process → store → record
- **Walrus Sites** — decentralized static frontend
- **Gated Content** — paywalled or access-controlled blobs

---

## Phase 2 — Build

### Step 1: Setup (30 minutes)

```bash
# Install tools — see deploy.md for platform-specific install
sui --version; walrus --version; site-builder --version

# Create package
sui move new my_project
cd my_project

# Configure testnet
sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443
sui client switch --env testnet
sui client faucet
walrus get-wal --amount 500000000
```

### Step 2: Write Move contracts

Order of operations:
1. Define your structs (see canonical schemas in `schemas.md`)
2. Define error constants in `errors.move` (see `errors.md`)
3. Write `init()` — create AdminCap, any shared objects
4. Write `register()` — validate blob, create Content object, emit event
5. Write `delete()` and admin variants
6. Write `renew()` if applicable (see `renewal.md`)
7. Add capability pattern (see `capabilities.md`)

See `move.md` for language reference.

### Step 3: Test locally

```bash
sui move build
sui move test
```

Assert protocol invariants at the end of every `test_scenario` block. See `testing.md`.

### Step 4: Deploy to testnet

```bash
sui client publish --gas-budget 100000000
```

Save the `packageId`, any `UpgradeCap` object ID, and shared object IDs from output.

### Step 5: Build upload + register scripts

Follow `e2e.md`:

```
scripts/upload.ts   → walrusClient.writeBlob(file) → blobObjectId
scripts/register.ts → PTB: register(blobObj, registry, clock)
```

Use PTBs for atomicity — see `ptb.md`. Never separate the upload and registration into two independent transactions.

### Step 6: Build frontend

```typescript
// Read Content object from Sui
const content = await suiClient.getObject({ id: contentId, options: { showContent: true } });
const blobId  = content.data?.content?.fields?.blob_id;

// Fetch blob from Walrus
const data = await fetch(`https://aggregator.walrus.space/v1/${blobId}`);
```

See `frontend-ux.md` for the `waitForTransaction` pattern and all UX rules.

---

## Phase 3 — Pre-Deploy Checklist

Run through `security.md` before every production deployment.

```
MOVE CONTRACT
□ All privileged functions gated by capability, not tx_context::sender()
□ No public(package) + entry on capability-gated functions
□ No capability struct has the copy ability
□ No unbounded vectors in objects — use Table or dynamic fields
□ Objects without copy ability confirmed (assets must NOT be copyable)
□ UID deleted with object::delete(id) after destructuring
□ Shared objects only where multi-user concurrent access is required
□ init() creates AdminCap, transfers to deployer
□ UpgradeCap strategy decided — keep / burn / lock in multisig
□ If UpgradeCap kept: Versioned Shared Object pattern implemented
□ All error codes are named constants from errors module
□ All state changes emit events

WALRUS INTEGRATION
□ assert!(blob.certified_epoch() > 0) — never skipped
□ assert!(blob.size() > 0 && blob.size() <= MAX_APP_BLOB_SIZE)
□ end_epoch stored per Content object for expiry tracking
□ deletable flag set deliberately — cannot change after upload
□ Renewal strategy defined and implemented
□ No sensitive data uploaded unencrypted

TYPESCRIPT / FRONTEND
□ walrus.writeBlob() / writeFiles() called before PTB construction (HTTP, not a Sui tx)
□ suiClient.waitForTransaction chained after every signAndExecuteTransaction
□ effects.status.status === 'success' checked after every tx
□ No private keys or secrets committed to git
□ Testnet URLs absent from production build
□ File size limit enforced on frontend before upload
```

---

## Phase 4 — Production

### Switch to mainnet

```typescript
const suiClient    = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });
const walrusClient = new WalrusClient({ network: 'mainnet', suiClient });
```

Network config reference: `addresses.md`

### Set up renewal monitoring

Blobs expire after paid epochs. Max prepaid: 52 epochs (2 years). Choose a strategy:
- **Automated**: off-chain watchdog calls `walrus extend` when `end_epoch - currentEpoch <= 2`
- **UI prompt**: notify user when near expiry
- **Decay**: deliberately let content expire (the status change is the intended behavior)

See `renewal.md` and `ops.md` for watchdog implementation.

### Set up event indexing

You cannot enumerate Sui objects. Events are the only way to build a queryable index. Subscribe to your `ContentRegistered`, `ContentDeleted`, `ContentRenewed` events from day one.

See `indexing.md`.

---

## Common Build Mistakes

1. **Designing without events** — you'll have no way to index your data. Add events to every state change before writing any other code.
2. **Storing blob_id list in a vector** — vectors grow unboundedly and will eventually break transactions. Use `Table`, dynamic fields, or a manifest blob.
3. **Skipping `certified_epoch` check** — a blob can be stored but not certified. Always assert before registering.
4. **Forgetting UpgradeCap decision** — after `sui client publish`, the package is immutable. Decide upgrade strategy first.
5. **Separate transactions for upload + register** — if registration fails after storage payment, you've lost WAL. Use a PTB. See `ptb.md`.
6. **Not chaining waitForTransaction** — `useSignAndExecuteTransaction` resolves on signature, not block confirmation. See `frontend-ux.md` Rule 1.
7. **Over-building** — most apps need 1 package, 2–3 modules. See the archetype table at the top of this file.

---

<!-- ═══════════════════════════════════════════════════ -->
