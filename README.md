# SierpinskiChain — Developer Docs

Build on **SierpinskiChain (SPC)**: a post-quantum Layer-1 with `.sp` addresses,
WASM smart contracts, and **Fractal** — static web-app hosting served from the
chain.

This directory is the developer-facing entry point. Everything here is
self-contained: you only need a Fractal wallet and the public testnet
endpoints.

| Guide | What you'll learn |
|---|---|
| [fractal.md](./fractal.md) | Host a static site / web app on SierpinskiChain: deploy with the CLI, routes, custom domains, fees, limits |
| [smart-contracts.md](./smart-contracts.md) | Write a WASM contract, deploy it, call it, and sign calls from a wallet |
| [triwallet.md](./triwallet.md) | Add **Sign in with TriWallet** to your dApp and sign transactions / contract calls with the user's wallet |
| [delegated-sessions.md](./delegated-sessions.md) | Sign once, then write: grant a delegate key to call one contract method for an hour — no popup per call |
| [addresses.md](./addresses.md) | `.sp` addresses (v3), hybrid post-quantum keys, and the caller-auth envelope |

## Quick start (5 minutes)

```bash
# 1. A wallet (holds a BIP-39 mnemonic in ~/.fractal/wallet)
npx @sierpinskichain/fractal login
npx @sierpinskichain/fractal wallet balance     # needs a little SPC

# 2. Build a static site (any static export: plain HTML, Vite, Next static export…)
cd my-site && npm run build                     # → dist/

# 3. Publish it
npx @sierpinskichain/fractal deploy dist --name myapp --no-build
# → https://myapp.spcapp.net  (costs 0.20 SPC to post; hosting 5 SPC/month, first month included)
```

```ts
// 4. Call a contract from JavaScript / TypeScript
import { SierpinskiClient, HdWallet } from "@sierpinskichain/sdk";

const client = new SierpinskiClient({ nodeUrl: "https://rpc1.testnet.sierpinskichain.com" });
const info = await client.getNodeInfo();          // { chain_id: 2, chain_time_ms: …, block_time_ms: 1500, … }
```

## Public endpoints (testnet)

| Service | URL |
|---|---|
| RPC proxy (token-free, allow-listed) | `https://fractal.sierpinskichain.com/api/rpc` |
| Blob gateway (Fractal sites) | `https://fractal.sierpinskichain.com/api/gw` |
| Named site | `https://<name>.spcapp.net` |
| RPC (direct node, needs a bearer) | `https://rpc1.testnet.sierpinskichain.com/rpc` |
| Explorer | `https://explorer.sierpinskichain.com` |
| Wallet | `https://triwallet.org` |

Chain id on testnet is **2**. The public RPC proxy above adds the node bearer
server-side and allow-lists the methods a site/app needs (`getNodeInfo`,
`getBalance`, `getContract`, `queryContract`, `callContract`, `deployContract`,
`sendTransaction`, `rpcBatch`, the `site*`/`domain*` methods, …). Writes are
still signed by the caller — the proxy never holds a key.

### Batch queries

To do many reads in one round-trip, use a JSON-RPC 2.0 **batch**: POST an array
of request objects and get an array of responses back, in order. A failing item
is an error object in its slot; the rest still run. Nested batches are rejected.

```json
[
  { "jsonrpc": "2.0", "id": 1, "method": "getNodeInfo", "params": {} },
  { "jsonrpc": "2.0", "id": 2, "method": "getBalance", "params": { "address": "…" } }
]
```

Through the Fractal `/api/rpc` proxy (which allow-lists by `method`, so a bare
array is not passable there), use the named method instead — same engine, same
gates:

```json
{ "jsonrpc": "2.0", "id": 1, "method": "rpcBatch", "params": {
  "requests": [
    { "method": "getNodeInfo", "params": {} },
    { "method": "getBalance", "params": { "address": "…" } }
  ]
} }
```

The SDK wraps it: `await client.rpcBatch([{ method: "getNodeInfo" },
{ method: "getBalance", params: { address } }])` → one `{ result }` / `{ error }`
per request (TS `@sierpinskichain/sdk` 1.15.0+, Dart `sierpinskichain_sdk`
1.17.0+). Requests longer than 100 items are split across several `rpcBatch`
POSTs and results still line up 1:1 with the input; results are aligned by
`id`, so a dropped slot yields a per-item error rather than shifting later
items. Every inner request goes through the normal dispatch path (permission,
signed-caller, actor binding), so a batch can never call a method you could not
call directly. Cap: 1000 items, bounded by the 512 KiB request and 128 KiB
response buffers.

## Sample app

**[SierpinskiChain/tic-tac-toe](https://github.com/SierpinskiChain/tic-tac-toe)**
is a complete sample that uses every guide here: a Zig WASM contract, a static
Next.js app with shadcn/ui, TriWallet sign-in, and deployment on Fractal at
<https://tic-tac-toe.spcapp.net>.

## Repositories

| Repo | Contents |
|---|---|
| [SierpinskiChain/tic-tac-toe](https://github.com/SierpinskiChain/tic-tac-toe) | Sample app (contract + frontend + deploy scripts) |
| [SierpinskiChain/dart-sdk](https://github.com/SierpinskiChain/dart-sdk) | Dart/Flutter SDK |
| `@sierpinskichain/sdk` (npm) | TypeScript SDK: wallet, RPC client, contract client, TriWallet connector |
| `@sierpinskichain/fractal` (npm) | Fractal CLI: deploy sites, domains, wallet |
| [SierpinskiChain/docs](https://github.com/SierpinskiChain/docs) | This directory (developer docs) |

## Conventions

- **Amounts** are integer base units (`μSPC`, 6 decimals) unless written as
  whole SPC: `1 SPC = 1_000_000 μSPC`.
- **Addresses** are `.sp` strings (44-char body + `.sp` in v3). Always treat
  them as opaque strings; never parse or truncate them.
- **Signing** on testnet: the node verifies a signed caller envelope
  (`caller_pubkey`, `caller_signature`, `caller_ts_ms`, `caller_nonce`,
  `caller_alg`, `caller_sig_version`). v3 accounts sign with the hybrid
  Ed25519 ‖ ML-DSA-65 key. See [addresses.md](./addresses.md).
