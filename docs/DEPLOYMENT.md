# Documentation site deployment playbook

Canonical production URL: **https://shimmer-from-structure.vercel.app**

This guide covers how the Next.js app in [`docs/`](.) is built, verified, and published on Vercel. npm package releases are separate (see [Release on npm](#release-on-npm-homepage-metadata)).

---

## How production deploys work

| Item                  | Value                                       |
| --------------------- | ------------------------------------------- |
| Host                  | [Vercel](https://vercel.com)                |
| Source                | GitHub `darula-hpp/shimmer-from-structure`  |
| **Production branch** | `main`                                      |
| **Root directory**    | `docs` (set in the Vercel project settings) |
| Integration trigger   | Push to `main` → production deployment      |

Integration branch for day-to-day work is **`dev`**. Merge doc changes into `main` when you want them live.

```mermaid
flowchart LR
  dev[dev branch]
  main[main branch]
  vercel[Vercel production]
  dev -->|PR or merge| main
  main -->|auto deploy| vercel
```

---

## Prerequisites

- Node.js LTS and npm (same as the monorepo)
- Access to the Vercel team/project that hosts this site
- Optional: [Vercel CLI](https://vercel.com/docs/cli) (`npm i -g vercel`) for manual deploys

---

## Local verification (before merge to `main`)

From the repository root:

```bash
cd docs
npm install
npm run lint
npm run build
npm run start
```

Open [http://localhost:3000](http://localhost:3000) and spot-check:

- Home page and one doc page (e.g. `/docs/getting-started`)
- Light/dark theme toggle
- No console errors on load

**SEO / canonical URL** (after URL or metadata changes):

- View page source on production and confirm `canonical` and `og:url` use `https://shimmer-from-structure.vercel.app`
- Canonical base is defined in [`lib/site.ts`](lib/site.ts) (`NEXT_PUBLIC_SITE_URL` overrides the default)

---

## Standard release path (recommended)

1. **Branch** off `dev` for doc changes.
2. **Open a PR** targeting `dev`. Run the local checklist above.
3. **Merge to `dev`** after review.
4. **Promote to production**: open a PR from `dev` → `main` (or merge `dev` into `main` if that is your release process).
5. **Wait for Vercel** to finish the production build on `main` (GitHub commit checks or Vercel dashboard).
6. Run the [post-deploy checklist](#post-deploy-checklist).

---

## Manual deploy (Vercel CLI)

Use when you need a preview or an emergency production deploy without waiting on a merge.

```bash
cd docs
npm install
vercel login
vercel link    # once per machine; select the existing project
vercel         # preview deployment
vercel --prod  # production (requires permission on the project)
```

CLI production deploys still respect project settings (root directory `docs`, env vars). Prefer git-based deploys via `main` for auditability.

---

## Vercel project configuration

Confirm in **Project → Settings**:

| Setting           | Expected                            |
| ----------------- | ----------------------------------- |
| Root Directory    | `docs`                              |
| Framework Preset  | Next.js                             |
| Build Command     | `npm run build` (default)           |
| Output            | Next.js default                     |
| Production domain | `shimmer-from-structure.vercel.app` |

### Environment variables

| Name                   | Required | Purpose                                                                                         |
| ---------------------- | -------- | ----------------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_SITE_URL` | No       | Overrides canonical base URL in metadata (default: `https://shimmer-from-structure.vercel.app`) |

Set production values under **Settings → Environment Variables** for the Production environment.

### Legacy domain redirect

[`vercel.json`](vercel.json) permanently redirects requests on `shimmer-from-structure-docs.vercel.app` to the canonical host **when that legacy hostname is still assigned to this project**. If the old URL is a separate Vercel project, configure an equivalent redirect there or remove the old project after DNS cutover.

---

## Post-deploy checklist

- [ ] https://shimmer-from-structure.vercel.app loads without errors
- [ ] View source: canonical and Open Graph URL use the new domain
- [ ] Sample doc routes work (`/docs/api`, `/docs/examples`)
- [ ] Legacy host (if still active): returns **301** to the canonical URL
- [ ] GitHub repo **About → Website** points to `https://shimmer-from-structure.vercel.app`

---

## Release on npm (homepage metadata)

Docs deploy **does not** publish npm packages. The `homepage` field in published `package.json` files points at the same canonical URL; it updates on the **next** npm release via the normal Changesets / `release.yml` workflow.

---

## Troubleshooting

| Symptom                        | What to check                                                                                                                                         |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Build fails on Vercel          | Build logs; run `npm run build` locally in `docs/`                                                                                                    |
| Wrong canonical / OG URL       | [`lib/site.ts`](lib/site.ts), `NEXT_PUBLIC_SITE_URL`, redeploy after merge                                                                            |
| 404 on doc routes              | Root directory must be `docs`, not repo root                                                                                                          |
| Shimmer demo broken on site    | `docs/package.json` local `file:` deps; Vercel may need install from monorepo root or published packages—match whatever the live project already uses |
| Preview vs production mismatch | Preview uses preview env vars; confirm Production env on Vercel                                                                                       |

---

## Related docs

- [`docs/README.md`](README.md) — local dev quick start
- [`AGENTS.md`](../AGENTS.md) — monorepo layout and doc page locations
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) — contribution workflow
