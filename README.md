# THE THING — Flagship Site

A local, dependency-free flagship site prototype for THE THING, a founder-led Swiss strategy and creative studio.

## Preview

Open `index.html` directly in a browser, or from the workspace run:

```bash
python3 -m http.server 8080 --directory FLAGSHIP_SITE
```

Then open `http://127.0.0.1:8080`.

## Before public launch

- Confirm the final legal/market-facing name and clear trademark/domain use.
- `hello@thething.agency` is a provisional launch address; replace it with a verified, owned mailbox before publication.
- Approve any case-study language and every factual founder/client claim.
- LOGISERVICE is the first founder-authorised named paid-client reference. Keep the current scope-only case copy unless the client separately releases metrics, testimonials, client-owned imagery or outcome language.
- Add a privacy policy, cookie treatment where applicable, and an imprint/legal notice appropriate to the launch jurisdiction.
- Confirm the Vercel account/team, GitHub repository visibility and access list, then approve the exact deployment and DNS changes.

## Deployment: GitHub + Vercel

This static site is prepared for a GitHub-connected Vercel project. Vercel should create preview deployments for pull requests and deploy the approved `main` branch only after Julian authorises release. `vercel.json` provides clean URLs and baseline response headers.

Use [DEPLOYMENT.md](DEPLOYMENT.md) for the approved connection sequence. There is deliberately no GitHub Pages workflow: Vercel is the intended public host.
