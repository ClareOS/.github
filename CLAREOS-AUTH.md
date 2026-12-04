
<div align="center">
  <a href="https://clareos.in">
    <img src="https://clareos.in/brand/clareos-logo.png" alt="ClareOS" width="110" />
  </a>

  <h1>ClareOS Auth</h1>

  <p><strong>Identity. Authentication. Centralized Cloudflare OAuth.</strong></p>

  <p>
    An independent authentication and identity platform for the ClareOS ecosystem,
    featuring a centralized Cloudflare OAuth broker and independently deployable
    customer authentication installations.
  </p>

  <p>
    <a href="https://clareos.in">Website</a> ·
    <a href="https://clareos.in/docs">Documentation</a> ·
    <a href="https://github.com/ClareOS">GitHub Organization</a> ·
    <a href="https://clareos.in/community">Community</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Runtime-Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
    <img src="https://img.shields.io/badge/Framework-Hono-E36002?style=flat-square" alt="Hono" />
    <img src="https://img.shields.io/badge/Auth-Better%20Auth-111827?style=flat-square" alt="Better Auth" />
    <img src="https://img.shields.io/badge/Database-Cloudflare%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare D1" />
    <img src="https://img.shields.io/badge/Language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  </p>
</div>

---

## Overview

**ClareOS Auth** is an independent, production-grade authentication, identity, and Central Cloudflare OAuth Broker platform built for the **ClareOS ecosystem**.

It uses Cloudflare Workers, Hono, Better Auth, and Cloudflare D1 to provide a secure authentication foundation, independent customer installations, and a centralized Cloudflare OAuth integration system.

Its architecture separates two responsibilities:

- **Central OAuth Broker:** Exclusively owns Cloudflare OAuth credentials and coordinates broker-mediated OAuth operations.
- **Self-Hosted Installation:** Provides independent authentication, users, databases, secrets, and Cloudflare integration management for each customer.

Customers deploying their own ClareOS Auth installation do not need to create a Cloudflare OAuth application or possess a Cloudflare OAuth client secret.

## Architecture: Two Isolated Deployment Roles

The `ClareOS/auth` repository supports two strictly isolated production deployment roles, controlled by `DEPLOYMENT_ROLE`.

The `local-combined` role is available exclusively in `local` and `test` environments.

| Deployment role | Configuration | Default domain | Responsibility |
|---|---|---|---|
| **Broker** | `wrangler.broker.jsonc` | `auth.clareos.workers.dev` | Central Cloudflare OAuth Broker |
| **Installation** | `wrangler.jsonc` | Your Worker or custom domain | Self-hosted customer authentication |

### 1. Central OAuth Broker

The `broker` deployment is the centralized Cloudflare OAuth authority.

It exclusively owns:

- `CLOUDFLARE_CLIENT_ID`
- `CLOUDFLARE_CLIENT_SECRET`

It manages:

- Installation registration
- Domain proof-of-control
- Cloudflare OAuth using PKCE S256
- Short-lived, single-use encrypted handoff codes
- Broker-mediated OAuth revocation
- Signed service-to-service communication

### 2. Self-Hosted Installation

The `installation` deployment is an independent customer-facing authentication service.

Each installation has its own:

- Cloudflare Worker
- D1 database
- Secrets and encryption keys
- Authentication configuration
- Users and sessions
- Cloudflare account connections

Cloudflare OAuth is delegated to the central broker through:

```env
BROKER_BASE_URL=https://auth.clareos.workers.dev
```

<blockquote>
  **Zero customer OAuth app setup.**

  Customers never create their own Cloudflare OAuth application and never receive or store `CLOUDFLARE_CLIENT_SECRET`.
</blockquote>

## Security-First Identity Model

Cloudflare OAuth is an authenticated integration-linking mechanism, not an authentication or account-creation provider.

### Authentication and ownership

New installations support local Better Auth credentials, passkeys, magic links, email OTP, and configured OIDC identity providers.

Cloudflare OAuth is restricted to authenticated integration operations:

- `connect_account`
- `upgrade_scopes`
- `reconnect`

The following behavior is deliberately disabled:

- `GET /api/v1/installation/cloudflare/start` with `purpose=login` fails closed with `403 FORBIDDEN`.
- Cloudflare accounts cannot create ClareOS users.
- Cloudflare OAuth cannot automatically link user email addresses.
- Cloudflare OAuth cannot create Better Auth sessions.

First-owner registration uses the dedicated bootstrap flow:

```text
POST /api/v1/installation/bootstrap/challenge
POST /api/v1/installation/bootstrap/claim
```

### Break-glass owner recovery

Operator-controlled recovery is available through:

```text
POST /api/v1/installation/recovery/claim
```

It requires:

- `ADMIN_RECOVERY_SECRET_HASH`
- MFA step-up verification
- Owner recovery event auditing
- Security event auditing

Recovery activity is recorded in `owner_recovery_events` and `security_events`.

## Core Capabilities

### Authentication and identity

The complete Better Auth suite includes:

| Capability | Implementation |
|---|---|
| Email and password | Better Auth |
| Email verification | Transactional email |
| Password reset | Secure reset flow |
| Multi-factor authentication | TOTP and encrypted backup codes |
| MFA step-up | Configurable security policy |
| Passkeys | `@better-auth/passkey` |
| Magic Link | Passwordless authentication |
| Email OTP | One-time email verification |
| Organizations and Teams | Better Auth |
| JWT and JWKS | EdDSA |
| Cross-origin sessions | Session handoff |
| Transactional email | Resend |
| Bot protection | Cloudflare Turnstile replay protection |

### Cloudflare integration platform

Authenticated users can manage multiple Cloudflare accounts through a versioned OAuth scope catalogue and capability registry.

**Catalogue coverage**

| Metric | Count |
|---|---:|
| Cloudflare OAuth scopes | 152 |
| Registered capabilities | 59 |
| Verified capabilities covered by typed operations | 57 |
| Unverified capabilities that fail closed | 2 |

**Integration management**

- Connect multiple Cloudflare accounts.
- Upgrade OAuth scopes incrementally.
- Enable or disable local capabilities.
- Inspect authorization attempt ledgers.
- Switch the active Cloudflare account.
- Reconnect integrations.
- Disconnect individual accounts.
- Perform signed, broker-mediated upstream RFC 7009 revocation.

**Versioned catalogue endpoint**

```http
GET /api/v1/integrations/cloudflare/catalogue
```

**Integration operations**

| Operation | Endpoint |
|---|---|
| Connect account | `POST /connect` |
| Upgrade scopes | `POST /:connectionId/upgrade-scopes` |
| Update capabilities | `PUT /:connectionId/capabilities` |
| Inspect attempts | `GET /attempts` |
| Capability-checked proxy | `POST /:connectionId/proxy` |
| Upstream OAuth revocation | `POST /api/v1/broker/oauth/cloudflare/revoke` |

**Typed Cloudflare service adapters**

- Accounts
- Zones
- DNS
- Cache Purge
- Workers
- Pages
- D1
- KV
- R2

### Hardened cryptography and isolation

Security controls are enforced across authentication, integration, broker communication, and deployment boundaries.

| Security area | Protection |
|---|---|
| Encryption | Versioned AES-256-GCM envelopes |
| Authenticated encryption | Mandatory Additional Authenticated Data (AAD) |
| Key rotation | Versioned keyrings |
| Permissions | Three-layer permission evaluation |
| Rate limiting | Atomic single-statement D1 rate limiting |
| Storage failures | Fail-closed `503` behavior |
| Client IP extraction | Strict trusted-proxy configuration |
| Broker communication | Replay-protected HMAC-SHA256 signing |
| OAuth redirects | Explicit origin allowlist |
| Browser security | CSP and `X-Frame-Options: DENY` |
| Deployment isolation | Production rejection of `local-combined` |

**Encryption envelope format**

```text
v1:<kid>:<iv>.<ct>
```

**Encryption keyrings**

```env
CLAREOS_ENCRYPTION_KEYS=
BROKER_ENCRYPTION_KEYS=
```

**Permission evaluation**

`evaluateCloudflarePermission` is enforced consistently across:

- Typed service adapters
- Capability-checked proxy calls
- `POST /authorize`

The permission system also accounts for omitted or empty capability lists and server-controlled policy floors.

**Broker request protection**

All five broker service-to-service endpoints use replay-protected HMAC-SHA256 signing backed by:

```text
broker_request_nonces
```

**Trusted proxy configuration**

```env
TRUST_CLOUDFLARE_HEADERS=
TRUSTED_PROXY_IPS=
TRUSTED_PROXY_HOPS=
```

**OAuth redirect protection**

```env
OAUTH_ALLOWED_REDIRECT_ORIGINS=
```

---

## Quick Start

### Requirements

- Bun
- Node.js and npm
- Cloudflare Wrangler CLI
- A local development environment

### 1. Install dependencies

```bash
bun install --frozen-lockfile
```

### 2. Configure local environment

```bash
cp .dev.vars.example .dev.vars
```

Configure the required local development values in `.dev.vars`.

### 3. Apply local D1 migrations

```bash
npm run db:migrate:local
```

### 4. Start the development server

```bash
npm run dev
```

The local development server runs on port `3000`.

### 5. Verify the application

| Endpoint | Description |
|---|---|
| `http://localhost:3000/` | Console UI: onboarding, authentication, and Cloudflare integrations |
| `http://localhost:3000/dashboard` | Account and Cloudflare integration management |
| `http://localhost:3000/health` | Health endpoint |
| `http://localhost:3000/ready` | Readiness endpoint |
| `http://localhost:3000/api/v1/integrations/config` | Integration configuration |
| `http://localhost:3000/api/v1/integrations/openapi.json` | Integration OpenAPI specification |

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start local server on port 3000 using `tsx server.ts`; automatically applies migrations to local SQLite |
| `npm run build` | Type-check and dry-run bundle the self-hosted installation Worker |
| `npm run build:broker` | Type-check and dry-run bundle the Central OAuth Broker Worker |
| `npm run typecheck` | Strict TypeScript check using `tsc --noEmit` |
| `npm test` | Run Vitest projects: Node unit tests and Cloudflare Workers tests |
| `npm run db:migrate:local` | Apply migrations 0001–0009 to local installation D1 |
| `npm run db:migrate:broker:local` | Apply migrations 0001–0009 to local broker D1 |
| `npm run db:migrate:remote` | Validate D1 configuration and apply production installation migrations |
| `npm run db:migrate:broker:remote` | Validate D1 configuration and apply production broker migrations |
| `npm run verify:migrations` | Validate migration ordering, foreign keys, integrity, and schema invariants |
| `npm run verify:release` | Validate environment isolation, Worker naming, D1 IDs, and secret hygiene |
| `npm run deploy` | Validate and deploy the self-hosted installation Worker |
| `npm run deploy:broker` | Validate and deploy the Central OAuth Broker Worker |

### Worker build configurations

| Deployment | Wrangler configuration | Environment |
|---|---|---|
| Installation | `wrangler.jsonc` | `production` |
| Broker | `wrangler.broker.jsonc` | `production` |

Strict release verification:

```bash
npm run verify:release -- --strict
```

Strict mode enforces provisioned D1 UUIDs and domains.

---

## Production Deployment

ClareOS Auth must be deployed as two independent Cloudflare Workers.

### Deployment 1: Self-Hosted Installation

Deploy the customer-facing authentication service using:

```bash
npm run build
npm run deploy
```

Configuration:

```text
wrangler.jsonc
```

### Deployment 2: Central OAuth Broker

Deploy the centralized OAuth service using:

```bash
npm run build:broker
npm run deploy:broker
```

Configuration:

```text
wrangler.broker.jsonc
```

### Production security checklist

- [ ] Provision independent installation and broker D1 databases.
- [ ] Configure production Worker names and domains.
- [ ] Configure production encryption keyrings.
- [ ] Configure broker-only Cloudflare OAuth credentials.
- [ ] Configure trusted proxy settings.
- [ ] Configure allowed OAuth redirect origins.
- [ ] Verify broker service-to-service signing.
- [ ] Verify domain proof-of-control.
- [ ] Verify first-owner bootstrap and recovery.
- [ ] Verify MFA and session policies.
- [ ] Run migration and release verification.
- [ ] Test fail-closed behavior for unverified capabilities.
- [ ] Deploy the installation and broker independently.

<blockquote>
  **Important deployment boundaries**

  Never deploy the broker using the installation Worker name.

  Never expose `CLOUDFLARE_CLIENT_SECRET` to customer installations.

  Never reuse the installation D1 database for the broker without an explicit data ownership design.

  Never deploy `local-combined` to preview or production.
</blockquote>

---

## Documentation

Explore the architecture, deployment procedures, security controls, and integration specifications.

### Architecture and deployment

- [Architecture](docs/ARCHITECTURE.md)
- [OAuth Broker Protocol](docs/architecture/OAUTH_BROKER_PROTOCOL.md)
- [Dual-Worker Deployment Guide](docs/DEPLOYMENT.md)
- [Cloudflare Production Guide](docs/CLOUDFLARE-DEPLOYMENT.md)
- [Installation Worker](docs/INSTALLATION-WORKER.md)
- [Central Broker Worker](docs/BROKER-WORKER.md)

### Database and configuration

- [Databases and D1 Migrations](docs/DATABASES.md)
- [Migration and Cutover Runbook](docs/MIGRATION-AND-BACKUP.md)
- [Secrets Management](docs/SECRETS.md)
- [Environment Variables Reference](docs/ENVIRONMENT_VARIABLES.md)
- [Database Migrations](docs/MIGRATIONS.md)

### OAuth and self-hosting

- [Cloudflare OAuth Flow](docs/OAUTH-FLOW.md)
- [Cloudflare OAuth Setup — Broker Operators Only](docs/CLOUDFLARE_OAUTH_SETUP.md)
- [Self-Hosting Guide — Zero OAuth App Setup](docs/SELF_HOSTING.md)
- [Central Broker Deployment](docs/CENTRAL_BROKER_DEPLOYMENT.md)
- [Installation Registration and Domain Verification](docs/INSTALLATION_REGISTRATION.md)

### Security and auditing

- [Security Architecture](docs/SECURITY.md)
- [Threat Model](docs/architecture/THREAT_MODEL.md)
- [Multi-Account Isolation Review](docs/security/MULTI_ACCOUNT_ISOLATION_REVIEW.md)
- [Broker Privacy and Retention](docs/security/BROKER_PRIVACY_AND_RETENTION.md)
- [Next Development Cycle Audit](docs/audits/CLAREOS_AUTH_NEXT_CYCLE_AUDIT.md)
- [Implementation Summary](docs/implementation/NEXT_DEVELOPMENT_CYCLE.md)

### Developer resources

- [API Reference](docs/API.md)
- [Testing Guide](docs/TESTING.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Changelog](CHANGELOG.md)

---

## Part of the ClareOS Ecosystem

ClareOS Auth provides the identity and Cloudflare OAuth foundation for the wider ClareOS platform.

<div align="center">
  <a href="https://clareos.in">
    <strong>ClareOS</strong>
  </a>
  <p>One ecosystem. Independent services. Secure integrations.</p>
  <p>
    <a href="https://clareos.in/platform">Platform</a> ·
    <a href="https://clareos.in/docs">Documentation</a> ·
    <a href="https://clareos.in/developers">Developers</a> ·
    <a href="https://clareos.in/community">Community</a> ·
    <a href="https://clareos.in/contact">Contact</a>
  </p>
</div>

## License

MIT License — see [LICENSE](LICENSE).
