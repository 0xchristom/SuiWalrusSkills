---
name: audit
description: Deep Move smart contract audit system for Sui + Walrus. Use when asked to audit a contract, find vulnerabilities, review code for security issues, or systematically analyze contracts you didn't write. Different from security.md (which teaches defensive coding while writing) — this is for auditing existing contracts. Runs parallel specialist agents against domain-specific checklists, synthesizes findings, and files issues.
---

<!-- MODULE: audit.md                                   -->
<!-- ═══════════════════════════════════════════════════ -->

# Audit — Move Contract Audit System

A systematic audit methodology for Sui Move contracts. Runs domain-specific checklists in parallel, synthesizes findings, and files issues. Use this when auditing contracts you **didn't write**.

For defensive coding while building your own contracts, see [`security.md`](security.md).

---

## Methodology

### Phase 1: Recon

Before loading any domain checklist, map the contract:

```
1. List all modules in the package
2. List all public/entry functions per module
3. List all structs and their abilities (key, store, copy, drop)
4. List all shared objects created in init()
5. List all capability types (AdminCap, ModCap, etc.)
6. List all event types
7. Map Walrus integration points (Blob object usage)
8. Identify external package dependencies
9. Count lines of code — estimate audit scope
```

Output a recon summary before proceeding to checklists.

### Phase 2: Domain Selection

From the domains below, select those applicable to the contract under review. Always include **General** and **Access Control**. Add others based on what the contract does.

| Domain | Load when... |
|---|---|
| `general` | Always |
| `access-control` | Always |
| `walrus-integration` | Contract uses `walrus::blob::Blob` |
| `object-lifecycle` | Contract creates, transfers, or deletes Sui objects |
| `shared-objects` | Contract has `transfer::share_object()` calls |
| `events` | Contract emits events |
| `upgrade-admin` | Contract has `UpgradeCap` or admin functions |
| `math-precision` | Contract does arithmetic, pricing, or token amounts |
| `capabilities` | Contract has a capability hierarchy |
| `renewal-expiry` | Contract manages blob lifecycle or expiry states |
| `ptb-integration` | Contract is designed to be called from PTBs |
| `dos-griefing` | Contract has unbounded loops, Tables, or public state mutations |

### Phase 3: Parallel Execution

Spawn one sub-agent per selected domain. Each agent:
1. Reads the contract source
2. Walks its domain checklist
3. Writes `findings-<domain>.md`

Do not wait for all domains to complete before filing critical findings.

### Phase 4: Synthesis

Collect all `findings-<domain>.md` files. Deduplicate overlapping findings. Assign final severity:

| Severity | Criteria |
|---|---|
| Critical | Funds can be stolen, objects can be destroyed without authorization, capability bypassed |
| High | Architectural flaw that breaks intended invariants, DoS vector, data corruption |
| Medium | Logic bug that degrades functionality but doesn't lose funds, missing access check on non-sensitive function |
| Low | Code quality issue, missing event, suboptimal pattern, untested edge case |
| Info | Suggestion, alternative pattern, documentation gap |

Write `AUDIT-REPORT.md`. File GitHub issues for Medium and above.

---

## Domain Checklists

### General

```
□ All entry functions have explicit capability checks or are intentionally permissionless
□ No raw integer assertions — all assert!() use named error constants
□ All error constants defined in a single errors module
□ No hardcoded addresses in logic (use capabilities, not address comparisons)
□ Package has a clear UpgradeCap disposition (kept / burned / multisig locked)
□ init() is the only place AdminCap is minted — not mintable by anyone after deploy
□ Every meaningful state change emits an event
□ No logic depends on transaction ordering within a block
□ No use of clock::timestamp_ms() as a substitute for Walrus epochs
□ No use of Walrus epoch as a substitute for wall-clock time
```

### Access Control

```
□ Privileged functions accept capability objects as parameters, not tx_context::sender() checks
□ AdminCap cannot be duplicated — it must NOT have the `copy` ability
□ Capabilities cannot be transferred to @0x0 without a delete (burning via delete ≠ transfer to zero)
□ No function accepts a &UID directly to bypass ownership checks
□ RenewCap (or equivalent scoped caps) are scoped to specific object IDs — not global
□ mint_cap functions are gated by AdminCap — not callable by any address
□ revoke functions destroy the capability object via object::delete() — not just transfer away
□ No function allows caller to obtain a capability they shouldn't have by passing a different object
□ Verify: can a non-admin ever obtain AdminCap? (follow all code paths to init + mint_cap)
```

### Walrus Integration

```
□ assert!(blob.certified_epoch() > 0, EBlobNotCertified) — present before every blob use
□ assert!(blob.size() > 0, EBlobEmpty) — present
□ assert!(blob.size() <= MAX_APP_BLOB_SIZE, EBlobTooLarge) — present
□ blob_id stored as vector<u8> — not as raw u256
□ end_epoch stored in the Content/Dataset struct at registration time
□ certified_epoch stored at registration (not recomputed later)
□ No contract code attempts to fetch blob content (contracts cannot make HTTP calls)
□ No contract code computes hashes (contracts cannot hash arbitrary inputs)
□ end_epoch passed as a u64 parameter — not derived from clock::timestamp_ms()
□ blob.blob_id() used to get the Walrus content ID — not the Sui object ID of the Blob
□ Blob Sui object ID stored as ID type — not as address
□ blob_hash stored (32 bytes / sha256) for integrity verification
□ Verify: what happens if a blob expires and a function tries to use it? Is status checked?
```

### Object Lifecycle

```
□ Every created object is either transferred to an owner, shared, or frozen — never dropped
□ UID is deleted with object::delete(id) after destructuring — never leaked
□ Objects without the `drop` ability cannot be silently discarded
□ Objects without the `copy` ability cannot be duplicated
□ Verify: can any object be created without a corresponding event? (missing index entry)
□ Can objects be created with no owner? (lost objects)
□ Shared objects: is there a path to unshare or delete a shared object if needed?
□ Wrapping: if an object is wrapped inside another, can it be unwrapped? By whom?
□ Dynamic fields: are keys unique? Is there a collision vector?
```

### Shared Objects

```
□ Is this shared object truly needed? Could it be owned instead?
□ What is the expected write frequency? (high-frequency shared writes = throughput bottleneck)
□ Table entries bounded or monitored? (unbounded Tables degrade object size over time)
□ No function iterates over a Table — only keyed lookups
□ Contention mitigation: are high-contention writes batched or rate-limited?
□ Can a malicious actor fill a shared Table to degrade performance for others?
□ If the shared object is deleted, are all entries properly cleaned up?
```

### Events

```
□ ContentRegistered (or equivalent) emitted on every create
□ ContentDeleted emitted on every delete
□ ContentExpired / ContentRenewed emitted on status transitions
□ Events contain all fields needed for off-chain indexing without querying the object
□ No event struct has the `key` ability (events should have copy + drop only)
□ Events are emitted inside the function that mutates state — not in a separate admin call
□ Verify: can any state change occur without an event? (creates a silent indexer gap)
□ Event field types match what the TypeScript SDK will parse (no exotic Move types in events)
```

### Upgrade / Admin

```
□ UpgradeCap disposition is explicit — kept (upgradeable), burned (immutable), or multisig
□ If UpgradeCap is kept: what is the governance process for upgrades?
□ Admin functions that modify shared state: are they timelocked or require multisig?
□ AdminCap transfer: is there a 2-step transfer pattern (propose + accept) to prevent accidental loss?
□ What happens if the AdminCap holder's key is lost? Is there a recovery path?
□ Package upgrade: does the new package maintain backward compatibility with existing objects?
□ Storage layout: are any struct fields removed or reordered in the upgrade? (breaks deserialization)
```

### Math & Precision

```
□ No division before multiplication (causes precision loss)
□ Division by zero: is a zero denominator possible? Is it asserted against?
□ Overflow: u64 max is ~18.4 × 10^18 — is any multiplication at risk of overflow?
□ Epoch arithmetic: end_epoch - current_epoch — can this underflow if epoch > end_epoch?
□ Cost calculations: is the order of operations (multiply first, then divide) correct?
□ MIST/WAL precision: are token amounts stored in their base unit (MIST, not SUI)?
```

### Capabilities

```
□ Capability hierarchy is documented in code comments
□ AdminCap can mint / revoke all other caps
□ Scoped caps (RenewCap, etc.) cannot be used outside their intended scope
□ No function escalates privilege from a lower cap to a higher cap
□ Verify: is there any code path where holding ModCap or AgentCap grants AdminCap powers?
□ Capability revocation is possible — object::delete() path exists for every cap type
```

### Renewal / Expiry

```
□ STATUS_ACTIVE / STATUS_EXPIRED / STATUS_DELETED constants defined and used correctly
□ mark_expired: can it be called before storage actually expires? (griefing vector)
□ mark_expired: is it permissionless once epoch > end_epoch? (required for trustless expiry)
□ High-value functions: do they assert_active() before executing?
□ renewal_count incremented correctly on each renewal
□ new_end_epoch > old_end_epoch asserted on renewal (cannot decrease storage duration)
□ RenewCap scoping: does RenewCap carry target_content_id? Is it checked?
□ Renewal watchdog: is there an off-chain service? (check ops.md for watchdog pattern)
```

### DoS / Griefing

```
□ No unbounded vector in any object that users can write to
□ Table entries per object are capped (MAX_REGISTRY_ENTRIES or equivalent)
□ Public functions that write to shared objects: can a spammer flood them?
□ Event spam: can an attacker emit thousands of events per block to degrade indexers?
□ mark_expired griefing: covered in Renewal / Expiry domain above
□ Gas griefing: is there any function where a caller can force the callee to spend unbounded gas?
□ Verify: can any function cause another user's Content/object to become inaccessible?
```

---

## Finding Format

Each finding in `findings-<domain>.md` and the final `AUDIT-REPORT.md`:

```markdown
## [SEVERITY] Short title

**Domain:** access-control
**File:** sources/content.move
**Lines:** 42–58

**Description:**
Plain language explanation of the vulnerability or issue.

**Impact:**
What an attacker can achieve. Quantify if possible (funds at risk, objects destroyed, etc.).

**Proof of concept:**
Minimal code or call sequence that demonstrates the issue.

**Recommendation:**
Specific fix. Include corrected code if the fix is non-trivial.

**References:**
Links to relevant Move docs, similar findings, or prior audits.
```

---

## Invocation

```
Audit this Move package and file issues:
[paste Move source or GitHub link]

Run the walrusskills audit methodology:
1. Recon — map all modules, structs, functions, capabilities
2. Select applicable domains from audit.md
3. Run each domain checklist
4. Write findings-<domain>.md for each domain
5. Synthesize into AUDIT-REPORT.md
6. File GitHub issues for Medium severity and above
```

---

<!-- ═══════════════════════════════════════════════════ -->
