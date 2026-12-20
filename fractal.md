# Fractal — host a web app on SierpinskiChain

**Fractal** turns a directory of static files into a site on the chain:

```
https://<name>.spcapp.net
```

You deploy with a CLI (or the SDK), the content is stored as
content-addressed blobs, and the site record is signed by your wallet and
committed on chain. The Fractal edge serves the site over HTTPS from the
storage network. There is no server to run and no cloud account.

Fractal is a **static host**: it serves files. Any framework that produces a
directory of HTML/JS/CSS works (plain HTML, Vite, Vue, Svelte, a Next.js
static export, …). Server-side rendering, API routes and server functions are
not part of static hosting — call the chain from the browser instead (see
[smart-contracts.md](./smart-contracts.md) and [triwallet.md](./triwallet.md)).

## 1. Install the CLI and get a wallet

The CLI needs Node 18+. Run it with `npx` or install it globally:

```sh
npx @sierpinskichain/fractal login
# or
npm i -g @sierpinskichain/fractal    # then `fractal …`
```

`login` creates a wallet (`~/.fractal/wallet`, mode 0600) with a BIP-39
mnemonic and prints your v3 `.sp` address. For CI, pass the mnemonic in
`FRACTAL_MNEMONIC` instead of a file.

```sh
fractal wallet address
fractal wallet balance
fractal wallet send <to.sp> <amount>        # amount in whole SPC
```

The wallet pays fees in native **SPC**:

| Action | Fee |
|---|---|
| Post a site (`fractal deploy`) | **0.20 SPC** flat — every deploy, new or redeploy |
| Hosting, per site | **5 SPC / month** — the first month is included in the post fee; extend with `fractal site renew --periods N` (12× for annual) |
| Attach a custom domain (`fractal domain add`) | **0.20 SPC** flat |
| Custom-domain hosting | **5 SPC / month** (first month included in the attach fee) |

Redeploying the same name costs only the flat 0.20 SPC post fee and leaves the
paid period running — iteration is cheap; time is what you buy with `renew`.
A deploy fails with `sitePublish: insufficient balance for site fee` if the
wallet is short.

## 2. First deploy

```sh
cd my-site
fractal deploy dist --name myapp
```

What happens:

1. If the directory has a `package.json` with a `build` script, the CLI runs
   it and picks the output from `dist/`, `out/`, `build/` or `public/`.
   Use `--no-build` to publish the directory as-is, or `--out DIR` to point at
   the build output.
2. The CLI walks the directory and builds a **manifest**: every file path →
   `{ h (content hash), len, ct (content type) }`.
3. Each distinct blob is uploaded to the blob gateway (blobs are
   content-addressed and immutable).
4. The manifest is uploaded, and one `sitePublish` transaction is submitted
   with the site name, the manifest hash and the fee.
5. The site is live once the transaction is included in a block:

```
https://myapp.spcapp.net
```

The first deploy of a *name* costs **0.20 SPC** (flat post fee, which
includes the first month of hosting). Redeploying the same name replaces the
manifest and costs the flat post fee only — it keeps the paid period running;
extend with `fractal site renew`. The old blobs stay addressable, so rolling
back is just deploying an older manifest again (or re-publishing the previous
build).

### Framework examples

**Vite / CRA / React Router (client-rendered):**

```sh
npm run build                      # → dist/
fractal deploy dist --name myapp --no-build
```

The edge serves `index.html` for `/`, hashed assets under `/assets/*` with
`Cache-Control: immutable`, and falls back to `index.html` for unknown paths
without an extension (so client-side routes work). A path that *has* an
extension and does not exist returns **404** — an asset never falls back to
HTML.

**Next.js static export:**

```js
// next.config.ts
export default { output: "export", images: { unoptimized: true }, trailingSlash: true };
```

```sh
next build                         # → out/  (index.html, about/index.html, 404.html, _next/static/*)
fractal deploy out --name myapp --no-build
```

`trailingSlash: true` gives `/about/` → `about/index.html`, which the static
host serves without configuration. SSR, ISR, API routes, Server Actions and
middleware need a server and are not supported — do the work in the browser
against the chain.

**SPA with `fractal.json`** — see routes below.

## 3. Routes (`fractal.json`)

Put a `fractal.json` in the site directory (or project root), or pass
`--routes FILE`. Routing is stored inside the manifest, so it is content-
addressed and signed on chain with the site.

```json
{
  "redirects": { "/old": "/new", "/blog/*": { "to": "/docs/*", "status": 302 } },
  "rewrites": { "/pricing": "/about.html", "/guide/*": "/docs/guide.html" },
  "headers": { "/assets/*": { "x-owner": "myapp" } },
  "cleanUrls": true,
  "notFound": "/404.html"
}
```

| Field | Meaning |
|---|---|
| `redirects` | path → target or `{ to, status }` (301 default, 302, 307, 308). A trailing `*` captures the remainder and substitutes it for `*` in the target. External `https://…` targets are allowed. |
| `rewrites` | path pattern → **file** served at that path (no redirect), same `*` wildcard. |
| `headers` | path pattern → extra response headers (e.g. a custom `Cache-Control`). |
| `cleanUrls` | serve `/foo` and `/foo/` from `/foo.html`. `--clean-urls` on deploy is shorthand when you have no `fractal.json`. |
| `notFound` | file served with status **404** when nothing matches. |

Resolution order for a request path:

1. redirect (`redirects`)
2. `/` → the manifest entry (`index.html`)
3. exact file match
4. rewrite
5. `cleanUrls` → `<path>.html`
6. directory index (`/foo/` → `/foo/index.html`)
7. a path with an extension → **404** (`notFound` file if declared)
8. otherwise → SPA fallback (`index.html`)

### Status pages and the edge's own errors

The edge renders branded HTML status pages itself when it, not your site,
answers: `notFound` (404 when nothing is deployed at the host), `parked` (402),
`retired` (451), `unavailable` (502 when the manifest/blob can't be fetched),
`forbidden` (403/451 blocks), `rateLimited` (429), and `error` (other failures).
Each is self-contained HTML (`services/edge/src/pages.ts`), mobile-first
(viewport-fit + safe-area insets, wrapping code, 44px+ tap targets, fluid
heading), light/dark via `prefers-color-scheme`, `cache-control: no-store`, and
an `x-fractal-page` header naming the kind.

**Browsers never see JSON errors.** When the request is a browser page load
(`Accept: text/html`, or `Sec-Fetch-Dest: document` / `Sec-Fetch-Mode: navigate`)
every error the edge produces is an HTML page: WAF/guard blocks (403, 429, 451,
400…), a non-GET request (405), a missing manifest/blob (404/502), and an
origin outage (503 with `retry-after`). API / fetch / asset callers (no HTML
signal in the request) keep the machine-readable JSON they branch on, e.g.
`{"error":"origin unavailable","retry_after":1}`. Clients that branch on the JSON
error must not send `Accept: text/html`.

Ship your own error documents by putting files in your build output and pointing
`fractal.json` at them, e.g.:

```json
{
  "notFound": "/error-404.html",
  "rewrites": { "/503": "/503.html" },
  "headers": { "/503.html": { "cache-control": "no-store" } }
}
```

A site's own `404.html` / `503.html` is served only when the edge routes to it
(`notFound` for an unmatched path, a rewrite for a named URL); during an
**origin outage** the edge cannot reach your files at all, so that page must be
served by the edge itself (see above).

## 4. Manage sites

```sh
fractal site ls                          # your sites, status, expiry, derived .sp address
fractal site get myapp                   # by name or by .sp address
fractal site renew myapp --periods 12    # prepay 12 months
fractal site retire myapp                # park/retire the site
```

Every site has a derived **v3 `.sp` address** (unique per owner and name),
shown by `fractal site get` and returned on every edge response as
`x-fractal-site-address`. Wherever a site reference is accepted you can pass
either the name or that address.

Site status: `active` (serving), `expired` (the paid period ended — deploy or
renew), `retired`.

## 5. Custom domains

Attach a domain to a site and prove control with a DNS TXT record:

```sh
fractal domain add app.example.com --site myapp
# prints the record to publish, e.g.
#   _fractal.app.example.com  TXT  fractal-verify=<challenge hex>
```

1. Add the TXT record at your DNS provider.
2. Add a `CNAME` for `app.example.com` → `spcapp.net` so traffic reaches the
   Fractal edge.
3. Run the verification:

```sh
fractal domain verify app.example.com
```

The node resolves the `_fractal.<domain>` TXT record and queues
`siteDomainVerify`; the domain becomes **active** in the next block and the
edge starts serving it over HTTPS (on-demand certificate). Until then the
domain returns the edge's "not found" page. Attaching a domain costs a flat
**0.20 SPC**; hosting is paid per month like a site (first month included,
extend with `--periods N`), and it can be removed with `fractal domain rm <domain>`.

## 6. Site RPC methods (for tools and SDKs)

`@sierpinskichain/sdk/site` (or the CLI) wraps these node methods:

| Method | Params | Purpose |
|---|---|---|
| `sitePublish` | `{ name, manifest_hash, entry?, periods?, address }` | publish/replace a site's manifest — 0.20 SPC flat, plus 5 SPC per extra month on a new name (routes live in the manifest) |
| `siteRenew` | `{ site_id \| name, periods, address }` | extend the paid period |
| `siteRetire` | `{ site_id, address }` | park/retire the site |
| `siteAdminRetire` | `{ site_id \| name }` | **sites authority only**: retire a site owned by someone else and release its name (record + domains removed) so another account can publish it |
| `siteGet` | `{ name }` \| `{ site_id }` \| `{ address }` | the site record (owner, manifest hash, entry, expiry, status, derived v3 address). `site_id` and `owner` are **JSON strings** (u64s exceed 2^53) |
| `siteList` | `{ address?, offset?, limit? }` | sites owned by an address |
| `siteDomainAdd` | `{ site_id \| name, domain, challenge?, periods?, address }` | attach a domain — 0.20 SPC flat, plus 5 SPC per extra month; returns the TXT challenge `fractal-verify=<hex>` under `_fractal.<domain>` |
| `siteDomainVerify` | `{ domain, address }` | check the `_fractal.<domain>` TXT record and activate the domain |
| `siteDomainDel` | `{ domain, address }` | detach a domain |
| `sitePrepare` | the write's params | build the exact op bytes + preimage to sign with a wallet (browser-signed site writes) |
| `dnsResolve` | `{ name }` | resolve TXT records (used by verification) |
| `resolveSite` | `{ host }` | resolve a host (`<name>.spcapp.net` or custom domain) to its site (used by the edge) |
| `deployContract` / `getContract` / `queryContract` / `callContract` | see [smart-contracts.md](./smart-contracts.md) | chain contracts |

The `address` field is the owner wallet (sent as `caller_principal` on signed
writes). `@sierpinskichain/sdk/site` (`SiteClient`) wraps all of these —
`publish`, `renew`, `retire`, `get`, `list`, `addDomain`, `verifyDomain`,
`removeDomain`, `resolveHost`, `prepare`, `dnsResolve`.

Writes are signed by the owner wallet (caller-auth envelope, see
[addresses.md](./addresses.md)); reads are public. The edge serves
`GET`/`HEAD` only — other methods return `405`.

A site's name is globally unique and an owner's `siteRetire` is permanent: it
leaves a tombstone, so the name stays reserved forever. `siteAdminRetire` is
the operator escape hatch for a site whose owner key is lost — the caller must
be a signer of the baked `[site_treasury]` config (`F4Z7…` on testnet); the
block apply re-checks the signer against that consensus state. It removes the
site record and every custom domain bound to it, freeing the name so any
account can `sitePublish` it again.

## 7. Endpoints and configuration

| Flag | Environment | Default |
|---|---|---|
| `--rpc URL` | `FRACTAL_RPC` / `RPC_URL` | `https://fractal.sierpinskichain.com/api/rpc` |
| `--token T` | `FRACTAL_RPC_TOKEN` / `RPC_TOKEN` | not needed on the public proxy |
| `--gateway URL` | `FRACTAL_GATEWAY` / `GATEWAY_URL` | `https://fractal.sierpinskichain.com/api/gw` |
| `--gateway-token T` | `FRACTAL_GATEWAY_TOKEN` | not needed on the public proxy |
| `--home DIR` | `FRACTAL_HOME` | `~/.fractal` |
| `--suffix HOST` | `FRACTAL_HOST_SUFFIX` | `spcapp.net` |
| `--json` | — | machine-readable output on any command |

The defaults point at the testnet public endpoints: `/api/rpc` is a token-free
JSON-RPC proxy (the node bearer is added server-side; methods are
allow-listed) and `/api/gw` fronts the blob gateway. For a local node, point
`--rpc http://127.0.0.1:40406 --gateway http://127.0.0.1:8788` (plus
`--token` / `--gateway-token` if your node requires them).

## 8. Limits and what is not supported

- Static files only — no server process, no database at the edge.
- No edge functions: `/api/*`, SSR/ISR, forms handlers, webhooks.
- `GET` and `HEAD` only.
- `index.html` (the entry) is served with `Cache-Control: public, max-age=0,
  must-revalidate`, so a redeploy is picked up immediately; hashed assets are
  `immutable`.
- Custom domains require the DNS TXT challenge before activation.
- Site name: lowercase letters, digits and `-` (the host name is
  `<name>.spcapp.net`).

## 9. Troubleshooting

| Symptom | Fix |
|---|---|
| `insufficient balance for site fee` | Top up the wallet (`fractal wallet balance`); a deploy costs 0.20 SPC, and 5 SPC per extra month of hosting. |
| Site returns the edge's "not found" page right after deploying | The node applies the transaction in the next block and the edge caches the site record for a few seconds — wait ~10 s and reload. |
| A `404` after deploy | The path has an extension and no file matches; use `cleanUrls` or a `rewrites` entry. |
| A nested route 404s on refresh | Client-rendered app: unknown non-extension paths fall back to `index.html`; make sure your router uses History API routes and the app uses root-absolute asset paths (`/assets/...`). |
| Custom domain still 404 | `fractal domain verify` not run / TXT not yet visible; check the record with `dnsResolve` or `dig TXT _fractal.<domain>`. |
| Redeploy did not change the site | Check the CLI printed a new manifest hash (`fractal site get <name>`), and that the build ran (`--no-build` skips the build script). |
