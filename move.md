---
name: move
description: Sui Move language fundamentals. Objects, ownership, abilities, entry vs public functions, Table vs vector, events, object deletion, and init() pattern.
---

<!-- MODULE: move.md                                    -->
<!-- ═══════════════════════════════════════════════════ -->

# Move — The Sui Move Language

This is not Solidity. Do not write Solidity in Move syntax.

---

## Objects and Ownership

Every asset on Sui is an object with:
- A globally unique `UID` (created with `sui::object::new(ctx)`)
- An **owner**: either an address (owned), shared (`transfer::share_object`), or immutable (`transfer::freeze_object`)

```move
module myapp::example {
    use sui::object::{Self, UID};
    use sui::transfer;
    use sui::tx_context::TxContext;

    struct MyAsset has key, store {
        id: UID,
        value: u64,
    }

    public fun create(value: u64, ctx: &mut TxContext): MyAsset {
        MyAsset {
            id: object::new(ctx),
            value,
        }
    }
}
```

---

## Abilities — Get This Right

Every struct must declare its abilities. AI agents commonly get this wrong.

| Ability | Meaning |
|---|---|
| `key` | Can be a top-level Sui object. Requires `id: UID` as the **first field**. |
| `store` | Can be stored inside other objects |
| `copy` | Can be duplicated — use sparingly; **assets must NOT have copy** |
| `drop` | Can be discarded without explicit handling |

**Common mistake:** Adding `copy` to asset structs. Assets should never be copyable.

```move
// CORRECT — an asset that can be owned and stored, but not copied
struct Content has key, store {
    id: UID,
    blob_id: vector<u8>,
    owner: address,
}

// WRONG — copyable asset can be duplicated, violating scarcity
struct BadAsset has key, store, copy {
    id: UID,
    value: u64,
}
```

---

## Entry vs Public Functions

| Function type | Callable from | Use for |
|---|---|---|
| `public fun` | Other Move packages AND PTBs | Composable library functions |
| `entry fun` | PTBs (user transactions) only, not from other packages | Top-level user-facing actions, randomness |
| `public entry fun` | Both — legacy pattern | Avoid; prefer separation of concerns |

```move
// Callable only from user transactions
public entry fun register(blob: &Blob, ctx: &mut TxContext) { ... }

// Callable from other packages and transactions
public fun get_blob_id(content: &Content): vector<u8> { content.blob_id }
```

---

## Module Initializer

The `init` function runs **exactly once** at publish time. Use it to create shared objects or capabilities.

```move
fun init(ctx: &mut TxContext) {
    // AdminCap goes to the deployer
    transfer::transfer(
        AdminCap { id: object::new(ctx) },
        tx_context::sender(ctx)
    );

    // Shared objects created here get their own Object IDs — save them after publishing
    transfer::share_object(ContentRegistry {
        id: object::new(ctx),
        entries: table::new(ctx),
        total_count: 0,
    });
}

// For testing: expose init to test_only modules
#[test_only]
public fun init_for_testing(ctx: &mut TxContext) {
    init(ctx)
}
```

---

## Object Ownership Modes

```move
// Owned by an address — only that address can use it by value
transfer::transfer(my_object, recipient_address);

// Shared — anyone can pass it as a mutable reference; requires consensus
transfer::share_object(my_registry);

// Immutable — anyone can read it; nobody can modify it
transfer::freeze_object(my_config);
```

**Performance rule:** Owned objects are processed in parallel. Shared objects require consensus and are slower. Default to owned unless you need multi-user concurrent access.

---

## Tables vs Vectors

Never use `vector<T>` for collections that grow over time. Use `Table`.

```move
use sui::table::{Self, Table};

// CORRECT — Table scales to millions of entries
struct Registry has key {
    id: UID,
    entries: Table<ID, address>,
    count: u64,
}

// WRONG — vector grows unboundedly inside the object; tx eventually fails
struct BadRegistry has key {
    id: UID,
    entries: vector<address>,   // ← will break at scale
}
```

---

## Dynamic Fields

Use `sui::dynamic_field` for heterogeneous or late-added fields — when you don't know the field shape at struct definition time.

```move
use sui::dynamic_field;

// Add a dynamic field at runtime
dynamic_field::add(&mut collection.id, key, blob_id_bytes);

// Read a dynamic field
let value: vector<u8> = *dynamic_field::borrow(&collection.id, key);

// Remove a dynamic field
let value: vector<u8> = dynamic_field::remove(&mut collection.id, key);
```

**Tradeoff:** Dynamic fields are more flexible but add one level of indirection and slightly more gas. Use static struct fields when the shape is known at compile time.

---

## Object Deletion

You cannot "burn" a Sui object by dropping it. You must destructure it and explicitly delete its UID.

```move
public entry fun delete(content: Content, ctx: &mut TxContext) {
    // Destructure to extract the UID
    let Content { id, blob_id: _, owner: _, created_epoch: _, size_bytes: _ } = content;

    // Emit event before deletion
    event::emit(ContentDeleted {
        content_id: object::uid_to_inner(&id),
        owner: tx_context::sender(ctx),
    });

    // Delete the UID — this removes the object from the Sui object graph
    object::delete(id);
}
```

---

## Object Wrapping

Putting an object inside another struct **wraps** it. A wrapped object cannot be accessed by its Object ID until it is unwrapped.

```move
struct Wrapper has key {
    id: UID,
    inner: MyAsset,   // MyAsset is wrapped — cannot be found by getObject(inner.id)
}
```

Use wrapping when you want to make an object temporarily inaccessible or bundle objects together. Use carefully — wrapped objects are invisible to off-chain tools.

---

## Events

Events are the **only** indexing mechanism. There is no way to enumerate objects. Every meaningful state change must emit an event.

```move
use sui::event;

struct ContentRegistered has copy, drop {
    content_id: ID,
    blob_id: vector<u8>,
    owner: address,
    created_epoch: u64,
}

// Emit inside your function
event::emit(ContentRegistered {
    content_id: object::uid_to_inner(&content.id),
    blob_id: blob.blob_id(),
    owner: sender,
    created_epoch: blob.certified_epoch(),
});
```

Events must have `copy` and `drop` abilities. They are not Sui objects — they are logged in transaction effects.

---

## Common Patterns Quick Reference

```move
// Get the sender address
let sender: address = tx_context::sender(ctx);

// Create a new UID
let id: UID = object::new(ctx);

// Get an object's ID (for storing references)
let obj_id: ID = object::id(&my_object);

// Convert UID to ID
let id: ID = object::uid_to_inner(&my_uid);

// Convert ID to address (when needed)
let addr: address = object::id_to_address(&id);

// String from bytes
let name: string::String = string::utf8(b"hello");

// Assert with named error code (never raw integers)
assert!(blob.certified_epoch() > 0, EBlobNotCertified);
```

---

<!-- ═══════════════════════════════════════════════════ -->
