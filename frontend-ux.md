---
name: frontend-ux
description: Frontend UX rules for Sui + Walrus dApps. waitForTransaction pattern (critical - dapp-kit resolves on signature not block confirmation), on-chain button states, two-phase upload flow, mobile deep-linking, epoch-to-date conversion, address display, blob status badges, env vars, pre-deploy checklist.
---

<!-- MODULE: frontend-ux.md                             -->
<!-- ═══════════════════════════════════════════════════ -->

# Frontend UX — Mandatory Rules for Sui + Walrus dApps

## What You Probably Got Wrong

**"The button works."** Working is not the standard. Does it disable on click? Does it show a spinner? Does it stay disabled until the transaction confirms onchain? Does it show an error when the user rejects? AI models skip all of this, every time.

**"I'm using useSignAndExecuteTransaction."** It resolves on signature, not block confirmation. Without chaining `suiClient.waitForTransaction`, your button re-enables while the transaction is still processing. See Rule 1.

**"I'm showing the address."** As raw hex? That's not showing it. Sui addresses are long — raw `0x1a2b...` without truncation, a copy button, and an explorer link is a UX failure.

**"I handle errors."** `console.error(e)` is not error handling. The user must see a readable inline message, not silence or a button reset.

**"I connected Walrus upload with the Sui transaction."** Upload is HTTP — if the user interrupts after upload but before the transaction, they paid WAL and have no Content object. It must be a PTB or you have a problem.

---

## Rule 1: useSignAndExecuteTransaction resolves on SIGNATURE — chain waitForTransaction

> ⚠️ **THIS IS THE #1 dapp-kit INTEGRATION BUG SHIPPED TO PRODUCTION.** Unlike some EVM libraries that wait for block confirmation, `useSignAndExecuteTransaction` resolves the promise immediately after the user signs and the payload is broadcast. It does NOT await block finality. The user clicks "Register", signs in the wallet, comes back — the button is active again — clicks again — duplicate transaction sent.

**The button MUST be disabled and show a spinner from click until `effects.status.status === 'success'` is confirmed on-chain.**

```typescript
import { useSignAndExecuteTransaction } from '@mysten/dapp-kit';
import { useSuiClient } from '@mysten/dapp-kit';

const { mutateAsync: signAndExecute } = useSignAndExecuteTransaction();
const suiClient = useSuiClient();

const [isRegistering, setIsRegistering] = useState(false);

async function handleRegister() {
  setIsRegistering(true);
  try {
    // Step 1: sign and broadcast (resolves immediately after signing)
    const result = await signAndExecute({ transaction: buildPTB(blobObjectId) });

    // Step 2: MUST wait for block finality — do not skip this
    await suiClient.waitForTransaction({
      digest: result.digest,
      options: { showEffects: true },
    });

    // Step 3: only now check success
    if (result.effects?.status?.status !== 'success') {
      throw new Error(result.effects?.status?.error ?? 'Transaction failed');
    }

    onSuccess(result);
  } catch (e) {
    setError(parseTransactionError(e));
  } finally {
    setIsRegistering(false);  // only re-enable after finality confirmed
  }
}

<button disabled={isRegistering} onClick={handleRegister}>
  {isRegistering ? 'Registering on Sui...' : 'Register'}
</button>
```

Every transaction button must have its **own separate loading state**. Never share `isLoading` across multiple buttons.

---

## Rule 2: Four-state flow — Connect → Network → Upload → Register

When a user wants to perform an action, there are FOUR states. Show exactly ONE primary button at a time:

```
1. No wallet?         → Button: "Connect wallet"
2. Wrong network?     → Button: "Switch to Sui Mainnet"
3. No file selected?  → Button: "Select file" (or drop zone)
4. Ready?             → Button: "Upload and register"
```

> **Never show the text "Connect wallet to continue."** Show a button. The user should always have exactly one thing to click.

```typescript
import { useCurrentAccount, useConnectModal } from '@mysten/dapp-kit';

const account     = useCurrentAccount();
const { connect } = useConnectModal();

const notConnected = !account;
const wrongNetwork = account && !isSuiMainnet(account.chains);
const noFile       = !selectedFile;

{notConnected ? (
  <button onClick={connect} className="btn btn-primary btn-lg w-full">
    Connect wallet
  </button>
) : wrongNetwork ? (
  <button onClick={switchToMainnet} disabled={isSwitching} className="btn btn-warning w-full">
    {isSwitching ? 'Switching...' : 'Switch to Sui Mainnet'}
  </button>
) : noFile ? (
  <label className="btn btn-outline w-full cursor-pointer">
    Select file
    <input type="file" className="hidden" onChange={handleFileSelect} />
  </label>
) : (
  <button onClick={handleUploadAndRegister} disabled={isUploading || isRegistering} className="btn btn-primary w-full">
    {isUploading ? 'Uploading to Walrus...' : isRegistering ? 'Registering on Sui...' : 'Upload and register'}
  </button>
)}
```

---

## Rule 3: Mobile deep-linking

On mobile, after triggering a transaction, the user must switch to their wallet app to sign. The wallet app will not open automatically.

dapp-kit uses the `@mysten/wallet-standard` API registry for wallet discovery — it detects browser extensions, mobile deep-link integrations (Sui Wallet, Phantom Sui), and WalletConnect bridges simultaneously without custom detection logic.

**Pattern: fire the transaction first, then deep-link after a delay.**

```typescript
async function signAndOpen(writeFn: () => Promise<any>) {
  const promise = writeFn();  // Fire TX — relay begins immediately

  setTimeout(() => {
    const isMobile = /iPhone|iPad|Android/i.test(navigator.userAgent);
    if (!isMobile || window.suiWallet) return;  // skip desktop or in-app browser

    // Get wallet info from dapp-kit's useCurrentWallet hook
    // connector.id from wallet-standard registry identifies the wallet
    // Phantom Sui: https://phantom.app/ul/v1/ (universal link) or phantom://
    openWalletDeepLink(walletConnectorId);
  }, 2000);  // 2s: allow WalletConnect relay to propagate before opening wallet

  return promise;
}

// Usage: wrap every write call
await signAndOpen(() => signAndExecute({ transaction: buildPTB(blobObjectId) }));
```

**Why 2 seconds:** `signAndExecuteTransaction` must estimate gas, encode calldata, and relay the signing request through WalletConnect servers. Opening the wallet before relay completes = user sees nothing to sign.

**Known mobile deep-link URIs:**
- Phantom (Sui/Solana): `https://phantom.app/ul/v1/` (universal link, recommended) or `phantom://`
- Sui Wallet: verify current scheme from `@mysten/wallet-standard` registry — scheme may change

---

## Rule 4: Address display — always truncate + link + copy

Every time you display a Sui address, use this component or equivalent:

```typescript
function AddressDisplay({ address }: { address: string }) {
  const short    = `${address.slice(0, 6)}...${address.slice(-4)}`;
  const explorer = `https://suiexplorer.com/address/${address}`;

  return (
    <span className="inline-flex items-center gap-1 font-mono text-sm">
      <a href={explorer} target="_blank" rel="noopener noreferrer"
         className="hover:underline">{short}</a>
      <button
        onClick={() => navigator.clipboard.writeText(address)}
        title="Copy address"
        className="opacity-60 hover:opacity-100"
      >
        📋
      </button>
    </span>
  );
}

// ✅ CORRECT
<AddressDisplay address={content.owner} />

// ❌ WRONG — raw hex with no context
<span>{content.owner}</span>
```

This applies to ALL addresses: content owner, Package ID, wallet address, Object IDs.

---

## Rule 5: Epochs as dates — never raw numbers

Walrus operates on epochs but users don't know what an epoch is. Always translate to dates and remaining time.

```typescript
const EPOCH_DURATION_MS = 14 * 24 * 60 * 60 * 1000; // exactly 2 weeks

function epochToDate(epoch: number, currentEpoch: number): Date {
  const epochsFromNow = epoch - currentEpoch;
  return new Date(Date.now() + epochsFromNow * EPOCH_DURATION_MS);
}

function formatExpiry(endEpoch: number, currentEpoch: number): string {
  const expiryDate    = epochToDate(endEpoch, currentEpoch);
  const msRemaining   = expiryDate.getTime() - Date.now();
  const daysRemaining = Math.floor(msRemaining / (1000 * 60 * 60 * 24));

  if (daysRemaining < 0)   return 'Expired';
  if (daysRemaining === 0) return 'Expires today';
  if (daysRemaining < 14)  return `Expires in ${daysRemaining} days ⚠️`;
  return `Expires ${expiryDate.toLocaleDateString()} (~${Math.floor(daysRemaining / 7)} weeks)`;
}

// ✅ CORRECT
<div className={daysRemaining < 14 ? 'text-warning' : 'text-muted'}>
  {formatExpiry(content.end_epoch, currentEpoch)}
</div>

// ❌ WRONG
<p>end_epoch: {content.end_epoch}</p>
```

---

## Rule 6: Sizes and costs in human-readable units

Users don't think in MIST or WAL.

```typescript
const MIST_PER_SUI = 1_000_000_000n;

function formatSui(mist: bigint): string {
  return `${(Number(mist) / Number(MIST_PER_SUI)).toFixed(4)} SUI`;
}

function formatBytes(bytes: number): string {
  if (bytes < 1024)             return `${bytes} B`;
  if (bytes < 1024 * 1024)      return `${(bytes / 1024).toFixed(1)} KB`;
  if (bytes < 1024 ** 3)        return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
  return `${(bytes / (1024 ** 3)).toFixed(2)} GB`;
}

// ✅ CORRECT
<p>Size: <strong>{formatBytes(content.blob_size)}</strong></p>
<p>Renewal cost: <strong>{formatSui(renewalCostMist)}</strong></p>

// ❌ WRONG
<p>size: {content.blob_size}</p>
<p>cost: {renewalCostMist} MIST</p>
```

---

## Rule 7: File upload — preview, size validation, two-phase progress

Always show a preview before upload and enforce the size limit on the frontend — before the user spends WAL.

```typescript
const MAX_APP_BYTES = 10 * 1024 * 1024; // 10 MB — your business rule

function FilePreview({ file }: { file: File }) {
  const isImage  = file.type.startsWith('image/');
  const url      = useMemo(() => URL.createObjectURL(file), [file]);
  const tooLarge = file.size > MAX_APP_BYTES;

  return (
    <div className="border rounded-lg p-4 space-y-2">
      {isImage && <img src={url} className="max-h-48 rounded object-contain" alt="preview" />}
      <p className="text-sm font-medium">{file.name}</p>
      <p className={`text-sm ${tooLarge ? 'text-error' : 'text-muted'}`}>
        {formatBytes(file.size)}
        {tooLarge && ` — exceeds ${formatBytes(MAX_APP_BYTES)} limit`}
      </p>
    </div>
  );
}
```

**Two-phase upload has two loading states.** HTTP upload to Walrus and the Sui registration transaction are separate operations — show the user where they are in the process.

```typescript
const [isUploading, setIsUploading]     = useState(false);  // Walrus HTTP
const [isRegistering, setIsRegistering] = useState(false);  // Sui transaction

// In the button:
{isUploading ? 'Uploading to Walrus...' : isRegistering ? 'Registering on Sui...' : 'Upload and register'}
```

If the Sui transaction fails after successful Walrus upload: show the `blob_id` and inform the user their file exists on Walrus — they paid WAL and should know.

---

## Rule 8: Transaction error translation — readable inline message

When a Sui transaction fails, the user must see a readable explanation. Not a hex error code. Not a button reset. Not `console.error`.

```typescript
function parseTransactionError(error: unknown): string {
  const msg = String(error);

  if (msg.includes('User rejected') || msg.includes('rejected the request'))
    return 'Transaction rejected in wallet.';
  if (msg.includes('Insufficient gas') || msg.includes('Cannot pay gas'))
    return 'Insufficient SUI balance for gas fees.';
  if (msg.includes('EBlobNotCertified') || msg.includes(', 1)'))
    return 'Blob not yet certified by Walrus. Wait a moment and try again.';
  if (msg.includes('EBlobTooLarge') || msg.includes(', 4)'))
    return 'File too large. Maximum size is 10 MB.';
  if (msg.includes('EBlobEmpty') || msg.includes(', 3)'))
    return 'Cannot register an empty file.';
  if (msg.includes('ENotOwner') || msg.includes(', 10)'))
    return 'You do not have permission for this action.';
  if (msg.includes('EContentNotActive') || msg.includes(', 20)'))
    return 'Content has expired or been deleted.';
  if (msg.includes('429') || msg.includes('Too Many Requests'))
    return 'Walrus rate limit hit. Wait a moment and try again.';
  if (msg.includes('network') || msg.includes('fetch'))
    return 'Network error. Check your connection and try again.';

  return 'Transaction failed. Please try again.';
}

// Display inline under the button — not as a toast
{txError && (
  <div role="alert" className="alert alert-error mt-3 text-sm">
    <span>{txError}</span>
    <button onClick={() => setTxError(null)} className="btn btn-ghost btn-xs">✕</button>
  </div>
)}
```

Map **all** error codes from your `errors.move`. If you can't parse the error, show something — never silence.

---

## Rule 9: Blob status badge

The user must see the storage state of every file. Never assume a blob is available.

```typescript
type BlobStatus = 'active' | 'expiring-soon' | 'expired' | 'unknown';

function getBlobStatus(endEpoch: number, currentEpoch: number): BlobStatus {
  if (endEpoch === 0)                return 'unknown';
  if (currentEpoch >= endEpoch)      return 'expired';
  if (endEpoch - currentEpoch <= 2)  return 'expiring-soon';
  return 'active';
}

const statusConfig = {
  'active':        { label: 'Active',          className: 'badge-success' },
  'expiring-soon': { label: 'Expiring soon',   className: 'badge-warning' },
  'expired':       { label: 'Expired',         className: 'badge-error'   },
  'unknown':       { label: 'Unknown',         className: 'badge-ghost'   },
} as const;

const status = getBlobStatus(content.end_epoch, currentEpoch);
const cfg    = statusConfig[status];

<span className={`badge ${cfg.className}`}>{cfg.label}</span>
{status === 'expiring-soon' && (
  <button onClick={() => openRenewalModal(content)} className="btn btn-xs btn-warning ml-2">
    Renew
  </button>
)}
{status === 'expired' && (
  <p className="text-error text-xs mt-1">Data may have been purged from Walrus storage nodes.</p>
)}
```

---

## Rule 10: Never hardcode network config — use environment variables

```typescript
// ❌ WRONG — hardcoded
const PACKAGE_ID = '0xabc123...';
const RPC_URL    = 'https://fullnode.mainnet.sui.io';

// ✅ CORRECT — env vars with testnet fallback in dev
const PACKAGE_ID  = process.env.NEXT_PUBLIC_PACKAGE_ID  ?? '';
const REGISTRY_ID = process.env.NEXT_PUBLIC_REGISTRY_ID ?? '';
const RPC_URL     = process.env.NEXT_PUBLIC_SUI_RPC ?? 'https://fullnode.testnet.sui.io:443';
const NETWORK     = process.env.NEXT_PUBLIC_NETWORK ?? 'testnet';

const walrusClient = new WalrusClient({
  network: NETWORK as 'mainnet' | 'testnet',
  suiClient,
});
```

`.env.local` must be in `.gitignore`. Never commit secrets.

---

## Pre-Deploy Checklist

```
WALLET AND TRANSACTIONS
□ useSignAndExecuteTransaction chained with suiClient.waitForTransaction before re-enabling buttons
□ Every button has its own separate loading state — never shared isLoading
□ Button stays disabled until effects.status.status === 'success' — not just until wallet signs
□ Walrus HTTP upload and Sui registration have separate loading states with descriptive text
□ Every failed transaction shows a readable inline error message (not console.error)

MOBILE
□ Mobile deep-linking tested on a real device
□ signAndOpen pattern used: fire TX first, deep-link after 2s delay
□ Wallet app opens with the transaction ready to sign

ADDRESSES AND VALUES
□ No raw hex address displayed without truncation + explorer link + copy button
□ Epochs translated to human-readable dates and time remaining (never raw epoch numbers)
□ File sizes displayed in KB/MB/GB (never raw bytes)
□ MIST converted to SUI with 4 decimal places

WALRUS SPECIFIC
□ File size limit enforced on frontend before upload — not just in Move contract
□ Blob status badge (active/expiring soon/expired) visible on every Content item
□ Renew button appears when blob expires within 2 epochs
□ File upload shows preview + size before sending
□ If Sui tx fails after successful Walrus upload: UI shows blob_id and explains the file exists

CONFIGURATION
□ All Package IDs, Registry IDs, and RPC URLs in environment variables
□ Network (mainnet/testnet) controlled by environment variable
□ No production addresses hardcoded in source files
□ .env.local in .gitignore
□ dapp-kit starter template branding removed: tab title, footer attribution, Radix UI placeholders, README
□ testnet aggregator URLs absent from production build
  grep -rn "walrus-testnet" frontend/src/  ← must return nothing in production
```

---

<!-- ═══════════════════════════════════════════════════ -->
