---
name: indexing
description: Querying on-chain data from Sui. Events-first design, queryEvents pagination, canonical event schemas, shared Registry pattern, off-chain indexer architecture.
---

<!-- MODULE: indexing.md                                -->
<!-- ═══════════════════════════════════════════════════ -->

# Indexing — Querying Onchain Data

You cannot loop over all objects of a type on Sui. **Events are the only indexing mechanism.** Design your event schema before writing any Move functions.

---

## The Core Rule

```
There is no "get all Content objects" query.
There is no "find all objects owned by address X" by type.
Events are how you build a queryable index of your app's state.
```

Every meaningful state change must emit an event. Off-chain indexers reconstruct application state exclusively from the event stream.

---

## Canonical Event Schema

Define these events before writing functions. Never omit them.

```move
struct ContentRegistered has copy, drop {
    content_id: ID,
    blob_object_id: ID,
    blob_id: vector<u8>,
    blob_hash: vector<u8>,       // sha256
    size_bytes: u64,
    creator: address,
    created_epoch: u64,          // Walrus certified_epoch
    end_epoch: u64,
    mime_type: string::String,
    timestamp_ms: u64,           // from clock::timestamp_ms(clock)
}

struct ContentExpired  has copy, drop { content_id: ID, owner: address, expired_epoch: u64 }
struct ContentDeleted  has copy, drop { content_id: ID, owner: address }
struct ContentRenewed  has copy, drop { content_id: ID, new_end_epoch: u64, renewal_count: u64 }
struct ContentMigrated has copy, drop { old_blob_id: vector<u8>, new_blob_id: vector<u8>, content_id: ID }
```

---

## Querying Events with TypeScript SDK

```typescript
import { SuiClient } from '@mysten/sui/client';

const suiClient = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' });

// Query a specific event type
const events = await suiClient.queryEvents({
  query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
  order: 'ascending',
  limit: 50,
});

// Paginate through all events
let cursor = null;
do {
  const page = await suiClient.queryEvents({
    query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
    cursor,
    limit: 50,
  });

  for (const event of page.data) {
    const fields = event.parsedJson as {
      content_id: string;
      blob_id: number[];
      creator: string;
      end_epoch: string;
      timestamp_ms: string;
    };
    // Process and store in your index
    await indexer.upsert(fields);
  }

  cursor = page.nextCursor;
} while (cursor);
```

---

## Indexer Contract

```
Subscribe to ContentRegistered  → insert row into index
Subscribe to ContentExpired     → update status to EXPIRED
Subscribe to ContentDeleted     → remove from active index; keep in history
Subscribe to ContentRenewed     → update end_epoch in index
Subscribe to ContentMigrated    → update blob_id reference for content_id

Rule: NEVER attempt to enumerate Sui objects by type — use only event stream
Rule: If you need objects owned by a specific address, filter ContentRegistered events by `creator` field
```

---

## Finding Objects by Owner

Do not attempt to query "all Content objects owned by address X" by type — this query is not efficient on Sui. Instead:

```typescript
// Filter events by owner address
const userContent = await suiClient.queryEvents({
  query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
});

const userItems = userContent.data
  .filter(e => (e.parsedJson as any).creator === userAddress)
  .map(e => (e.parsedJson as any).content_id);
```

Or use `getOwnedObjects` if you know the object type and don't need history:

```typescript
const ownedContent = await suiClient.getOwnedObjects({
  owner: userAddress,
  filter: { StructType: `${PACKAGE_ID}::content::Content` },
  options: { showContent: true },
});
```

---

## Shared Registry: When to Use It

A shared `ContentRegistry` object provides on-chain lookups for contracts that need to verify membership at execution time. It is **not a replacement for an indexer**.

```move
struct ContentRegistry has key {
    id: UID,
    entries: Table<ID, address>,  // content_id → owner_address
    total_count: u64,
}
```

```typescript
// Query the registry object directly (if small enough)
const registry = await suiClient.getObject({
  id: REGISTRY_ID,
  options: { showContent: true },
});

// Query registry entry count
const total = registry.data?.content?.fields?.total_count;
```

**Use shared Registry when:**
- Contracts must verify membership at transaction execution time
- You need on-chain lookups (e.g. "is this content_id registered before allowing access?")

**Do not use shared Registry as:**
- A substitute for an event-based indexer
- A queryable database by field value — it's only queryable by key (content_id)
- Storage for content that grows unboundedly without rate limits

---

## Sui GraphQL API

For complex queries across objects and events:

```
https://graphql.sui.io/
```

```graphql
query {
  events(
    filter: {
      eventType: "0xPACKAGE_ID::content::ContentRegistered"
    }
    first: 50
  ) {
    nodes {
      json
      timestamp
    }
  }
}
```

---

## Production Indexing Tools

| Tool | Use case |
|---|---|
| `suiClient.queryEvents()` | Simple pagination, direct SDK integration |
| `suiClient.getOwnedObjects()` | Objects owned by a specific address |
| Sui GraphQL API (`graphql.sui.io`) | Complex multi-field queries, joins |
| Indexer.xyz | Managed indexing service, SQL queries over Sui events |
| Custom event listener | Full control, streaming, application-specific logic |

**Recommendation:** For production apps, run a custom event listener from day one. Rebuild your index at any time by replaying all events from block 0.

---

## Common Indexing Mistakes

| Mistake | Fix |
|---|---|
| No events on state changes | Add events to every `register`, `delete`, `expire`, `renew` function |
| Using shared registry as a query DB | Events + off-chain indexer for queries; registry only for on-chain verification |
| Querying objects by type without events | Emit events; use `queryEvents()` to filter by field |
| Not paginating | Always paginate — event queries are limited; use `nextCursor` |
| Assuming event order is guaranteed | Use `order: 'ascending'` and process by timestamp for deterministic ordering |

---

<!-- ═══════════════════════════════════════════════════ -->
