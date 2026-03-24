---
name: errors
description: Canonical error code constants for Move contracts, operational limits, and the integration boundary rule between Sui and Walrus error surfaces.
---

<!-- MODULE: errors.md                                  -->
<!-- ═══════════════════════════════════════════════════ -->

# Errors — Error Codes, Operational Limits & Integration Boundary

---

## Common Operational Errors

### ⛽ Error: Cannot find gas coin for signer address
*   **Cause**: SUI (Gas) objects are too small to cover the declared `--gas-budget`, even if total balance is high.
*   **Solution**: Consolidate gas using `sui client pay-sui` instead of `merge-coin`. `pay-sui` allows multiple input objects to fund the consolidation transaction itself.
*   **Command**: `sui client pay-sui --input-coins <COIN1> <COIN2> --recipients <MY_ADDRESS> --amounts <TOTAL_MINUS_FEES> --gas-budget 10000000`

### 📦 Error: Dependent package not found on-chain
*   **Cause**: This usually happens after a Sui Testnet reset (wipe). The package IDs hardcoded or cached in your tools no longer exist.
*   **WRONG ACTION**: Do NOT try to manually pass `--package-id` unless specifically instructed by documentation for a custom contract.
*   **Solution**: Force an update of the tool to fetch latest contract addresses.
*   **Command**: `cargo install --git https://github.com/MystenLabs/walrus-sites.git site-builder --force`

## Canonical Error Codes

Every Move module must define these constants. Use them consistently. **Never assert with raw integer literals.**

```move
module myapp::errors {
    // ── Blob validation ───────────────────────────────────────────
    const EBlobNotCertified:        u64 = 1;  // certified_epoch == 0
    const EBlobExpired:             u64 = 2;  // end_epoch < current_epoch
    const EBlobEmpty:               u64 = 3;  // size == 0
    const EBlobTooLarge:            u64 = 4;  // size > MAX_APP_BLOB_SIZE
    const EInvalidBlobHash:         u64 = 5;  // hash length != 32 bytes
    const EInvalidEpoch:            u64 = 6;  // end_epoch <= certified_epoch

    // ── Access control ────────────────────────────────────────────
    const ENotOwner:                u64 = 10;
    const ENotCreator:              u64 = 11;
    const ECapabilityRequired:      u64 = 12;
    const EWrongAgent:              u64 = 13;

    // ── Content state ─────────────────────────────────────────────
    const EContentNotActive:        u64 = 20;
    const EContentAlreadyExpired:   u64 = 21;
    const EContentDeleted:          u64 = 22;
    const EAlreadyMigrated:         u64 = 23;
    const EAlreadyInactive:         u64 = 24;

    // ── Registry / dataset ────────────────────────────────────────
    const ERegistryFull:            u64 = 30;
    const EShardCountMismatch:      u64 = 31;
    const EManifestInvalid:         u64 = 32;
    const EDuplicateEntry:          u64 = 33;

    // ── Renewal ───────────────────────────────────────────────────
    const EInsufficientRenewalBudget: u64 = 40;
    const ERenewalTooEarly:         u64 = 41;

    // ── Job / pipeline ────────────────────────────────────────────
    const EJobNotRunning:           u64 = 50;
    const EJobAlreadyComplete:      u64 = 51;
}
```

Import in each module:
```move
use myapp::errors;
// Then use:
assert!(blob.certified_epoch() > 0, errors::EBlobNotCertified);
```

---

## Operational Limits

Hardcode these constants at the top of every module. Adjust for your application, but never omit them.

```move
// ── Blob size limits ──────────────────────────────────────────────
// These are APPLICATION-LEVEL business rules, NOT Walrus protocol limits.
// Walrus uses RedStuff erasure coding and handles blobs of any size natively.
// Set these to enforce your app's upload policy (spam prevention, cost control).
const MAX_BLOB_SIZE:        u64 = 104_857_600; // 100 MB — example app upload limit
const MIN_BLOB_SIZE:        u64 = 1;
const MAX_APP_BLOB_SIZE:    u64 = 10_485_760;  // 10 MB — stricter per-use-case limit
const BLOB_HASH_BYTES:      u64 = 32;          // sha256 output length in bytes

// ── Dataset / manifest limits ─────────────────────────────────────
const MAX_FILES_PER_DATASET:  u64 = 1_000;    // prevent unbounded manifest JSON
const MAX_MANIFEST_SIZE:      u64 = 1_048_576; // 1 MB max manifest blob
const MIN_RENEWAL_EPOCHS:     u64 = 2;         // minimum epochs ahead to trigger renewal

// ── Registry limits ───────────────────────────────────────────────
const MAX_REGISTRY_ENTRIES:   u64 = 100_000;   // Table entries before perf degrades
// If you need more: use an off-chain indexer as the primary store

// ── Event limits (informational) ──────────────────────────────────
// Sui enforces ~256KB per tx effects — keep event structs under 1KB each.
// Emit at most one event per object state transition per transaction.
```

---

## Integration Boundary

This boundary is violated frequently. The rule is absolute.

```
UPLOAD SERVICE (off-chain TypeScript / backend)       SMART CONTRACT (Move)
────────────────────────────────────────────────      ──────────────────────────────────
Read file from disk or user upload                    Validate blob is certified
Compute sha256 hash                                   Validate blob size
Call walrusClient.store() → blob_object_id            Validate blob hash length (32 bytes)
Query Walrus system object → current_epoch            Create Content / Dataset object
Calculate end_epoch from blob storage field           Emit events
Build PTB                                             Transfer object to owner
Sign and submit transaction                           (nothing else)
```

**Contracts CANNOT:**
- Initiate HTTP requests to Walrus publishers
- Read file contents from Walrus
- Compute hashes
- Know the current Walrus epoch without it being passed as a parameter

**Contracts CAN ONLY:**
- Receive `&Blob` objects that already exist on Sui
- Read `blob.certified_epoch()`, `blob.size()`, `blob.blob_id()`
- Assert correctness of values passed by the caller
- Create, transfer, and mutate Sui objects
- Emit events

```typescript
// Correct integration sequence — always this order, never reversed
async function publishContent(file: Buffer): Promise<string> {
  // 1. Off-chain: hash + upload
  const hash     = crypto.createHash('sha256').update(file).digest('hex');
  const { blobObject } = await walrusClient.store(file, { epochs: 10, signer });
  const endEpoch = blobObject.storage.end_epoch;

  // 2. On-chain: register (contract validates, doesn't upload)
  const tx = new Transaction();
  tx.moveCall({
    target: `${PACKAGE_ID}::content::register`,
    arguments: [
      tx.object(blobObject.id),                           // Blob object ref
      tx.pure.vector('u8', Array.from(Buffer.from(hash, 'hex'))),      // sha256 bytes
      tx.pure.u64(endEpoch),                                  // epoch from Walrus, not clock
      tx.object('0x6'),                                   // Clock for timestamp_ms only
    ],
  });
  const result = await client.signAndExecuteTransaction({ signer, transaction: tx });
  return result.objectChanges?.find(c => c.type === 'created')?.objectId!;
}
```

---

## Epoch Source — Definitive Specification

The only valid sources of Walrus epoch numbers, in priority order:

```typescript
// Source 1 (preferred): read from Walrus system object on Sui
// System object ID is network-specific — fetch from docs.wal.app/developer-guide/sui-struct
const WALRUS_SYSTEM_OBJECT_ID = '0x...';

const sysObj = await suiClient.getObject({
  id: WALRUS_SYSTEM_OBJECT_ID,
  options: { showContent: true },
});
const currentEpoch: number    = sysObj.data?.content?.fields?.current_epoch;
const epochDurationMs: number = sysObj.data?.content?.fields?.epoch_duration_ms;

// Source 2: read from Blob object fields after store()
const { blobObject } = await walrusClient.store(data, { epochs: 5, signer });
const certifiedEpoch: number = blobObject.certified_epoch;
const endEpoch: number       = blobObject.storage.end_epoch;

// Source 3: Walrus CLI
// walrus info                  → prints current epoch
// walrus blob-status <BLOB_ID> → prints certified_epoch + end_epoch
```

Pass `end_epoch` as a `u64` parameter into Move functions. Never compute it inside contracts.

```move
// ONLY valid epoch usage inside Move contracts:
public entry fun register(
    blob: &Blob,
    end_epoch: u64,          // caller reads this off-chain, passes it in
    ctx: &mut TxContext,
) {
    let certified = blob.certified_epoch();  // valid — comes from Blob object
    assert!(certified > 0, errors::EBlobNotCertified);
    assert!(end_epoch > certified, errors::EInvalidEpoch);
}
```

---

<!-- ═══════════════════════════════════════════════════ -->
