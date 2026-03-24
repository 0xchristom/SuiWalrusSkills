---
name: addresses
description: Mainnet and testnet contract addresses for Sui and Walrus. WAL token, Clock 0x6, SuiNS, Walrus system objects, Switchboard oracle, network config table, exact cost formulas (gas and Walrus storage). Never hallucinate these numbers.
---

<!-- MODULE: addresses.md                               -->
<!-- ═══════════════════════════════════════════════════ -->

# Addresses — Contract Addresses, Network Config & Real Costs

Never hallucinate addresses or costs. Verify onchain before use. If anything here conflicts with what you see onchain, the onchain source wins.

---

## Key Contract Addresses (Mainnet)

| Contract / Object | Address |
|---|---|
| **WAL token** | `0x356a26eb9343ad7b717b052fcfc1c8cb90ae02b5bbe12a7c75b4b040f3f8d462::wal::WAL` |
| **SUI coin type** | `0x2::sui::SUI` |
| **Sui Clock object** | `0x6` (always `0x6` on all Sui networks) |
| **SuiNS registry** | `0x6e0ddefc0ad98889c04bab9639e512c21766c5e6366f89e696956d9be6952871` |
| **Switchboard oracle** | `0x465e420630570b780bd8bfc25bfadf444e98594357c488fe397a1142a7b11ffa` |
| **Walrus system object** | Network-specific — check `https://docs.wal.app/developer-guide/sui-struct` |

---

## Network Configuration Table

| Config | Testnet | Mainnet |
|---|---|---|
| Sui RPC | `https://fullnode.testnet.sui.io:443` | `https://fullnode.mainnet.sui.io:443` |
| Walrus publisher | `https://publisher.walrus-testnet.walrus.space` | `https://publisher.walrus.space` |
| Walrus aggregator | `https://aggregator.walrus-testnet.walrus.space` | `https://aggregator.walrus.space` |
| SUI faucet | `sui client faucet` or `https://faucet.sui.io` | Must buy SUI |
| WAL faucet | `walrus get-wal --amount 500000000` (1:1 SUI→WAL) | Must buy WAL on DEX |
| Sui Explorer | `https://suiexplorer.com/?network=testnet` | `https://suiexplorer.com` |
| Walrus epoch duration | Exactly 2 weeks | Exactly 2 weeks |
| Max prepaid epochs | 52 (2 years) | 52 (2 years) |

---

## TypeScript Client Configuration

### Testnet

```typescript
import { SuiClient }    from '@mysten/sui/client';
import { WalrusClient } from '@mysten/walrus';

const suiClient = new SuiClient({ url: 'https://fullnode.testnet.sui.io:443' });
const walrusClient = new WalrusClient({ network: 'testnet', suiClient });
```

### Mainnet

```typescript
const suiClient    = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });
const walrusClient = new WalrusClient({ network: 'mainnet', suiClient });
```

---

## Cost Formulas

### Sui gas cost (exact formula)

```
gas_cost = gas_units × reference_gas_price
```

- `reference_gas_price` is in MIST. Run `sui client gas-price` for the current value.
- 1 SUI = 1,000,000,000 MIST
- Gas cost scales **linearly** with compiled bytecode size — smaller, modular packages cost significantly less to publish than monolithic ones.
- Sui's gas market is highly predictable — no EVM-style fee auction spikes.

### Walrus storage cost (exact formula)

```
Total_Cost = size_in_storage_units × price_per_unit × epochs

User_Price = Storage_Price × (1 − Subsidy_Rate)
```

- `price_per_unit` is governance-defined, denominated in WAL
- Use `https://costcalculator.wal.app/` for current `price_per_unit` — it reflects live network parameters
- Storage is purchased upfront for the full epoch duration
- Max prepaid: **52 epochs (2 years)** — hard protocol limit
- When `end_epoch` is reached, storage nodes purge immediately — no grace period

### Approximate cost reference (order of magnitude only)

These are approximate ranges — use the cost calculator for precise numbers.

| Operation | Approximate Sui gas |
|---|---|
| Simple SUI transfer | ~0.001–0.003 SUI |
| Move function call (simple) | ~0.002–0.005 SUI |
| `sui client publish` (small package, 2–3 modules) | ~0.05–0.2 SUI |
| PTB with 3–5 Move calls | ~0.005–0.02 SUI |
| Table insertion per entry | ~0.001–0.003 SUI |

| Walrus scenario | Approximate WAL (verify with cost calculator) |
|---|---|
| 1 MB for 1 epoch (~2 weeks) | ~0.1 WAL |
| 10 MB for 1 epoch | ~1 WAL |
| 10 MB for 52 epochs (~2 years) | ~52 WAL |
| 1 GB for 1 epoch | ~100 WAL |

**Do not hardcode these numbers.** WAL price and `price_per_unit` change with governance decisions and WAL/SUI exchange rates.

---

## Well-Known Object IDs

### Sui Clock

Always `0x6` on every Sui network (testnet, mainnet, devnet).

```typescript
const CLOCK_ID = '0x6';
```

```move
public entry fun my_fn(clock: &Clock, ...) {
    let ts_ms = clock::timestamp_ms(clock);
    // ts_ms is wall-clock milliseconds — NOT a Walrus epoch number
}
```

### Walrus System Object

Network-specific. Changes between major network versions. Always fetch from `https://docs.wal.app/developer-guide/sui-struct` before using.

Used to read: current Walrus epoch number, storage price per unit, epoch duration.

---

## Move.toml Framework References

```toml
[dependencies]
Sui = {
  git = "https://github.com/MystenLabs/sui.git",
  subdir = "crates/sui-framework/packages/sui-framework",
  rev = "framework/mainnet"
}

# For Walrus Blob type in Move:
Walrus = {
  git = "https://github.com/MystenLabs/walrus.git",
  subdir = "contracts/walrus",
  rev = "mainnet"
}

# For external dependencies via Move Registry:
# SomeLib = { mvr = "@organization/module" }
```

---

## Resources

- Sui docs: `https://docs.sui.io/`
- Walrus docs: `https://docs.wal.app/`
- Move book: `https://move-book.com/`
- Sui TypeScript SDK: `https://sdk.mystenlabs.com/typescript`
- Walrus cost calculator: `https://costcalculator.wal.app/`
- Walrus Sites docs: `https://docs.wal.app/walrus-sites/intro.html`
- Switchboard Sui docs: `https://docs.switchboard.xyz/docs/sui`
- Pyth Sui docs: `https://docs.pyth.network/price-feeds/use-real-data/sui`
- DeepBook docs: `https://docs.deepbook.tech/`
- Sui Explorer mainnet: `https://suiexplorer.com`
- Sui Explorer testnet: `https://suiexplorer.com/?network=testnet`
- SuiNS: `https://suins.io`

---

<!-- ═══════════════════════════════════════════════════ -->
