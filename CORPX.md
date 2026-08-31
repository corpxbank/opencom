# CorpX overlay

This public fork tracks [opencom-org/opencom](https://github.com/opencom-org/opencom) (`dev`).
License remains **AGPLv3**. See `infra_corpx/docs/OPENCOM.md` for legal notes and the AWS runbook.

## Pinned Convex images

Do not use `:latest` in production. Backend and dashboard must share the same tag.

```
ghcr.io/get-convex/convex-backend:precompiled-2026-08-29-1733af0
ghcr.io/get-convex/convex-dashboard:precompiled-2026-08-29-1733af0
```

npm `convex` in this monorepo: `1.35.1`.

## CorpX hosts

| Host | Role |
|------|------|
| `support-api.corpx.com` | Convex API :3210 |
| `support-actions.corpx.com` | HTTP actions :3211 + Resend inbound webhook |
| `suporte.corpx.com` | Agent dashboard (VPN) |
| `ajuda.corpx.com` | Public help center (`/help`) |

## Deploy

GitHub Actions: `.github/workflows/deploy.yml` (copied from `infra_corpx/templates/github-actions/deploy-opencom.yml`).
Web image: `deploy/Dockerfile.web`.
