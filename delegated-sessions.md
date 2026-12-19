# Delegated contract-write sessions

A delegated session lets an app call **one contract method** as the user
**without a wallet popup per call**: the user signs a short-lived grant once,
and the app signs each call with a delegate key until expiry.

Use it for "chat" or "post" style apps: the owner signs once, then the app
writes a stream of small calls. The delegate is a **messaging credential, not a
second account** — it can never move SPC, submit a state op, or touch any other
contract or method.

> Normative spec (wire layouts, preimages, verification rules):
> [`docs/delegated-contract-write-session.md`](../delegated-contract-write-session.md).
> This guide is the developer-facing walkthrough.

## What the delegate can and cannot do

| Delegate key can | Delegate key cannot |
|---|---|
| `callContract` on the **one** contract + method named in the grant | call any other contract or method |
| call it as the owner (`caller` = owner `.sp`, so the contract sees the owner) | call after `expiry_ms` or after revocation |
| call repeatedly until `max_uses` (if set) or expiry | send SPC / token transfers |
| | submit banking, private-state, accounting, KYC, treasury, multisig, custody, payment, pool, price, site ops |

A grant is bounded to one hour (`expiry_ms ≤ block time + 1 h`, enforced at
apply time) and can be revoked at any time by the owner.

> **Timeout deadlines are chain time, not wall clock.** The node's block clock
> is synthetic: a block's timestamp is `height × block_time_ms` (1,500 ms on
> testnet), *not* `Date.now()`. A grant's `expiry_ms` is compared against that
> block timestamp, so a `Date.now() + 1h` expiry looks roughly 70,000 years in
> the future to the node and is **rejected at apply time** (silently — the RPC
> still answers `status: ok`, and the next delegated call then fails with
> `Caller does not match provided public key`). Read the node's clock from
> `getNodeInfo().chain_time_ms` and compute the expiry from it. See
> [§7 Chain time, not wall clock](#7-chain-time-not-wall-clock).

## How it works

```mermaid
sequenceDiagram
    participant Owner as Owner wallet
    participant Node as Node
    participant App as Your app

    Owner->>Node: callerDelegateGrant (owner-signed op)
    Node-->>App: grant committed for (owner, delegate key, contract, method, expiry)
    loop each write until expiry
        App->>Node: callContract { caller: owner, delegate_pubkey, delegate_signature }
        Node->>Node: verify live grant + delegate signature
    end
```

1. **Grant** — the owner signs an op (`callerDelegateGrant`) that authorizes a
   delegate public key to call `contract_address.method` until `expiry_ms`.
2. **Delegate calls** — the app signs the chain-bound delegate preimage with the
   delegate key and submits `callContract` with `delegate_pubkey` /
   `delegate_signature` instead of `caller_pubkey` / `caller_signature`.
3. **Verify** — the node checks the committed grant (scope, expiry, use cap)
   and the signature, then runs the contract exactly as an owner call. The
   contract's `host_getCaller` still returns the owner's `.sp` address.

## 1. Prepare the grant preimage (owner-facing)

`callerDelegatePrepare` is public and state-free: it returns the op hash and
the `spc-state-op-v1` preimage the **owner** signs.

```json
{ "jsonrpc": "2.0", "id": 1, "method": "callerDelegatePrepare",
  "params": {
    "address": "<owner .sp>",
    "delegate_pubkey": "<hex of the delegate public key; hybrid ed25519‖ml_dsa65 on a min_sig_version 3 chain>",
    "delegate_alg": 4,
    "contract_address": "<contract .sp>",
    "method": "sendOne",
    "expiry_ms": 24199500,
    "max_uses": 0,
    "nonce": 1797645899000
  }
}
```

`expiry_ms` here is **chain time** (`getNodeInfo().chain_time_ms + up to 1 h`),
not `Date.now()`. The example value (24,199,500 ms ≈ height 16,133 × 1,500 ms)
is what a grant minted at testnet height ~16,110 would use.

> **Delegate key algorithm.** A chain with `--min-sig-version 3` (testnet,
> mainnet) refuses an Ed25519-only delegate, so use a **hybrid** delegate key:
> `delegate_alg: 4`, `delegate_pubkey` = `ed25519_pk(32) ‖ ml_dsa65_pk(1952)`,
> and keep the 64-byte secret `ed25519_seed(32) ‖ ml_dsa65_seed(32)` for signing
> (`delegate_sig_version: 3`). An Ed25519-only delegate (`alg 1`, version 2) is
> accepted only where `min_sig_version` allows it.

Response:

```json
{ "op_type": 85, "op_hash": "<hex>", "principal": 12345,
  "preimage": "spc-state-op-v1|2|85|<op_hash>|<principal>|<nonce>" }
```

The owner wallet signs `preimage` (Ed25519 or the v3 hybrid envelope) — this is
the same state-op proof used by `appPrepare`/`sitePrepare`.

## 2. Submit the grant

```json
{ "jsonrpc": "2.0", "id": 2, "method": "callerDelegateGrant",
  "params": {
    "address": "<owner .sp>",
    "delegate_pubkey": "<hex>", "delegate_alg": 4,
    "contract_address": "<contract .sp>", "method": "sendOne",
    "expiry_ms": 24199500, "max_uses": 0, "nonce": 1797645899000,
    "proof": { "pubkey": "<owner pubkey hex>", "signature": "<owner sig hex>",
               "nonce": 1797645899000, "alg": 4, "sig_version": 3 }
  }
}
```

- `proof` is the owner's signature over the `callerDelegatePrepare` preimage.
  `alg` / `sig_version` follow the usual envelope rules (Ed25519 = 1 / 2;
  v3 hybrid = 4 / 3).
- `expiry_ms` must be in the **future in chain time** and at most **one hour**
  from the grant block's timestamp (`expiry_ms > now_ms`, `expiry_ms ≤ now_ms + 3,600,000`,
  where `now_ms = height × block_time_ms`). A wall-clock expiry is rejected at
  apply time; use `getNodeInfo().chain_time_ms` and see §7.
- `max_uses` is `0` for unbounded, or a cap on the number of delegated calls.
- Response: `{ "status": "ok", "owner": "<owner .sp>", "height": <n> }`.

The grant is an owner-signed state op (`caller_delegate_grant = 85`). The RPC
verifies the owner's `spc-state-op-v1` `proof` inside the handler; it does not
need the generic `caller_*` envelope (the two methods are exempt from the
generic signed-caller gate, like `appPrepare`/`sitePrepare`).

## 3. Make a delegated call

Sign the delegate preimage with the delegate key:

```
spc-contract-call-delegate-v1|<chain_id>|<owner_sp>|<contract_sp>|<method>|<args>|<ts_ms>|<nonce>
```

Then submit `callContract` exactly as a normal call, except the proof fields
are the delegate's:

```json
{ "jsonrpc": "2.0", "id": 3, "method": "callContract",
  "params": {
    "contract_address": "<contract .sp>",
    "method": "sendOne",
    "args": "conv1|7|hello",
    "caller": "<owner .sp>",
    "delegate_pubkey": "<hex>", "delegate_signature": "<hex>",
    "delegate_alg": 4, "delegate_sig_version": 3,
    "caller_ts_ms": 1797645899123, "caller_nonce": 11
  }
}
```

- `caller` is still the **owner's** `.sp` address; the contract sees the owner.
  The delegate key is what signs (`delegate_*` fields), and it must match a
  live grant for this contract and method.
- `caller_ts_ms` must be within ±5 minutes of the node's **wall clock**
  (`Date.now()`). This is different from `expiry_ms`, which is chain time.
- `caller_nonce` is the delegate's own counter and must strictly increase per
  delegate key (it is tracked separately from the owner's nonces).
- `caller` and `contract_address` + `method` must match the grant's scope, or
  the call is refused (`Caller principal/signature mismatch`).
- The response is the same as an owner call
  (`{ accepted, contract_address, method, tx_hash, result }`).

## 4. Using the SDK

The SDK ships the wire helpers (`@sierpinskichain/sdk` 1.14.0+):

```ts
import { ed25519 } from "@noble/curves/ed25519";
import { toHex } from "@sierpinskichain/sdk";
import {
  contractDelegateCallMessage,
  delegatePubkeyHash,
  deriveGrantId,
  encodeDelegateGrantOp,
  encodeDelegateRevokeOp,
} from "@sierpinskichain/sdk";
```

- `contractDelegateCallMessage(chainId, owner, contract, method, args, tsMs, nonce)`
  → the exact UTF-8 bytes the delegate signs.
- `encodeDelegateGrantOp({ owner, delegatePubkey, contract, method, expiryMs, maxUses, grantNonce, delegateAlg? })`
  → the `caller_delegate_grant` op bytes (what `callerDelegatePrepare` hashes).
- `encodeDelegateRevokeOp(owner, grantId, pkHash?)` → the revoke op bytes.
- `deriveGrantId(owner, delegatePubkey, contract, method)` → the grant id you
  pass to `callerDelegateRevoke` (or to revoke by key).
- `delegatePubkeyHash(pk)` → `BLAKE3-256(pk)`.

> The Dart SDK (`sierpinskichain_sdk` 1.15.0+) provides the same helpers in
> `lib/src/delegates.dart`.

### Example: owner grants once, app signs silently

```ts
import { SierpinskiClient, toHex } from "@sierpinskichain/sdk";
import { ed25519 } from "@noble/curves/ed25519";
import { ml_dsa65 } from "@noble/post-quantum/ml-dsa.js";
import { contractDelegateCallMessage, delegatePubkeyHash } from "@sierpinskichain/sdk";

const client = new SierpinskiClient({ nodeUrl: "https://fractal.sierpinskichain.com/api/rpc" });
const chainId = (await client.getNodeInfo()).chain_id;   // 2 on testnet

// App-side hybrid delegate key (testnet's min_sig_version 3 refuses an
// Ed25519-only delegate). Secret = ed25519_seed(32) ‖ ml_dsa65_seed(32).
const edSeed = ed25519.utils.randomSecretKey();
const pqSeed = crypto.getRandomValues(new Uint8Array(32));
const delegatePub = concat(ed25519.getPublicKey(edSeed), ml_dsa65.keygen(pqSeed).publicKey);
const pkHash = delegatePubkeyHash(delegatePub);

// Grant expiry is in CHAIN time (block clock), not Date.now(): the node's
// block timestamp is `height * block_time_ms` and it rejects a grant whose
// expiry is more than 1 h past the grant block. Read the node clock first.
const info = await client.getNodeInfo();
const chainNow = info.chain_time_ms ?? (info.height + 1) * (info.block_time_ms ?? 1500);

// Owner (wallet) signs the grant preimage from `callerDelegatePrepare`, then:
await client.rpc("callerDelegateGrant", {
  address: owner,                       // owner .sp
  delegate_pubkey: toHex(delegatePub),
  delegate_alg: 4,
  contract_address: contract,
  method: "sendOne",
  expiry_ms: chainNow + 60 * 60 * 1000,
  max_uses: 0,
  nonce: Date.now() * 1000,
  proof: ownerSig,                      // from owner wallet over prepare preimage
});

// Each message — no popup:
const ts = Date.now();
const nonce = nextDelegateNonce();      // strictly increasing per delegate
const msg = contractDelegateCallMessage(chainId, owner, contract, "sendOne", args, ts, nonce);
const sig = concat(ed25519.sign(msg, edSeed), ml_dsa65.sign(msg, ml_dsa65.keygen(pqSeed).secretKey));
await client.rpc("callContract", {
  contract_address: contract,
  method: "sendOne",
  args,
  caller: owner,
  delegate_pubkey: toHex(delegatePub),
  delegate_signature: toHex(sig),
  delegate_alg: 4,
  delegate_sig_version: 3,
  caller_ts_ms: ts,
  caller_nonce: nonce,
});
```

### Revoke early

```json
{ "jsonrpc": "2.0", "id": 4, "method": "callerDelegateRevoke",
  "params": {
    "address": "<owner .sp>",
    "grant_id": "1234567890",
    "nonce": 1797645899001,
    "proof": { "pubkey": "<owner pubkey hex>", "signature": "<owner sig hex>",
               "nonce": 1797645899001, "alg": 4, "sig_version": 3 }
  }
}
```

Revocation is owner-signed (`caller_delegate_revoke = 86`); the grant is
inactive from the block that applies it.

## 5. Handling expiry and rejection

- `Caller does not match provided public key` (the RPC's message for
  `CallerPrincipalMismatch`) → no live grant for this delegate key, owner,
  contract, and method (expired, revoked, used up, wrong scope, or the grant op
  was silently rejected because its `expiry_ms` was wall-clock rather than
  chain time). Fall back to the owner-signed call and/or re-grant.
- `Caller nonce already used (replay)` → the delegate nonce must strictly
  increase per delegate key.
- `Caller timestamp out of range` → `caller_ts_ms` is more than 5 minutes from
  the node clock.

Expiry is checked against the **block timestamp** on-chain (`height × block_time_ms`,
not wall clock), so a grant can be used until the block that includes it passes
`expiry_ms`. Set the app's own timer a little earlier (e.g. 30 s) to re-grant in
time — measured in chain time as well.

## 6. Limits and safety notes

- **One scope per grant**: `(owner, delegate key, contract, method)`. The same
  delegate key may hold several grants with different scopes.
- **One hour max**, enforced at apply time (a longer grant is rejected, never
  clamped).
- **No value authority**: `.delegate` proofs are refused on block transactions
  (transfers and state ops), and `callContract` is the only path that accepts
  a delegate envelope.
- **Delegate key handling**: the delegate private key is a bearer credential
  for its scope and lifetime. Keep it in memory / short-lived storage; scope,
  expiry and revocation are the blast-radius limit. Optionally keep the key in
  the wallet and sign through a channel instead of exporting it.
- **Activation**: the node must have `--delegates-height` scheduled (the
  delegate root folds into the v12 block root once active). A chain that has not
  activated the module ignores grant ops.

## 7. Chain time, not wall clock

The node has no wall-clock timestamp inside consensus. A block's timestamp is
the deterministic **block clock**:

```
block_timestamp_ms = height × block_time_ms        (1,500 ms/block on testnet)
```

Every deadline a client writes into an op is compared against this clock at
apply time. For grants, `delegates.zig` checks:

```
expiry_ms > now_ms                (must be in the future)
expiry_ms ≤ now_ms + 3_600_000    (at most one hour out)
```

where `now_ms` is the timestamp of the block applying the grant. A grant minted
at height 16,110 on a 1,500 ms testnet sees `now_ms ≈ 24,165,000`; on the same
block `Date.now()` is ≈ `1.79e12`. The two differ by six orders of magnitude, so:

- **`Date.now() + 1h` is rejected** — the node logs
  `delegates: grant expiry … is more than 1 h past chain time now=…` and drops
  the op. The `callerDelegateGrant` RPC still returns `{"status":"ok"}` (it only
  enqueues the tx), so the failure is silent until the next delegated
  `callContract` fails with `Caller does not match provided public key`.
  `callerDelegatePrepare` is stateless and does not validate the expiry — it
  will happily hash a wall-clock expiry.
- **Read the clock from `getNodeInfo`**: it exposes
  `"chain_time_ms"` (the next block's timestamp, `committedBlockMs()`) and
  `"block_time_ms"`. Derive `expiry_ms` from it:
  `chain_time_ms + 3_600_000 - 5_000` (leave a few seconds so the grant is still
  live when it applies). `getNodeInfo` on an older node that lacks the field:
  fall back to `(height + 1) * block_time_ms`.
- **`getBlock(height)`**: the timestamp of a persisted block is `height × block_time_ms`.
  For a head that is not yet persisted the stub also reports
  `height × block_time_ms` (plus `"pending": true`) rather than a misleading `0`.
- **Two clocks, two fields.** Only the grant's lifetime lives in chain time:
  `expiry_ms` (apply-time check) and the scope check when a delegated
  `callContract` looks up a live grant (`findActive(..., committedBlockMs())`)
  both use `height × block_time_ms`. `caller_ts_ms` on that same delegated call
  is checked within ±5 minutes of the node's **wall clock**, so sign it with
  `Date.now()` (exactly like an owner call). Client-side timers ("refresh the
  grant 30 s before it expires") also run on `Date.now()`.

A quick check before submitting a grant:

```ts
const info = await client.getNodeInfo();
const chainNow = info.chain_time_ms;            // next block's timestamp
const expiry = chainNow + 60 * 60 * 1000 - 5000;
// → op is accepted; next delegated callContract finds the live grant
```

## 8. See also

- [smart-contracts.md](./smart-contracts.md) — contracts and the `callContract`
  preimage the delegate version extends.
- [addresses.md](./addresses.md) — `.sp` addresses, `address.toU64`, and the
  `getNodeInfo` fields used for chain time.
- [triwallet.md](./triwallet.md) — wallet signing and the caller-auth envelope.
- [Delegated Contract-Write Session (spec)](../delegated-contract-write-session.md)
  — normative op layouts, preimages, the v12 root fold and the open questions.
