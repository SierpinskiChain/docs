# TriWallet — sign in and sign with a Sierpinski wallet

**TriWallet** (`https://triwallet.org`) is a browser wallet for SierpinskiChain.
Your dApp talks to it through `@sierpinskichain/sdk/triwallet`: the wallet
opens as a popup, shows a consent screen, and answers over `postMessage`. No
extension, no keys in your app — the user's key stays in the wallet.

A connected account is a v3 `.sp` address. For v3 accounts TriWallet returns
the **hybrid** signature (Ed25519 ‖ ML-DSA-65), so your dApp can submit signed
writes the node accepts: transactions, `callContract`, and any other
caller-auth method.

```sh
npm install @sierpinskichain/sdk
```

```ts
import {
  connectTriWallet, signMessageWithTriWallet, sendTransactionViaTriWallet,
} from "@sierpinskichain/sdk/triwallet";
```

## 1. Sign in — request accounts with a challenge

Pass a challenge so the wallet proves ownership of the account (the response
then carries `signature`, `pubkey` and, for a v3 account, the ML-DSA binding
`pq`):

```ts
const challenge = `MyApp sign-in|${location.origin}|${Date.now()}|${crypto.randomUUID()}`;
const result = await connectTriWallet(undefined, challenge);
// result.accounts          → ["<addr>.sp"]
// result.accountsDetailed  → [{ address, legacyAddress?, pubkey?, spName? }]
// result.signature, result.pubkey   → Ed25519 signature over `challenge`
// result.pq                → { address, alg: 4, pqPubkey, pqSignature }   (v3 accounts)
```

- Choose the address from `result.pq?.address ?? result.accountsDetailed?.[0]?.address ?? result.accounts[0]` —
  the PQ binding names the canonical v3 address even if the wallet also
  reports a legacy alias.
- Verify on your server (or not, for a pure UI sign-in). The Ed25519 half
  verifies with any Ed25519 library over the challenge string; the PQ half
  verifies the same bytes against `pqPubkey` with ML-DSA-65
  (`@noble/post-quantum`). The v3 address commits to both keys
  (`addressV3(alg, pubkey)` in the SDK).
- If you don't need proof, `connectTriWallet()` without a challenge still
  returns the accounts.

Keep the connected address in `localStorage`; the wallet may also report
`migratedFrom` / `legacyAccounts` aliases after an account upgrade.

## 2. Sign a message

```ts
const sig = await signMessageWithTriWallet("hello from my app");
// sig.signature  — hex (Ed25519 signature, without 0x)
// sig.pubkey     — hex Ed25519 public key
// sig.pq         — { alg, pqPubkey, pqSignature } for v3 accounts
```

The wallet signs the **exact bytes of the string** you pass. Anything that
binds the meaning (domain, chain, contract, method, args, timestamp, nonce)
must be written into the string itself — see §4.

## 3. Build the v3 hybrid envelope for the node

The node verifies a signed caller envelope:

| Field | v3 hybrid account |
|---|---|
| `caller_pubkey` | `ed25519_pubkey ‖ ml_dsa_pubkey` (hex) |
| `caller_signature` | `ed25519_sig ‖ ml_dsa_sig` (hex) |
| `caller_alg` | `4` (Ed25519 ‖ ML-DSA-65; `5` = ‖ ML-DSA-87) |
| `caller_sig_version` | `3` |

The SDK normalises the wallet's response (`parseSignResult`), keeping `pq`:

```ts
import { parseSignResult } from "@sierpinskichain/sdk/triwallet";

function callerAuthFields(address: string, sig: ReturnType<typeof parseSignResult>) {
  const strip = (h: string) => h.replace(/^0x/, "");
  const edPk = strip(sig.pubkey), edSig = strip(sig.signature);
  const pq = sig.pq;
  const isV3 = address.replace(/\.sp$/, "").length === 44;
  if (isV3 && (pq?.alg === 4 || pq?.alg === 5) && pq.pqPubkey && pq.pqSignature) {
    return {
      caller_pubkey: edPk + strip(pq.pqPubkey),
      caller_signature: edSig + strip(pq.pqSignature),
      caller_alg: pq.alg,
      caller_sig_version: 3,
    };
  }
  return { caller_pubkey: edPk, caller_signature: edSig, caller_alg: 1, caller_sig_version: 1 };
}
```

A legacy (v1/v2) account has no `pq`; its envelope is Ed25519 only. On testnet
`min_sig_version = 3`, so signed writes (other than legacy-compatible reads)
need a **v3 account** — prompt the user to upgrade in TriWallet if the call is
rejected with `Invalid caller signature`.

## 4. Sign a write — what exactly to sign

The message depends on the RPC method. Keep these byte-for-byte identical to
what the node builds:

| Method | Message (UTF-8 string) | Extra params |
|---|---|---|
| `callContract` **with** `method` (WASM) | `spc-contract-call-v1\|{chain}\|{contract}\|{method}\|{args}\|{ts}\|{nonce}` | — |
| `callContract` KV form (no `method`), `sendTransaction`, `sitePublish`, `deployContract`, … | the binary v3 caller-auth preimage: `SPC/v3` ‖ tag `2` ‖ chain_id(le8) ‖ alg(u8) ‖ lp16(method) ‖ principal(u64 le) ‖ ts(u64 le) ‖ nonce(u64 le) — signed via `signCallerAuthPq` for local keys | — |

`ts` is milliseconds (must be within ±5 min of the node clock); `nonce` must
strictly increase per address (e.g. `Date.now() * 1000`).

### 4a. Log a game (contract call) — the tic-tac-toe example

```ts
import { SierpinskiClient } from "@sierpinskichain/sdk";
import { signMessageWithTriWallet, parseSignResult } from "@sierpinskichain/sdk/triwallet";

const CONTRACT = "HkxK2UhxpLWQNYNQT2nNacZpiZHrdkF4o2DgCgLdFwAR.sp";
const chainId = 2;                        // getNodeInfo().chain_id
const args = `game42|Ada|Grace|X|XXXOO----|${Date.now()}`;
const ts = Date.now();
const nonce = ts * 1000;

const message = `spc-contract-call-v1|${chainId}|${CONTRACT}|record|${args}|${ts}|${nonce}`;
const sig = parseSignResult(await signMessageWithTriWallet(message));
const fields = callerAuthFields(address, sig);

const rpc = new SierpinskiClient({ nodeUrl: "https://fractal.sierpinskichain.com/api/rpc" });
const res = await rpc.rpc("callContract", {
  contract_address: CONTRACT, method: "record", args,
  caller: address, caller_principal: address,
  ...fields, caller_ts_ms: ts, caller_nonce: nonce,
});
// { accepted: true, result: "…" }  or  { accepted: false, error: "…" }
```

Inside a static site hosted on Fractal, use the **same-origin** RPC proxy
instead of an absolute URL: `nodeUrl: `${location.origin}/api/rpc`` (the SDK
appends `/rpc`; the edge forwards `/api/rpc/rpc` to the node and adds the
bearer token server-side).

> **SDK gotcha:** send `callContract` with `SierpinskiClient.rpc(...)` and the
> params above. `ContractClient.callMethod()` compacts the params and drops
> `caller_principal`, which the node rejects with "Missing caller principal".

### 4b. Send SPC (native transfer)

```ts
import { sendTransactionViaTriWalletDetailed } from "@sierpinskichain/sdk/triwallet";

const { hash, from } = await sendTransactionViaTriWalletDetailed({
  from: address, to: recipient, amount: "1.5",   // SPC
});
```

The wallet signs the transfer with the hybrid key and returns the tx hash
(`from` is the address the wallet actually signed from). Alternatively sign
locally with `signTransferPq(key, from, to, amount, nonce, { chainId })` and
submit via `sendTransaction`.

### 4c. Other signed methods (generic caller-auth)

A method like `deployContract` or a `site*` write signs the v3 caller-auth
preimage, which is a **binary** structure (not text). `signMessageWithTriWallet`
signs a string, so to sign a binary preimage with TriWallet you must either
(a) use the SDK helper that builds its text form, if the method accepts it
(`caller_text: true`), or (b) sign locally with the SDK's
`signCallerAuthPq(key, method, principal, nonce, { chainId })` (needs the key).
Fractal's CLI and `scripts/deploy-contract.ts` do (b); a dApp that only reads
and calls contracts only needs (4a)/(4b).

## 5. Transports: popup and redirect

The popup flow works everywhere except **installed PWAs on Safari**
(`window.opener` is null). For those, use the redirect flow:

```ts
import {
  shouldUseRedirectFlow, redirectConnect, redirectSignMessage, consumeWalletRedirect,
} from "@sierpinskichain/sdk/triwallet";

if (shouldUseRedirectFlow()) redirectSignMessage(message);   // navigates away
// On the page TriWallet returns to (same URL + ?spc_response=…):
const res = consumeWalletRedirect();          // null when there is nothing to consume
if (res?.method === "spc_signMessage" && !res.error) {
  const sig = parseSignResult(res.result);    // { signature, pubkey, pq? }
}
```

Helpers: `isStandalonePwa()`, `shouldUseRedirectFlow()`, `redirectConnect()`,
`redirectSignMessage(msg)`, `redirectSendTransaction(params)`,
`redirectRequest(method, params)`, `consumeWalletRedirect()`.

## 6. React bindings

```tsx
import { TriWalletProvider, TriWalletListener, useTriWallet } from "@sierpinskichain/sdk/triwallet-react";

// app root
<TriWalletProvider><TriWalletListener /><App /></TriWalletProvider>;

// inside
const { connect, accounts, isConnecting, error, disconnect } = useTriWallet();
```

`TriWalletListener` mounts the `postMessage` listener — render it once, or
call `listenForWalletResponses()` yourself when using the framework-agnostic
API. For a sign-in with a challenge, call `connectTriWallet(undefined, challenge)`
from `@sierpinskichain/sdk/triwallet` directly: the React hook forwards only
the wallet URL and would drop the challenge.

## 7. The wallet protocol (for debugging)

`connectToTriWallet(walletUrl, method, params, origin)` opens
`https://triwallet.org/dapp/connect?spc_request=<encoded JSON>` in a popup,
where the request is `{ id, method, params, origin }`. The wallet responds with
`window.opener.postMessage({ type: "SPC_RESPONSE", id, result | error }, origin)`
(or navigates back with `?spc_response=<encoded JSON>` in redirect mode).

| Method | Params | Result |
|---|---|---|
| `spc_requestAccounts` | `["", challenge?]` | `{ accounts, accountsDetailed, legacyAccounts?, migratedFrom?, signature?, pubkey?, pq? }` |
| `spc_signMessage` | `[message]` | `{ signature, pubkey, pq? }` (or a JSON-encoded string of it) |
| `spc_sendTransaction` | `[{ from, to, amount, token?, memo? }]` | `{ hash, from? }` |
| `spc_signTypedData` | `[data]` | signature |
| `spc_getBalance` / `spc_resolveName` / `spc_hasSbt` / `spc_getAccountKind` / `spc_createDid` / `spc_openMpcSession` | see types | — |

The wallet only answers to the origin that made the request; a popup the user
closes rejects the promise (`TriWallet was closed before responding`).

## 8. Checklist

- [ ] `connectTriWallet(undefined, challenge)` → verify the challenge
      signature (Ed25519 + ML-DSA-65 over `challenge`, bound to the v3 address).
- [ ] Store the address; show it shortened, link to the explorer.
- [ ] For writes: build the exact message (`spc-contract-call-v1|…` for a
      WASM call), `signMessageWithTriWallet`, concatenate the hybrid halves,
      send `caller` + `caller_principal` + `caller_*` + `caller_ts_ms/nonce`.
- [ ] Fresh `ts` and strictly increasing `nonce` per call.
- [ ] Handle `{ accepted: false, error }` — show the error and let the user
      retry (the sample app's win-log box does this).
- [ ] Offer the redirect flow for Safari PWAs.
- [ ] Keep a fallback for users without TriWallet if the app should work
      without a wallet (the tic-tac-toe sample uses a browser guest wallet).
