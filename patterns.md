---
name: patterns
description: Seven architecture patterns for Sui + Walrus dApps: Content Registry, NFT+Walrus, AI Dataset/Manifest, Walrus Sites, Gated Content, AI Agent Pipeline, Multi-blob Collection.
---

<!-- MODULE: patterns.md                                -->
<!-- ═══════════════════════════════════════════════════ -->

# Patterns — Walrus + Sui Architecture Patterns

Use these as templates — adapt, don't reinvent. Each pattern is a proven solution for a common use case.

---

## Pattern 1: Content Registry

**Use case:** Decentralized file storage, document vault, media platform.

```
Architecture:
  Walrus        → stores the actual file bytes
  Content obj   → owned by user, holds blob_id + metadata
  Registry obj  → shared, Table<ID, address> for discovery
  Events        → ContentRegistered, ContentDeleted for off-chain indexing

Flow:
  1. walrusClient.store(file)          → blobObjectId
  2. PTB: register(blob, registry)     → Content object → transfer to user
  3. Frontend: query ContentRegistered events   → show all content
  4. User: fetch blob_id from Content  → GET aggregator.walrus.space/v1/<blob_id>

Key structs:
  Content { id, blob_id, blob_hash, owner, created_epoch, end_epoch, status }
  ContentRegistry { id, entries: Table<ID, address>, total_count }
```

See [`../e2e/SKILL.md`](../e2e/SKILL.md) for the full code implementation.

**Shared Registry — when to use:**
- Marketplace / discovery feed: yes — multiple users need to browse all entries
- User's own content list: no — query by owner address via events instead
- High-frequency writes: reconsider — shared objects require consensus

```move
module myapp::registry {
    use sui::table::{Self, Table};

    struct ContentRegistry has key {
        id: UID,
        entries: Table<ID, address>,  // content_id → owner_address
        total_count: u64,
    }

    fun init(ctx: &mut TxContext) {
        transfer::share_object(ContentRegistry {
            id: object::new(ctx),
            entries: table::new(ctx),
            total_count: 0,
        });
    }

    public fun add_to_registry(
        registry: &mut ContentRegistry,
        content_id: ID,
        owner: address,
    ) {
        table::add(&mut registry.entries, content_id, owner);
        registry.total_count = registry.total_count + 1;
    }
}
```

---

## Pattern 2: NFT with Walrus Metadata

**Use case:** On-chain NFT where image and JSON metadata live on Walrus — not IPFS, not a centralized CDN.

```
Architecture:
  Walrus        → stores image bytes + JSON metadata blob
  NFT obj       → owned by collector, contains blob_ids for image + metadata
  Collection    → shared object, tracks supply and royalties

Key difference from IPFS NFTs:
  - blob_id is content-addressed AND verifiable on Sui
  - Metadata can be updated by owner (store new blob, update NFT's blob_id field)
  - No centralized pinning service dependency
```

```move
struct WalrusNFT has key, store {
    id: UID,
    name: string::String,
    image_blob_id: vector<u8>,       // Walrus blob ID for the image
    metadata_blob_id: vector<u8>,    // Walrus blob ID for JSON metadata
    image_end_epoch: u64,            // track expiry separately for each blob
    metadata_end_epoch: u64,
    royalty_bps: u16,                // basis points 0–10000
}

public entry fun mint(
    image_blob: &Blob,
    metadata_blob: &Blob,
    name: vector<u8>,
    image_end_epoch: u64,       // read from blobObject.storage.end_epoch off-chain
    metadata_end_epoch: u64,
    ctx: &mut TxContext,
) {
    assert!(image_blob.certified_epoch() > 0, EBlobNotCertified);
    assert!(metadata_blob.certified_epoch() > 0, EBlobNotCertified);

    let nft = WalrusNFT {
        id: object::new(ctx),
        name: string::utf8(name),
        image_blob_id: image_blob.blob_id(),
        metadata_blob_id: metadata_blob.blob_id(),
        image_end_epoch,
        metadata_end_epoch,
        royalty_bps: 500,  // 5%
    };
    transfer::transfer(nft, tx_context::sender(ctx));
}
```

---

## Pattern 3: AI Dataset with Manifest

> **⛔ DO NOT SHARD SINGLE FILES.** Walrus natively handles multi-gigabyte files (model weights, video, archives) as a single blob via RedStuff erasure coding. Splitting one large file into chunks wastes WAL, creates unnecessary on-chain objects, and is architecturally wrong.
> Use the manifest pattern **only** to logically group multiple **independent** files (e.g. separate train/val/test splits, individually replaceable checkpoints). Not to work around a size limit that does not exist.

**Use case:** Group multiple independent files — training splits, model checkpoints, multi-modal assets — as a single addressable dataset on Sui.

**Critical:** Walrus has **no single-blob size limit**. RedStuff erasure coding handles any file size natively. A 10 GB or 100 GB file is one blob. Do not split a single file into chunks — upload it as one blob.

**Use the manifest only when files are genuinely independent** (separate train/val/test splits, individually addressable layers, or files that may be updated independently).

```
Walrus storage:
  manifest.json  → one blob; JSON index of all logical files
  train.bin      → full training split (can be 50 GB — upload as one blob)
  val.bin        → full validation split
  test.bin       → full test split

Sui object:
  Dataset { manifest_blob_id, manifest_hash, file_count, version, ... }
  ← stores only the manifest reference, not individual file blob_ids
  ← The Move object stays small regardless of how large each file is
```

**Manifest JSON format** (stored as a Walrus blob):
```json
{
  "version": 1,
  "name": "imagenet-subset-v2",
  "total_bytes": 847293440,
  "files": [
    { "name": "train", "blob_id": "abc123...", "size_bytes": 700000000, "sha256": "e3b0c4..." },
    { "name": "val",   "blob_id": "def456...", "size_bytes": 100000000, "sha256": "a87ff6..." },
    { "name": "test",  "blob_id": "ghi789...", "size_bytes": 47293440,  "sha256": "d41d8c..." }
  ]
}
```

```move
struct Dataset has key {
    id: UID,
    name: string::String,
    manifest_blob_id: vector<u8>,  // points to manifest JSON on Walrus
    manifest_hash: vector<u8>,     // sha256 of manifest blob
    manifest_end_epoch: u64,
    file_count: u64,
    total_bytes: u64,
    version: u64,                  // increment on manifest update
    creator: address,
}

public entry fun update_manifest(
    dataset: &mut Dataset,
    new_manifest_blob: &Blob,
    new_manifest_end_epoch: u64,
    new_file_count: u64,
    new_total_bytes: u64,
    ctx: &TxContext,
) {
    assert!(tx_context::sender(ctx) == dataset.creator, ENotCreator);
    assert!(new_manifest_blob.certified_epoch() > 0, EBlobNotCertified);
    dataset.manifest_blob_id   = new_manifest_blob.blob_id();
    dataset.manifest_end_epoch = new_manifest_end_epoch;
    dataset.file_count         = new_file_count;
    dataset.total_bytes        = new_total_bytes;
    dataset.version            = dataset.version + 1;
}
```

---

## Pattern 4: Decentralized Website (Walrus Sites)

**Use case:** Deploy a frontend entirely on Walrus. No Vercel, no AWS, no single point of failure.

> **⛔ NO DYNAMIC ROUTING ON WALRUS SITES.** Walrus serves flat static files. There is no Node.js server, no Express, no Next.js runtime. File-system routing like `/post/[id]` or `/user/[slug]` does not work — the portal cannot resolve dynamic path segments to blobs.

### What breaks on Walrus Sites

```
❌ Next.js file-system routing — pages/post/[id].tsx
❌ React Router <Route path="/item/:id">
❌ Any URL pattern that requires a server to resolve to a file
❌ API routes (pages/api/*, app/api/*)
❌ Server components, SSR, ISR — no Node.js runtime exists
❌ Deploying from the browser dApp — site-builder is a CLI tool, not a web service
```

### What works

```
✅ Hash routing:   https://myapp.wal.app/#/post/123
✅ Query params:   https://myapp.wal.app/?id=123
✅ Static pages:   /index.html, /about/index.html, /faq/index.html
✅ SPA with hash:  one index.html + client-side hash router (React Router hashRouter,
                   Vue Router hash mode, etc.)
```

### Required Next.js config for Walrus Sites

```typescript
// next.config.ts — mandatory for Walrus Sites static export
const nextConfig = {
  output: 'export',        // generates flat HTML files — required
  trailingSlash: true,     // /about → /about/index.html — required for portal routing
  images: { unoptimized: true }, // next/image needs a server — disable it
};
```

```typescript
// ❌ WRONG — dynamic segment, breaks on Walrus
// app/post/[id]/page.tsx

// ✅ CORRECT — static page reads id from URL hash or query string
// app/post/page.tsx
'use client';
const id = new URLSearchParams(window.location.search).get('id');
// or: const id = window.location.hash.replace('#/', '');
```

### Frontend deploy is CLI-only — never from the browser

`site-builder` is a local CLI tool. It reads your wallet from `~/.sui/sui_config/client.yaml` and signs a Sui transaction from your machine. There is no web interface for it.

```bash
# ✅ Agent runs this locally — with a funded local wallet
site-builder publish ./out --epochs 10 --context testnet
# Output: Site object created at: 0xSITE_OBJECT_ID

# ✅ Update existing site
site-builder update 0xSITE_OBJECT_ID ./out --context testnet

# ❌ WRONG — no npm script wrapper, no browser deploy
npm run deploy:walrus:testnet   # does not exist
```

**The agent must have `site-builder` installed locally, a configured `sites-config.yaml`, and a funded Sui Address before running these commands.** See `deploy.md → Agent Pre-Flight Check`.


```
Architecture:
  Walrus    → stores HTML, CSS, JS, images as blobs
  Site obj  → Sui object owned by deployer, routes paths to blob_ids
  SuiNS     → optional: map myapp.sui → Site object for human-readable URL
  Portal    → wal.app resolves Site objects to files (or self-host)

Access:
  https://myapp.wal.app
    → portal resolves SuiNS name → Site object ID
    → reads path→blob_id routing table from Site object
    → fetches blobs from Walrus aggregator
    → serves to browser

CLI:
  site-builder publish ./dist --epochs 52    # ~1 year
  site-builder update <SITE_OBJ_ID> ./dist   # update in place
```

**When to use Walrus Sites vs traditional hosting:**
- Use Walrus Sites: censorship-resistant apps, DAO frontends, trustless deployment
- Use Vercel/Netlify: server-side rendering, heavy backend, sub-second CI/CD

---

## Pattern 5: Gated Content / Paywalled Media

**Use case:** Content that requires on-chain payment or NFT ownership to access.

```
Architecture:
  Walrus       → stores encrypted content blobs
  ContentKey   → owned token proving access rights
  AccessGate   → shared object: checks ownership before issuing ContentKey

Flow:
  1. Creator encrypts content client-side, stores ciphertext on Walrus
  2. Creator creates AccessGate with price + blob_id
  3. Consumer PTB: pay(gate, coin) → ContentKey (contains decryption info)
  4. Consumer: fetch ciphertext from Walrus → decrypt locally with key from ContentKey

Key constraint: Walrus itself is NOT an encryption layer.
  Encryption must happen client-side before upload.
  ContentKey holds the decryption key or a reference to a key service.
```

---

## Pattern 6: AI Agent Data Pipeline

**Use case:** An AI agent that autonomously ingests data, processes it, stores results on Walrus, and records provenance on Sui.

```
Pipeline stages:
  1. INGEST   → Agent fetches raw data from external source
  2. PROCESS  → Agent runs inference / transformation
  3. STORE    → Agent uploads result blob to Walrus → gets blob_id
  4. RECORD   → Agent calls Move: record_result(blob_id, job_id, metadata)
  5. PAY      → Contract releases payment to agent (or charges caller)

On Sui:
  Job { id, input_blob_id, status, result_blob_id?, agent: address }
  AgentCap { id } → issued to trusted agent addresses

Provenance guarantee:
  input_blob_id is content-addressed → input cannot be retroactively changed
  result_blob_id links output to that exact input
  Both recorded in immutable Sui transaction history
```

```move
const JOB_PENDING:  u8 = 0;
const JOB_RUNNING:  u8 = 1;
const JOB_COMPLETE: u8 = 2;
const JOB_FAILED:   u8 = 3;

struct Job has key {
    id: UID,
    input_blob_id: vector<u8>,
    result_blob_id: option::Option<vector<u8>>,
    status: u8,
    created_by: address,
    agent: address,
    created_epoch: u64,
}

public entry fun submit_result(
    _cap: &AgentCap,
    job: &mut Job,
    result_blob: &Blob,
    ctx: &TxContext,
) {
    assert!(job.status == JOB_RUNNING, EJobNotRunning);
    assert!(tx_context::sender(ctx) == job.agent, EWrongAgent);
    assert!(result_blob.certified_epoch() > 0, EBlobNotCertified);

    job.result_blob_id = option::some(result_blob.blob_id());
    job.status = JOB_COMPLETE;
}
```

---

## Pattern 7: Multi-Blob Collection (Dynamic Fields)

**Use case:** NFT collections, photo albums, document bundles — any object logically grouping multiple blobs.

```
DO NOT: store all blob_ids in a vector<vector<u8>> inside the object
  → vector grows unbounded → object too large → tx fails

DO: use dynamic fields (small-to-medium collections ≤1000 items)
  or a manifest blob (large collections or bulk updates)
```

```move
use sui::dynamic_field;

struct Collection has key {
    id: UID,
    name: string::String,
    item_count: u64,
    owner: address,
}

public entry fun add_item(
    collection: &mut Collection,
    blob: &Blob,
    ctx: &TxContext,
) {
    assert!(tx_context::sender(ctx) == collection.owner, ENotOwner);
    assert!(blob.certified_epoch() > 0, EBlobNotCertified);
    let key = collection.item_count;
    dynamic_field::add(&mut collection.id, key, blob.blob_id());
    collection.item_count = collection.item_count + 1;
}

public fun get_item(collection: &Collection, index: u64): vector<u8> {
    *dynamic_field::borrow(&collection.id, index)
}
```

For collections larger than ~1000 items or with frequent bulk updates, use a manifest blob (see Pattern 3) instead.

---

<!-- ═══════════════════════════════════════════════════ -->
