---
name: qa
description: Pre-ship audit checklist for Sui + Walrus dApps. Give to a fresh agent after build is complete. Covers waitForTransaction pattern, two-phase upload states, contract error translation, blob certification, Walrus aggregator URL validation, Walrus Sites post-deploy, dapp-kit branding, and mobile signing. Reports PASS/FAIL per item — does not fix.
---

<!-- MODULE: qa.md                                      -->
<!-- ═══════════════════════════════════════════════════ -->

# QA — Pre-Ship Audit for Sui + Walrus dApps

This module is for **reviewing, not building.** Give it to a fresh agent or reviewer after the build is complete. The reviewer should:

1. Read source code (`sources/`, `frontend/`, `scripts/`)
2. Open the app in a browser and walk through every flow
3. Check each item below — report PASS/FAIL, do not fix

---

## 🚨 Critical: Button, not text

Open the app WITHOUT a connected wallet.

- ❌ **FAIL:** Text saying "Connect wallet to continue" / "Log in" / any paragraph instructing the user
- ✅ **PASS:** A large, obvious "Connect wallet" button as the primary UI element

This is the most common AI model mistake. Every LLM generates `<p>Connect wallet to see content</p>` instead of rendering a connect button.

---

## 🚨 Critical: waitForTransaction chained after every sign

`useSignAndExecuteTransaction` resolves on signature, not block confirmation. Without chaining `waitForTransaction`, the button re-enables before the transaction finalizes — users double-submit.

- ❌ **FAIL:** `useSignAndExecuteTransaction` used without `suiClient.waitForTransaction`
- ❌ **FAIL:** Button re-enables before `effects.status.status === 'success'` is confirmed
- ✅ **PASS:** Every sign call chains `waitForTransaction` and checks effects before re-enabling UI

```bash
grep -rn "signAndExecuteTransaction\|mutateAsync" frontend/
# Every match must be followed by: await suiClient.waitForTransaction(...)
# AND: if (result.effects?.status?.status !== 'success') throw
```

---

## 🚨 Critical: Button disabled until block confirmation

Click any button that triggers a Sui transaction. Sign in the wallet. Return to the app.

- ❌ **FAIL:** Button is active before the transaction confirmed — can be clicked again
- ❌ **FAIL:** Button only disables while the wallet popup is open
- ❌ **FAIL:** Spinner appears but disappears before `effects.status` is checked
- ✅ **PASS:** Button disabled + spinner from click to confirmed `effects.status.status === 'success'`

---

## 🚨 Critical: Two upload phases — two loading states

File upload is two separate operations. Check that the UI reflects this.

- ❌ **FAIL:** Single "Loading..." spinner for the entire upload + registration flow
- ❌ **FAIL:** No indication which step the user is on
- ❌ **FAIL:** If the Sui transaction fails after a successful Walrus upload — user has no information they paid WAL
- ✅ **PASS:** Separate states: "Uploading to Walrus..." → "Registering on Sui..." → success/error
- ✅ **PASS:** When Sui tx fails after successful upload — UI shows the `blob_id` and informs user the file exists on Walrus

```bash
grep -rn "setIsUploading\|setIsRegistering\|isUploading\|isRegistering" frontend/
# Must find separate state variables for each phase
```

---

## 🚨 Critical: No hardcoded testnet URLs in production build

- ❌ **FAIL:** `walrus-testnet` aggregator or publisher URL appears in the production frontend
- ❌ **FAIL:** Package ID, Registry ID, or RPC URL hardcoded in source files (not env vars)
- ✅ **PASS:** All addresses in environment variables, `.env.local` not committed

```bash
grep -rn "walrus-testnet" frontend/src/
# Must return nothing in a production build

grep -rn "fullnode.testnet" frontend/src/
# Must return nothing in a production build

grep -rn "0x[a-f0-9]\{40,\}" frontend/src/ --include="*.ts" --include="*.tsx"
# Review any matches — hardcoded addresses should be in env vars
```

---

## Move Contract Checks

### Blob certification guard present

- ❌ **FAIL:** Any function accepting `&Blob` does not check `certified_epoch > 0`
- ✅ **PASS:** `assert!(blob.certified_epoch() > 0, EBlobNotCertified)` before every blob registration

```bash
grep -rn "certified_epoch" contracts/sources/
# Must appear in every function that accepts a &Blob argument
```

### All privileged functions use capability objects

- ❌ **FAIL:** Any privileged function uses `tx_context::sender(ctx) == @0x...` as its only gate
- ✅ **PASS:** All privileged functions accept `&AdminCap`, `&ModCap`, etc.

```bash
grep -rn "tx_context::sender" contracts/sources/
# Acceptable in events (creator: tx_context::sender(ctx)) and setting owner fields
# NOT acceptable as the sole authorization gate on privileged functions
```

### Named error constants throughout

- ❌ **FAIL:** Raw integers in `assert!()` calls — `assert!(condition, 1)`
- ✅ **PASS:** All `assert!()` calls use named constants — `assert!(condition, EBlobNotCertified)`

```bash
grep -rn "assert!" contracts/sources/ | grep -v "E[A-Z]"
# Should return nothing — all asserts should reference named error constants
```

### No `public(package)` + `entry` on capability-gated functions

- ❌ **FAIL:** Any function combines `public(package)` and `entry` while requiring a capability
- ✅ **PASS:** Capability-gated internal functions use `public(package)` only (no `entry`)

### Versioned Shared Object pattern present (if UpgradeCap kept)

- ❌ **FAIL:** Package has UpgradeCap but no `version` field in shared state objects
- ✅ **PASS:** `assert!(state.version == CURRENT_VERSION, EWrongVersion)` on every shared object entry function

### Events emitted on all state changes

- ❌ **FAIL:** Any `register`, `delete`, `expire`, or `renew` function without `event::emit()`
- ✅ **PASS:** Every state transition emits a named event with sufficient fields for off-chain indexing

### UID deleted on object destruction

- ❌ **FAIL:** Object destructured but `object::delete(id)` not called
- ✅ **PASS:** Every destructured object calls `object::delete(id)` on the `UID`

---

## Frontend Checks

### Every address truncated + explorer link + copy

Find any displayed Sui address in the app.

- ❌ **FAIL:** Raw hex displayed: `0x1a2b3c4d5e6f...` with no truncation
- ✅ **PASS:** Truncated with copy button and explorer link: `0x1a2b...3c4d 📋`

### Epochs shown as dates

Find any displayed `end_epoch` or expiry information.

- ❌ **FAIL:** Raw epoch number: `end_epoch: 47`
- ✅ **PASS:** Human-readable: `Expires May 14, 2025 (~3 weeks)`

### File sizes in human-readable units

- ❌ **FAIL:** Raw bytes: `10485760`
- ✅ **PASS:** Formatted: `10 MB`

### Blob status badge visible

- ❌ **FAIL:** No status indicator on content items
- ✅ **PASS:** Active / Expiring soon / Expired badge visible, with "Renew" button when near expiry

### Network mismatch handled

Connect a wallet on the wrong network.

- ❌ **FAIL:** App breaks silently or shows confusing data
- ✅ **PASS:** "Switch to Sui Mainnet" button appears as the primary action

### Mobile signing tested

Open the app on a mobile device, connect via WalletConnect, trigger a transaction.

- ❌ **FAIL:** Nothing happens — user must manually switch to wallet app
- ❌ **FAIL:** Deep link fires before the transaction is relayed — user sees nothing to sign
- ✅ **PASS:** TX fires first, wallet app opens ~2 seconds later with transaction ready to sign

---

## Walrus Sites Checks (if deployed to Walrus Sites)

- ❌ **FAIL:** Site object not verifiable on Sui Explorer
- ❌ **FAIL:** Nested routes return 404 (`trailingSlash: true` missing in next.config.ts)
- ❌ **FAIL:** CSS/JS chunks not uploaded — blank page in browser
- ❌ **FAIL:** Frontend contains testnet aggregator URL (`walrus-testnet`) in production build
- ✅ **PASS:** `sui client object <SITE_OBJECT_ID>` shows the Site object owned by deployer
- ✅ **PASS:** `https://<SITE_OBJECT_ID>.wal.app` loads correctly
- ✅ **PASS:** All sub-routes resolve without 404
- ✅ **PASS:** No testnet URLs in built assets

---

## Security Spot Checks

### No private keys in code or git history

```bash
git log --all --full-history -- '*.env*'
grep -rn "suiprivkey\|private.*key\|secret.*key" . --exclude-dir=node_modules --exclude-dir=.git
```

- ❌ **FAIL:** Any private key found in git history or source files
- ✅ **PASS:** Clean

### File size limit enforced on frontend before upload

- ❌ **FAIL:** Size limit only in Move contract — user pays gas/WAL before learning the limit
- ✅ **PASS:** Frontend validates file size before any upload begins, shows error immediately

### Walrus upload before PTB construction (never reversed)

```bash
grep -rn "writeBlob\|writeFiles\|store(" scripts/ frontend/
# Must appear BEFORE the corresponding PTB construction / signAndExecute call
```

- ❌ **FAIL:** PTB constructed before Walrus upload
- ✅ **PASS:** `writeBlob()` / `writeFiles()` called first, `blobObjectId` then passed into PTB

---

## dapp-kit Branding Audit

Before shipping any dapp-kit project:

- ❌ **FAIL:** Tab title contains "Sui dApp", "Mysten Labs", or default template text
- ❌ **FAIL:** Footer contains Mysten Labs attribution or default template links
- ❌ **FAIL:** README describes the dapp-kit template, not this project
- ❌ **FAIL:** Generic Radix UI placeholder theme unchanged
- ✅ **PASS:** All placeholder branding replaced with project-specific content

---

## Operations Checks

### Renewal watchdog configured

- ❌ **FAIL:** No renewal mechanism — blobs will expire silently
- ✅ **PASS:** One of: (a) `ops/renewal-watchdog.ts` implemented, (b) GitHub Actions scheduled workflow, (c) UI renewal prompt, or (d) explicit "decay is intended" decision documented

### Balance monitor configured

- ❌ **FAIL:** No monitoring for depleted SUI/WAL in the operator wallet
- ✅ **PASS:** Alert when SUI < threshold or WAL < threshold

---

## Final Report Format

```
QA REPORT — [App Name] — [Date]

PASS: [N] items
FAIL: [N] items

Critical failures (must fix before ship):
  - [item] — [file:line reference]

Non-critical failures (should fix):
  - [item] — [file:line reference]

Notes:
  - [any observations not mapped to a specific check]
```

Report PASS/FAIL per item. **Do not fix.** Return the report to the requesting agent or human.

---

<!-- ═══════════════════════════════════════════════════ -->
