---
name: testing
description: Move contract testing with sui move test and test_scenario. Coverage tool limits, invariant assertions, randomness testing, TypeScript integration patterns for Walrus, and what to test vs not to test.
---

<!-- MODULE: testing.md                                 -->
<!-- ═══════════════════════════════════════════════════ -->

# Testing — Move Contract Tests

The `tests/` directory contains Move unit tests run with `sui move test`. Test everything that can fail: blob validation, access control, status transitions, math.

---

## Basic Test Structure

```move
// tests/content_tests.move
#[test_only]
module myapp::content_tests {
    use sui::test_scenario::{Self, Scenario};
    use sui::test_utils;
    use myapp::content::{Self, Content, AdminCap};

    const CREATOR: address = @0xCAFE;
    const OTHER:   address = @0xBEEF;

    // ── Test: init creates AdminCap for deployer ──────────────────
    #[test]
    fun test_init_creates_admin_cap() {
        let mut scenario = test_scenario::begin(CREATOR);
        {
            content::init_for_testing(test_scenario::ctx(&mut scenario));
        };
        test_scenario::next_tx(&mut scenario, CREATOR);
        {
            let cap = test_scenario::take_from_sender<AdminCap>(&scenario);
            test_scenario::return_to_sender(&scenario, cap);
        };
        test_scenario::end(scenario);
    }

    // ── Test: non-owner cannot delete content ─────────────────────
    #[test]
    #[expected_failure]
    fun test_non_owner_cannot_delete() {
        let mut scenario = test_scenario::begin(CREATOR);
        // ... setup content owned by CREATOR ...
        test_scenario::next_tx(&mut scenario, OTHER);
        {
            // OTHER cannot take_from_sender a Content owned by CREATOR
            let _content = test_scenario::take_from_sender<Content>(&scenario);
        };
        test_scenario::end(scenario);
    }

    // ── Test: boundary values for blob size ───────────────────────
    #[test]
    fun test_blob_size_boundary() {
        // size = 0 → aborts with EBlobEmpty
        // size = MAX_APP_BLOB_SIZE → succeeds
        // size = MAX_APP_BLOB_SIZE + 1 → aborts with EBlobTooLarge
    }
}
```

---

## Running Tests

```bash
sui move test
sui move test test_init_creates_admin_cap   # specific test by name
sui move test --verbose                     # see pass/fail per test
sui move test --gas-limit 10000000
sui move test --coverage                    # LCOV coverage report
sui move test --coverage --trace            # full execution trace
```

---

## Coverage Tool Limits

`sui move test --coverage --trace` generates LCOV output and identifies uncalled functions, bypassed branches, and uncovered `assert!` failure paths. This is useful — but dangerously incomplete.

**The coverage tool is blind to:**
- Off-chain TypeScript integration logic
- Interactions traversing the Walrus storage network
- Economic invariant violations
- Rounding and slippage errors in AMM pools

100% branch coverage does not mean secure. The $22.3M Cetus exploit happened in a package with well-structured Move code — the bug was arithmetic truncation in a third-party library that coverage metrics cannot catch.

**When using `#[expected_failure(abort_code = X)]`:** verify the abort is triggered by the intended `assert!`, not an unrelated out-of-gas failure. The macro accepts any abort — a test that passes because the contract ran out of gas instead of failing with your error code gives false confidence.

---

## Multi-Transaction Sequences with `test_scenario`

Objects instantiated within a transaction sequence cannot be fetched from global state within that same sequence. Advance the state machine explicitly:

```move
#[test]
fun test_permission_escalation_fails() {
    let mut scenario = test_scenario::begin(CREATOR);

    // Tx 1: CREATOR deploys and gets AdminCap
    {
        content::init_for_testing(test_scenario::ctx(&mut scenario));
    };
    test_scenario::next_tx(&mut scenario, CREATOR);  // commit effects

    // Tx 2: CREATOR mints a ModCap for OTHER
    {
        let admin_cap = test_scenario::take_from_sender<AdminCap>(&scenario);
        content::mint_mod_cap(&admin_cap, OTHER, test_scenario::ctx(&mut scenario));
        test_scenario::return_to_sender(&scenario, admin_cap);
    };
    test_scenario::next_tx(&mut scenario, OTHER);  // commit, switch sender

    // Tx 3: OTHER uses ModCap — verifying correct scope
    {
        let mod_cap = test_scenario::take_from_sender<ModCap>(&scenario);
        // Verify ModCap works for moderation
        // Verify ModCap does NOT work for admin functions
        test_scenario::return_to_sender(&scenario, mod_cap);
    };

    test_scenario::end(scenario);
}
```

`next_tx(scenario, address)` commits pending object effects to localized test storage and sets the next sender. This is the canonical method for testing permission escalation attacks and shared object contention offline.

---

## Invariant Assertions — Assert at Every Boundary

Move lacks Foundry's native fuzzer, but the invariant mindset applies. Define hard invariants for your protocol and assert them at the end of every test scenario block:

```move
// After every sequence of operations, verify protocol invariants:

// 1. Registry count must exactly equal Table length
assert!(
    registry.total_count == table::length(&registry.entries),
    EInvariantViolated
);

// 2. Every registered blob must have end_epoch > certified_epoch
assert!(content.end_epoch > content.created_epoch, EInvariantViolated);

// 3. No Content can be ACTIVE with a zero end_epoch
assert!(
    content.status != STATUS_ACTIVE || content.end_epoch > 0,
    EInvariantViolated
);

// 4. Status transitions are monotonic — ACTIVE → EXPIRED → DELETED only
// Cannot transition backwards without explicit renewal
```

These invariants catch bugs that individual function tests miss — especially across PTB compositions that leave the protocol in a fractional, corrupted state.

---

## Randomness Testing

Sui implements native on-chain randomness via a distributed VRF beacon (drand protocol). The `Random` object is injected at the consensus level.

In `test_scenario`, standard environments cannot resolve consensus-level entropy. Use the mock injector provided by `sui::random` for deterministic seeding:

```move
#[test_only]
use sui::random::{Self, Random};

#[test]
fun test_lottery_boundary() {
    let mut scenario = test_scenario::begin(CREATOR);
    {
        // Create a deterministic Random object for testing
        random::create_for_testing(test_scenario::ctx(&mut scenario));
    };
    test_scenario::next_tx(&mut scenario, CREATOR);
    {
        let mut rand = test_scenario::take_shared<Random>(&scenario);
        // Use rand to test your lottery / random selection logic
        // with controlled, deterministic outputs
        test_scenario::return_shared(rand);
    };
    test_scenario::end(scenario);
}
```

**Important:** Entry functions using `Random` must be `entry` not `public entry`. This prevents composition — if a function using randomness were `public`, another contract could call it and observe the result before it's used, enabling prediction attacks.

---

## What to Test

```
✅ Test these:
  □ Access control: non-owner/non-cap calls abort with the correct error code
  □ Status transitions: ACTIVE → EXPIRED → cannot go back without renewal
  □ Boundary values: blob size = 0, blob size = MAX, blob size = MAX + 1
  □ Event emission: correct fields emitted on register, delete, expire, renew
  □ init(): AdminCap goes to deployer, shared objects created
  □ Capability gating: calling privileged function without cap aborts
  □ Object deletion: UID deleted correctly, object no longer accessible
  □ Renewal: end_epoch updates correctly, renewal_count increments
  □ Protocol invariants: assert at end of every multi-step scenario
  □ Arithmetic boundaries: overflow conditions in any cost calculations

❌ Do NOT test these:
  □ Move framework internals (object::new, transfer::transfer)
  □ That sui move test itself works
  □ Gas cost exact values (these change with network upgrades)
  □ Off-chain Walrus blob storage (use TypeScript integration tests)
  □ HTTP calls or external services
```

---

## Test Utilities

```move
// Expose init to test modules
#[test_only]
public fun init_for_testing(ctx: &mut TxContext) {
    init(ctx)
}

// Use test_utils::assert_eq for value comparisons
use sui::test_utils;
test_utils::assert_eq(content.status, 0u8); // STATUS_ACTIVE

// Destroy objects in tests that don't have drop ability
public fun destroy_for_testing(content: Content) {
    let Content { id, .. } = content;
    object::delete(id);
}
```

---

## Integration Testing (TypeScript + Walrus)

Move unit tests cannot test off-chain Walrus interactions. Use TypeScript integration tests against testnet.

**Canonical isolation pattern:** generate an ephemeral unique keypair per test suite to prevent object ID collisions between runs.

```typescript
import { WalrusClient } from '@mysten/walrus';
import { SuiClient }    from '@mysten/sui/client';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';

// Ephemeral keypair per test suite — prevents state pollution
const testKeypair = new Ed25519Keypair();

describe('Content registration e2e', () => {
  it('stores a blob and registers it on Sui', async () => {
    // 1. Upload to Walrus testnet
    const result = await walrusClient.writeBlob({
      blob: Buffer.from('test content'),
      epochs: 2,
      deletable: true,   // use deletable: true in tests — can clean up
      signer: testKeypair,
    });
    const blobObjectId = result.blobObject.id;

    // 2. Register via contract
    const contentObjectId = await registerContent(blobObjectId, ...);

    // 3. Poll Sui RPC to verify Certified event was emitted
    const events = await suiClient.queryEvents({
      query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
    });
    expect(events.data.length).toBeGreaterThan(0);

    // 4. Verify Content object exists with correct fields
    const content = await suiClient.getObject({
      id: contentObjectId,
      options: { showContent: true },
    });
    expect(content.data?.content?.fields?.status).toBe('0'); // STATUS_ACTIVE

    // 5. Validate full reconstruction from Walrus
    const blobId = content.data?.content?.fields?.blob_id;
    const fetched = await walrusClient.readBlob({ blobId });
    expect(Buffer.from(fetched).toString()).toBe('test content');
  });
});
```

Run integration tests against testnet only. Never against mainnet in CI. Fund the test keypair from the faucet as part of CI setup.

---

<!-- ═══════════════════════════════════════════════════ -->
