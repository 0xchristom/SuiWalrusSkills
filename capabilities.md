---
name: capabilities
description: Access control patterns in Sui Move. AdminCap, ModCap, AgentCap, RenewCap - capability hierarchy, delegation, and revocation patterns.
---

<!-- MODULE: capabilities.md                            -->
<!-- ═══════════════════════════════════════════════════ -->

# Capabilities — Access Control in Move

The capability pattern is Move's access control. **Never use `tx_context::sender()` as your only gate on privileged functions.**

---

## Why Capabilities Beat Address Checks

The capability object **IS** the permission. You can transfer it, revoke it (by deleting it), or wrap it. No hardcoded addresses. No `onlyOwner` modifier.

```move
// CORRECT — capability object gates the function
public entry fun admin_delete(_cap: &AdminCap, content: Content) {
    // Move checks that the caller owns an AdminCap in their wallet.
    // If they don't have one, the tx fails automatically.
    let Content { id, .. } = content;
    object::delete(id);
}

// WRONG — hardcoded address is fragile and non-transferable
public entry fun bad_admin_delete(ctx: &mut TxContext) {
    assert!(tx_context::sender(ctx) == @0xSomeHardcodedAddress, 0);
    // Cannot transfer ownership, cannot revoke without redeploying
}
```

---

## Defining Capabilities

```move
// Full admin — all privileged operations
struct AdminCap has key { id: UID }

// Content moderation only — cannot delete users or change config
struct ModCap has key { id: UID }

// Automated pipeline — can submit results, cannot modify ownership
struct AgentCap has key { id: UID }

// Renewal delegation — scoped to one Content object
struct RenewCap has key, store {
    id: UID,
    target_content_id: ID,  // scoped to specific content
}
```

---

## Issuing Capabilities in `init`

```move
fun init(ctx: &mut TxContext) {
    let sender = tx_context::sender(ctx);
    // AdminCap goes to deployer at publish time — keep it safe
    transfer::transfer(AdminCap { id: object::new(ctx) }, sender);
    // ModCap and AgentCap are minted later by AdminCap holder
}
```

---

## Full Capability Hierarchy Example

```move
module myapp::caps {
    use sui::object::{Self, UID, ID};
    use sui::transfer;
    use sui::tx_context::{Self, TxContext};

    struct AdminCap has key { id: UID }
    struct ModCap   has key { id: UID }
    struct AgentCap has key { id: UID }

    fun init(ctx: &mut TxContext) {
        transfer::transfer(AdminCap { id: object::new(ctx) }, tx_context::sender(ctx));
    }

    // AdminCap can mint ModCaps for moderators
    public entry fun mint_mod_cap(
        _cap: &AdminCap,
        recipient: address,
        ctx: &mut TxContext,
    ) {
        transfer::transfer(ModCap { id: object::new(ctx) }, recipient);
    }

    // AdminCap can mint AgentCaps for backend services
    public entry fun mint_agent_cap(
        _cap: &AdminCap,
        recipient: address,
        ctx: &mut TxContext,
    ) {
        transfer::transfer(AgentCap { id: object::new(ctx) }, recipient);
    }

    // Revoke a ModCap — transfer to a burn address or delete
    public entry fun revoke_mod_cap(_admin: &AdminCap, cap: ModCap) {
        let ModCap { id } = cap;
        object::delete(id);
    }
}
```

---

## Gating Functions with Capabilities

```move
// Only AdminCap holders can perform admin actions
public entry fun admin_action(_cap: &AdminCap, /* ... */ ) { ... }

// Only ModCap holders can moderate content
public entry fun moderate_content(_cap: &ModCap, content: &mut Content, /* ... */ ) { ... }

// Only AgentCap holders can submit pipeline results
public entry fun submit_result(_cap: &AgentCap, job: &mut Job, /* ... */ ) { ... }

// RenewCap scoped to one content object — delegation without full admin
public entry fun renew(_cap: &RenewCap, content: &mut Content, new_end_epoch: u64) {
    // Move verifies caller owns a RenewCap; caller cannot bypass this
    assert!(content.status == STATUS_ACTIVE, EContentNotActive);
    assert!(new_end_epoch > content.end_epoch, EInvalidEpoch);
    content.end_epoch = new_end_epoch;
}
```

---

## Delegating Renewal to a Backend Service

```move
/// Owner delegates renewal rights to a specific backend service address
public entry fun issue_renew_cap(
    content: &Content,
    recipient: address,
    ctx: &mut TxContext,
) {
    assert!(tx_context::sender(ctx) == content.owner, ENotOwner);
    transfer::transfer(
        RenewCap {
            id: object::new(ctx),
            target_content_id: object::id(content),
        },
        recipient,
    );
}
```

The backend service receives a `RenewCap` scoped to one content object. It can call `renew()` without being able to delete content, change ownership, or perform any other admin action.

---

## Revoking Capabilities

```move
// Delete a cap to permanently revoke it
public entry fun revoke_agent_cap(_admin: &AdminCap, cap: AgentCap) {
    let AgentCap { id } = cap;
    object::delete(id);  // cap is gone; that address can no longer submit results
}

// Transfer a cap to a new address (key rotation)
public entry fun transfer_admin(_cap: AdminCap, new_owner: address) {
    transfer::transfer(_cap, new_owner);
}
```

---

## Capability Hierarchy Summary

```
AdminCap        → full control: mint/revoke other caps, delete any content, change config
  ├── ModCap    → moderation: delete content, flag users (cannot modify ownership or config)
  ├── AgentCap  → pipeline: submit results, read jobs (cannot touch content or ownership)
  └── RenewCap  → renewal: extend one specific content object (scoped, non-transferable power)
```

**Revocation:** Transfer to a burn address (`@0x0`) or delete the object. The address that lost the cap immediately loses all associated privileges.

---

<!-- ═══════════════════════════════════════════════════ -->
