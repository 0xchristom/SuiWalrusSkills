---
name: monorepo
description: Monorepo structure for Sui + Walrus projects. Canonical directory layout, workspace package.json, env var specification for frontend/ops/scripts, Vercel config, Walrus Sites static export, GitHub Actions CI/CD.
---

<!-- MODULE: monorepo.md                                -->
<!-- ═══════════════════════════════════════════════════ -->

# Monorepo — Struktura projektu, Vercel i deployment

## Co prawdopodobnie zrobiłeś źle

**"Wrzuciłem wszystko do jednego katalogu."** Mieszanie Move, TypeScript i skryptów operacyjnych w jednym folderze sprawia że agenci AI gubią się przy każdej kolejnej zmianie. Każda warstwa ma osobne zależności, osobny build i osobne zmienne środowiskowe — muszą żyć osobno.

**"Skonfigurowałem Vercel przez GUI i jakoś działa."** Bez jawnej konfiguracji `vercel.json` każdy nowy deploy może użyć złych ustawień. Konfiguracja musi być w repozytorium — nie w panelu Vercel.

**"Zmienne środowiskowe wrzuciłem bezpośrednio do kodu."** Package ID, Registry ID, klucze RPC — żaden z tych elementów nie powinien być hardkodowany. Jeśli adres Package ID siedzi w kodzie TypeScript, każdy upgrade kontraktu wymaga ręcznej edycji wielu plików i ryzykuje wyciekiem na git.

**"Mam jeden `.env` dla testnet i mainnet."** Środowiska muszą być izolowane. Jeden błąd w zmiennej i skrypt operacyjny uderzy w mainnet zamiast w testnet.

---

## Kanoniczna struktura monorepo

Każdy projekt Sui + Walrus powinien używać tej struktury. Agenci AI którzy ją ignorują generują projekty niemożliwe do utrzymania.

```
my_project/
│
├── contracts/                        # Warstwa Move (Sui on-chain)
│   ├── Move.toml
│   ├── sources/
│   │   ├── content.move
│   │   ├── registry.move
│   │   └── errors.move
│   └── tests/
│       └── content_tests.move
│
├── sdk/                              # Współdzielone typy i stałe (opcjonalne)
│   ├── package.json
│   ├── src/
│   │   ├── types.ts                  # Typy Content, Dataset, Job
│   │   ├── constants.ts              # MIST_PER_SUI, EPOCH_DURATION_MS
│   │   └── errors.ts                 # parseTransactionError()
│   └── tsconfig.json
│
├── scripts/                          # Jednorazowe skrypty CLI
│   ├── package.json
│   ├── tsconfig.json
│   ├── upload.ts                     # walrusClient.store() → blobObjectId
│   ├── register.ts                   # PTB: register(blob, registry)
│   ├── renew.ts                      # Jednorazowe ręczne odnowienie
│   └── migrate.ts                    # Migracja blob po upgradzie
│
├── ops/                              # Serwisy operacyjne (long-running)
│   ├── package.json
│   ├── tsconfig.json
│   ├── renewal-watchdog.ts           # Cron: odnawia blobs przed wygaśnięciem
│   ├── balance-monitor.ts            # Cron: alert gdy SUI/WAL poniżej progu
│   └── event-indexer.ts              # Daemon: indeksuje eventy Sui
│
├── frontend/                         # Next.js dApp
│   ├── package.json
│   ├── next.config.ts
│   ├── vercel.json                   # Konfiguracja Vercel — MUSI być w repo
│   ├── .env.local                    # Lokalne sekrety — nigdy w git
│   ├── .env.production               # Produkcyjne zmienne — bez sekretów
│   ├── public/
│   │   └── thumbnail.png             # OG image 1200×630
│   ├── app/
│   │   ├── layout.tsx                # metadata z absolutnymi OG URL
│   │   └── page.tsx
│   └── components/
│       ├── AddressDisplay.tsx
│       ├── BlobStatusBadge.tsx
│       └── EpochCountdown.tsx
│
├── .github/
│   └── workflows/
│       ├── test.yml                  # sui move test + tsc na każdy PR
│       └── watchdog.yml             # Scheduled: renewal watchdog co 6h
│
├── package.json                      # Root — workspace config (npm/yarn/pnpm)
└── .gitignore
```

---

## Root `package.json` — konfiguracja workspaces

```json
{
  "name": "my-sui-walrus-project",
  "private": true,
  "workspaces": [
    "sdk",
    "scripts",
    "ops",
    "frontend"
  ],
  "scripts": {
    "build":          "yarn workspace frontend build",
    "dev":            "yarn workspace frontend dev",
    "test:contracts": "cd contracts && sui move test",
    "test:ts":        "tsc --noEmit -p scripts/tsconfig.json && tsc --noEmit -p ops/tsconfig.json",
    "test":           "yarn test:contracts && yarn test:ts",
    "upload":         "yarn workspace scripts ts-node upload.ts",
    "register":       "yarn workspace scripts ts-node register.ts",
    "watchdog":       "yarn workspace ops ts-node renewal-watchdog.ts"
  }
}
```

---

## Zmienne środowiskowe — kompletna specyfikacja

### `frontend/.env.local` (dev, nigdy w git)

```bash
# Sieć
NEXT_PUBLIC_NETWORK=testnet
NEXT_PUBLIC_SUI_RPC=https://fullnode.testnet.sui.io:443
NEXT_PUBLIC_WALRUS_NETWORK=testnet

# Adresy kontraktów (testnet)
NEXT_PUBLIC_PACKAGE_ID=0x...
NEXT_PUBLIC_REGISTRY_ID=0x...
NEXT_PUBLIC_WALRUS_SYSTEM_OBJECT_ID=0x...

# OG / metadata
NEXT_PUBLIC_PRODUCTION_URL=http://localhost:3000
```

### `frontend/.env.production` (produkcja, bez sekretów, może trafić do repo)

```bash
# Sieć
NEXT_PUBLIC_NETWORK=mainnet
NEXT_PUBLIC_SUI_RPC=https://fullnode.mainnet.sui.io
NEXT_PUBLIC_WALRUS_NETWORK=mainnet

# Adresy kontraktów (mainnet — aktualizuj po każdym upgrade)
NEXT_PUBLIC_PACKAGE_ID=0x...
NEXT_PUBLIC_REGISTRY_ID=0x...
NEXT_PUBLIC_WALRUS_SYSTEM_OBJECT_ID=0x...

# OG / metadata — MUSI być absolutny URL produkcji
NEXT_PUBLIC_PRODUCTION_URL=https://twojadomena.wal.app
```

### `ops/.env` (serwisy operacyjne — TYLKO na serwerze, nigdy w repo)

```bash
# Sieć i RPC
NETWORK=mainnet
SUI_RPC=https://fullnode.mainnet.sui.io
WALRUS_NETWORK=mainnet

# Adresy
PACKAGE_ID=0x...
REGISTRY_ID=0x...
WALRUS_SYSTEM_OBJECT_ID=0x...

# Klucze operatora — dedykowany adres BEZ AdminCap
OPERATOR_PRIVATE_KEY=suiprivkey1...
RENEW_CAP_ID=0x...

# Alerty
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...

# Progi
ALERT_THRESHOLD_SUI=0.5
ALERT_THRESHOLD_WAL=10
RENEWAL_THRESHOLD_EPOCHS=2
```

### Reguły zmiennych środowiskowych

```
□ NEXT_PUBLIC_* — widoczne w przeglądarce, NIE umieszczaj sekretów
□ Klucze prywatne — TYLKO w ops/.env, NIGDY w frontend
□ .env.local — zawsze w .gitignore
□ ops/.env — zawsze w .gitignore
□ Wszystkie Package ID w envach — aktualizuj po każdym sui client upgrade
□ NEXT_PUBLIC_PRODUCTION_URL — absolutny URL z https://, NIE localhost
```

---

## Konfiguracja Vercel

### `frontend/vercel.json`

```json
{
  "framework": "nextjs",
  "rootDirectory": "frontend",
  "installCommand": "cd .. && npm install --workspaces",
  "buildCommand": "cd ../.. && npm run build",
  "outputDirectory": ".next",
  "env": {
    "NEXT_PUBLIC_NETWORK": "mainnet",
    "NEXT_PUBLIC_SUI_RPC": "https://fullnode.mainnet.sui.io",
    "NEXT_PUBLIC_WALRUS_NETWORK": "mainnet"
  }
}
```

> **Uwaga:** Sekrety i adresy kontraktów ustaw w panelu Vercel → Settings → Environment Variables, nie w `vercel.json`. Plik `vercel.json` trafia do repo — nie umieszczaj w nim wrażliwych wartości.

### Ustawienia projektu w Vercel

| Pole | Wartość |
|---|---|
| Framework Preset | Next.js |
| Root Directory | `frontend` |
| Build Command | *(domyślny: `next build`)* |
| Output Directory | *(domyślny: `.next`)* |
| Install Command | `cd .. && npm install --workspaces` |
| Node.js Version | 20.x (LTS) |

### Zmienne środowiskowe w panelu Vercel

Dodaj przez Vercel Dashboard → Settings → Environment Variables:

```
NEXT_PUBLIC_PACKAGE_ID         → wartość z mainnet deploy
NEXT_PUBLIC_REGISTRY_ID        → wartość z mainnet deploy
NEXT_PUBLIC_WALRUS_SYSTEM_OBJECT_ID → z docs.wal.app (zależy od sieci)
NEXT_PUBLIC_PRODUCTION_URL     → https://twojadomena.wal.app (lub Vercel URL)
```

### Typowe błędy przy deployu na Vercel

| Błąd | Przyczyna | Fix |
|---|---|---|
| `Cannot find module '@mysten/sui'` | Vercel nie instaluje zależności workspace | Ustaw Install Command na `cd .. && npm install --workspaces` |
| `next: command not found` | Root Directory ustawiony na `/` zamiast `frontend` | Zmień Root Directory na `frontend` |
| Puste zmienne `NEXT_PUBLIC_*` | Zmienne dodane po buildzie bez redeploy | Triggeruj nowy deploy po dodaniu zmiennych |
| OG image jako `localhost:3000` | `NEXT_PUBLIC_PRODUCTION_URL` nie ustawione | Dodaj zmienną z absolutnym URL przed buildem |
| Build pass, strona 404 | Brak `output: "export"` dla static hosting | Vercel obsługuje dynamiczny routing — `output: "export"` usuń jeśli używasz Vercel |

---

## Deployment na Walrus Sites (alternatywa dla Vercel)

Walrus Sites to natywna opcja dla aplikacji Sui — cały frontend żyje na Walrus, ownership zarządzane przez Sui obiekt. Bez Vercel, bez AWS, bez central point of failure.

### Kiedy Walrus Sites, kiedy Vercel

| | Walrus Sites | Vercel |
|---|---|---|
| Centralizacja | Zero — storage na Walrus, ownership na Sui | Scentralizowany CDN |
| Censorship resistance | Tak | Nie |
| Server-side rendering | Nie (tylko static export) | Tak |
| Deploy czas | ~2 min | ~3 min |
| Koszt | WAL za epochs | Free tier / płatne |
| Nadaje się dla | DAO frontends, trustless dApps | Aplikacje z SSR/API routes |

### Konfiguracja `next.config.ts` dla static export

```typescript
// frontend/next.config.ts
import type { NextConfig } from 'next';

const isStaticExport = process.env.STATIC_EXPORT === 'true';

const nextConfig: NextConfig = {
  // Static export dla Walrus Sites — wymagane
  ...(isStaticExport && {
    output: 'export',
    trailingSlash: true,          // KRYTYCZNE — bez tego routing się łamie na IPFS/Walrus
    images: { unoptimized: true }, // next/image nie działa w static export
  }),
};

export default nextConfig;
```

### Build i deploy na Walrus Sites

```bash
# 1. Zbuduj jako static export
cd frontend
STATIC_EXPORT=true \
NEXT_PUBLIC_PRODUCTION_URL=https://twoja-nazwa.wal.app \
NEXT_PUBLIC_NETWORK=mainnet \
npm run build

# 2. Sprawdź że każda strona ma swój katalog
ls out/*/index.html

# 3. Deploy na Walrus Sites
site-builder publish ./out --epochs 52   # ~1 rok przechowywania

# 4. Przy aktualizacji — nie tworzy nowego Site obiektu, aktualizuje istniejący
site-builder update <SITE_OBJECT_ID> ./out
```

### Weryfikacja po deploy

```bash
# Sprawdź że Site obiekt istnieje na Sui
sui client object <SITE_OBJECT_ID>

# Otwórz w przeglądarce
# https://<SITE_OBJECT_ID>.wal.app
# lub jeśli masz SuiNS:
# https://twoja-nazwa.wal.app
```

---

## GitHub Actions — CI/CD

### `.github/workflows/test.yml` — testy na każdy PR

```yaml
name: Test

on:
  pull_request:
    branches: [main]

jobs:
  contracts:
    name: Move contracts
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Sui CLI
        run: |
          cargo install --locked --git https://github.com/MystenLabs/sui.git sui
      - name: Build
        run: cd contracts && sui move build
      - name: Test
        run: cd contracts && sui move test

  typescript:
    name: TypeScript
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm install --workspaces
      - name: Type check
        run: |
          npx tsc --noEmit -p scripts/tsconfig.json
          npx tsc --noEmit -p ops/tsconfig.json
          npx tsc --noEmit -p frontend/tsconfig.json
```

### `.github/workflows/watchdog.yml` — renewal watchdog co 6 godzin

```yaml
name: Renewal Watchdog

on:
  schedule:
    - cron: '0 */6 * * *'   # Co 6 godzin
  workflow_dispatch:          # Możliwość ręcznego uruchomienia

jobs:
  watchdog:
    name: Check and renew expiring blobs
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm install --workspaces
      - name: Run watchdog
        run: npm run watchdog
        env:
          NETWORK:                    mainnet
          SUI_RPC:                    https://fullnode.mainnet.sui.io
          WALRUS_NETWORK:             mainnet
          PACKAGE_ID:                 ${{ secrets.PACKAGE_ID }}
          REGISTRY_ID:                ${{ secrets.REGISTRY_ID }}
          WALRUS_SYSTEM_OBJECT_ID:    ${{ secrets.WALRUS_SYSTEM_OBJECT_ID }}
          OPERATOR_PRIVATE_KEY:       ${{ secrets.OPERATOR_PRIVATE_KEY }}
          RENEW_CAP_ID:               ${{ secrets.RENEW_CAP_ID }}
          SLACK_WEBHOOK_URL:          ${{ secrets.SLACK_WEBHOOK_URL }}
          RENEWAL_THRESHOLD_EPOCHS:   "3"
```

> **Klucze w GitHub Secrets:** Idź do Settings → Secrets and variables → Actions → New repository secret. Nigdy nie commituj klucza prywatnego operatora.

---

## `.gitignore` dla całego monorepo

```gitignore
# Zależności
node_modules/
**/node_modules/

# Buildy
.next/
out/
dist/
build/

# Zmienne środowiskowe — NIGDY w repo
.env
.env.local
.env*.local
ops/.env
scripts/.env

# Klucze i sekrety
*.pem
*.key
suiprivkey*

# Sui / Move
contracts/build/

# Logi
*.log
/var/log/

# OS
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
```

---

## Checklist przed pierwszym deployem produkcyjnym

```
STRUKTURA
□ Każda warstwa w osobnym katalogu: contracts/ scripts/ ops/ frontend/
□ Root package.json z workspaces skonfigurowanymi
□ .gitignore pokrywa wszystkie .env i klucze prywatne

ZMIENNE ŚRODOWISKOWE
□ frontend/.env.local istnieje i nie jest w git
□ NEXT_PUBLIC_PRODUCTION_URL ustawiony jako absolutny URL (nie localhost)
□ Adresy kontraktów w envach, nie hardkodowane w kodzie
□ ops/.env na serwerze/GitHub Secrets, nie w repo

VERCEL (jeśli używasz)
□ vercel.json w frontend/ i zacommitowany do repo
□ Root Directory ustawiony na frontend
□ Install Command: cd .. && npm install --workspaces
□ Zmienne środowiskowe dodane w panelu Vercel
□ Node.js 20.x ustawiony w Vercel

WALRUS SITES (jeśli używasz)
□ next.config.ts ma output: 'export' + trailingSlash: true dla static export
□ ls out/*/index.html — każda strona ma katalog po buildzie
□ NEXT_PUBLIC_PRODUCTION_URL wskazuje na *.wal.app URL

CI/CD
□ GitHub Actions test.yml uruchamia sui move test i tsc na każdy PR
□ GitHub Actions watchdog.yml scheduled co 6h z sekretami w GitHub Secrets
□ Klucz prywatny operatora TYLKO w GitHub Secrets, nigdy w kodzie

PO DEPLOY
□ Otwórz aplikację w przeglądarce i kliknij przez każdy flow
□ Sprawdź OG image przez https://opengraph.xyz lub podobne
□ Sprawdź że PACKAGE_ID w envach odpowiada deployowi na chainie
□ Uruchom watchdog ręcznie (workflow_dispatch) i sprawdź logi
```
