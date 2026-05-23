# Deploy Documenso on Railway

This guide deploys [Documenso](https://documenso.com) — the open-source DocuSign alternative — to [Railway](https://railway.com) using a one-click template that includes the application, PostgreSQL, and Redis-backed background jobs.

Unlike a from-source build, this template uses the official pre-built `documenso/documenso` Docker image, so a full stack is live in **~2–3 minutes**. Redis and a BullMQ job queue are included, so transactional email and document processing run asynchronously out of the box.

## Prerequisites

- A [Railway account](https://railway.com) (the trial includes starter credit).
- **SMTP credentials** from an email provider (Resend, SendGrid, AWS SES, Postmark, or any SMTP relay). Documenso emails signing links to recipients, so this is required.
- *Optional*: a custom domain for production.

## What Gets Deployed

| Service | Image | Port | Public | Storage |
|---------|-------|------|--------|---------|
| **Documenso** | `documenso/documenso:latest` | 3000 | Yes | — (stateless) |
| **PostgreSQL** | `ghcr.io/railwayapp-templates/postgres-ssl:17` | 5432 | TCP proxy | Volume |
| **Redis** | `redis:8.2.1` | 6379 | TCP proxy | Volume |

Documenso is stateless: documents and signatures are stored in **PostgreSQL**, and Redis powers the BullMQ queue for background email and document processing. Database migrations run automatically on container startup.

## One-Click Deploy

### 1. Launch the template

Click **Deploy on Railway** and authenticate if prompted. The template provisions all three services and wires their connections automatically.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/documenso-background-jobs-supported)

### 2. Configure SMTP

The only values you must provide are your SMTP credentials. Set these on the **Documenso** service when prompted (or in **Variables** after deploy):

| Variable | Example | Description |
|----------|---------|-------------|
| `NEXT_PRIVATE_SMTP_HOST` | `smtp.resend.com` | SMTP server hostname |
| `NEXT_PRIVATE_SMTP_USERNAME` | `resend` | SMTP username |
| `NEXT_PRIVATE_SMTP_PASSWORD` | `re_…` | SMTP password or API key |
| `NEXT_PRIVATE_SMTP_FROM_ADDRESS` | `noreply@yourdomain.com` | Sender email address |

These ship with working defaults — override only if needed: `NEXT_PRIVATE_SMTP_PORT` (`587`), `NEXT_PRIVATE_SMTP_TRANSPORT` (`smtp-auth`), `NEXT_PRIVATE_SMTP_FROM_NAME` (`Documenso`).

> **Using Resend's API instead of SMTP?** Set `NEXT_PRIVATE_SMTP_TRANSPORT=resend` and provide `NEXT_PRIVATE_RESEND_API_KEY` in place of the SMTP credentials above.

Everything else is configured for you: `NEXTAUTH_SECRET`, `NEXT_PRIVATE_ENCRYPTION_KEY`, and `NEXT_PRIVATE_ENCRYPTION_SECONDARY_KEY` are generated automatically, and the database/Redis URLs are wired across services.

### 3. Wait for services to start

All three services deploy in parallel. Documenso may restart once while it waits for Postgres and Redis to come online — this is normal and resolves within a couple of minutes. Confirm health at `https://<your-domain>/api/health` (expect `"status": "ok"`).

### 4. Generate a domain and create your account

1. Open the **Documenso** service → **Settings** → **Networking** → **Generate Domain**. `NEXT_PUBLIC_WEBAPP_URL` updates automatically.
2. Visit the URL, register your first account, and send a test signing request to verify email delivery.

## Environment Variables

Railway manages variables per service in the dashboard, and supports referencing one service's variables from another with `${{ServiceName.VARIABLE}}` syntax. This template uses that to wire Documenso to its dependencies — for example:

```
NEXT_PRIVATE_DATABASE_URL = ${{Postgres.DATABASE_PRIVATE_URL}}
NEXT_PRIVATE_REDIS_URL    = redis://default:${{Redis.REDIS_PASSWORD}}@${{Redis.RAILWAY_PRIVATE_DOMAIN}}:6379
NEXT_PUBLIC_WEBAPP_URL    = https://${{Documenso.RAILWAY_PUBLIC_DOMAIN}}
```

**Auto-configured (no action required):**

| Variable | Value |
|----------|-------|
| `PORT` | `3000` |
| `NEXTAUTH_SECRET` | auto-generated |
| `NEXT_PRIVATE_ENCRYPTION_KEY` / `…_SECONDARY_KEY` | auto-generated |
| `NEXTAUTH_URL` / `NEXT_PUBLIC_WEBAPP_URL` | bound to your public domain |
| `NEXT_PRIVATE_DATABASE_URL` | wired to Postgres |
| `NEXT_PRIVATE_REDIS_URL` | wired to Redis |
| `NEXT_PRIVATE_JOBS_PROVIDER` | `bullmq` |

The Postgres and Redis services are fully pre-configured — database name, user, ports, and passwords are all set for you.

## Database Setup

Railway's managed PostgreSQL service runs with a persistent volume and automatic backups on paid plans. Documenso runs its migrations automatically on startup, so no manual schema setup is needed.

To connect with an external client, open the **Postgres** service → **Connect** tab and use the provided connection string (or the public TCP proxy URL exposed as `DATABASE_PUBLIC_URL`).

## Document Storage

By default, Documenso stores uploaded documents **in PostgreSQL** (`NEXT_PUBLIC_UPLOAD_TRANSPORT=database`). This template does **not** provision object storage — there is no bucket in the deployed stack, which keeps it simple and self-contained.

For high-volume deployments you can switch to S3-compatible storage using a [Railway Bucket](https://docs.railway.com/reference/object-storage). Because buckets are project-level resources that can't be created by a template, this is a **post-deploy** step:

1. In your project, click **Create → Bucket**, name it (e.g. `documenso-uploads`), and deploy it.
2. Fetch credentials: `railway bucket credentials --bucket documenso-uploads --json`
3. On the **Documenso** service, set:

   | Variable | Value |
   |----------|-------|
   | `NEXT_PUBLIC_UPLOAD_TRANSPORT` | `s3` |
   | `NEXT_PRIVATE_UPLOAD_ENDPOINT` | bucket endpoint |
   | `NEXT_PRIVATE_UPLOAD_BUCKET` | bucket name |
   | `NEXT_PRIVATE_UPLOAD_ACCESS_KEY_ID` | access key |
   | `NEXT_PRIVATE_UPLOAD_SECRET_ACCESS_KEY` | secret key |
   | `NEXT_PRIVATE_UPLOAD_REGION` | `auto` |
   | `NEXT_PRIVATE_UPLOAD_FORCE_PATH_STYLE` | `true` |

4. Redeploy. New uploads use object storage; documents already in Postgres remain there.

## Custom Domain

For production email links and branding, add a custom domain:

1. **Documenso** → **Settings** → **Networking** → **Custom Domain**.
2. Add your domain (e.g. `sign.yourdomain.com`) and create the CNAME record Railway shows you.
3. Update `NEXT_PUBLIC_WEBAPP_URL` to `https://sign.yourdomain.com`.

Railway provisions and renews the SSL certificate automatically.

## Signing Certificate

Documenso signs PDFs with a certificate.

- **Testing (default):** a self-signed certificate is auto-generated — no action needed.
- **Production:** supply your own `.p12`. Railway has no file volumes for certs, so pass it base64-encoded:

  ```bash
  base64 -i your-cert.p12 | tr -d '\n'
  ```

  Then set on the **Documenso** service:

  | Variable | Value |
  |----------|-------|
  | `NEXT_PRIVATE_SIGNING_LOCAL_FILE_CONTENTS` | base64 `.p12` contents |
  | `NEXT_PRIVATE_SIGNING_PASSPHRASE` | certificate password (required) |

See the [Documenso signing certificate docs](https://docs.documenso.com/docs/self-hosting/configuration/signing-certificate).

## Scaling

- **Vertical:** raise memory/CPU limits in the Documenso service settings.
- **Horizontal:** increase replicas — Documenso keeps sessions in the database, so multiple instances load-balance with no extra config. Background jobs are handled by the BullMQ/Redis queue.
- **Database:** upgrade the Postgres plan and add connection pooling for heavy workloads.

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| **`Invalid URL` / `input: 'https://'` on boot** | Generate a public domain so `NEXT_PUBLIC_WEBAPP_URL` resolves, then redeploy. |
| **Documenso keeps restarting** | Normal for the first 2–3 min while Postgres/Redis start. If it persists, check the Postgres and Redis services are healthy. |
| **`/api/health` returns `warning`/`error`** | Usually the database or Redis connection — verify both services are running and their reference variables resolved. |
| **Emails not sending** | Re-check the four SMTP variables; confirm the provider allows your `FROM_ADDRESS` and the port (587/465) matches the transport. |
| **Database connection errors** | Confirm `NEXT_PRIVATE_DATABASE_URL` resolves to `${{Postgres.DATABASE_PRIVATE_URL}}` and the Postgres volume is attached. |
| **Certificate signing errors in production** | Ensure the `.p12` was base64-encoded on a single line and `NEXT_PRIVATE_SIGNING_PASSPHRASE` is set. |

## See Also

- [Documenso Self-Hosting Docs](https://docs.documenso.com/docs/self-hosting)
- [Email Configuration](https://docs.documenso.com/docs/self-hosting/configuration/email)
- [Signing Certificate](https://docs.documenso.com/docs/self-hosting/configuration/signing-certificate)
- [Storage Configuration](https://docs.documenso.com/docs/self-hosting/configuration/storage)
- [Environment Variables](https://docs.documenso.com/docs/self-hosting/configuration/environment)
- [Railway Object Storage](https://docs.railway.com/reference/object-storage)
