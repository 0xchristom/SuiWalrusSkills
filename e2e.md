---
name: e2e
description: Full end-to-end example: upload blob to Walrus, register on Sui, verify certification, read back. Canonical skeleton for all content-registration dApps.
---

<!-- MODULE: e2e.md                                     -->
<!-- ═══════════════════════════════════════════════════ -->

# E2E — Upload → Register → Verify → Access

The canonical Walrus + Sui pattern. Build every content-registration app from this skeleton.

---

## The Flow

```
1. Upload file to Walrus (HTTP) → blobObjectId returned
2. Call Move contract register(blob_object) → Content Sui object created, owned by user
3. Anyone reads blob_id from the Content object
4. Fetch blob data from Walrus aggregator using blob_id
5. Owner can extend storage (renewal) or delete the Content object
```

**Key rule:** Walrus `store()` is an HTTP call, not a Sui transaction. It happens **before** the PTB. The PTB then registers the blob object that was already created on Sui.

---

## Step 1 — Upload Blob (`scripts/upload.ts`)

```typescript
import { WalrusClient } from '@mysten/walrus';
import { SuiClient }    from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import * as fs from 'fs';
import * as crypto from 'crypto';

const suiClient    = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });
const walrusClient = new WalrusClient({ network: 'mainnet', suiClient });
const keypair      = Ed25519Keypair.fromSecretKey(process.env.SUI_PRIVATE_KEY!);

const fileBuffer = fs.readFileSync('./myfile.json');

// App-level size guard — Walrus has no protocol size limit (RedStuff handles any size)
const MAX_APP_BLOB_BYTES = 10_485_760; // 10 MB — your business rule
if (fileBuffer.length > MAX_APP_BLOB_BYTES) throw new Error('File exceeds app size limit');

// Compute hash before upload — store on-chain for integrity verification
const sha256 = crypto.createHash('sha256').update(fileBuffer).digest('hex');

// Upload to Walrus
const { blobId, blobObject } = await walrusClient.store(fileBuffer, {
  epochs: 5,
  signer: keypair,
});

console.log('blob_id:', blobId);
console.log('blob_object_id:', blobObject.id);   // ← pass THIS to Move
console.log('sha256:', sha256);
console.log('end_epoch:', blobObject.storage.end_epoch);
```

**Important:** The `blobObject.id` is the Sui Object ID of the `Blob` object on-chain. Pass this to your Move contract — not the raw `blobId` string. The contract receives the object and reads certified status, size, and blob_id directly from it.

---

## Step 2 — Move Contract (`sources/content.move`)

```move
module myapp::content {
    use sui::object::{Self, UID, ID};
    use sui::transfer;
    use sui::tx_context::{Self, TxContext};
    use sui::clock::{Self, Clock};
    use sui::event;
    use walrus::blob::Blob;

    // ─── Error codes ──────────────────────────────────────────────
    const EBlobNotCertified: u64 = 1;
    const EBlobEmpty:        u64 = 3;
    const EBlobTooLarge:     u64 = 4;
    const EInvalidBlobHash:  u64 = 5;
    const ENotOwner:         u64 = 10;

    // ─── App-level blob size limit (NOT a Walrus protocol limit) ──
    const MAX_APP_BLOB_SIZE: u64 = 10_485_760; // 10 MB — set to your policy

    // ─── Capability ───────────────────────────────────────────────
    struct AdminCap has key { id: UID }

    // ─── Data struct ──────────────────────────────────────────────
    struct Content has key, store {
        id: UID,
        blob_id: vector<u8>,         // Walrus blob identifier
        blob_object_id: ID,          // Sui Object ID of the Blob (use ID, not address)
        blob_hash: vector<u8>,       // sha256, stored for integrity verification
        blob_size: u64,
        owner: address,
        created_epoch: u64,          // Walrus certified_epoch at registration
        end_epoch: u64,              // when Walrus storage expires
        status: u8,
    }

    // ─── Events ───────────────────────────────────────────────────
    struct ContentRegistered has copy, drop {
        content_id: ID,
        blob_id: vector<u8>,
        owner: address,
        created_epoch: u64,
        end_epoch: u64,
        timestamp_ms: u64,
    }

    struct ContentDeleted has copy, drop {
        content_id: ID,
        owner: address,
    }

    // ─── Init ─────────────────────────────────────────────────────
    fun init(ctx: &mut TxContext) {
        transfer::transfer(
            AdminCap { id: object::new(ctx) },
            tx_context::sender(ctx)
        );
    }

    #[test_only]
    public fun init_for_testing(ctx: &mut TxContext) { init(ctx) }

    // ─── Register ─────────────────────────────────────────────────
    /// Register a Walrus blob as owned Content on Sui.
    /// blob:      the Blob object returned after walrusClient.store()
    /// blob_hash: sha256 of raw bytes, computed off-chain before upload
    /// end_epoch: from blobObject.storage.end_epoch, read off-chain
    /// clock:     always pass Sui's shared Clock object (0x6)
    public entry fun register(
        blob: &Blob,
        blob_hash: vector<u8>,
        end_epoch: u64,
        clock: &Clock,
        ctx: &mut TxContext,
    ) {
        // Blob must be certified — storage nodes confirmed it exists
        assert!(blob.certified_epoch() > 0, EBlobNotCertified);

        // Size validation — app-level spam guard, not a Walrus protocol limit
        let size = blob.size();
        assert!(size > 0, EBlobEmpty);
        assert!(size <= MAX_APP_BLOB_SIZE, EBlobTooLarge);

        // Hash must be 32 bytes (sha256 output)
        assert!(vector::length(&blob_hash) == 32, EInvalidBlobHash);

        let sender     = tx_context::sender(ctx);
        let content_uid = object::new(ctx);
        let content_id  = object::uid_to_inner(&content_uid);

        let content = Content {
            id: content_uid,
            blob_id: blob.blob_id(),
            blob_object_id: object::id(blob),   // ID type, not address
            blob_hash,
            blob_size: size,
            owner: sender,
            created_epoch: blob.certified_epoch(),
            end_epoch,
            status: 0, // STATUS_ACTIVE
        };

        transfer::transfer(content, sender);

        event::emit(ContentRegistered {
            content_id,
            blob_id: blob.blob_id(),
            owner: sender,
            created_epoch: blob.certified_epoch(),
            end_epoch,
            timestamp_ms: clock::timestamp_ms(clock),
        });
    }

    /// Delete content — Move's ownership system ensures only the owner can call this
    public entry fun delete(content: Content, ctx: &mut TxContext) {
        let Content {
            id, blob_id: _, blob_object_id: _, blob_hash: _,
            blob_size: _, owner: _, created_epoch: _, end_epoch: _, status: _
        } = content;

        event::emit(ContentDeleted {
            content_id: object::uid_to_inner(&id),
            owner: tx_context::sender(ctx),
        });

        object::delete(id);
    }

    /// Admin-only delete (e.g. DMCA compliance)
    public entry fun admin_delete(_cap: &AdminCap, content: Content) {
        let Content {
            id, blob_id: _, blob_object_id: _, blob_hash: _,
            blob_size: _, owner: _, created_epoch: _, end_epoch: _, status: _
        } = content;
        object::delete(id);
    }

    // ─── Accessors ────────────────────────────────────────────────
    public fun get_blob_id(c: &Content): vector<u8>  { c.blob_id }
    public fun get_owner(c: &Content):   address      { c.owner }
    public fun get_size(c: &Content):    u64           { c.blob_size }
    public fun get_end_epoch(c: &Content): u64         { c.end_epoch }
}
```

---

## Step 3 — Call Contract from TypeScript (`scripts/register.ts`)

```typescript
import { Transaction }    from '@mysten/sui/transactions';
import { SuiClient }      from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';
import * as crypto from 'crypto';
import * as fs from 'fs';

const PACKAGE_ID = '0x...';   // from `sui client publish` output
const CLOCK_ID   = '0x6';     // always 0x6 on all Sui networks

const client  = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });
const keypair = Ed25519Keypair.fromSecretKey(process.env.SUI_PRIVATE_KEY!);

async function registerContent(
  blobObjectId: string,
  sha256Hex: string,
  endEpoch: number,
) {
  const tx = new Transaction();

  tx.moveCall({
    target: `${PACKAGE_ID}::content::register`,
    arguments: [
      tx.object(blobObjectId),                          // Blob Sui object
      tx.pure.vector('u8', Array.from(Buffer.from(sha256Hex, 'hex'))), // sha256 as vector<u8>
      tx.pure.u64(endEpoch),                                // end_epoch u64
      tx.object(CLOCK_ID),                              // Clock shared object
    ],
  });

  const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
    options: { showEvents: true, showObjectChanges: true },
  });

  if (result.effects?.status?.status !== 'success') {
    throw new Error(`Transaction failed: ${result.effects?.status?.error}`);
  }

  // Find the created Content object
  const created = result.objectChanges?.find(c => c.type === 'created');
  console.log('Content object created:', created?.objectId);

  const event = result.events?.find(e => e.type.includes('ContentRegistered'));
  console.log('Event:', event?.parsedJson);

  return created?.objectId;
}
```

---

## Step 4 — Read the Blob (`frontend/app.ts`)

```typescript
import { SuiClient } from '@mysten/sui/client';

const suiClient = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });

async function fetchContent(contentObjectId: string) {
  // 1. Get Content object from Sui
  const content = await suiClient.getObject({
    id: contentObjectId,
    options: { showContent: true },
  });

  const fields   = content.data?.content?.fields;
  const blobId   = fields?.blob_id;
  const onChainHash = fields?.blob_hash;

  // 2. Fetch actual data from Walrus aggregator
  const response = await fetch(`https://aggregator.walrus.space/v1/${blobId}`);
  const bytes    = await response.arrayBuffer();

  // 3. Verify integrity against on-chain hash
  const hash = crypto.createHash('sha256').update(Buffer.from(bytes)).digest('hex');
  const expectedHex = Buffer.from(onChainHash).toString('hex');
  if (hash !== expectedHex) throw new Error('Integrity check failed — blob may be corrupted');

  return bytes;
}
```

---

## Complete Atomic Version (Upload + Register in one PTB)

For production, combine upload and registration atomically. See [`../ptb/SKILL.md`](../ptb/SKILL.md) for the full PTB example that chains `store() → register() → pay() → transfer()` in one atomic transaction.

---

<!-- ═══════════════════════════════════════════════════ -->
