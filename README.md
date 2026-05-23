# Documenso on Railway

Deploy [Documenso](https://documenso.com) — the open-source DocuSign alternative — to [Railway](https://railway.com) in ~2–3 minutes. One click provisions the Documenso app, PostgreSQL, and Redis-backed BullMQ background jobs, with encryption secrets and service networking wired automatically.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/documenso-background-jobs-supported)

## What's included

| Service | Image | Role |
|---------|-------|------|
| **Documenso** | `documenso/documenso:latest` | Web app (port 3000, public) |
| **PostgreSQL** | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database + document storage |
| **Redis** | `redis:8.2.1` | BullMQ background-job queue |

- Documents are stored in **PostgreSQL** by default — no object storage to configure.
- Encryption/session secrets are generated automatically; database and Redis URLs are pre-wired.
- The only values you provide are **SMTP credentials** so Documenso can email signing links.

## Deployment guide

For the full step-by-step walkthrough — environment variables, SMTP setup, custom domains, signing certificates, scaling, and troubleshooting:

**→ [docs/railway-deployment.md](docs/railway-deployment.md)**

## Quick start

1. Click **Deploy on Railway** above.
2. Set your SMTP variables on the Documenso service: `NEXT_PRIVATE_SMTP_HOST`, `NEXT_PRIVATE_SMTP_USERNAME`, `NEXT_PRIVATE_SMTP_PASSWORD`, `NEXT_PRIVATE_SMTP_FROM_ADDRESS`.
3. Generate a public domain (Documenso → Settings → Networking).
4. Open the URL, create your account, and send a test signing request.

Verify health at `https://<your-domain>/api/health` (expect `"status": "ok"`).

## License

Documenso is open source ([GitHub](https://github.com/documenso/documenso)). This Railway template configuration is provided by [Protemplate](https://github.com/protemplate).
