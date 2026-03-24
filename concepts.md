---
name: concepts
description: Mental model corrections for Sui + Walrus. Hard constraints, EVM-to-Move equivalence table, the most common misunderstandings AI agents carry from Ethereum training data, incentive design framework, shared object economics, and decentralization integrity four-question framework.
---

<!-- MODULE: concepts.md                                -->
<!-- ═══════════════════════════════════════════════════ -->

# Concepts — Mental Models for Sui + Walrus

Read this before writing any code. These are the things you are most likely wrong about.

---

## Critical Corrections

### Solidity is not the language

Sui uses **Move** — a resource-oriented language where assets cannot be copied or deleted arbitrarily.

- No `mapping(address => uint)` — use `Table<K, V>` inside an object
- No `msg.sender` — use `tx_context::sender(ctx)`
- No `require(condition)` — use `assert!(condition, ERROR_CODE)`
- No reentrancy guards needed — Move's linear type system makes reentrancy impossible
- No `uint256` — use `u64` or `u128`
- Say **"package"** not "smart contract". Say **"entry function"** not "method".

See `move.md` for the full language reference.

### There is no global state

**Everything is an object with a unique ID and an owner.** You cannot iterate over all objects of a type. There is no global registry unless you create one explicitly as a shared object.

```
Wrong mental model:   contract storage → mappings → query by value
Correct mental model: owned objects → transfer between addresses → index via events
```

If you need discoverability, emit events. Build an off-chain indexer. Optionally create a shared `Table`-based Registry object. See `indexing.md`.

### Gas is cheap but paid in SUI

Gas is called "gas" but paid in **SUI tokens** (MIST subdivision).

```
1 SUI = 1,000,000,000 MIST
gas_cost = gas_units × reference_gas_price
Simple transactions: fractions of a cent
```

### Walrus storage is NOT permanent

Walrus storage is **epoch-based**. You pay for a number of epochs (exactly 2 weeks each, max 52). If you don't extend before `end_epoch`, storage nodes purge the data immediately — irreversible.

```
"blob stored" ≠ "blob certified"   (check certified_epoch > 0)
"blob certified" ≠ "storage paid"  (check end_epoch)
"storage paid" ≠ "data forever"    (check end_epoch hasn't passed)
```

### Shared objects are slower

Owned objects can be processed **in parallel** — extremely high throughput.
Shared objects require **consensus** — slower, lower throughput.

Default to owned objects. Use shared objects only when you explicitly need concurrent multi-user access (e.g. a marketplace registry, a governance contract).

### Packages are immutable after publish by default

To allow upgrades, you must use an `UpgradeCap` at publish time. This is not automatic. Decide your upgrade strategy **before** running `sui client publish`. If you keep the UpgradeCap, implement the Versioned Shared Object pattern — see `security.md`.

---

## Nothing Is Automatic — Incentive Design

**This is the most important concept for designing Sui apps.**

### Move contracts are state machines

A Move package is a state machine. It sits in one state and moves to another state when someone **calls a function** — pays gas, provides the required capability, triggers a transition. Between calls, it does absolutely nothing.

```
State A ──[someone calls function]──→ State B ──[someone calls function]──→ State C
              ↑                                        ↑
         WHO calls this?                          WHO calls this?
         WHY would they?                          WHY would they?
         What if nobody does?                     What if nobody does?
```

**For every state transition in your system, answer:**

1. **Who calls it?** (someone must pay gas and provide the right capability)
2. **Why would they?** (what is their incentive?)
3. **What if nobody does?** (can your app get stuck?)

If you cannot answer these questions, that state transition may never happen in production.

### Shared object economics

Shared objects on Sui require consensus — they are a limited resource. Every concurrent write creates contention.

```
Wrong: Put all app state in one shared Registry object
       → All users compete for the same lock
       → Throughput collapses under load
       → Protocol becomes a bottleneck at scale

Right: User owns their Content objects
       → Parallel processing — no contention
       → Registry shared object only for on-chain lookup by other contracts
       → Frontend queries use events + off-chain indexer
```

Ask: does this operation *actually* need concurrent access from multiple users? If not, make the object owned.

### Examples of good incentive design

**Renewal (Walrus apps):**
```
Blob approaches expiry → UI warns user → user pays renewal
OR
Off-chain watchdog runs every 6h → finds blobs near expiry → extends automatically
OR
Decay: deliberately let content expire — the status change is the intended behavior
```
All three are valid. Pick one, implement it explicitly. Silence is not a renewal strategy.

**Permission delegation:**
```
Owner issues a RenewCap scoped to their content → backend service holds it
→ Service can renew without holding AdminCap
→ Owner can revoke by destroying the RenewCap (object::delete)
→ Backend can never do anything beyond renewal
```

### Examples of bad design — missing incentives

```
❌ "The contract will automatically mark content as expired"
   → WHO calls mark_expired? WHY would they pay gas?
   → Fix: make it permissionless once epoch > end_epoch
   OR: call mark_expired lazily inside the next user interaction

❌ "An admin will manually trigger renewal for all users"
   → What if the admin disappears? Is on vacation? Loses their key?
   → Fix: delegate RenewCap to an automated watchdog service
   → Or: let each user renew their own content

❌ "The registry will grow and we'll handle pagination later"
   → Table entries approach 100k → getObject cost grows → eventually broken
   → Fix: event-based indexing from day one; cap registry size; shard if needed
```

### The shared object registry trap

The most common architectural mistake in Sui apps:

```
Wrong: shared ContentRegistry with Table<ID, ContentData>
       → Every register() call writes to shared object under consensus
       → "queryable database" pattern that Sui is not designed for

Right: Content objects owned by users
       → Events emitted on every state change
       → Off-chain indexer rebuilds the query index from events
       → Registry shared object only for on-chain lookup (is this ID registered?)
       → NOT for frontend queries
```

See `indexing.md` for the correct architecture.

---

## Hard Constraints

Design around these from day one.

### Sui constraints

```
□ No global state — no "get all objects of type X" — use events + indexer
□ Objects are owned — only owner can pass them by value to functions
□ Shared objects require consensus — slower, use sparingly
□ No on-chain timers or cron — every function needs a caller + incentive
□ Max transaction size: 128KB (bytecode + data combined)
□ Max objects per transaction: 2,048
□ Sui Clock (0x6) gives milliseconds — NOT the same as Walrus epoch numbers
□ Packages are immutable by default — plan UpgradeCap strategy at deploy
□ UID must be deleted explicitly with object::delete(id) after destructuring
□ public(package) + entry on a cap-gated function = anyone can call it
```

### Walrus constraints

```
□ No protocol blob size limit — RedStuff handles any file size natively
□ Set MAX_APP_BLOB_SIZE in your Move contract as a business rule (spam guard)
□ Storage expires after paid epochs — nothing is permanent
□ Max prepaid: 52 epochs (2 years) — hard protocol limit
□ "blob stored" ≠ "blob certified" — check certified_epoch > 0
□ No partial reads — fetch the full blob via aggregator HTTP GET
□ Public by default — encrypt before upload if data is sensitive
□ Publishers = write only; Aggregators = read only — never mix them
□ blob_id is content-addressed — same bytes always produce same blob_id
□ deletable flag is irrevocable — set deliberately at upload time
□ end_epoch = immediate purge — no grace period
```

---

## The Two-Layer Architecture

```
┌──────────────────────────────────────────────────────┐
│  SUI LAYER (execution + ownership + coordination)    │
│                                                      │
│  Move packages  → immutable deployed code            │
│  Sui objects    → owned / shared / immutable         │
│  PTBs           → atomic multi-call transactions     │
│  Events         → the ONLY way to index state changes│
│  Clock (0x6)    → wall-clock time (ms), NOT epochs   │
└──────────────────────┬───────────────────────────────┘
                       │ blob_id references
┌──────────────────────▼───────────────────────────────┐
│  WALRUS LAYER (blob storage)                         │
│                                                      │
│  Blobs      → any binary data, any size (RedStuff)   │
│  blob_id    → content-addressed identifier           │
│  Epochs     → exactly 2 weeks, storage paid per epoch│
│  Certified  → >2f+1 nodes signed Merkle root         │
│  Aggregators→ read blobs (HTTP GET)                  │
│  Publishers → write blobs (HTTP PUT)                 │
└──────────────────────────────────────────────────────┘
```

**The four layers of every production app:**

```
WHAT  → Sui Move contracts   (logic, ownership, access control)
WHERE → Walrus blobs         (data storage, content-addressed)
PROOF → Move contract state  (blob_hash, end_epoch, status)
INDEX → Events + indexer     (queries, discovery, history)
```

Violating a layer boundary is an architectural defect:
- Business logic in blob JSON → logic in wrong layer
- Large data in Sui object fields → data in wrong layer
- Shared objects used as a query database → indexing in wrong layer
- Trusting blob availability without certification check → missing invariant

---

## Decentralization Integrity — Four Questions

Before shipping, answer these four questions. If any answer is "no" or "only with team cooperation", document it explicitly — don't hide it from users.

**1. Can anyone be censored from using it?**

Sui's parallel processing and Narwhal mempool separation give validators a narrow window to censor individual transactions — significantly narrower than EVM environments. However: if your app has an `AdminCap` function that can pause it, a single key can freeze all users. That is a censorship vector. Document it. Consider timelocks or multisig on pause functions.

**2. Can someone fork and run the whole stack?**

Move packages are onchain and verifiable. Walrus blobs are content-addressed. Walrus Sites have no central server. But: does your off-chain indexer have proprietary logic? Is your renewal watchdog open source? Is your frontend configuration baked into env vars only you control? Full forkability requires all layers to be open — code, data, and configuration.

**3. What can an observer learn about users?**

All Sui object fields are public by default. All Walrus blobs are public by default. Any actor with a `blob_id` can fetch the full contents from any aggregator. If your app stores personal data, financial amounts, or sensitive content in plaintext — it is visible to anyone. Encrypt before upload. Inform your users what is and isn't onchain.

**4. What happens if your team disappears?**

- If blobs expire and no watchdog renews them → data is lost permanently
- If `AdminCap` is held by one person → protocol freezes on their disappearance
- If your indexer goes down → discoverability breaks (but the data is still on-chain)

Design renewal as permissionless (anyone can renew when `end_epoch` is near, with incentive). Distribute `AdminCap` via multisig. Make the indexer replayable from events with no proprietary state.

---

## EVM → Sui Equivalence Table

| Ethereum / EVM | Sui Move equivalent |
|---|---|
| `mapping(address => uint)` global state | `Table<K, V>` inside a Sui object |
| `for` loop over all contract state | Emit events; query off-chain indexer |
| `block.timestamp` for expiration | `blob.certified_epoch()` + `end_epoch` from Blob object |
| `require(msg.sender == owner)` | Capability object passed as function argument |
| Reentrancy guard (`nonReentrant`) | Not needed — Move linear type system prevents it |
| `emit Event(...)` as optional | Events are **mandatory** — they are the only indexing mechanism |
| Global ERC-20 `balanceOf` | Objects are owned; query by address using `getOwnedObjects` or events |
| Contract-to-contract sync calls | PTB chaining — output of one `moveCall` is input to the next |
| `address` for object references | `sui::object::ID` for cross-object references in structs |
| `onlyOwner` modifier | `AdminCap` capability object as function parameter |
| Flash loan (EVM) | Hot Potato pattern — struct with no abilities, must be returned in same PTB |
| Proxy upgradeable contracts | `UpgradeCap` + Versioned Shared Object pattern |
| `public` function | `public entry fun` (callable from PTBs) or `public fun` (composable) |
| Internal function | `public(package) fun` (accessible within package only — never add `entry`) |

---

<!-- ═══════════════════════════════════════════════════ -->
