---
name: renewal
description: Blob lifecycle, expiration, and storage renewal. RenewCap pattern, TypeScript renewal job, four renewal strategies, and lifecycle state machine.
---

<!-- MODULE: renewal.md                                 -->
<!-- ═══════════════════════════════════════════════════ -->

# Renewal — Blob Lifecycle, Expiration & Storage Management

Walrus storage expires after the paid epochs (~2 weeks each). Build renewal into every app that holds long-lived data. **Never assume blobs last forever.**

---

## Blob Lifecycle States

Every Content object must track one of these states:

| State | Meaning | Action |
|---|---|---|
| `ACTIVE (0)` | Storage paid, blob available | Normal operation |
| `EXPIRED (1)` | `end_epoch` passed; nodes may have deleted data | Block value operations; prompt renewal |
| `DELETED (2)` | Owner explicitly destroyed the Content object | Terminal; object no longer exists |

```move
const STATUS_ACTIVE:   u8 = 0;
const STATUS_EXPIRED:  u8 = 1;
const STATUS_DELETED:  u8 = 2;
```

---

## Content Struct with Lifecycle Fields

```move
struct Content has key, store {
    id: UID,
    blob_id: vector<u8>,
    blob_object_id: ID,
    blob_hash: vector<u8>,
    blob_size: u64,
    owner: address,
    created_epoch: u64,
    end_epoch: u64,          // ← must store this at registration time
    renewal_count: u64,
    status: u8,              // STATUS_ACTIVE | STATUS_EXPIRED | STATUS_DELETED
}
```

---

## Mark Expired (Move)

```move
// NOT permissionless — permissionless mark_expired enables expiration griefing:
// an attacker could call it on active content before storage actually expires.
public entry fun mark_expired(
    content: &mut Content,
    current_epoch: u64,           // pass from off-chain Walrus system object
    ctx: &TxContext,
) {
    // Allow owner OR anyone who proves epoch > end_epoch
    let is_owner         = tx_context::sender(ctx) == content.owner;
    let is_expired_by_epoch = current_epoch > content.end_epoch;
    assert!(is_owner || is_expired_by_epoch, ENotOwner);
    assert!(content.status == STATUS_ACTIVE, EAlreadyInactive);

    content.status = STATUS_EXPIRED;
    event::emit(ContentExpired {
        content_id: object::uid_to_inner(&content.id),
        blob_id: content.blob_id,
        expired_epoch: current_epoch,
    });
}

// Gate high-value operations on active status
public fun assert_active(content: &Content) {
    assert!(content.status == STATUS_ACTIVE, EContentNotActive);
}
```

**Rule:** Any operation that unlocks value (NFT mint, payment release, access grant) must call `assert_active(content)` before proceeding.

---

## Renewal Capability Pattern

Renewal requires its own capability to allow delegation to backend services without granting full admin rights.

```move
/// Issued to the address or service responsible for automated renewal.
/// Separate from AdminCap — renewal agent cannot delete content or change ownership.
struct RenewCap has key, store {
    id: UID,
    target_content_id: ID,     // scoped to one Content object
}

struct ContentRenewed has copy, drop {
    content_id: ID,
    old_end_epoch: u64,
    new_end_epoch: u64,
    renewal_count: u64,
    renewed_by: address,
}

public entry fun renew(
    _cap: &RenewCap,
    content: &mut Content,
    new_end_epoch: u64,        // read from Walrus system object off-chain
    ctx: &TxContext,
) {
    assert!(content.status == STATUS_ACTIVE, EContentNotActive);
    assert!(new_end_epoch > content.end_epoch, EInvalidEpoch);

    let old = content.end_epoch;
    content.end_epoch     = new_end_epoch;
    content.renewal_count = content.renewal_count + 1;

    event::emit(ContentRenewed {
        content_id: object::uid_to_inner(&content.id),
        old_end_epoch: old,
        new_end_epoch,
        renewal_count: content.renewal_count,
        renewed_by: tx_context::sender(ctx),
    });
}

/// Owner delegates renewal rights to a backend service
public entry fun issue_renew_cap(
    content: &Content,
    recipient: address,
    ctx: &mut TxContext,
) {
    assert!(tx_context::sender(ctx) == content.owner, ENotOwner);
    transfer::transfer(
        RenewCap { id: object::new(ctx), target_content_id: object::id(content) },
        recipient,
    );
}
```

---

## TypeScript Renewal Job

```typescript
const WALRUS_SYSTEM_OBJECT_ID = '0x...'; // from docs.wal.app — network-specific

async function getCurrentEpoch(): Promise<number> {
  const sysObj = await suiClient.getObject({
    id: WALRUS_SYSTEM_OBJECT_ID,
    options: { showContent: true },
  });
  return sysObj.data?.content?.fields?.current_epoch as number;
}

async function checkAndRenew(blobObjectId: string, blobId: string, contentObjectId: string) {
  const blob = await suiClient.getObject({
    id: blobObjectId,
    options: { showContent: true },
  });
  const endEpoch     = blob.data?.content?.fields?.storage?.fields?.end_epoch as number;
  const currentEpoch = await getCurrentEpoch();

  // Renew if within 2 epochs of expiry
  if (endEpoch - currentEpoch <= 2) {
    console.log(`Renewing blob ${blobId} — expires epoch ${endEpoch}, now ${currentEpoch}`);

    // Step 1: Extend storage on Walrus
    const newEndEpoch = await walrusClient.extend(blobId, {
      additionalEpochs: 10,
      signer: keypair,
    });

    // Step 2: Update Content object on Sui via PTB
    const tx = new Transaction();
    tx.moveCall({
      target: `${PACKAGE_ID}::content::renew`,
      arguments: [
        tx.object(RENEW_CAP_ID),
        tx.object(contentObjectId),
        tx.pure.u64(newEndEpoch),
      ],
    });

    const result = await client.signAndExecuteTransaction({ signer: keypair, transaction: tx });
    if (result.effects?.status?.status !== 'success') {
      throw new Error('Renewal transaction failed');
    }
  }
}

// Run as a cron job or background worker
setInterval(async () => {
  for (const { blobObjectId, blobId, contentObjectId } of trackedContent) {
    await checkAndRenew(blobObjectId, blobId, contentObjectId).catch(console.error);
  }
}, 60 * 60 * 1000); // check hourly
```

---

## CLI Renewal

```bash
# Extend a specific blob by 10 more epochs
walrus extend <BLOB_ID> --epochs 10

# Check current status and end_epoch
walrus blob-status <BLOB_ID>
# Output: status: "certified" | "invalid" | "nonexistent"
#         end_epoch: 42  ← when storage expires
```

---

## Renewal Strategies

Choose one per application. Document your choice in the codebase.

| Strategy | Implementation | Best for |
|---|---|---|
| **Manual** | Owner calls `extend()` when prompted by UI | Simple apps, user-owned content |
| **Automated** | Off-chain service monitors `end_epoch`; calls `walrus extend` + `record_renewal()` 2 epochs before expiry | Production apps, long-lived data |
| **Prepaid reserve** | `renewal_budget_mist` funded at registration; contract releases payment to renewal service | Autonomous systems, AI agents |
| **Decay** | Content intentionally expires; `mark_expired()` is the terminal state | Temporary content, events, ephemeral data |

### Renewal budget field

```move
struct Content has key, store {
    // ... other fields ...
    end_epoch: u64,
    renewal_count: u64,
    renewal_budget_mist: u64,  // WAL/SUI reserve for automated renewal; 0 = manual only
    status: u8,
}
```

Minimum reserve: `cost_per_epoch × epochs_per_renewal × 2` (safety buffer).

---

## Storage Budget Object

For apps managing many blobs, track renewal reserves explicitly:

```move
struct StorageBudget has key {
    id: UID,
    owner: address,
    reserve_mist: u64,           // SUI held for future renewals
    tracked_blobs: u64,          // count of active blobs
    next_expiring_epoch: u64,    // earliest end_epoch across all tracked content
}
```

---

<!-- ═══════════════════════════════════════════════════ -->
