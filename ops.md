---
name: ops
description: Production operations for Sui + Walrus. Renewal watchdog implementation, balance monitoring, package upgrade procedure, event indexer, failure playbook for 5 common production scenarios.
---

<!-- MODULE: ops.md                                     -->
<!-- ═══════════════════════════════════════════════════ -->

# Operations — Produkcyjne Utrzymanie Sui + Walrus

Deployment to nie koniec. Aplikacja Sui + Walrus wymaga aktywnego zarządzania: blobs wygasają, epoki się przesuwają, rekordy wymagają migracji. Ten moduł pokrywa wszystko co potrzebne po `sui client publish`.

---

## Model awarii produkcyjnych

Zanim zaczniesz konfigurować monitoring, zrozum co może pójść źle.

```
WARSTWA SUI
  □ Transakcja zawiedzie → effects.status.status !== 'success' → sprawdź error string
  □ Brak gazu → konto deploya musi mieć SUI → monitoruj saldo
  □ Shared object contention → zbyt wiele równoczesnych tx na jednym obiekcie → backoff + retry
  □ Package upgrade bez UpgradeCap → niemożliwe → zmusza do redeployu
  □ Clock drift → clock::timestamp_ms() to czas Sui (może odstawać od UTC) → nie używaj do krytycznej logiki

WARSTWA WALRUS
  □ Blob expired → end_epoch minął → dane usunięte przez storage nodes → nie do odzyskania
  □ Blob uncertified → certified_epoch == 0 → tymczasowe → retry po ~30s
  □ Publisher 429 → zbyt szybki upload → exponential backoff
  □ Aggregator 404 → blob nie istnieje lub wygasł → sprawdź status on-chain
  □ WAL balance zero → upload niemożliwy → monitoruj saldo WAL
  □ Epoch rollover → currentEpoch wzrósł → end_epoch bliski wygaśnięcia
```

---

## Serwis odnowienia blobów (Renewal Watchdog)

**To jest najważniejszy serwis operacyjny dla aplikacji Walrus.** Bez niego blobs wygasają cicho.

### Architektura

```
Cron job (co godzinę) → sprawdź aktywne Content obiekty → if (end_epoch - currentEpoch <= 2) → extend
```

### Implementacja

```typescript
// ops/renewal-watchdog.ts

import { SuiClient }    from '@mysten/sui/client';
import { WalrusClient } from '@mysten/walrus';
import { Transaction }  from '@mysten/sui/transactions';
import { Ed25519Keypair } from '@mysten/sui/keypairs/ed25519';

const PACKAGE_ID              = process.env.PACKAGE_ID!;
const WALRUS_SYSTEM_OBJECT_ID = process.env.WALRUS_SYSTEM_OBJECT_ID!; // z docs.wal.app
const RENEWAL_THRESHOLD_EPOCHS = 2;
const RENEWAL_ADD_EPOCHS       = 10;

const suiClient    = new SuiClient({ url: process.env.SUI_RPC! });
const walrusClient = new WalrusClient({ network: process.env.NETWORK as 'mainnet', suiClient });
const keypair      = Ed25519Keypair.fromSecretKey(process.env.OPERATOR_PRIVATE_KEY!);

async function getCurrentEpoch(): Promise<number> {
  const sysObj = await suiClient.getObject({
    id: WALRUS_SYSTEM_OBJECT_ID,
    options: { showContent: true },
  });
  return Number(sysObj.data?.content?.fields?.current_epoch ?? 0);
}

async function getContentObjectsNearExpiry(): Promise<ContentObject[]> {
  // Pobierz z własnego indeksera lub odpytaj ContentRegistered events
  const events = await suiClient.queryEvents({
    query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
    order: 'ascending',
    limit: 1000,
  });
  return events.data
    .map(e => e.parsedJson as ContentObject)
    .filter(c => c.status === '0'); // STATUS_ACTIVE
}

async function renewBlob(
  blobId: string,
  blobObjectId: string,
  contentObjectId: string,
  renewCapId: string,
): Promise<void> {
  console.log(`[renewal] Renewing blob ${blobId}`);

  // Krok 1: Rozszerz storage na Walrus
  const newEndEpoch = await walrusClient.extend(blobId, {
    additionalEpochs: RENEWAL_ADD_EPOCHS,
    signer: keypair,
  });

  // Krok 2: Zaktualizuj Content obiekt na Sui
  const tx = new Transaction();
  tx.moveCall({
    target: `${PACKAGE_ID}::content::renew`,
    arguments: [
      tx.object(renewCapId),
      tx.object(contentObjectId),
      tx.pure.u64(newEndEpoch),
    ],
  });

  const result = await suiClient.signAndExecuteTransaction({
    signer: keypair,
    transaction: tx,
    options: { showEffects: true },
  });

  if (result.effects?.status?.status !== 'success') {
    throw new Error(`Renewal tx failed: ${result.effects?.status?.error}`);
  }

  console.log(`[renewal] ✓ blob ${blobId} extended to epoch ${newEndEpoch}`);
}

export async function runRenewalWatchdog(): Promise<void> {
  console.log('[watchdog] Starting renewal check...');

  const currentEpoch = await getCurrentEpoch();
  console.log(`[watchdog] Current epoch: ${currentEpoch}`);

  const contentObjects = await getContentObjectsNearExpiry();
  const expiring = contentObjects.filter(c =>
    Number(c.end_epoch) - currentEpoch <= RENEWAL_THRESHOLD_EPOCHS
  );

  console.log(`[watchdog] ${expiring.length} blobs need renewal`);

  for (const content of expiring) {
    try {
      await renewBlob(
        Buffer.from(content.blob_id).toString('hex'),
        content.blob_object_id,
        content.content_id,
        process.env.RENEW_CAP_ID!,
      );
    } catch (err) {
      console.error(`[watchdog] FAILED renewal for ${content.content_id}:`, err);
      // Wyślij alert (Slack, PagerDuty, email)
      await sendAlert(`Renewal failed for content ${content.content_id}: ${err}`);
    }
  }

  console.log('[watchdog] Renewal check complete');
}

// Uruchom jako cron co godzinę
runRenewalWatchdog().catch(console.error);
```

### Deployment watchdoga

```bash
# Crontab — uruchamiaj co godzinę
0 * * * * cd /app && node dist/ops/renewal-watchdog.js >> /var/log/renewal-watchdog.log 2>&1

# Alternatywnie jako systemd service
# Lub jako GitHub Actions scheduled workflow
```

**Zasada minimalna:** Uruchamiaj watchdoga co najmniej raz na dobę. Blobs wygasają po epokach (~2 tygodnie) — jeden dzień przerwy to mały margines bezpieczeństwa, ale wystarczający jeśli próg alertu to `end_epoch - currentEpoch <= 2`.

---

## Monitoring sald (Balance Monitor)

Każda operacja kosztuje SUI (gas) lub WAL (storage). Zero salda = stop.

```typescript
// ops/balance-monitor.ts

const ALERT_THRESHOLD_SUI  = 0.5;  // SUI — próg alertu
const ALERT_THRESHOLD_WAL  = 10;   // WAL — próg alertu

async function checkBalances(): Promise<void> {
  const operatorAddress = keypair.getPublicKey().toSuiAddress();

  // SUI balance (dla gazu)
  const suiCoins = await suiClient.getBalance({
    owner: operatorAddress,
    coinType: '0x2::sui::SUI',
  });
  const suiBalance = Number(BigInt(suiCoins.totalBalance)) / 1e9;
  if (suiBalance < ALERT_THRESHOLD_SUI) {
    await sendAlert(`⚠️ LOW SUI BALANCE: ${suiBalance.toFixed(4)} SUI (threshold: ${ALERT_THRESHOLD_SUI})`);
  }

  // WAL balance (dla Walrus storage)
  const walCoins = await suiClient.getBalance({
    owner: operatorAddress,
    coinType: '0x356a26eb9343ad7b717b052fcfc1c8cb90ae02b5bbe12a7c75b4b040f3f8d462::wal::WAL',
  });
  const walBalance = Number(BigInt(walCoins.totalBalance)) / 1e9;
  if (walBalance < ALERT_THRESHOLD_WAL) {
    await sendAlert(`⚠️ LOW WAL BALANCE: ${walBalance.toFixed(4)} WAL (threshold: ${ALERT_THRESHOLD_WAL})`);
  }

  console.log(`[balance] SUI: ${suiBalance.toFixed(4)}, WAL: ${walBalance.toFixed(4)}`);
}
```

---

## Migracja kontraktu (Package Upgrade)

Sui packages są immutable by default. Upgrade jest możliwy tylko gdy zachowałeś `UpgradeCap` przy deployu.

### Zasady bezpiecznego upgradu

```
□ Nowe funkcje mogą być dodawane swobodnie
□ Istniejące funkcje publiczne NIE mogą zmienić sygnatury (typy argumentów)
□ Istniejące structs NIE mogą tracić pól (mogą dostawać nowe)
□ Istniejące error codes NIE powinny być zmieniane (off-chain mapowania bazują na nich)
□ Przetestuj upgrade na testnecie przed mainntem — zawsze
```

```bash
# 1. Wprowadź zmiany w kodzie Move
# 2. Zbuduj
sui move build

# 3. Uruchom testy
sui move test

# 4. Uprade (wymaga UpgradeCap)
sui client upgrade \
  --upgrade-capability <UPGRADE_CAP_OBJECT_ID> \
  --gas-budget 200000000

# 5. Zanotuj nowy packageId z outputu (packageId zmienia się po upgrade!)
# 6. Zaktualizuj zmienne środowiskowe w serwisach
# 7. Zaktualizuj frontend — nowy PACKAGE_ID
```

### Po upgradzie

```typescript
// Stary packageId przestaje działać dla NOWYCH transakcji
// Istniejące obiekty wciąż działają — nie trzeba migrować danych
// Stary packageId nadal widoczny w historii (immutable)

// W serwisach operacyjnych: zaktualizuj PACKAGE_ID
const PACKAGE_ID = process.env.PACKAGE_ID!; // upewnij się że .env ma nową wartość
```

---

## Indexer eventów

Aplikacje produkcyjne potrzebują własnego indeksu stanów — nie można polegać tylko na `queryEvents()` w runtime.

### Minimalny indexer

```typescript
// ops/event-indexer.ts

interface IndexedContent {
  content_id:    string;
  blob_id:       string;
  owner:         string;
  end_epoch:     number;
  status:        number;  // 0=active, 1=expired, 2=deleted
  timestamp_ms:  number;
  tx_digest:     string;
}

const db = new Map<string, IndexedContent>(); // W produkcji: PostgreSQL/SQLite

async function indexEvents(fromCursor?: string): Promise<string | null> {
  let cursor: string | null = fromCursor ?? null;

  do {
    const page = await suiClient.queryEvents({
      query: { MoveEventType: `${PACKAGE_ID}::content::ContentRegistered` },
      cursor: cursor ?? undefined,
      order: 'ascending',
      limit: 50,
    });

    for (const event of page.data) {
      const fields = event.parsedJson as any;
      db.set(fields.content_id, {
        content_id:   fields.content_id,
        blob_id:      Buffer.from(fields.blob_id).toString('hex'),
        owner:        fields.creator,
        end_epoch:    Number(fields.end_epoch),
        status:       0, // active at registration
        timestamp_ms: Number(fields.timestamp_ms),
        tx_digest:    event.id.txDigest,
      });
    }

    // Aplikuj ContentExpired, ContentDeleted, ContentRenewed
    const expiredPage = await suiClient.queryEvents({
      query: { MoveEventType: `${PACKAGE_ID}::content::ContentExpired` },
      cursor: cursor ?? undefined,
      order: 'ascending',
      limit: 50,
    });
    for (const event of expiredPage.data) {
      const fields = event.parsedJson as any;
      const existing = db.get(fields.content_id);
      if (existing) existing.status = 1;
    }

    cursor = page.nextCursor ?? null;
  } while (cursor);

  return cursor;
}
```

### Persistence cursora

```typescript
// Zapisuj ostatni cursor żeby nie reindeksować od zera po restarcie
async function saveCursor(cursor: string | null): Promise<void> {
  await fs.writeFile('.indexer-cursor', cursor ?? '', 'utf8');
}

async function loadCursor(): Promise<string | undefined> {
  try {
    const cursor = await fs.readFile('.indexer-cursor', 'utf8');
    return cursor || undefined;
  } catch {
    return undefined; // Pierwsze uruchomienie
  }
}
```

---

## Operacyjny playbook: typowe scenariusze

### Scenariusz 1: Blob wygasł zanim watchdog zdążył odnowić

```
Objawy: GET aggregatora zwraca 404; Content obiekt ma status !== STATUS_ACTIVE
Diagnoza:
  1. walrus blob-status <BLOB_ID> → sprawdź czy "nonexistent"
  2. Sprawdź logs watchdoga — czy był błąd przy próbie odnowienia?
  3. Sprawdź saldo WAL — czy watchdog miał środki?

Jeśli dane są nie do odzyskania:
  1. Poinformuj użytkownika
  2. Jeśli użytkownik ma oryginał → re-upload + migrate_content()
  3. Jeśli dane stracone bezpowrotnie → oznacz Content jako DELETED

Zapobieganie:
  □ Zwiększ RENEWAL_THRESHOLD_EPOCHS z 2 do 5
  □ Dodaj backup alerting gdy saldo WAL < 2× koszt odnowienia wszystkich blobów
```

### Scenariusz 2: Transakcja Sui zawiedzie z "InsufficientGas"

```
Diagnoza:
  sui client balance --address <OPERATOR_ADDRESS>
  → jeśli SUI bliskie zera → doładuj

Tymczasowe obejście:
  Masz ~60 minut zanim watchdog uruchomi się ponownie.
  Prześlij SUI na adres operatora natychmiast.

Zapobieganie:
  □ Alert gdy SUI < 0.5 (powinien dać ~100-200 prostych transakcji)
  □ Osobny adres operatora od adresu deployu/AdminCap
```

### Scenariusz 3: Package upgrade zerwał frontend

```
Objawy: TypeError w konsoli, transakcje odrzucane z "function not found"
Diagnoza:
  1. Sprawdź czy NEXT_PUBLIC_PACKAGE_ID w .env.production to NOWY packageId
  2. Sprawdź czy sygnatury funkcji nie zmieniły się (nowe typy argumentów)
  3. Sprawdź czy externalContracts.ts / deployedContracts.ts zaktualizowane

Fix:
  1. Zaktualizuj PACKAGE_ID w .env.production → redeploy frontend
  2. Jeśli sygnatura się zmieniła → zaktualizuj argumenty w tx.moveCall()
```

### Scenariusz 4: Shared object contention — transakcje odrzucane

```
Objawy: Wiele transakcji na ContentRegistry kończy się błędem concurrency
Diagnoza: Duży ruch na shared obiekcie wymaga serialized consensus

Krótkoterminowo:
  □ Exponential backoff + retry (max 3 próby, opóźnienie 1s/2s/4s)
  □ Queue żądań po stronie serwera

Długoterminowo:
  □ Ogranicz zapisy do shared Registry — przenieś indeksowanie na events
  □ Rozważ shardowanie Registry na wiele obiektów
  □ Owned objects zamiast shared — jeśli nie potrzebujesz on-chain discoverability
```

### Scenariusz 5: Walrus publisher zwraca 429

```
Objawy: HTTP 429 Too Many Requests przy walrusClient.store()
Diagnoza: Rate limiting publicznych endpointów Walrus

Fix:
  1. Exponential backoff: 1s → 2s → 4s → 8s (max 4 próby)
  2. Dla produkcji: rozważ własny węzeł Walrus lub enterprise endpoint

Kod:
  async function storeWithRetry(data: Buffer, opts: object, maxRetries = 4) {
    for (let attempt = 0; attempt < maxRetries; attempt++) {
      try {
        return await walrusClient.store(data, opts);
      } catch (err) {
        if (String(err).includes('429') && attempt < maxRetries - 1) {
          await new Promise(r => setTimeout(r, (2 ** attempt) * 1000));
          continue;
        }
        throw err;
      }
    }
  }
```

---

## Checklist gotowości produkcyjnej

```
MONITORING
□ Watchdog odnowień uruchamia się min. co 24h
□ Alert gdy saldo SUI < 0.5 na koncie operatora
□ Alert gdy saldo WAL < 10 WAL na koncie operatora
□ Alert gdy watchdog zakończy się błędem
□ Logi watchdoga zachowywane min. 30 dni

OPERACJE
□ Indexer eventów uruchomiony i zsynchronizowany
□ Cursor indexera persystowany między restartami
□ Klucz prywatny operatora w zmiennych środowiskowych (nie w kodzie)
□ RenewCap ID w zmiennych środowiskowych
□ Playbook awarii dostępny dla osób dyżurnych

BEZPIECZEŃSTWO
□ AdminCap w osobnym, zimnym portfelu (nie używanym do tx operacyjnych)
□ RenewCap w portfelu operatora (gorący, ale ograniczone uprawnienia)
□ Backup klucza prywatnego operatora w bezpiecznym miejscu
□ UpgradeCap strategia udokumentowana i wdrożona

UPGRADE
□ Procedura upgradu przetestowana na testnecie
□ Rollback plan istnieje (zwykle: stary packageId nadal działa dla istniejących obiektów)
□ Komunikacja do użytkowników przy breaking changes
```

---

<!-- ═══════════════════════════════════════════════════ -->

<!-- ═══════════════════════════════════════════════════ -->
