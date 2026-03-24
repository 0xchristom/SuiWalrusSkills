---
name: walrus
description: Walrus decentralized blob storage. Identity prerequisite guard, CLI commands, HTTP API, TypeScript SDK (writeBlob/writeFiles vs store), blob_id vs blobObject.id distinction, deletable flag, blob deletion, certification guarantee, cost estimation, Walrus Sites deployment.
---

<!-- MODULE: walrus.md                                  -->
<!-- ═══════════════════════════════════════════════════ -->

> Run the pre-flight check in `deploy.md` before any command in this file. Tools must be installed and both SUI + WAL balances funded before proceeding.

# Walrus — Decentralized Blob Storage

Walrus is a decentralized blob storage layer built on Sui. It stores any binary data — files, JSON, images, model weights — using the **RedStuff 2D erasure coding algorithm**. 1,000 logical shards, Byzantine Fault Tolerant — an adversary must compromise >1/3 of the total staked storage committee weight to corrupt a certified blob. 4.5x replication factor vs 25x for full-replication protocols.

---

## Core Concepts

| Concept | Detail |
|---|---|
| **Blob** | Any binary data stored on Walrus |
| **blob_id** | Content-addressed identifier — same bytes always produce the same ID |
| **Epoch** | Exactly 2 weeks on mainnet. Storage is paid per epoch. Max prepaid: 52 epochs (2 years) |
| **Certified** | A blob is certified when >2f+1 storage nodes have cryptographically signed the Merkle root commitments of their slivers — absolute guarantee of availability and retrievability |
| **WAL token** | Token used to pay for storage |
| **Publisher** | Write endpoint — HTTP PUT to store blobs |
| **Aggregator** | Read endpoint — HTTP GET to fetch blobs |
| **deletable** | A flag set at upload time. If `true`, blob can be explicitly deleted before end_epoch. If `false` (default), mathematically enforced immutability — cannot be deleted under any circumstances |

**Critical:** `blob stored` ≠ `blob certified`. Always check `certified_epoch > 0` before trusting a blob.

**Critical:** Publishers and Aggregators are separate. Write-only vs read-only. Never mix them.

**Critical:** All blobs are **public by default**. Any actor with the `blob_id` can fetch the full contents. Encrypt client-side before uploading sensitive data.

**Critical:** When `end_epoch` is reached, storage nodes purge the slivers — **irreversible data decay**. No grace period. Run a renewal watchdog. See `ops.md` and `renewal.md`.

---

## Identity Prerequisite

> Every `walrus` CLI command is a Sui transaction. The CLI reads your Sui wallet to sign and pay.

```bash
sui client active-env      # Must print: testnet (or mainnet — match your intent)
sui client active-address  # Must print: 0x...
sui client balance         # Must show WAL > 0 AND SUI > 0
```

If WAL balance is zero on testnet:
```bash
walrus get-wal --amount 500000000   # Converts 0.5 SUI → 0.5 WAL (1:1 on testnet)
```

---

## Walrus CLI

```bash
# Store a file (pay for 5 epochs ≈ 10 weeks)
walrus store myfile.json --epochs 5

# Store and get structured JSON output
walrus store myfile.json --epochs 5 --json

# Read a blob by ID to stdout
walrus read <BLOB_ID>

# Read a blob and save to file
walrus read <BLOB_ID> --out recovered.json

# Check blob status (certified / invalid / nonexistent + end_epoch)
walrus blob-status <BLOB_ID>

# Get current Walrus epoch info
walrus info

# Extend a blob's storage by 10 more epochs
walrus extend <BLOB_ID> --epochs 10
```

---

## HTTP API

### Upload (Publisher)

```bash
# PUT /v1/blobs — testnet
curl -X PUT "https://publisher.walrus-testnet.walrus.space/v1/store?epochs=5" \
  --upload-file myfile.json

# PUT /v1/blobs — mainnet
curl -X PUT "https://publisher.walrus.space/v1/store?epochs=5" \
  --upload-file myfile.json
```

**HTTP response codes:**
- `200 OK` — successful storage commitment
- `413 Payload Too Large` — payload exceeds node buffering capacity; reduce file size
- `429 Too Many Requests` — rate limit hit; use exponential backoff retry

Response body:
```json
{
  "newlyCreated": {
    "blobObject": {
      "id": "0xBLOB_OBJECT_ID",
      "blobId": "BLOB_ID_STRING",
      "storage": { "endEpoch": 42 }
    }
  }
}
```

### Read (Aggregator)

```bash
curl "https://aggregator.walrus-testnet.walrus.space/v1/<BLOB_ID>"   # testnet
curl "https://aggregator.walrus.space/v1/<BLOB_ID>"                   # mainnet
```

Returns raw blob bytes. No authentication required.

---

## TypeScript SDK — `writeBlob` and `writeFiles`

The current `@mysten/walrus` SDK uses `writeBlob()` for single raw blobs and `writeFiles()` for multiple files. The CLI command `walrus store` is separate from the SDK methods.

```bash
npm install @mysten/sui @mysten/walrus
```

### `writeBlob` — single raw blob

```typescript
import { SuiClient }      from '@mysten/sui/client';
import { WalrusClient }   from '@mysten/walrus';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';

const suiClient    = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });
const walrusClient = new WalrusClient({ network: 'mainnet', suiClient });
const keypair      = Ed25519Keypair.fromSecretKey(process.env.SUI_PRIVATE_KEY!);

const fileBuffer = fs.readFileSync('./myfile.json');

const result = await walrusClient.writeBlob({
  blob: fileBuffer,
  epochs: 5,          // number of epochs to store (1 epoch = 2 weeks; max 52)
  deletable: false,   // false = immutable (default); true = can delete before end_epoch
  signer: keypair,    // funds the write and storage execution fees
});

const blobId       = result.blobId;        // Walrus content-addressed ID
const blobObjectId = result.blobObject.id; // Sui Object ID — pass this to Move contracts
const endEpoch     = result.blobObject.storage.endEpoch;
```

### `writeFiles` — multiple files

```typescript
const result = await walrusClient.writeFiles({
  files: [file1, file2],
  epochs: 3,
  deletable: true,   // true = can explicitly delete before end_epoch, recovers storage rebate
  signer: keypair,
});
```

### The `deletable` flag — choose deliberately

This flag is **permanent and irrevocable** — it cannot be changed after upload.

```typescript
// deletable: false (default) — mathematically enforced immutability
// The blob cannot be deleted under any circumstances.
// It will only disappear via natural epoch expiry.
const immutableResult = await walrusClient.writeBlob({
  blob: fileBuffer, epochs: 52, deletable: false, signer: keypair,
});

// deletable: true — explicit deletion available before end_epoch
// Recovering minor storage rebates is possible.
const deletableResult = await walrusClient.writeBlob({
  blob: fileBuffer, epochs: 5, deletable: true, signer: keypair,
});
```

### Read a blob

```typescript
const data = await walrusClient.readBlob({ blobId });
// Returns: Uint8Array of the full blob bytes
```

### Cost estimation

```typescript
// Option A: Walrus SDK
const pricePerUnit = await walrusClient.storagePricePerUnit();
const cost = pricePerUnit * Math.ceil(sizeBytes / 1024) * epochs;

// Option B: Walrus system object (network-specific ID — get from docs.wal.app)
const sysObj = await suiClient.getObject({
  id: WALRUS_SYSTEM_OBJECT_ID,
  options: { showContent: true },
});
const pricePerUnit = sysObj.data?.content?.fields?.storage_price_per_unit_size;
```

---

## blob_id vs blobObject.id

These are two different things. AI agents confuse them constantly.

| | `blobId` | `blobObject.id` |
|---|---|---|
| **Type** | Content-addressed string (Walrus identifier) | Sui Object ID (on-chain) |
| **Use** | Fetch data from Walrus aggregator | Pass to Move contracts as `&Blob` |
| **Used in** | HTTP GET `/v1/<blobId>` | `tx.object(blobObject.id)` in PTBs |
| **Stored in Move** | `blob_id: vector<u8>` field | `blob_object_id: ID` field |

Move contracts receive the **Blob Sui object** and call methods on it (`blob.certified_epoch()`, `blob.size()`, `blob.blob_id()`). They do not receive the raw `blobId` string directly.

---

## What Walrus Cannot Do

- **No partial reads** — always fetches the entire blob
- **No server-side encryption** — encrypt before upload if data is sensitive
- **No metadata queries** — no "find all blobs uploaded by address X"
- **No on-chain execution** — Move contracts cannot call Walrus HTTP APIs; they only receive Blob objects that already exist on Sui
- **No permanent storage** — storage expires after paid epochs; max 52 epochs (2 years) per payment; renew or lose data permanently
- **No deletion if deletable: false** — immutability is mathematically enforced at the protocol level

---

## Network Reference

| | Testnet | Mainnet |
|---|---|---|
| Publisher | `publisher.walrus-testnet.walrus.space` | `publisher.walrus.space` |
| Aggregator | `aggregator.walrus-testnet.walrus.space` | `aggregator.walrus.space` |
| SUI faucet | `https://faucet.sui.io` (choose Testnet) | Buy on exchange |
| Get WAL | `walrus get-wal --amount 500000000` (1:1 SUI→WAL on testnet) | Buy WAL on DEX |
| Epoch duration | Exactly 2 weeks | Exactly 2 weeks |
| Max epochs per payment | 52 (2 years) | 52 (2 years) |

---

## Walrus Sites

> A Walrus Site is a Sui object you own — not a file upload. `site-builder publish` executes a Sui transaction. You need a funded address.

**Next.js configuration for static export (required for Walrus Sites):**

```typescript
// next.config.ts
const isStaticExport = process.env.STATIC_EXPORT === 'true';

const nextConfig = {
  ...(isStaticExport && {
    output: 'export',
    trailingSlash: true,           // CRITICAL — without this, all routes except / return 404
    images: { unoptimized: true }, // next/image doesn't work in static export
  }),
};
export default nextConfig;
```

**Build and deploy:**

```bash
# Build as static export
STATIC_EXPORT=true NEXT_PUBLIC_NETWORK=mainnet npm run build

# Deploy (first publish — creates Site object)
site-builder publish ./out --epochs 52 --context mainnet
# Output: Site object created at: 0xSITE_OBJECT_ID  ← save this

# Verify the Site object is owned by your address
sui client object 0xSITE_OBJECT_ID

# Update existing site (reuses same object)
site-builder update 0xSITE_OBJECT_ID ./out --context mainnet
```

Access at `https://<SITE_OBJECT_ID>.wal.app` or `https://yourname.wal.app` with SuiNS.

**Walrus Sites limitations:**
- No Server-Side Rendering (SSR)
- No dynamic API routes
- No runtime environment variable injection
- All configuration must be baked in at build time
- `trailingSlash: true` is non-negotiable — nested routes 404 without it

---

<!-- ═══════════════════════════════════════════════════ -->
