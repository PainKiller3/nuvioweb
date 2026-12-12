# Nuvio Web PWA

Mobile-first browser proof of concept for Nuvio accounts and Stremio addons.

## Run

```powershell
npm install
npm run dev
```

The official backend is read from `NUVIO_SUPABASE_URL` and
`NUVIO_SUPABASE_ANON_KEY` in `.env.local`. You can also select **Self-hosted**
on the sign-in screen and enter a URL and publishable key on the device.

## Hosting on Cloudflare Workers

The repository includes a root [wrangler.toml](wrangler.toml) configured to
build `npm run build` and serve `dist/` with SPA fallback (`not_found_handling =
"single-page-application"` for deep links such as `/random`). `VITE_BASE_PATH`
defaults to `/`, which works directly on a `*.workers.dev` subdomain or custom
domain.

- **Cloudflare Dashboard (Git integration):** Import the repository as a Worker
  and leave the default deploy command (`npx wrangler deploy`) as-is — no
  custom build or deploy command changes are needed.
- **CLI:** Run `npx wrangler deploy` (Wrangler runs `npm run build`
  automatically via `[build]` in `wrangler.toml`).

If you want the backend baked into the bundle, set `NUVIO_SUPABASE_URL`,
`NUVIO_SUPABASE_ANON_KEY`, and optionally `NUVIO_SUPABASE_FALLBACK_URL` in
`.env.local` (for local deploys) or in Cloudflare's build environment variables.
Leave them unset to enter a **Self-hosted** backend on the device instead.

### Custom domain via DigitalPlat (optional)

If you want a free custom domain instead of `*.workers.dev`, you can delegate a
[DigitalPlat FreeDomain](https://dash.domain.digitalplat.org/) (such as
`*.dpdns.org` or `*.qzz.io`) to Cloudflare:

1. Register your domain in the DigitalPlat dashboard.
2. In the Cloudflare dashboard (`dash.cloudflare.com`), go to **Domains** →
   **Overview** → **+ Add domain**, enter your full DigitalPlat domain on the
   **Free** plan, skip adding DNS records (**Continue to activation** → **Add
   records later**), and copy the two Cloudflare nameservers shown (also listed
   anytime under your domain's **Overview** or **DNS → Records**).
3. Back in DigitalPlat, set those two Cloudflare nameserver hostnames on your
   domain, then click **Check nameservers now** in Cloudflare and wait for the
   zone to become **Active**.
4. Attach the domain to your deployed `nuvio-web` Worker under **Compute** →
   **Workers & Pages** → your Worker → **Domains** tab → **Custom Domains and
   Routes** → **+ Add Domain** (Cloudflare creates the DNS record and SSL
   certificate automatically).

If you also deploy the companion Workers below, include this domain in their
`ALLOWED_APP_HOSTS` or `EXTRA_APP_HOSTS`.

### Companion Workers (optional)

The repository also includes two standalone Workers used by the web client:

- [worker/README.md](worker/README.md) (`nuvio-return-relay`) — carries playback
  position back into an installed iOS web app from an external player.
- [worker-imdb-ratings/README.md](worker-imdb-ratings/README.md)
  (`nuvio-imdb-ratings`) — proxies and caches per-episode IMDb ratings (requires
  `npx wrangler secret put IMDB_RATINGS_BASE_URL`).

Both restrict browser access to `ALLOWED_APP_HOSTS` (and the `EXTRA_APP_HOSTS`
secret) in their own `wrangler.toml`, and the client points to them via
`RELAY_URL` in `src/lib/returnRelay.ts` and `WORKER_URL` in
`src/lib/episodeRatings.ts`. When hosting `nuvio-web` on your own domain,
deploy those Workers under your account, add your app hostname to
`ALLOWED_APP_HOSTS` or `EXTRA_APP_HOSTS`, and update both URLs before building
(otherwise both features fall back silently — external playback prompts for your
position and episode rating badges are omitted).

## Translations

Interface text lives in `src/locales/`, one JSON file per language — never in a
component. Correcting a word is a one-line change and a pull request, with no
TypeScript involved. See [TRANSLATING.md](TRANSLATING.md).

The translations were written by an AI rather than by native speakers, so
corrections from people who actually speak the language are welcome and
expected.

## Current scope

- Persistent sign-in and session refresh. Account creation is delegated to
  nuvio.tv; this client only signs in.
- Synced profiles, installed addons, library, watch progress and collections
- Home ordering and per-catalog visibility read from Nuvio's synced home layout
- Direct addon manifest/catalog/meta/stream calls
- Responsive home, discover, library and settings views (addons live inside
  settings), with paginated catalogs and collection folders
- Series episodes, source selection, and marking episodes watched via a
  right-click menu or a touch hold
- Native video/HLS.js playback with external handoff, plus codec diagnostics
  for Matroska audio the browser cannot decode
- Installable PWA shell with a prompted update flow

Library, watched and progress writes mirror the desktop client's sync payloads
field for field. The home layout and collections are read-only here: this
client never pushes them, so it cannot overwrite what another device saved.
See [ARCHITECTURE.md](./ARCHITECTURE.md) for the full design and limitations.

