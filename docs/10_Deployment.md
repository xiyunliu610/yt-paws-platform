# Y&T Paws Platform — Deployment

**Version:** 1.3
**Updated:** 2026-12-11
**Status:** Deployment code baseline implemented; hosting, domains and production credentials are not yet provisioned.

## 1. Target topology

```mermaid
flowchart LR
  M[iOS / Android App] -->|HTTPS| A[Backend container]
  W[Stripe / public web users] -->|HTTPS| A
  A --> P[(Managed PostgreSQL)]
  A --> O[S3 / R2 object storage]
  A --> R[Resend]
  A --> S[Stripe]
  A --> E[Expo Push]
  A --> L[Alert webhook]
```

Recommended low-operations setup: Cloudflare DNS, Railway or Render container hosting, managed PostgreSQL, Cloudflare R2 or S3, Resend and Stripe. Equivalent providers are acceptable if HTTPS, secrets, backups and health probes are supported.

## 2. Environments

| Environment | Purpose | Data/providers |
|---|---|---|
| Local | Development | Local PostgreSQL, test/mock provider keys. |
| Preview/Staging | EAS preview and real-device regression | Separate managed DB/bucket, Stripe test mode, verified test email domain. |
| Production | Store release | Dedicated DB/bucket, live Stripe, production email/push and monitored alerts. |

Never share databases, buckets, Stripe mode or secrets between staging and production. `eas.json` currently contains placeholder staging/production domains and must be updated after hosting is provisioned. The EAS pre-install hook rejects preview/production builds while either public URL is missing, malformed, non-HTTPS or still a placeholder.

## 3. Backend container

The multi-stage Node 22 Dockerfile installs/builds dependencies, generates Prisma Client, copies only runtime artifacts, runs as the non-root `node` user, exposes platform `PORT`, and defines a readiness health check.

`docker-entrypoint.sh` executes `prisma migrate deploy` before `node dist/src/main.js`. Nest enables shutdown hooks; `PrismaService` closes its PostgreSQL adapter pool during termination. Hosting must provide enough shutdown grace for in-flight HTTP requests and database cleanup.

## 4. Health and rollout

- `/health/live`: process is running.
- `/health/ready`: performs a real `SELECT 1` against PostgreSQL.
- Container `HEALTHCHECK` targets readiness.

Use readiness for traffic admission and deployment success. A failed migration must stop startup; do not route traffic to an instance that has not completed migrations. For a single-instance V1 deployment, schedule a maintenance window for destructive/long-running migrations. Later adopt backward-compatible expand/migrate/contract releases.

## 5. Required production configuration

The backend fails fast when required values are missing or unsafe:

- database/JWT: `DATABASE_URL`, strong `JWT_SECRET`;
- public network: `PUBLIC_WEB_URL`, `SUPPORT_EMAIL`, explicit HTTPS `CORS_ORIGINS`;
- email: `RESEND_API_KEY`, `MAIL_FROM`;
- payment: live `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`;
- media: private bucket and access credentials, plus endpoint/region where needed;
- operations: HTTPS `ALERT_WEBHOOK_URL`;
- platform: `NODE_ENV=production`, optional platform `PORT`.

`EXPOSE_PASSWORD_RESET_TOKEN` must be false. Secrets belong in the hosting secret manager, never Git, EAS public variables or the mobile bundle.

## 6. Database deployment and backup

Use managed PostgreSQL with private networking or enforced TLS, automated daily backups, point-in-time recovery if available and retention matching business/legal needs. Test restoration before launch and periodically thereafter.

Only committed migrations run in production. Use `prisma migrate deploy`, never `db push`. Review generated migrations because hand-written partial payment indexes are not representable in the Prisma DSL. Back up before risky changes and verify `/health/ready` plus critical queries after migration.

## 7. Object storage

Create separate staging/production buckets and least-privilege credentials. Configure CORS for the App's presigned PUT flow, HTTPS public/custom domain, content-type/size policy and lifecycle deletion. Migrate legacy base64 media before public rollout with the supplied migration command, then verify URLs and database size.

## 8. External integrations

- Resend: verify sending domain, configure SPF/DKIM and production sender.
- Stripe: verified merchant, live key, HTTPS webhook endpoint and required Checkout/refund events.
- Expo: EAS project UUID, APNs and FCM credentials; physical-device validation.
- Alert webhook: monitored Slack/Teams/incident receiver with restricted access.

## 9. Mobile delivery

Set real `EXPO_PUBLIC_API_URL` and `EXPO_PUBLIC_WEB_URL` for preview and production before building. Configure EAS project ID, Apple/Google credentials, bundle/package ownership, native permissions, icons/splash and store metadata.

Pipeline: deploy staging backend → apply migrations → preview EAS build → physical-device regression → deploy production backend → production EAS build → store submission. A mobile release must stay compatible with the deployed API while older store versions remain installed.

Production promotion uses the manual `Production release readiness` workflow and its protected `production` environment. It runs `npm run release:check`, uploads the validated evidence manifest and builds an immutable commit-SHA image candidate. Every evidence variable uses `owner|verifiedAt|expiresAt|reference`; the reference must be an HTTPS link, ticket or provider ID. Repository administrators must enable required reviewers on the GitHub environment.

Before applying `20260808000000_business_singleton` to an existing environment, run `npm run business:audit`. More than one Business blocks the migration intentionally. Select the canonical record and review/reassign all users, services, bookings and dependent financial rows under an approved data-remediation plan; never auto-delete a duplicate tenant.

## 10. CI/CD

GitHub Actions currently installs locked dependencies, generates Prisma Client, migrates an isolated PostgreSQL service, builds/tests backend with coverage floors/artifact, verifies generated OpenAPI, builds the production Docker image, type-checks the App, runs App policy/configuration tests and rejects known drift.

CI does not currently deploy automatically. Initial production deployment should use an approved manual promotion from a passing commit. Add environment protection, immutable image tags, deployment logs and rollback procedures before enabling automatic production releases.

## 11. Monitoring and rollback

At minimum monitor availability/readiness, error rate, latency, DB connections/storage/backup age, Stripe webhook failures, stale refunds, email failures and object-storage errors. Current webhook alerts cover the highest-risk payment/email paths; centralized logs, metrics and error tracing still require a real provider.

Rollback the container to the previous immutable image only when its code is compatible with the migrated schema. Database rollback is restore/forward-fix, not an unreviewed reverse migration. Preserve payment webhooks during incidents and reconcile events after recovery.

Operational commands:

- `BACKUP_DIR=/explicit/path npm run ops:backup` creates a custom-format `pg_dump` plus SHA-256 checksum.
- `BACKUP_FILE=... RESTORE_DATABASE_URL=... npm run ops:restore-verify` restores only into an explicitly supplied disposable database and verifies migrations/core tables.
- `ROLLBACK_IMAGE=registry/image@sha256:... npm run ops:rollback-verify` refuses mutable tags, pulls and inspects the exact rollback digest before protected hosting promotion.

## 12. Provisioning checklist

- Production/staging domains and DNS.
- Hosting project and managed PostgreSQL URLs.
- Backup and restore test.
- Resend domain/key/sender.
- R2/S3 bucket, keys, public domain and CORS.
- Stripe test/live keys, webhook endpoints and merchant verification.
- Alert receiver.
- EAS UUID, Apple and Google credentials.
- Replace every EAS placeholder and run preview/production smoke tests.

## 13. Planned deployment for the rewrite (added 2026-12-11)

> Planned, not implemented. §1–§12 describe the deployment baseline as it exists (container, migrations, health probes, CI). Nothing below changes them until the maintainer provisions the new environment.

### 13.1 Target on AWS (New Zealand region)

```mermaid
flowchart LR
  M[Mobile app] -->|HTTPS| CF[CloudFront]
  W[Web client / shared report links] -->|HTTPS| CF
  D[E-ink display, 2.4 GHz Wi-Fi] -->|HTTPS| CF
  CF --> A[API container on EC2]
  A --> R[(RDS PostgreSQL)]
  A --> S[S3 private bucket]
  A --> X[Resend / Stripe / Expo Push]
```

| Item | Plan |
|---|---|
| Region | AWS NZ region (ap-southeast-6). The availability of EC2, RDS, S3, CloudFront and any other service there must be checked before the account is opened; fall back to the nearest region that offers them only with a recorded decision |
| Compute | The existing Docker image on EC2 with `/health/live` and `/health/ready` probes |
| Database | RDS PostgreSQL with automated backups; the checksum backup, disposable-restore and immutable-digest rollback commands from §6/§11 are reused |
| Media | Private S3 bucket, signed reads as today, lifecycle rule matching `Business.mediaRetentionMonths` (`04_Database_Design.md` §9.7) |
| Edge | CloudFront in front of the API and the public shared-link page; the application rate limits stay in place, an edge/WAF limit is added for `GET /s/:token` and `/device/*` |
| Timing | The AWS account is opened only when hands-on practice starts (`14_Roadmap.md` §7.4); the current provider recommendation in §1 remains valid until then |

The provider-agnostic rule in `03_System_Architecture.md` still applies: AWS is a plan, and no code may depend on an AWS-only feature without a recorded decision.

### 13.2 New runtime concerns

- **Scheduled jobs** (task purge after 30 days, share-link expiry, media retention, pairing-code expiry) run inside the API process. With more than one instance they must be idempotent and use a database lock or a single scheduled runner.
- **Devices.** Displays connect over 2.4 GHz Wi-Fi only (candidate hardware limit). The device endpoints share the API host; there is no separate device broker.
- **Shared-link domain.** A stable HTTPS domain for report links is needed before links are sent to customers, because a link that changes domain breaks every link already sent. Whether the page is served by the API host or a separate web host is open (`01_Project_Overview.md` §16).
- **Config additions** (names provisional): `VOICE_COMMANDS_ENABLED` (default off), speech/LLM provider keys (only when voice is on), share-link base URL, display image format limits. Production startup must still fail fast when a required value is missing or unsafe.
- **Monorepo CI.** The workflow is extended for `apps/*` and `packages/shared` paths with the same gates as §10 (`15_Development_Handbook.md` §12).

### 13.3 Provisioning checklist additions

- AWS account, budget alarm, NZ-region service availability check.
- RDS, EC2, S3 bucket with lifecycle rule, CloudFront distribution and certificates.
- Domain for shared report links and DNS.
- Display firmware signing/update path (when firmware starts).
- Voice provider account and spend limit (V1.5).

## Change Log

| Date | Version | Change |
|---|---|---|
| 2026-08-07 | 1.0 | Documented the implemented container/migration/health/CI baseline and the remaining production provisioning, release and rollback process. |
| 2026-08-08 | 1.1 | Added fail-fast EAS release URL validation and CI checks for App policies plus core-document/configuration drift. |
| 2026-08-09 | 1.2 | Added checksum backups, disposable restore verification and immutable-digest rollback verification commands. |
| 2026-12-11 | 1.3 | Added §13 planned AWS NZ deployment, new runtime concerns (scheduled jobs, devices, shared-link domain, config, monorepo CI) and checklist additions; §1–§12 unchanged. |
