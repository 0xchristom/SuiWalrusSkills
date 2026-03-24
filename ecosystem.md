---
name: ecosystem
description: Sui ecosystem protocols and DeFi composability. Oracle security (Pyth, Switchboard, DeepBook TWAP), flash loan attack vectors, DeepBook (CLOB DEX), Scallop (lending), Cetus (AMM), Aftermath (LST), SuiNS, zkLogin. Use when building on existing Sui protocols or integrating DeFi primitives.
---

<!-- MODULE: ecosystem.md                               -->
<!-- ═══════════════════════════════════════════════════ -->

# Ecosystem — Sui Protocol Legos

Sui has a growing set of composable protocols. All addresses and versions should be verified against current mainnet state before use — protocol packages upgrade.

---

## The Composability Model

On Ethereum you call another contract. On Sui you do the same via PTBs — chain calls to multiple packages in a single atomic transaction.

```typescript
const tx = new Transaction();

// 1. Swap SUI → USDC via Cetus
const [usdcCoin] = tx.moveCall({
  target: `${CETUS_PACKAGE}::router::swap_a2b`,
  arguments: [...],
});

// 2. Supply USDC to Scallop as collateral — all atomic
tx.moveCall({
  target: `${SCALLOP_PACKAGE}::market::deposit`,
  arguments: [usdcCoin, ...],
});
```

---

## Oracles — Never Use AMM Spot Prices

> **This is not theoretical.** Flash loan oracle manipulation is a live attack vector on Sui. PTB atomicity enables the full attack in a single transaction.

### The flash loan + oracle attack

Flash loans on Sui use the **Hot Potato pattern**: a struct with no abilities (`no copy, drop, store, key`) that the compiler forces the borrower to pass back to a repayment function before the PTB ends. Within one PTB:

1. Borrow massive uncollateralized flash loan
2. Flood AMM pool → skew spot price (`Reserves_A / Reserves_B` to any value)
3. Use skewed price to borrow undercollateralized assets from lending protocol
4. Repay flash loan in final PTB step

All atomic. All in one transaction. Any contract using AMM spot prices as an oracle is vulnerable.

```move
// ❌ DANGEROUS — spot price manipulable in a single PTB
fun get_price(pool: &Pool): u64 {
    pool.reserve_a / pool.reserve_b
}

// ✅ SAFE — use Pyth, Switchboard, or DeepBook TWAP
```

---

### Pyth Network (push-based oracle)

Pyth uses a confidence-weighted average from first-party institutional publishers. Smart contracts must implement staleness checks.

```move
use pyth::price_info::PriceInfoObject;
use pyth::price_feed;
use pyth::price;

const MAX_STALENESS_MS: u64 = 60_000; // 60 seconds

public entry fun use_price(
    price_info: &PriceInfoObject,
    clock: &Clock,
    ctx: &mut TxContext,
) {
    let price_struct = price_feed::get_price(price_info);

    // Staleness check — reject prices older than threshold
    let price_timestamp_ms = price::get_timestamp(&price_struct) * 1000;
    let current_ms = clock::timestamp_ms(clock);
    assert!(
        current_ms - price_timestamp_ms < MAX_STALENESS_MS,
        EPriceStale
    );

    // Access price components
    let price_val  = price::get_price(&price_struct);      // i64 price
    let confidence = price::get_conf(&price_struct);       // u64 confidence interval
    let expo       = price::get_expo(&price_struct);       // i32 exponent
    // Actual price = price_val × 10^expo
}
```

- Docs: `https://docs.pyth.network/price-feeds/use-real-data/sui`
- The Price object contains: aggregate price, confidence interval, and timestamp. Always check confidence interval — wide confidence means low-quality data.

---

### Switchboard (pull-based oracle)

Switchboard uses a decentralized "Quote Verifier" pull architecture for on-demand data feeds. Trust is distributed across a customizable validator set.

```move
use switchboard::aggregator::{Aggregator, CurrentResult};
use switchboard::decimal::Decimal;

public entry fun use_switchboard_value(aggregator: &Aggregator) {
    let current_result = aggregator.current_result();

    let result: Decimal = current_result.result();       // median result
    let value: u128     = result.value();                // as u128
    let min_ts: u64     = current_result.min_timestamp_ms();
    let max_ts: u64     = current_result.max_timestamp_ms();

    // Add your own staleness check using max_ts vs clock::timestamp_ms()
}
```

- Mainnet address: `0x465e420630570b780bd8bfc25bfadf444e98594357c488fe397a1142a7b11ffa`
- Docs: `https://docs.switchboard.xyz/docs/sui`

---

### DeepBook V3 TWAP (manipulation-resistant onchain price)

DeepBook V3 natively supports TWAP pricing metrics resistant to single-block attacks. Because a flash loan attacker cannot maintain their skewed AMM position across multiple blocks (Hot Potato forces same-PTB repayment), the TWAP filters out the manipulation spike entirely.

TWAP formula: `(cumulative_price_T2 - cumulative_price_T1) / (T2 - T1)`

Use DeepBook TWAP when Pyth/Switchboard doesn't cover your asset pair, or as a secondary validation check.

- Docs: `https://docs.deepbook.tech/`
- Package: Part of Sui framework — verify current package IDs from docs

---

## DeepBook — Native On-Chain Order Book

DeepBook V3 is Sui's native central limit order book (CLOB). Core Sui framework component.

**Use when:** price discovery with limit orders, fully decentralized market, trading terminal.

```move
use deepbook::pool::Pool;
use deepbook::account::Account;

public fun place_order(
    pool: &mut Pool<BaseAsset, QuoteAsset>,
    account: &mut Account,
    price: u64,
    quantity: u64,
    is_bid: bool,
    ctx: &mut TxContext,
) {
    deepbook::clob_v2::place_limit_order(pool, account, price, quantity, is_bid, ctx);
}
```

- Docs: `https://docs.deepbook.tech/`

---

## Cetus — AMM / Concentrated Liquidity

Primary AMM on Sui, Uniswap V3-style concentrated liquidity. Deepest swap liquidity on Sui.

**Use when:** token swaps, liquidity positions, general token exchange.

```typescript
import { CetusClmmSDK } from '@cetusprotocol/cetus-sui-clmm-sdk';

const sdk = new CetusClmmSDK({ network: 'mainnet' });
const txb = await sdk.Swap.createSwapTransactionPayload({
  pool_id: POOL_ID,
  a2b: true,
  by_amount_in: true,
  amount: '1000000',
  amount_limit: '0',
  coinTypeA: SUI_TYPE,
  coinTypeB: USDC_TYPE,
});
```

> ⚠️ Do not use Cetus pool prices as a price oracle. Prices are manipulable within a single PTB. Use Pyth, Switchboard, or DeepBook TWAP.

- Docs: `https://docs.cetus.zone/`
- SDK: `@cetusprotocol/cetus-sui-clmm-sdk`

---

## Scallop — Lending Protocol

Primary Sui lending protocol. Overcollateralized lending and borrowing, utilization-curve interest rates, permissionless liquidations.

```typescript
import { Scallop } from '@scallop-io/sui-scallop-sdk';

const scallop = new Scallop({ networkType: 'mainnet' });
const scallopBuilder = await scallop.createScallopBuilder();
const tx = scallopBuilder.createTxBlock();

await tx.depositCollateral('sui', suiCoinId);
await tx.borrow('usdc', borrowAmount);
```

- Docs: `https://docs.scallop.io/`
- SDK: `@scallop-io/sui-scallop-sdk`

---

## Aftermath Finance — LST / Staking

afSUI liquid staking (stake SUI, receive yield-bearing afSUI) + AMM optimized for correlated asset pairs.

**Use when:** users want staking yield with liquidity, or efficient stablecoin / afSUI-SUI swaps.

- Docs: `https://docs.aftermath.finance/`
- SDK: `aftermath-ts-sdk`

---

## Turbos Finance — AMM

Second major AMM on Sui, concentrated liquidity (Uniswap V3 model). Use as alternative swap route when Cetus lacks a pool for your pair.

- Docs: `https://docs.turbos.finance/`

---

## SuiNS — Human-Readable Names

Maps `.sui` names to Sui addresses. NFT-based ownership.

```typescript
import { SuiNSClient } from '@mysten/suins';
import { SuiClient }   from '@mysten/sui/client';

const suinsClient = new SuiNSClient({ client: suiClient });

const address = await suinsClient.getAddress('alice.sui');  // resolve name → address
const name    = await suinsClient.getName(address);          // reverse lookup
```

- Registry (mainnet): `0x6e0ddefc0ad98889c04bab9639e512c21766c5e6366f89e696956d9be6952871`
- Site: `https://suins.io`
- SDK docs: `https://sdk.mystenlabs.com/typescript/sui-ns`

---

## zkLogin — Social Login / AI Agent Identity

ZK proofs link OAuth sessions (Google, Apple, Twitch) to Sui addresses without seed phrases. For AI agents, use a Seal Key Server or TEE to manage the OAuth handshake autonomously. See `why.md` → "The AI Agent Angle" for the full flow.

- Docs: `https://docs.sui.io/concepts/cryptography/zklogin-integration/zklogin`

---

## Composability Patterns

```typescript
// Swap → Deposit (leverage entry)
const tx = new Transaction();
const [usdc] = tx.moveCall({ target: `${CETUS}::router::swap`, arguments: [...] });
tx.moveCall({ target: `${SCALLOP}::market::deposit`, arguments: [usdc] });

// Upload → Register → List (marketplace entry)
const tx = new Transaction();
const [content] = tx.moveCall({ target: `${YOUR_PKG}::content::register`, arguments: [blob, ...] });
tx.moveCall({ target: `${YOUR_PKG}::market::list`, arguments: [content, price] });
```

---

## Protocol Comparison

| Protocol | Type | Best for |
|---|---|---|
| Pyth | Push oracle | Price feeds with confidence intervals |
| Switchboard | Pull oracle | On-demand bespoke feeds |
| DeepBook V3 | CLOB DEX + TWAP | Limit orders, manipulation-resistant price |
| Cetus | AMM (CLMM) | Most liquid swaps |
| Turbos | AMM (CLMM) | Alternative swap routes |
| Scallop | Lending | Yield on deposits, borrowing |
| Aftermath | LST + AMM | Liquid staking (afSUI), correlated pairs |
| SuiNS | Naming | Human-readable addresses, site domains |
| zkLogin | Auth | Consumer onboarding, agent identity |

---

<!-- ═══════════════════════════════════════════════════ -->
