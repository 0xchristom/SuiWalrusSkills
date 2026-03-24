---
name: ptb
description: Programmable Transaction Blocks. PTB fundamentals, canonical argument order, full TypeScript example, and Move call primitives reference.
---

<!-- MODULE: ptb.md                                     -->
<!-- ═══════════════════════════════════════════════════ -->

# PTB — Programmable Transaction Blocks

PTBs are Sui's biggest architectural advantage over EVM. One signed transaction can execute up to **1,024 Move function calls atomically** — if any step fails, the entire PTB reverts. No multi-step coordination, no partial state.

---

## Why PTBs Matter for Walrus Apps

Without PTBs:
```
Tx 1: walrus.store() → pays WAL, creates Blob
Tx 2: register(blobObjectId) → may fail → Blob paid for, Content never created
```

With a PTB:
```
walrus.store()  ← HTTP (before PTB, off-chain)
PTB {
  register(blob_object)     ← validates blob, creates Content
  pay_fee(coin)             ← splits from gas
  add_to_registry(content)  ← shared registry update
  transfer(content, user)   ← ownership transfer
}
← if any step fails, ALL revert atomically
```

**Rule:** Any flow with more than one state change must use a PTB.

---

## Canonical PTB Order

```
1. walrusClient.store()           ← HTTP, before PTB construction
2. PTB {
     register(blob_object_id)     ← validates blob, creates Content
     pay_fee(coin)                ← split from tx.gas
     add_to_registry(content)     ← shared registry update
     transfer(content, user)      ← ownership transfer
     [events emitted automatically inside Move functions]
   }
```

---

## Full Example: Upload + Register + Pay

```typescript
import { Transaction }    from '@mysten/sui/transactions';
import { SuiClient }      from '@mysten/sui/client';
import { WalrusClient }   from '@mysten/walrus';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';

const PACKAGE_ID  = '0x...';  // your deployed package
const CLOCK_ID    = '0x6';    // Sui Clock — always 0x6
const REGISTRY_ID = '0x...';  // your shared ContentRegistry object

async function uploadAndRegister(fileBuffer: Buffer) {
  // ── Step 1: Upload blob to Walrus (off-chain, before PTB) ────────
  // walrus.store() is an HTTP call, NOT a Sui transaction.
  // It creates a Blob object on Sui owned by the signer.
  // Do this first, then build the PTB with the resulting blobObjectId.
  const { blobId, blobObject } = await walrusClient.store(fileBuffer, {
    epochs: 5,
    signer: keypair,
  });
  const blobObjectId = blobObject.id;
  const endEpoch     = blobObject.storage.end_epoch;

  // ── Step 2: Build PTB ────────────────────────────────────────────
  const tx = new Transaction();

  // Split a payment coin from gas (e.g. 0.01 SUI registration fee)
  const [paymentCoin] = tx.splitCoins(tx.gas, [tx.pure.u64(10_000_000)]); // 0.01 SUI in MIST

  // Call 1: register the blob in your contract
  // Output (contentObj) is a Move object that can be chained into the next call
  const [contentObj] = tx.moveCall({
    target: `${PACKAGE_ID}::content::register`,
    arguments: [
      tx.object(blobObjectId),    // Blob Sui object — NOT the raw blobId string
      tx.object(REGISTRY_ID),     // shared ContentRegistry
      tx.pure.u64(endEpoch),          // end_epoch from blobObject, not derived from clock
      tx.object(CLOCK_ID),        // Sui Clock for timestamp_ms only
    ],
  });

  // Call 2: pay registration fee — uses contentObj output from Call 1
  tx.moveCall({
    target: `${PACKAGE_ID}::content::pay_registration_fee`,
    arguments: [contentObj, paymentCoin],
  });

  // Call 3: transfer the Content object to the user's wallet
  tx.transferObjects(
    [contentObj],
    tx.pure.address(await keypair.getPublicKey().toSuiAddress())
  );

  // ── Step 3: Execute atomically ───────────────────────────────────
  const result = await client.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
    options: { showEvents: true, showObjectChanges: true, showEffects: true },
  });

  // Always check status — don't trust absence of thrown error alone
  if (result.effects?.status?.status !== 'success') {
    throw new Error(`PTB failed: ${result.effects?.status?.error}`);
  }

  return {
    blobId,
    contentObjectId: result.objectChanges?.find(c => c.type === 'created')?.objectId,
    events: result.events,
  };
}
```

---

## PTB Primitives Reference

```typescript
const tx = new Transaction();

// Pass an object by reference or value
tx.object(objectId)                    // by reference (most common)

// Pass a primitive value
tx.pure.u64(value)                     // typed: tx.pure.u64(), tx.pure.address(), tx.pure.vector('u8', ...)

// Pass a vector of values
tx.pure.vector('u8', [1, 2, 3])

// Split coins from gas object
const [coin] = tx.splitCoins(tx.gas, [tx.pure.u64(amount_in_mist)]);

// Chain outputs between calls
const [outputObj] = tx.moveCall({ target, arguments });
tx.moveCall({ target: other, arguments: [outputObj, ...] }); // use output

// Transfer objects to an address
tx.transferObjects([obj1, obj2], tx.pure.address(recipientAddress));

// Merge coins
tx.mergeCoins(targetCoin, [sourceCoin1, sourceCoin2]);
```

---

## Key PTB Rules

1. **Walrus `store()` is off-chain HTTP** — do it before building the PTB, never inside it
2. **Output of one `moveCall` can be input to the next** — this is PTB's power
3. **`tx.pure.<type>()` for primitives, `tx.object()` for object IDs** — never mix them. Use `tx.pure.u64()`, `tx.pure.address()`, `tx.pure.bool()`, `tx.pure.vector('u8', ...)` — not bare `tx.pure()`
4. **`tx.splitCoins(tx.gas, ...)` for payment** — never hardcode a gas object ID
5. **Always check `effects.status.status === 'success'`** — don't rely on exception absence alone
6. **If any call inside the PTB fails, all revert atomically** — design for this

---

## Common PTB Mistakes

| Mistake | Fix |
|---|---|
| Calling `walrus.store()` inside the PTB | Move it before PTB construction — it's HTTP |
| Using bare `tx.pure(value)` without type | Use `tx.pure.u64()`, `tx.pure.address()`, `tx.pure.bool()`, `tx.pure.vector('u8', ...)` |
| Using `tx.pure(objectId)` for objects | Use `tx.object(objectId)` for Sui objects |
| Ignoring `effects.status` | Always check `effects.status.status === 'success'` |
| Building separate txs for register + pay | Combine in one PTB for atomicity |
| Hardcoding object IDs as `tx.pure` strings | Wrap with `tx.object()` |

---

<!-- ═══════════════════════════════════════════════════ -->
