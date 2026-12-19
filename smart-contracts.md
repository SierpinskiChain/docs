# Smart contracts on SierpinskiChain

SierpinskiChain runs **WebAssembly (WASM)** contracts with the Ethereum
deploy → address → call → execute model, minus the EVM:

- a contract is a `.wasm` module plus a deterministic **contract address**
  derived from the deployer's key and the contract name;
- contract state is a per-contract key-value store (`host_read` / `host_write`);
- a call executes an exported function in a sandboxed WASM instance; a non-zero
  return code reverts the call's state changes;
- the caller is authenticated by a wallet signature (see
  [addresses.md](./addresses.md)).

Contracts can be written in **Zig** (the reference style, no framework needed)
or any language that compiles to freestanding `wasm32` and respects the host
ABI below. A complete example contract is in
[tic-tac-toe/contracts/tic-tac-toe.zig](https://github.com/SierpinskiChain/tic-tac-toe/blob/main/contracts/tic-tac-toe.zig).

## 1. The host ABI

The node calls an exported function with **no parameters**. Everything is
passed through fixed offsets in the contract's linear memory:

```
memory[0..len]        the caller's .sp address (written by host_getCaller)
memory[64..]          the args string, pipe-delimited (up to 256 bytes, NUL-terminated)
memory[256..]         output buffer: the contract writes its text result here (NUL-terminated, ≤ 255 bytes)
memory[512..]         scratch: host_read writes the value here
```

| Import | Signature | Meaning |
|---|---|---|
| `env.host_getCaller() → i32` | `() → i32` | length of the caller's `.sp` address, written at memory `0`. Read the length — v3 addresses are 47 bytes, legacy 25/15. |
| `env.host_read(key_ptr, key_len, out_ptr) → i32` | `(i32,i32,i32) → i32` | read a state value into `out_ptr`; returns the value length (`0` = absent) |
| `env.host_write(key_ptr, key_len, val_ptr, val_len) → i32` | `(i32,i32,i32,i32) → i32` | write a state value; returns `0` on success |

Optional private-storage imports (ACL-scoped namespace owned by the contract):

| Import | Meaning |
|---|---|
| `env.host_private_read(key_ptr, key_len, out_ptr) → i32` | read from the contract's private namespace (value length, `0` if absent) |
| `env.host_private_write(key_ptr, key_len, val_ptr, val_len) → i32` | write to it (`0` on success) |
| `env.host_private_delete(key_ptr, key_len) → i32` | delete a key |

Status codes for private storage: `-1` unauthorized, `-2` namespace missing,
`-3` frozen/retired, `-4` invalid key, `-5` value too large, `-6` full, `-7`
other.

> **Zig gotcha:** a slice over address 0 (the caller) can be mis-optimised by
> the Zig WASM backend because a many-pointer may not be null. Copy the caller
> through a byte loop over a `*allowzero const [64]u8` (see `copyCaller` in the
> sample contract) — a plain `@memcpy` from a slice at address 0 can be elided.

The WASM runtime supports the integer subset: i32/i64 arithmetic and
comparisons, control flow (`block`/`loop`/`if`/`br*`/`call`/`return`/`select`),
memory loads/stores, `memory.size`/`memory.grow`/`memory.copy`/`memory.fill`,
locals and globals. Floating point, `call_indirect`/tables, reference types,
SIMD and exceptions are **not** implemented and trap.

## 2. State and storage

Each contract has its own key-value store. Conventions:

| Parameter | Limit |
|---|---|
| Key | ≤ 256 bytes |
| Value | ≤ 64 KB |
| Total per contract | ≤ 10 MB |
| Call args string | ≤ 256 bytes |

Use key prefixes to organise data: `bal:<addr>`, `allowance:<addr>:<spender>`,
`roles:<addr>`, `w:<n>` (an append-only log), `total`, ….

## 3. Writing a contract (Zig)

```zig
extern "env" fn host_getCaller() i32;
extern "env" fn host_read(key_ptr: i32, key_len: i32, out_ptr: i32) i32;
extern "env" fn host_write(key_ptr: i32, key_len: i32, val_ptr: i32, val_len: i32) i32;

const OUT: usize = 256;
const SCRATCH: usize = 512;

// Args are read from memory[64..] up to the first NUL, split on '|'.
// Write the text result at OUT; return 0 on success, non-zero to revert.
export fn record() i32 {
    // ...
    setOutput("ok");
    return 0;
}
```

Build it for a freestanding wasm32 target and export each callable function:

```sh
zig build-exe -target wasm32-freestanding -O ReleaseSmall -fno-entry -rdynamic \
  --export=record --export=total \
  tic-tac-toe.zig -femit-bin=artifacts/tic-tac-toe.wasm
```

**Return value.** The `i32` returned by an exported function is the status:
`0` = success, anything else = error. The node maps a few well-known codes to
human-readable messages for token-style contracts (`1` unauthorized, `2`
paused, `3` insufficient balance/allowance, `4` frozen, `5` overflow, `6`
locked, `7` blacklisted, `8` restricted, `9` transfer limit, `10` already
claimed, `99` invalid input) and otherwise reports `unknown error` — so for
your own contract, put a descriptive message in the **output buffer** (and/or
pick a code that fits, e.g. `0` with the output text `"game 12 recorded"`).
The output is returned as `result` in the `callContract` response.

**Gas.** Every WASM instruction deducts gas (arithmetic 3, load/store 10,
call 20, branch 5, `memory.grow` 1000; default 1,000,000 per call, overridable
with the `gas_limit` param). Exhausting gas reverts the call.

## 4. Deploying a contract

A contract address is **deterministic**: the deployer's Ed25519 key and the
contract name are the inputs (`alg = 1`):

```
contractAddressV3(1, ed25519_pubkey, "<name>")  →  a v3 .sp address
```

Redeploying the same name from the same wallet replaces the bytecode at the
same address and keeps existing storage.

**Any valid v3 `.sp` address can deploy** — the wallet's signature over the
`deployContract` caller-auth envelope is the proof (a Fractal wallet works with
no role to request). Legacy v1/v2 callers need the `DEPLOY_CONTRACT` role.

### Raw RPC

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "deployContract",
  "params": {
    "name": "tic-tac-toe",
    "wasm": "<base64 of the .wasm>",
    "caller": "GoU4kBap3…Aapb.sp",
    "caller_principal": "GoU4kBap3…Aapb.sp",
    "caller_pubkey": "<ed25519_pk ‖ ml_dsa_pk hex>",
    "caller_signature": "<ed25519_sig ‖ ml_dsa_sig hex>",
    "caller_alg": 4, "caller_sig_version": 3,
    "caller_ts_ms": 1797645899000, "caller_nonce": 1797645899000000
  }
}
```

- `name` is the salt; optional `key`/`value` seed initial storage (e.g. `root`).
- The `caller_*` fields are the **generic caller-auth envelope**: sign the v3
  caller preimage `SPC/v3 | 2 (caller_auth) | chain_id | alg | len(method) | "deployContract" | principal | ts | nonce`
  — the SDK's `signCallerAuthPq(key, "deployContract", principal, nonce, { chainId })`
  builds exactly this for a hybrid v3 key (see [addresses.md](./addresses.md)).

With the SDK:

```ts
import { HdWallet, addressToPrincipal, contractAddressV3, signCallerAuthPq, toPublicKeyBytes } from "@sierpinskichain/sdk";

const wallet = HdWallet.fromMnemonic(mnemonic.split(" "), 3);
const address = wallet.address(0);
const edPub = toPublicKeyBytes(wallet.deriveAccount(0));
const expected = contractAddressV3(1, edPub, "tic-tac-toe");   // check the node returns this

const auth = signCallerAuthPq(wallet.deriveAccount(0), "deployContract",
  addressToPrincipal(address), Date.now() * 1000, { chainId: 2n });

await rpc("deployContract", {
  name: "tic-tac-toe", wasm: wasmBase64,
  caller: address, caller_principal: address, ...auth,
});
```

The response is `{ accepted: true, contract_address, tx_hash, name, deployer, keys }`.
The contract may be called right away; the bytecode is persisted by the next
block.

**Passing `pubkey`:** normally omit it — the node takes the Ed25519 key from
`caller_pubkey`. An explicit `pubkey` must match the caller, and for a v3
caller it is checked against the v3 commitment with `alg = 1`, i.e. only the
bare Ed25519 key.

## 5. Calling a contract

### WASM call (`callContract` with `method`)

```json
{
  "jsonrpc": "2.0", "id": 2, "method": "callContract",
  "params": {
    "contract_address": "HkxK2UhxpLWQNYNQT2nNacZpiZHrdkF4o2DgCgLdFwAR.sp",
    "method": "record",
    "args": "game42|Ada|Grace|X|XXXOO----|1797647891349",
    "caller": "8BdxFWsuEvkmZyoiRuWfQZ4d5wVmLqmnUtgTt9XFSof1.sp",
    "caller_principal": "8BdxFWsuEvkmZyoiRuWfQZ4d5wVmLqmnUtgTt9XFSof1.sp",
    "caller_pubkey": "…", "caller_signature": "…",
    "caller_alg": 4, "caller_sig_version": 3,
    "caller_ts_ms": 1797647891349, "caller_nonce": 1797647891349000,
    "gas_limit": 1000000
  }
}
```

- `args` is the pipe-delimited string the contract reads at memory 64.
  Keep it ≤ 256 bytes.
- The caller signs the **contract-call preimage**:

  ```
  spc-contract-call-v1|<chain_id>|<contract>|<method>|<args>|<ts>|<nonce>
  ```

  with the v3 hybrid key (`caller_alg: 4`, `caller_sig_version: 3`) — or
  Ed25519 only for legacy v1/v2 addresses. The SDK's
  `signContractCallPq(key, contract, method, args, nonce, { chainId, timestampMs })`
  builds it. In the browser, TriWallet signs the same string for you — see
  [triwallet.md](./triwallet.md).
- `caller` and `caller_principal` must both be the acting `.sp` address.
- `ts` must be within ±5 minutes of the node clock; `nonce` must strictly
  increase per address (`Date.now() * 1000` works).
- Response: `{ accepted: true, contract_address, method, tx_hash, result }`
  where `result` is the contract's output string (or `(already processed)` when
  the exact same call was submitted before — the node deduplicates on
  `contract:method:caller:args`).

### Reading

```json
{ "jsonrpc": "2.0", "id": 3, "method": "queryContract",
  "params": { "contract_address": "…", "key": "total" } }
```

→ `{ accepted: true, found: true, value: "12" }` (reads are public). `getContract`
returns the contract's metadata (bytecode hash, keys, deployer).

Use a **unique args value** per write (e.g. a timestamp/random game id): the
dedup key is the whole call, so an identical repeat returns `(already processed)`
without running the contract again.

### Legacy KV mode

`callContract` **without** a `method` is the old KV write path:
`{ contract_address, key, value, caller, … }` — the node writes `value` at
`key` after RBAC checks. New contracts should use the WASM `method` path; the
KV mode's signature is the generic caller-auth preimage, not the contract
preimage.

## 6. Worked example — the tic-tac-toe contract

The sample contract (`tic-tac-toe.zig`) verifies a finished game and appends it
to storage:

```
record(game_id|winner|loser|mark|board|ts) → 0, output = game index
  errors: 2 duplicate game_id, 3 bad args, 4 board is not a win, 5 storage error
total()        → output = number of games
wins(address)  → output = a player's win count
get(index)     → output = game_id|winner|loser|mark|board|recorder|ts
```

Storage keys: `total`, `w:<index>`, `g:<game_id>` (duplicate guard),
`cw:<name>` (per-winner count); the recorder is the caller's `.sp` address
(`host_getCaller`). Checks: `game_id` `[A-Za-z0-9_-]{1,40}`; names 1–60
printable bytes (spaces allowed, no `|`); board 9 chars of `X`/`O`/`-` with a
winning line for the claimed mark, no line for the other, and consistent move
counts (the winner has the same number of marks as the other player, or one
more for X).

Call it:

```ts
const { signContractCallPq } = await import("@sierpinskichain/sdk");
const args = `${gameId}|Ada|Grace|X|XXXOO----|${Date.now()}`;
const ts = Date.now();
const nonce = ts * 1000;
const auth = signContractCallPq(wallet.deriveAccount(0), CONTRACT, "record", args, nonce,
  { chainId: 2n, timestampMs: ts });
await client.rpc("callContract", {
  contract_address: CONTRACT, method: "record", args,
  caller: address, caller_principal: address, ...auth,
});
```

## 7. Security model

- **Caller = signer.** The node binds the signing key to the `.sp` address
  (v3: `matchesPubkeyV3(addr, alg, pubkey)`), checks the timestamp window and
  rejects a reused nonce. A call can never impersonate another address.
- **Bytecode is fixed at deploy.** `callContract` never accepts bytecode from
  the caller; the node loads the stored `wasm_code`. Redeploying the name from
  the same key replaces it (the name + key are the address).
- **State is per-contract.** Contract storage is namespaced by the contract
  address; the KV path is RBAC-gated, the WASM path runs as the contract.
- **Gas bounds work; a failed call reverts.**
- **Determinism.** The contract must be deterministic: no clocks, no random
  numbers — pass `ts`/ids in `args` from the caller.

## 8. Limits at a glance

| Thing | Limit |
|---|---|
| `.wasm` size | 512 KiB |
| `args` string | 256 bytes |
| `memory[64..]` the contract reads | up to 256 bytes |
| state key / value / per contract | 256 B / 64 KB / 10 MB |
| gas | 1,000,000 default per call (`gas_limit`) |
| caller timestamp skew | ±5 minutes |
| caller nonce | strictly increasing per address |
| contract address | `contractAddressV3(1, ed25519_pk, name)` (salt = name) |

## 9. Errors you may see

| Error | Cause |
|---|---|
| `Permission denied` | legacy (v1/v2) caller without `DEPLOY_CONTRACT`, or unsigned call |
| `Invalid caller signature` | signature does not match the preimage/key; wrong `chain_id`; wrong `alg`/`sig_version`; timestamp outside the window |
| `Caller does not match provided public key` | `caller` is not bound to `caller_pubkey` |
| `Caller nonce already used (replay)` | reuse of `caller_nonce` for the address |
| `Caller timestamp out of range` | `caller_ts_ms` more than 5 minutes off |
| `Missing caller principal` / `Missing caller_pubkey/signature/ts/nonce` | incomplete caller-auth fields (send `caller_principal` explicitly) |
| `args too large (max 256 bytes)` | shorten `args` |
| `contract has no deployed bytecode` | wrong address, or the deploy has not been applied yet |
| `insufficient balance or allowance` | the contract returned code 3 — often "bad args" for a non-token contract; check the contract's own validation |
