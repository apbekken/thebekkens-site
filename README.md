# thebekkens.com

Source for the Bekken household's public site, served by the Cloudflare Worker **`winter-credit-07f9`**
(static assets, custom domain `thebekkens.com`). Recovered on 3 Dec 2026 from the live pages, which had been
pasted into Cloudflare on 22 Nov and never kept in source control.

| File | URL | Purpose |
|---|---|---|
| `public/index.html` | `/` | Home: About, Bekken Mail, Assistant tabs (`/#mail`, `/#assistant`) |
| `public/privacy.html` | `/privacy.html` (also `/privacy`) | Bekken Mail privacy policy |

## Rules for changes
- **The privacy policy is load-bearing.** The BknOS Google OAuth app's branding points at it, and it states
  exactly what Bekken Mail can do (read-only, processed at home, count-only notifications). Change it only when
  the system's actual behavior changes, and update its effective date when you do. When the D-025 mail tab
  (compose to drafts, triage on command) ships, this page must be updated **before** the new Google permission
  is granted.
- **The Assistant tab is a public promise.** It says every message from assistant@thebekkens.com identifies
  itself as AI, and that the assistant never signs, agrees, or pays without a family member's direct approval.
  The PA must be built to match it.
- Changes go through pull requests. Aaron approves each deploy.

## What was removed when recovering the pages
- The Cloudflare Web Analytics beacon: Cloudflare injects it at the edge, so it isn't part of the source.
- Grammarly's browser-extension markup and the browser's "saved from" comment.
- Links rewritten from absolute (`https://thebekkens.com/...`) to site-relative (`/`, `/privacy.html`).
- The Google Fonts link was restored as Fraunces 600 and Inter 400/500/600 (the browser had saved a local copy).

## Deploying
Merging to `main` **is** deploying: Cloudflare Workers Builds is connected to this repo and runs
`npx wrangler deploy` with `wrangler.jsonc`, which uploads `public/` as a new version of the Worker
`winter-credit-07f9`. So approving a pull request is approving the change going live.

- If a deploy fails, the live site stays on the previous version. The build log is in the Cloudflare dashboard
  (Workers & Pages → winter-credit-07f9 → Deployments).
- To roll back: revert the pull request (a new merge redeploys the old files), or pick an earlier version under
  Deployments in the dashboard.
- `wrangler.jsonc` deliberately has no `routes` (the thebekkens.com Custom Domain is managed in the dashboard)
  and no `addresses` (Email Routing for privacy@ is never touched by a deploy).

Workers Builds was connected on 3 Dec 2026; the merge of the pull request that added this line was the first automatic deploy.

`bold-leaf-3b67` is an unused Worker from the same day. It isn't attached to the domain.
