# THE THING — GitHub + Vercel Deployment Runbook

## Recommendation

Use one public GitHub repository for the flagship source and Vercel for preview and production deployment. Keep the Agency OS, Obsidian notes, client material, contacts, pricing and private credentials out of that repository.

## Proposed public architecture

```text
FLAGSHIP_SITE local Git repository
  → GitHub: the-thing-public (public, source and approved public assets only)
  → Vercel: the-thing-public (Git-connected)
  → Preview deployment for each pull request
  → Approved main branch
  → thething.ch at Infomaniak DNS
```

## Current state

- The static flagship source is local and commits are recorded.
- No GitHub remote is configured.
- No Vercel project link or Vercel CLI authentication is configured locally.
- Infomaniak’s authenticated domain search reported that `thething.ch` and hosting have already been purchased. Do not order, cancel or change billing until Julian reviews the account record.
- `vercel.json` is prepared locally; it does not create a Vercel project or publish the site.

## Exact external actions awaiting approval

1. Create GitHub repository `the-thing-public` as **public**.
2. Give access to **Julian only** unless Julian names additional collaborators.
3. Push the current local `main` branch to that repository.
4. Create/link Vercel project `the-thing-public` in Julian’s selected Vercel account or team.
5. Create a **preview** deployment first; review the exact Vercel URL before production.
6. Add `thething.ch` and `www.thething.ch` to Vercel, then enter only the exact DNS records that Vercel provides in Infomaniak.
7. After DNS verification, approve production deployment and redirects/canonical host.

## DNS rule

Do not guess DNS records. Vercel will display the required apex and `www` records after the project is linked. Copy those exact values into Infomaniak; preserve mail records and unrelated existing records. DNS propagation can take time, so verify in Vercel before declaring the domain live.

## Obsidian connection

Open `AGENCY_OS` as an Obsidian vault and start at `obsidian/THE_THING_COMMAND_CENTRE.md`. It links the internal master prompt, decisions, client case records, creative-research adapter and this release runbook. Obsidian remains the private source of thought and operating memory; it never auto-publishes into GitHub or Vercel.

## Repository boundary

Allowed in `the-thing-public`:

- `index.html`, approved public art assets and Vercel configuration.
- Public-facing product/design documentation when intentionally approved.

Never add:

- `AGENCY_OS/`, Obsidian notes, client source files, private credentials, lead records, pricing, payment details, legal drafts, personal contacts or secrets.

Quality check
- Relevant capabilities selected: `gh-cli`, `deploy-to-vercel`, `impeccable`.
- Why these capabilities fit: GitHub connection routing, Vercel preview-first deployment and a restrained, accessible public-surface release.
- Source / craft / delivery checks completed: local Git, current remote, Vercel link state and CLI availability checked; public/private repository boundary defined; external actions kept approval-gated.
- Risk level: Amber — public hosting, domain DNS and repository visibility change external state.
- Founder approval required: Yes — for repository creation, push, Vercel project/team selection, DNS updates and production release.

**Decision needed from Julian:** Approve the named public repository, its public visibility, Julian-only access, selected Vercel account/team and a preview-first connection.
