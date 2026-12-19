# Addresses, keys and the caller-auth envelope

SierpinskiChain accounts are **`.sp` addresses**: 47 characters, a Base58
body left-padded with `1` to 44 characters, then `.sp`.

```
address = Base58( BLAKE3("sierpinski-address-v3" ‖ alg:u8 ‖ u16_le(len(pk)) ‖ pk)[0..32] )
          padded left with '1' to 44 chars
          ‖ ".sp"
```

- Case-sensitive, opaque — compare the whole string; never strip leading `1`s
  or truncate.
- The **algorithm byte** is part of the hash, so an Ed25519 key, an ML-DSA key
  and a hybrid key never collide.
- The digest is 256 bits (BLAKE3-256 truncated to 32 bytes).

## Key algorithms (`alg`)

| alg | Algorithm | Public key | Used by |
|---|---|---|---|
| 1 | Ed25519 (32 B) | 32 bytes | legacy v1/v2 accounts (migration window) |
| 2 | ML-DSA-65 (FIPS 204) | 1952 B | pure post-quantum accounts |
| 3 | ML-DSA-87 (FIPS 204) | 2592 B | validators, treasuries |
| **4** | **Ed25519 ‖ ML-DSA-65 (hybrid)** | 1984 B | **v3 user accounts (TriWallet, Fractal wallets) — the default** |
| 5 | Ed25519 ‖ ML-DSA-87 (hybrid) | 2624 B | privileged accounts |

A v3 account created by TriWallet or a Fractal wallet is usually `alg = 4`:

```
ed25519_pk  (32 bytes)  ‖  ml_dsa_65_pk (1952 bytes)        → 1984 bytes → 3968 hex chars
ed25519_sig (64 bytes)  ‖  ml_dsa_65_sig (3309 bytes)       → 3373 bytes → 6746 hex chars
```

The ML-DSA key is derived from the same HD seed as the Ed25519 key (HKDF-SHA256
with an algorithm-specific info string), so one mnemonic restores both halves.
Hybrid signatures verify **both** halves over the same message.

## Contract addresses

A contract address is the same v3 commitment with the contract name as a salt:

```
contract = Base58( BLAKE3("sierpinski-address-v3" ‖ 0x01 ‖ u16_le(32) ‖ ed25519_pk
                         ‖ u16_le(len(name)) ‖ name)[0..32] )  padded + ".sp"
```

- `alg = 1`, `name` = the contract name (UTF-8, not normalised).
- Deterministic: the same deployer key + name always gives the same address.
- SDK: `contractAddressV3(1, toPublicKeyBytes(wallet.deriveAccount(0)), "my-name")`.

## Signing a request (the caller-auth envelope)

On testnet the node requires a **signed caller** on writes: which address is
acting, and proof that the signer holds its key. The fields go in the same
JSON-RPC `params` object:

| Field | Value |
|---|---|
| `caller` / `caller_principal` | the acting `.sp` address (send both) |
| `caller_pubkey` | hex public key — for v3 hybrid accounts: `ed25519_pk ‖ ml_dsa_pk` |
| `caller_signature` | hex signature — `ed25519_sig ‖ ml_dsa_sig` |
| `caller_alg` | `4` (hybrid Ed25519 ‖ ML-DSA-65), `5`, `1` (Ed25519), `2`/`3` (ML-DSA only) |
| `caller_sig_version` | `3` for hybrid, `4` for PQ-only |
| `caller_ts_ms` | milliseconds; must be within **±5 minutes** of node time |
| `caller_nonce` | strictly increasing per address (`Date.now() * 1000` is fine) |

The message signed depends on the method:

1. **`callContract` with an explicit `method`** (the WASM path) signs the
   contract-call preimage — a UTF-8 string:

   ```
   spc-contract-call-v1|<chain_id>|<contract_sp>|<method>|<args>|<ts>|<nonce>
   ```

   SDK: `signContractCallPq(key, contract, method, args, nonce, { chainId })`
   (for a local key) — or ask the wallet to sign the string (TriWallet:
   `signMessageWithTriWallet`). See [triwallet.md](./triwallet.md).

2. **Every other protected method** (`sendTransaction`, `deployContract`,
   `sitePublish`, `siteRenew`, `grantPermission`, …) signs the binary v3
   caller-auth preimage:

   ```
   "SPC/v3" ‖ 0x02 (caller_auth) ‖ chain_id (u64 LE) ‖ alg (u8)
           ‖ u16_le(len(method)) ‖ method
           ‖ principal (u64 LE)  ← address → u64
           ‖ ts (u64 LE) ‖ nonce (u64 LE)
   ```

   where `principal = address.toU64(addr)` (BLAKE3 derived; the SDK's
   `addressToPrincipal`). SDK: `signCallerAuthPq(key, method, principal, nonce, { chainId })`.

   The legacy KV `callContract` form (no `method`) also uses this preimage
   (with its `caller_text` variant when the client sends `caller_text: true`).

**Address binding.** The node checks the key binds `caller`:
`matchesPubkeyV3(caller, alg, caller_pubkey)` — the address must be exactly
`addressV3(alg, caller_pubkey)`. A key presented under the wrong `alg`, or a
truncated/extended signature (`pk.len != alg.pkLen()` or
`sig.len != alg.sigLen()`), is rejected.

**Chain id.** The preimages include `chain_id` (testnet: **2**; read it from
`getNodeInfo`). A signature made for one chain does not verify on another.

**Timestamps & nonces.** `caller_ts_ms` outside ±5 min → `Caller timestamp out
of range`. A nonce not strictly greater than the last seen for the address →
`Caller nonce already used (replay)`.

**Chain time vs wall clock.** `caller_ts_ms` is compared to the node's *wall
clock* (`Date.now()`). Deadlines written into ops — e.g. a delegate grant's
`expiry_ms` — are compared to the node's *chain clock* (block timestamp =
`height × block_time_ms`). `getNodeInfo` reports it as `chain_time_ms` (plus
`block_time_ms`); see
[delegated-sessions.md §7](./delegated-sessions.md#7-chain-time-not-wall-clock).

## Typical errors

| Error | Meaning |
|---|---|
| `Invalid caller signature` | signature/preimage mismatch (wrong chain id, method, args, ts or nonce), wrong `alg`/`sig_version`, or the key algorithm is not allowed by `min_sig_version` (testnet requires v3/hybrid: `sig_version >= 3`) |
| `Caller does not match provided public key` | `caller` is not the v3 commitment of `caller_pubkey` with `caller_alg` |
| `Caller signature replay detected` | the nonce was already used for this address |
| `Caller signature timestamp out of range` | `caller_ts_ms` is more than 5 minutes from the node clock (wall clock) |
| `Caller does not match provided public key` (on a delegated call) | `CallerPrincipalMismatch`: no live grant for this delegate key / owner / contract / method (`delegated-sessions.md` §5) |
| `Missing caller signature` / `Missing caller_pubkey/signature/ts/nonce` | a required field is absent |
| `Missing caller principal` | `caller_principal` not sent (or the SDK compacted it away) |
| `Permission denied` | the principal lacks the method's role (e.g. a legacy v1/v2 `deployContract`) — a signed **v3** address may deploy contracts with no role |

## Getting a wallet

New wallets use a **BIP39 recovery phrase of 24 words (256-bit)** — the
Sierpinski standard. 12-word (128-bit) BIP39 phrases still work (e.g. guest
wallets) and 16/17-word legacy phrases remain importable; the address of an
existing wallet never changes.

- **TriWallet** (browser): create an account at <https://triwallet.org>; the
  dApp talks to it through `@sierpinskichain/sdk/triwallet`
  ([triwallet.md](./triwallet.md)).
- **Fractal CLI wallet**: `npx @sierpinskichain/fractal login` → a mnemonic in
  `~/.fractal/wallet`, usable by the CLI and by `@sierpinskichain/sdk`
  (`HdWallet.fromMnemonic(words, 3)` → `wallet.address(0)`), account 0,
  hybrid v3.
