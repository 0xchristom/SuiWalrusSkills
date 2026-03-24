---
name: security
description: Security patterns and pre-deploy checklist for Sui + Walrus. What Move eliminates automatically, common vulnerabilities with wrong/right code pairs, real-world exploits, attack surface table, Walrus-specific guards, and per-layer audit items.
---

<!-- MODULE: security.md                                -->
<!-- ═══════════════════════════════════════════════════ -->

# Security — Patterns, Checklists & Attack Surface

Run through this before every deployment. Move eliminates entire classes of Ethereum bugs, but has its own attack surface. The exploits below happened on Sui mainnet with real money lost.

---

## What Move Eliminates Automatically

- **Reentrancy** — Move's linear type system makes reentrancy structurally impossible. Do not add reentrancy guards; they are unnecessary and signal Solidity thinking.
- **Integer overflow/underflow** — Move aborts on overflow by default. No `unchecked` equivalent.
- **Arbitrary deletion** — Objects cannot be dropped or destroyed without explicit handling. `object::delete(id)` must be called intentionally.

**What Move does NOT protect against:** business logic errors, arithmetic truncation in third-party libraries, phantom type misuse, and oracle manipulation. The $22.3M Cetus exploit and the $22.3M Typus Finance exploit both happened on production Sui Move.

---

## Common Vulnerabilities — Wrong Code / Right Code

### 1. `public(package)` + `entry` bypass

Developers assume `public(package)` restricts invocation to the module boundary. The `entry` keyword overrides this at the transaction boundary. Any external actor can construct a PTB that directly invokes the function, bypassing capability gating entirely.

```move
// ❌ WRONG — entry overrides the package restriction
// Anyone can call this from an external PTB
public(package) entry fun privileged_action(_cap: &AdminCap, ...) { ... }

// ✅ CORRECT — remove entry for internal-only functions
public(package) fun privileged_action(_cap: &AdminCap, ...) { ... }

// ✅ CORRECT — entry is for genuinely permissionless user-facing functions only
public entry fun register_content(blob: &Blob, ...) { ... }
```

Never combine `public(package)` and `entry` on a capability-gated function.

---

### 2. Capability with `copy` ability

Any holder can duplicate a `copy` capability token infinitely. One temporarily authorized user creates permanent, unrevocable copies — access control granularity is destroyed forever.

```move
// ❌ WRONG — copy ability destroys access control permanently
struct AdminCap has key, store, copy { id: UID }

// ✅ CORRECT — capabilities must never be copyable
struct AdminCap has key { id: UID }          // non-transferable
struct AdminCap has key, store { id: UID }   // transferable — never copy
```

---

### 3. Burning caps via `transfer to @0x0` vs `object::delete`

Sending a capability to the zero address locks the object in the Sui state tree forever, incurring permanent storage costs. The object still occupies state.

```move
// ❌ WRONG — object locked in state tree permanently
transfer::transfer(old_cap, @0x0);

// ✅ CORRECT — unpacks and deletes UID, prunes state tree, refunds storage rebate
public entry fun revoke_cap(_admin: &AdminCap, cap: ModCap) {
    let ModCap { id } = cap;
    object::delete(id);
}
```

---

### 4. Dynamic field key collision

Two independent modules writing the same primitive key (`b"config"`, `42u64`) to the same shared object's dynamic fields causes a permanent DoS. The second `add()` hits `EFieldAlreadyExists` — no recovery path exists.

```move
// ❌ WRONG — raw string key collides across modules
dynamic_field::add(&mut obj.id, b"config", my_config);

// ✅ CORRECT — module-scoped struct key is namespaced by Move's type system
// ModuleA::ConfigKey hashes differently than ModuleB::ConfigKey — no collision possible
struct ConfigKey has copy, drop, store {}
dynamic_field::add(&mut obj.id, ConfigKey {}, my_config);
```

Always use module-scoped empty structs as dynamic field keys. Never raw primitives on shared objects.

---

### 5. Phantom type + missing `assert!` — Typus Finance $22.3M

An `UpdateAuthority` capability shared object managed a whitelist via `vector::contains`. The generic implementation accepted any phantom type variant. The contract executed the `contains` check but never wrapped the result in `assert!()` — the boolean was discarded, execution continued.

```move
// ❌ WRONG — boolean result not asserted, check is effectively dead code
fun check_authority<T>(auth: &UpdateAuthority<T>, caller: address): bool {
    vector::contains(&auth.whitelist, &caller)
    // caller gets bool back; if they ignore it, authorization is bypassed
}

// Called like: check_authority(auth, ctx.sender()); // no assert — useless

// ✅ CORRECT — assert terminates execution on failure
fun assert_authorized<T>(auth: &UpdateAuthority<T>, caller: address) {
    assert!(vector::contains(&auth.whitelist, &caller), ENotAuthorized);
}
```

Every authorization check must end in `assert!()`. A boolean from `contains` or `has_field` that is not asserted is not a security check.

---

### 6. Flash loan oracle manipulation

Within a single PTB, an attacker executes: borrow flash loan → flood AMM pool → skew spot price → drain undercollateralized lending protocol → repay flash loan. All atomic.

Flash loans on Sui use the **Hot Potato pattern**: a struct with no abilities (`no copy, drop, store, key`) that the Move compiler forces the borrower to pass back to a repayment function before the PTB ends.

```move
// ❌ DANGEROUS — AMM spot price is manipulable within a single PTB
fun get_price(pool: &Pool): u64 {
    pool.reserve_a / pool.reserve_b  // flash loan moves this to any value
}

// ✅ SAFE options (in order of preference):
// 1. Pyth Network — push oracle, confidence interval + staleness check
// 2. Switchboard — pull oracle, on-demand feeds
// 3. DeepBook V3 TWAP — time-weighted, flash-loan resistant
// See ecosystem.md → "Oracles" for integration code
```

---

### 7. Cetus Protocol arithmetic overflow — $22.3M

A third-party `integer-mate` library for bitwise left-shift operations failed to validate bit-shift truncation limits. High liquidity volume + narrow concentrated liquidity tick range induced integer overflow that bypassed Move's type-safety checks. The treasury was drained.

Move prevents reentrancy and memory corruption. It provides **zero protection** against arithmetic truncation in business logic or flawed third-party dependencies.

```
Audit rule: every third-party math library must be explicitly reviewed for
overflow and truncation at boundary values. High-volume + narrow-range
combinations are the most common trigger. Fuzz with extreme inputs.
```

---

### 8. Versioned Shared Object pattern

Old package versions persist immutably on Sui forever. Users calling the old package ID bypass new logic — silent fragmented state.

```move
struct AppState has key {
    id: UID,
    version: u64,
}

const CURRENT_VERSION: u64 = 2;
const EWrongVersion:   u64 = 100;

public entry fun do_something(state: &mut AppState, ...) {
    assert!(state.version == CURRENT_VERSION, EWrongVersion);
    // proceed
}
// On upgrade: bump CURRENT_VERSION. Old callers hit EWrongVersion immediately.
```

---

## Pre-Deploy Checklist

### Move Contract

```
□ All privileged functions gated by capability object, not tx_context::sender()
□ No capability struct has the `copy` ability
□ Burned caps use object::delete(id) — not transfer to @0x0
□ No public(package) + entry combination on capability-gated functions
□ Dynamic field keys are module-scoped structs, not raw primitives
□ Every authorization vector::contains / has_field check is wrapped in assert!()
□ No unbounded vectors in objects — use Table or dynamic fields
□ init() creates AdminCap and transfers to deployer — minted nowhere else
□ UpgradeCap disposition decided at publish time (keep / burn / lock in multisig)
□ Versioned Shared Object pattern if UpgradeCap is kept —
  assert!(state.version == CURRENT_VERSION) on every entry function touching shared state
□ All error codes are named constants — no raw integer assertions
□ Events emitted on every meaningful state change
□ No third-party math library used without reviewing overflow/truncation at boundary values
```

### Walrus Blob Guards

```
□ assert!(blob.certified_epoch() > 0, EBlobNotCertified) — never skipped
□ assert!(blob.size() > 0 && blob.size() <= MAX_APP_BLOB_SIZE) — app-level spam guard
□ blob sha256 hash stored in Content struct at registration time
□ end_epoch stored per Content object for expiration tracking
□ No sensitive data stored as unencrypted public blobs — all Walrus blobs are public by default
□ deletable flag set deliberately at upload time — cannot change after upload
□ Renewal logic exists — automated watchdog, UI prompt, or explicit decay policy
□ Status field (ACTIVE/EXPIRED/DELETED) updated when blob expires
```

### PTBs and TypeScript

```
□ walrus.writeBlob() or walrus.writeFiles() called before PTB construction (HTTP, not Sui tx)
□ effects.status.status === 'success' checked after every transaction
□ suiClient.waitForTransaction chained after useSignAndExecuteTransaction (see frontend-ux.md)
□ Payment split from gas using tx.splitCoins — never hardcode gas object ID
□ No private keys or secrets committed to git
□ Testnet URLs replaced with mainnet before go-live
□ MAX_APP_BLOB_SIZE enforced off-chain before upload AND on-chain in Move
```

---

## Attack Surface Reference

| Attack | Vector | Mitigation |
|---|---|---|
| Flash loan oracle manipulation | PTB atomicity + AMM spot price as oracle | Pyth, Switchboard, or DeepBook TWAP — never AMM spot price |
| public(package) + entry bypass | External PTB invokes internal cap-gated function | Remove `entry` from package-internal functions |
| Cap copy duplication | AdminCap has `copy` ability | Never add `copy` to capability structs |
| Phantom type bypass | Generic cap accepts wrong type variant | Always assert! the result of contains/has_field checks |
| Arithmetic overflow | Third-party math library truncation | Review all external math at boundary values; fuzz |
| Upgrade desync | Users call old package ID after upgrade | Versioned Shared Object pattern |
| Dynamic field collision | Two modules write same primitive key | Module-scoped struct keys only |
| Blob substitution | Attacker registers different blob under same metadata | Store `blob_hash` on-chain; verify sha256 on read |
| Expiration griefing | Attacker calls `mark_expired()` on active content | Gate on epoch proof or owner-only |
| Storage spam | Attacker registers thousands of blobs | Minimum size + max size + registration fee |
| Shared object DoS | High-frequency writes stall consensus | Rate-limit; shard; event-based indexing for reads |

---

<!-- ═══════════════════════════════════════════════════ -->
