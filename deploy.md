---
name: deploy
description: Deploy Sui Move packages and Walrus Sites. Agent Pre-Flight Check with platform-specific install (Linux/macOS via suiup, Windows via cargo source build). Requirement 0 - Sui identity, testnet faucets, SUI to WAL exchange. Deployment scenarios - mandatory 3-option wallet consent model. CLI setup, Move.toml, UpgradeCap strategy, sites-config.yaml, dry-run protocol, gas fragmentation, financial safety rules.
---

<!-- MODULE: deploy.md                                  -->
<!-- ═══════════════════════════════════════════════════ -->

# Deploy — Tools, Identity, Wallet Consent & Publishing

---

## AGENT PRE-FLIGHT CHECK — Run This Before Anything Else

### Step 1 — Verify installed tools

```bash
sui --version; walrus --version; site-builder --version
```

If any returns "not recognized" → **do not proceed**. Install using the platform-specific procedure below.

---

### Step 2 — Install missing tools

#### Linux / macOS (recommended — pre-built binaries via suiup)

suiup is the official Sui toolchain version manager. It installs pre-built binaries — no 20-minute cargo compile. Supports Linux x86_64, Linux arm64, macOS x86_64, and macOS arm64 with the same command.

```bash
# Install suiup
curl -sSfL https://raw.githubusercontent.com/MystenLabs/suiup/main/install.sh | sh

# Install Sui CLI and site-builder (pre-built binaries)
suiup install sui@mainnet
suiup install site-builder

# Install Walrus CLI — pre-built binary (bypasses cargo entirely)
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
OS=$(uname -s | tr '[:upper:]' '[:lower:]')
curl -fLO "https://github.com/MystenLabs/walrus/releases/latest/download/walrus-${OS}-${ARCH}"
chmod +x "./walrus-${OS}-${ARCH}"
sudo mv "./walrus-${OS}-${ARCH}" /usr/local/bin/walrus

# Verify all three
sui --version; walrus --version; site-builder --version
```

#### Windows (source build — no pre-built binaries available)

suiup does not support Windows. On Windows, source build via Cargo is the only reliable method. Do not search the internet for `.exe` download links. Use `$env:USERPROFILE` (not `%USERPROFILE%`) in all PowerShell commands.

**A. Compilation environment (C++ Build Tools)**
```powershell
Invoke-WebRequest -Uri "https://aka.ms/vs/17/release/vs_BuildTools.exe" -OutFile "vs_BuildTools.exe"
Start-Process -FilePath "vs_BuildTools.exe" -ArgumentList "--passive", "--wait", "--add", "Microsoft.VisualStudio.Workload.VCTools", "--includeRecommended" -Wait
Remove-Item "vs_BuildTools.exe"
```

**B. Modern TLS & Rust**
```powershell
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Invoke-WebRequest -Uri "https://win.rustup.rs" -OutFile "rustup-init.exe"
.\rustup-init.exe -y
Remove-Item "rustup-init.exe"
```

**C. Cargo PATH refresh**
```powershell
$env:PATH = "$env:USERPROFILE\.cargo\bin;$env:PATH"
```

**D. Install via Cargo**
```powershell
cargo install --locked --git https://github.com/MystenLabs/sui.git sui
cargo install --locked --git https://github.com/MystenLabs/walrus.git walrus
cargo install --locked --git https://github.com/MystenLabs/walrus-sites.git site-builder
```

### Step 3 — Confirm all three are ready

```bash
sui --version; walrus --version; site-builder --version
```

All three must print version numbers before proceeding.

---

## FINANCIAL SAFETY RULES — Agent Must Follow These Always

**Critical rule:** As an AI agent, you are **prohibited** from executing any command that results in a blockchain transaction without explicit, per-transaction consent from the user.

**Prohibited without explicit user request:**
- `sui client pay` / `sui client transfer`
- `walrus get-wal` / `walrus exchange`
- `site-builder publish` / `site-builder update`
- Any command that signs a transaction

**Required workflow before any transaction:**
1. **Check balance first:** `sui client balance` — view only, safe to run
2. **Report shortage:** If insufficient, stop and inform the user with exact address and amount needed
3. **Never auto-repair:** Do not use faucets, exchange objects, or bridge tools automatically
4. **Ask permission:** Show the command you intend to run and estimated cost — wait for Y/N

**Before every planned transaction, report:**
- SUI balance (gas)
- WAL balance (storage)
- Estimated cost of the operation

### Gas fragmentation

If `site-builder` or `walrus` reports "insufficient balance" while `sui client balance` shows enough total, coins are fragmented (many small objects).

```bash
sui client gas   # check gas objects — if largest < 10,000,000 MIST (0.01 SUI), consolidate

# Merge coins (ask user permission before each)
sui client merge-coin --primary-coin <PRIMARY_ID> --coin-to-merge <OTHER_ID> --gas-budget 10000000

# Alternative: pay-sui funds itself from input coins
sui client pay-sui --input-coins <COIN1> <COIN2> --recipients <MY_ADDRESS> --amounts <TOTAL_MINUS_FEES> --gas-budget 10000000
```

### Testnet reset recovery

On testnet, contracts are frequently reset. If you see "Dependent package not found":
- **Never** use `--package-id` as a workaround
- Force-update the tool: `cargo install --git https://github.com/MystenLabs/walrus-sites.git site-builder --force`

---

## Move Type Handling (Walrus SDK)

**Blob ID handling:**
- `blob.blob_id()` returns `u256`
- To store as `vector<u8>`: `sui::address::to_bytes(sui::address::from_u256(blob.blob_id()))`

**Epoch handling:**
- `blob.certified_epoch()` returns `&Option<u32>`
- Always verify certification: `assert!(std::option::is_some(blob.certified_epoch()), ENotCertified)`
- To extract as `u64`: `(std::option::destroy_with_default(*blob.certified_epoch(), 0) as u64)`

---

## Deployment Scenarios — Agent Must Present These Before Any Transaction

> **This is mandatory for AI agents.** Before executing any deployment, wallet interaction, or on-chain transaction on behalf of a user, present these three options in this exact order and wait for the user to choose.

When a user says "deploy this", "publish to testnet", "register this blob", or any instruction implying an on-chain transaction, the agent must stop and present:

```
Before I proceed with deployment, I need to know how you want to handle the Sui wallet.
There are 3 options:

  Option 1 (Recommended) — Agent Wallet
    I generate a new wallet, show you the private key and address,
    you fund it with SUI/WAL, I ask Y/N before each transaction.

  Option 2 — Localhost dApp
    I build a temporary frontend. You sign transactions yourself
    in your browser wallet. I never touch any private key.

  Option 3 — Your Private Key
    You provide your own key. I will display a mandatory risk
    warning and require you to type "Confirm" before proceeding.

Which option do you want to use? (1 / 2 / 3)
```

### Option 1 (Recommended): Agent Wallet

```typescript
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';

const keypair   = new Ed25519Keypair();
const address   = keypair.getPublicKey().toSuiAddress();
const secretKey = keypair.getSecretKey(); // bech32: suiprivkey1...
```

The agent MUST print this block verbatim:

```
╔══════════════════════════════════════════════════════════════╗
║  AGENT WALLET GENERATED — SAVE THIS INFORMATION             ║
║                                                              ║
║  Sui Address  : 0x<ADDRESS>                                  ║
║  Private Key  : suiprivkey1<SECRET_KEY>                      ║
║                                                              ║
║  This is a throwaway wallet for this session.                ║
║  You hold the key — you can import it into any Sui wallet.   ║
║  Fund this address, then confirm when ready.                 ║
╚══════════════════════════════════════════════════════════════╝

Steps to fund:
  1. Send ≥0.5 SUI to 0x<ADDRESS>  (for gas)
     Testnet SUI faucet: https://faucet.sui.io → choose Testnet
  2. Once funded, run: walrus get-wal --amount 500000000
     (converts 0.5 SUI → 0.5 WAL for storage)
  3. Verify: sui client balance — must show both SUI > 0 AND WAL > 0

Type "funded" when ready.
```

**Before every on-chain call**, print:

```
About to execute: [describe the transaction in plain language]
Estimated cost: ~[X] SUI gas + [Y] WAL storage
Proceed? (Y / N / Yes to all / Cancel)
```

- **Y** — execute, ask again before next
- **Yes to all** — execute all remaining without interruption
- **N** — skip this transaction
- **Cancel** — stop, sweep all coins back to user's return address

```typescript
// On Cancel — return all coins to user
const returnTx = new Transaction();
const coins    = await suiClient.getCoins({ owner: address });
if (coins.data.length > 0) {
    returnTx.transferObjects(
        coins.data.map(c => returnTx.object(c.coinObjectId)),
        returnTx.pure.address(returnAddress)
    );
    await suiClient.signAndExecuteTransaction({ signer: keypair, transaction: returnTx });
}
```

> **Note on site-builder:** The CLI reads from `~/.sui/sui_config/client.yaml`. To use the agent wallet: `sui keytool import <SECRET_KEY> ed25519`

### Option 2: Localhost dApp

Build a minimal Next.js or Vite app with `@mysten/dapp-kit`. User signs all transactions in their browser wallet. Agent never touches a private key.

Cannot do: `site-builder publish` (CLI only), `sui client publish` (unless user has CLI locally).

### Option 3: Private Key

The agent MUST display this block and halt until user types exactly `Confirm` (case-sensitive):

```
╔══════════════════════════════════════════════════════════════╗
║  ⚠️  RISK WARNING — READ BEFORE PROCEEDING                  ║
║                                                              ║
║  You are about to give this AI agent access to your wallet.  ║
║  The agent will be able to sign any Sui transaction and      ║
║  transfer tokens and objects out of your wallet.             ║
║                                                              ║
║  STRONG RECOMMENDATIONS:                                     ║
║    • Use a dedicated throwaway wallet, NOT your main wallet  ║
║    • Fund it with only the minimum SUI/WAL needed            ║
║    • Empty the wallet after this session to revoke access    ║
║                                                              ║
║  To proceed, type exactly:  Confirm                          ║
╚══════════════════════════════════════════════════════════════╝
```

`yes`, `YES`, `confirm`, `ok`, `sure` — all treated as cancellation. The private key must never be logged, printed, stored, or echoed back.

### Summary

| | Option 1: Agent Wallet ⭐ | Option 2: Localhost dApp | Option 3: Private Key |
|---|---|---|---|
| Recommended | ✅ Yes | For Move/data only | Advanced only |
| Key exposure | Agent-generated, shown to user | None | User's own key |
| Confirmation per tx | Y/N/Yes to all/Cancel | User clicks button | After `Confirm` gate |
| Works with site-builder | ✅ Yes | ❌ No | ✅ Yes |
| Cancel / refund | ✅ Returns tokens | n/a | Manual |

---

## Requirement 0: Your Sui Address

> Every Walrus operation is a Sui transaction. Every Sui transaction requires a funded address. This is the prerequisite for every single command in this file.

```bash
sui client active-env      # Must print: testnet (or mainnet — match your intent)
sui client active-address  # Must print: 0x... (save this)
sui client balance         # Must show SUI > 0 AND WAL > 0
```

### Testnet identity setup

**Step 1 — Confirm testnet environment**
```bash
sui client active-env
# If wrong: sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443
#           sui client switch --env testnet
```

> ⚠️ Always check `active-env` before faucet and `walrus get-wal`. Tokens on mainnet are real. A network mistake = loss of real funds.

**Step 2 — Get testnet SUI**
```bash
# Option A: CLI
sui client faucet

# Option B: Web — https://faucet.sui.io → choose Testnet → paste address

# Option C: Discord — discord.gg/sui → #testnet-faucet → !faucet 0xYOUR_ADDRESS
```

**Step 3 — Exchange SUI for WAL**
```bash
walrus get-wal --amount 500000000   # 500,000,000 MIST = 0.5 SUI → 0.5 WAL
```

**Step 4 — Confirm both balances**
```bash
sui client balance   # Must show: SUI > 0 AND WAL > 0
```

### Pre-deployment dry-run (Walrus Sites)

Before any `site-builder publish`, run a dry-run to avoid losing gas if WAL balance is insufficient:

```bash
site-builder --walrus-config ~/.walrus/walrus-testnet.yaml publish --epochs 1 --dry-run <site_directory>
```

> ⚠️ Use `--walrus-config` for the network config (aggregator/publisher). Using `--config` here causes a `MultiConfig` deserialization error.

Decision after dry-run:
- **Balance insufficient** → report and wait for user to top up
- **"could not find WAL coins" with sufficient total** → coin fragmentation → merge-coin procedure above
- **Success** → proceed with actual publish only after user confirmation

---

## CLI Setup & Build

After completing Requirement 0:

```bash
sui move build
sui move test
sui client publish --gas-budget 100000000
```

---

## Automated Address Management

The Move.lock file tracks package IDs per environment (devnet/testnet/mainnet) automatically when using `sui client publish`. Use named addresses in Move.toml:

```toml
[addresses]
my_package = "0x0"   # 0x0 before publish; compiler replaces with real address post-publish
```

This eliminates hardcoded address management across CI environments. In CI, set `ACTIVE_ENV` to the target network before publishing — Move.lock tracks the rest.

---

## Move.toml Structure

```toml
[package]
name = "my_package"
version = "0.0.1"
edition = "2024"

[dependencies]
Sui = { git = "https://github.com/MystenLabs/sui.git", subdir = "crates/sui-framework/packages/sui-framework", rev = "framework/mainnet" }

# If your package uses Walrus blob types:
Walrus = { git = "https://github.com/MystenLabs/walrus.git", subdir = "contracts/walrus", rev = "mainnet" }

[addresses]
my_package = "0x0"
```

---

## After Publishing

```
----- Transaction Effects ----
Status: Success
Created Objects:
  - ID: 0xPACKAGE_ID  , Owner: Immutable        ← your package ID
  - ID: 0xADMIN_CAP   , Owner: Account Address  ← AdminCap object
  - ID: 0xREGISTRY_ID , Owner: Shared           ← shared Registry (if init creates one)
```

**Save immediately:** `packageId`, any `UpgradeCap` object ID, any shared object IDs from `init()`.

---

## UpgradeCap Strategy

Decide before `sui client publish`. Cannot change after.

| Strategy | When to use | How |
|---|---|---|
| **Keep UpgradeCap** | Active development | Default — CLI gives you the cap |
| **Burn UpgradeCap** | Fully immutable | `transfer::public_freeze_object(upgrade_cap)` |
| **Lock in multisig** | DAO / team control | Transfer to a multisig address |
| **Time-lock** | Community assurance | Wrap in a time-lock contract |

If you keep UpgradeCap: implement the Versioned Shared Object pattern (see security.md) to prevent desync after upgrades.

---

## sites-config.yaml

```yaml
# ~/.config/walrus/sites-config.yaml
contexts:
  testnet:
    wallet: ~/.sui/sui_config/client.yaml
    walrus_context: testnet
  mainnet:
    wallet: ~/.sui/sui_config/client.yaml
    walrus_context: mainnet
default_context: testnet
```

```bash
site-builder publish ./dist --epochs 10 --context testnet
site-builder update 0xSITE_OBJECT_ID ./dist --context testnet
```

---

## Switching to Mainnet

```bash
sui client new-env --alias mainnet --rpc https://fullnode.mainnet.sui.io:443
sui client switch --env mainnet
sui client publish --gas-budget 100000000
```

Replace all testnet URLs in TypeScript. See `addresses.md` for the full network config table.

---

## Common Deploy Errors

| Error | Cause | Fix |
|---|---|---|
| `Bytecode version mismatch` | Sui CLI version doesn't match framework rev | Update Sui CLI |
| `Insufficient gas` | `--gas-budget` too low | Increase to `200000000` or higher |
| `Missing UpgradeCap` | Trying to upgrade an immutable package | Redeploy fresh |
| `Address 0x0 not found` | Referencing package before deploy | Run `sui client publish` first |
| `Dependent package not found` | Testnet reset — cached old package IDs | Force update: `cargo install ... --force` |
| `Cannot find gas coin` | Gas fragmented across small objects | Merge coins — see gas fragmentation above |
| `MultiConfig deserialization error` | Used `--config` instead of `--walrus-config` | Use `--walrus-config` for network YAML |

---

<!-- ═══════════════════════════════════════════════════ -->
