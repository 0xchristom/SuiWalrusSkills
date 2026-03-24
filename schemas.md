---
name: schemas
description: Canonical data structures and blob object model. Definitive epoch vs timestamp reference, canonical Move structs for Content/Dataset/MediaAsset/ContentRegistry, SHA-256 workflow, anti-hallucination table.
---

<!-- MODULE: schemas.md                                 -->
<!-- ═══════════════════════════════════════════════════ -->

# Schemas — Canonical Data Structures & Blob Object Model

Copy these directly. Do not invent variations. This section overrides any ambiguity elsewhere.

---

## Blob Object Model (Read This First)

A Walrus `Blob` on Sui is an **owned object**. It is NOT shared and NOT immutable.

```
Blob ownership lifecycle:
  walrusClient.store()  → Blob object created → owned by the signer's address
  After registration   → Blob can be transferred, wrapped, or left with owner
  After epoch expires  → Blob object still EXISTS on Sui; only storage is gone
                         certified_epoch + end_epoch determine storage validity,
                         not the object's existence
```

**Always pass `Blob` as an immutable reference.** Never consume it (take by value) unless you intend to wrap or delete it.

```move
// CORRECT — read blob fields without consuming the object
public entry fun register(blob: &Blob, ctx: &mut TxContext) {
    let blob_id   = blob.blob_id();           // vector<u8>
    let cert      = blob.certified_epoch();   // u64 — Walrus epoch, NOT clock ms
    let size      = blob.size();              // u64 — bytes
    let obj_id    = object::id(blob);         // ID — use ID type, not address
}

// WRONG — consumes the Blob object; caller loses it from their wallet
public entry fun register(blob: Blob, ctx: &mut TxContext) { ... }
```

The Blob object stays in the caller's wallet after the transaction. Your `Content` object stores the `blob_id` (bytes) and `blob_object_id` (ID) as references — not the Blob itself.

---

## Epoch vs Timestamp — Definitive Reference

`sui::clock::Clock` (object `0x6`) gives **wall-clock milliseconds**. It does NOT give the Walrus epoch number. These are entirely different clocks.

```move
// FORBIDDEN — clock ms is NOT a Walrus epoch number
let epoch = clock::timestamp_ms(clock) / 1_209_600_000; // NEVER do this

// CORRECT — read certified_epoch from the Blob object directly
let certified = blob.certified_epoch();  // u64 Walrus epoch

// CORRECT — end_epoch passed in as a parameter read off-chain
public entry fun register(blob: &Blob, end_epoch: u64, ctx: &mut TxContext) {
    let certified = blob.certified_epoch();
    assert!(certified > 0, EBlobNotCertified);
    assert!(end_epoch > certified, EInvalidEpoch);
}
```

**Sources for Walrus epoch numbers (priority order):**

```typescript
// Source 1 (preferred): Walrus system object on Sui
// System object ID is network-specific — get from docs.wal.app
const sysObj = await suiClient.getObject({
  id: WALRUS_SYSTEM_OBJECT_ID,
  options: { showContent: true },
});
const currentEpoch: number   = sysObj.data?.content?.fields?.current_epoch;
const epochDurationMs: number = sysObj.data?.content?.fields?.epoch_duration_ms;

// Source 2: Blob object fields after store()
const { blobObject } = await walrusClient.store(data, { epochs: 5, signer });
const certifiedEpoch: number = blobObject.certified_epoch;
const endEpoch: number       = blobObject.storage.end_epoch;

// Source 3: Walrus CLI
// walrus info                  → prints current epoch
// walrus blob-status <BLOB_ID> → prints certified_epoch + end_epoch
```

Pass `end_epoch` as a `u64` parameter into Move functions. **Never derive epochs from clock ms inside contracts.**

---

## Object ID Types

Use `sui::object::ID` for all cross-object references. Never use `address` as a substitute.

```move
use sui::object::{Self, UID, ID};

// CORRECT
struct Content has key, store {
    id: UID,
    blob_object_id: ID,          // reference to Blob Sui object
    registry_id: ID,             // reference to Registry object
}

// WRONG — address is valid Move but loses type semantics and IDE tooling
struct Content has key, store {
    id: UID,
    blob_object_id: address,     // don't do this
}

// Conversions when needed:
let id: ID        = object::id(&some_object);
let addr: address = object::id_to_address(&id);
let id2: ID       = object::id_from_address(addr);
```

---

## Canonical Struct: Content (single file or document)

```move
struct Content has key, store {
    id: UID,
    blob_id: vector<u8>,         // Walrus blob identifier
    blob_object_id: ID,          // Sui Object ID of the Blob — use ID, not address
    blob_hash: vector<u8>,       // sha256, 32 bytes, stored for integrity verification
    blob_size: u64,              // bytes
    owner: address,
    created_epoch: u64,          // Walrus epoch at registration (blob.certified_epoch())
    end_epoch: u64,              // Walrus epoch when storage expires
    renewal_count: u64,
    status: u8,                  // STATUS_ACTIVE | STATUS_EXPIRED | STATUS_DELETED
    mime_type: string::String,   // e.g. "application/json", "image/png"
}
```

---

## Canonical Struct: Dataset (multi-file via manifest)

```move
struct Dataset has key {
    id: UID,
    name: string::String,
    manifest_blob_id: vector<u8>,  // points to JSON manifest blob on Walrus
    manifest_hash: vector<u8>,     // sha256 of the manifest blob
    manifest_end_epoch: u64,
    file_count: u64,               // logical file count in the dataset
    total_bytes: u64,
    version: u64,                  // incremented on each manifest update
    price_mist: u64,               // 0 = free
    creator: address,
    status: u8,
}
```

---

## Canonical Struct: MediaAsset (NFT with image + metadata blobs)

```move
struct MediaAsset has key, store {
    id: UID,
    name: string::String,
    image_blob_id: vector<u8>,
    image_hash: vector<u8>,
    image_end_epoch: u64,
    metadata_blob_id: vector<u8>,  // JSON metadata blob
    metadata_hash: vector<u8>,
    metadata_end_epoch: u64,
    owner: address,
    royalty_bps: u16,              // basis points, 0–10000
}
```

---

## Canonical Struct: ContentRegistry (shared discovery index)

```move
struct ContentRegistry has key {
    id: UID,
    entries: Table<ID, address>,  // content_object_id → owner_address
    total_count: u64,
    // Do NOT add fields that grow unboundedly
}
```

---

## Canonical Event Set

```move
struct ContentRegistered has copy, drop {
    content_id: ID,
    blob_object_id: ID,
    blob_id: vector<u8>,
    blob_hash: vector<u8>,
    size_bytes: u64,
    creator: address,
    created_epoch: u64,
    end_epoch: u64,
    mime_type: string::String,
    timestamp_ms: u64,           // clock::timestamp_ms(clock)
}

struct ContentExpired  has copy, drop { content_id: ID, owner: address, expired_epoch: u64 }
struct ContentDeleted  has copy, drop { content_id: ID, owner: address }
struct ContentRenewed  has copy, drop { content_id: ID, new_end_epoch: u64, renewal_count: u64 }
struct ContentMigrated has copy, drop { old_blob_id: vector<u8>, new_blob_id: vector<u8>, content_id: ID }
```

---

## SHA-256 Hash Workflow

Compute hash off-chain before upload. Store on-chain at registration. Verify on read.

```typescript
// Before upload
const sha256 = crypto.createHash('sha256').update(fileBuffer).digest('hex');

// Pass as vector<u8> to Move
tx.pure.vector('u8', Array.from(Buffer.from(sha256, 'hex')))
```

```move
// Validate in Move
assert!(vector::length(&blob_hash) == 32, EInvalidBlobHash); // sha256 = 32 bytes
```

```typescript
// Verify on consumer read
const bytes = await fetch(`https://aggregator.walrus.space/v1/${blobId}`).then(r => r.arrayBuffer());
const hash  = crypto.createHash('sha256').update(Buffer.from(bytes)).digest('hex');
const onChainHex = Buffer.from(onChainHashBytes).toString('hex');
if (hash !== onChainHex) throw new Error('Integrity check failed');
```

---

## Anti-Hallucination: EVM Patterns That Do Not Exist in Move

| Forbidden | Correct equivalent |
|---|---|
| `mapping(address => uint)` global state | `Table<K,V>` inside a Sui object |
| `for` loop over all contract state | Emit events; query off-chain indexer |
| `block.timestamp` for expiration | `blob.certified_epoch()` + `end_epoch` from Blob |
| `require(msg.sender == owner)` | Capability object passed as function argument |
| Reentrancy guard | Not needed — Move linear types prevent reentrancy |
| Optional event emission | Events are **mandatory** — the only indexing mechanism |
| `address` for object cross-references | `sui::object::ID` type |
| Contract-to-contract sync return values | PTB chaining — output of one moveCall is input to next |

If you find yourself writing any pattern in the left column, stop and use the right column instead.

---
## Anti-Hallucination: Forbidden npm run Scripts for Infrastructure Operations

> **⛔ ABSOLUTE PROHIBITION.** AI agents MUST NOT invent `npm run` scripts for blockchain infrastructure operations. These scripts do not exist in the project unless a human explicitly created them. Inventing them causes silent failures with no useful error message.

**Forbidden — never suggest these:**
```bash
# ❌ These do not exist — do not suggest them
npm run get-wal
npm run deploy:walrus
npm run deploy:walrus:testnet
npm run publish:site
npm run fund-wallet
npm run setup:testnet
```

**Always use native CLI commands instead:**
```bash
# ✅ Get WAL tokens on testnet
walrus get-wal --amount 500000000

# ✅ Deploy a site to testnet Walrus
site-builder publish ./dist --epochs 5 --context testnet

# ✅ Update an existing site
site-builder update <SITE_OBJECT_ID> ./dist --context testnet

# ✅ Store a blob
walrus store myfile.json --epochs 5

# ✅ Deploy a Move package
sui client publish --gas-budget 100000000
```

**Rule:** If an infrastructure operation requires a CLI tool (`sui`, `walrus`, `site-builder`), the agent must provide the exact native CLI command. Wrapping it in an `npm run` alias is only acceptable if the `package.json` script is shown to the user and explicitly created first.

---


<!-- ═══════════════════════════════════════════════════ -->
