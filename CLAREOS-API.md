
<div align="center">

  <a href="https://clareos.in" title="Visit ClareOS">
    <img src="https://clareos.in/brand/clareos-logo.png" alt="ClareOS" width="76" />
  </a>

  <h1>ClareOS API</h1>

  **Private · Versioned · Edge-Native API**

  A dedicated API edge for ClareOS platform services.

  <br />

  <a href="https://clareos.in">
    <img src="https://img.shields.io/badge/ClareOS-Official_Website-ff6a00?style=for-the-badge&logo=cloudflare&logoColor=white" alt="ClareOS Website" />
  </a>
  <a href="https://clareos.in/platform">
    <img src="https://img.shields.io/badge/Platform-Explore-131922?style=for-the-badge&logo=cloudflareworkers&logoColor=white" alt="Platform" />
  </a>
  <a href="https://clareos.in/docs">
    <img src="https://img.shields.io/badge/Documentation-Read_Docs-131922?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation" />
  </a>
  <a href="https://github.com/ClareOS">
    <img src="https://img.shields.io/badge/GitHub-ClareOS-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>

  <br />
  <br />

  <img src="https://img.shields.io/badge/Runtime-Cloudflare_Workers-f38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Framework-Hono-E36002?style=flat-square" alt="Hono" />
  <img src="https://img.shields.io/badge/Language-TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Specification-OpenAPI_3.1-6ba539?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI 3.1" />
  <img src="https://img.shields.io/badge/API-v1-7c3aed?style=flat-square" alt="API v1" />

</div>

---

## Overview

ClareOS API is a separate, versioned API edge for ClareOS platform services.

Built on Cloudflare Workers, Hono, and TypeScript, it provides a structured `/v1` façade, typed provider contracts, operational health endpoints, OpenAPI documentation, request tracing, and integration boundaries.

Its purpose is to establish a clean API surface without replacing the existing ClareOS application backend or authentication architecture.

<div align="center">

  **One platform. Separate boundaries. Versioned interfaces.**

</div>

---

## Architecture & ownership

The API repository is an independent integration layer.

It does **not** replace or take ownership of existing application systems.

| System | Responsibility | Authority |
|---|---|---|
| `ClareOS/ClareOS` | Application backend, users, sessions, MFA, organizations, roles, permissions, audit records, and existing `/api/*` domain routes | Authoritative |
| `ClareOS/auth` | Authentication broker boundary | Separate |
| `ClareOS API` | Versioned `/v1` façade, provider contracts, health/readiness, OpenAPI, tracing, and integration boundaries | API layer |

### Design principles

- **Separation of concerns** — Keep the API edge independent of the existing application backend.
- **Versioned contracts** — Expose platform integrations through a structured `/v1` interface.
- **Typed integrations** — Define explicit provider contracts and integration boundaries.
- **Fail-closed security** — Sensitive operations remain unavailable until production identity and provider adapters are configured and tested.
- **Independent deployment** — Deploy the API as its own Cloudflare Worker.

---

## Architecture at a glance

```mermaid
flowchart TD
    A["Clients & Integrations"]
    B["ClareOS API · Cloudflare Worker"]
    C["Hono Router"]
    D["Versioned API · /v1"]
    E["Health & Readiness"]
    F["OpenAPI 3.1"]
    G["Request Tracing"]
    H["Typed Provider Contracts"]
    I["Production Identity Verifier"]
    J["GitHub App Provider"]
    K["Existing ClareOS Application Backend"]
    L["ClareOS Auth Broker"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    D --> H
    H --> I
    H --> J
    I -. "Identity integration" .-> K
    L -. "Separate broker boundary" .-> K
```

<sub>Conceptual integration boundaries. Production connections require configuration and verification.</sub>

---

## API endpoints

| Endpoint | Purpose |
|---|---|
| `/health` | Health endpoint |
| `/ready` | Readiness endpoint |
| `/v1` | Versioned API façade |
| `/openapi.json` | OpenAPI 3.1 specification |

Local development endpoints are available at the same paths.

---

## Quick start

### Requirements

- Bun
- Git
- Cloudflare Workers development environment

### 1. Clone the repository

```bash
git clone <YOUR-CLAREOS-API-REPOSITORY-URL>
cd <YOUR-REPOSITORY-DIRECTORY>
```

### 2. Install dependencies

```bash
bun install
```

### 3. Configure local environment

```bash
cp .dev.vars.example .dev.vars
```

Configure the required local variables in `.dev.vars`.

### 4. Start development

```bash
bun run dev
```

### 5. Check local endpoints

```text
/health
/ready
/v1
/openapi.json
```

---

## Verification

Run the project verification commands before deployment.

```bash
# TypeScript verification
bun run typecheck

# Test suite
bun run test

# OpenAPI specification validation
bun run openapi:check
```

All checks should pass before considering a deployment ready.

---

## Security & integration boundaries

Security-sensitive operations must fail closed until the required production integrations are configured and tested.

| Component | Requirement |
|---|---|
| Identity verification | Configure and test a real JWT/JWKS identity verifier |
| GitHub integration | Configure and test the GitHub App provider |
| Installation ownership | Validate the GitHub App installation ownership model |
| Environment secrets | Store production credentials as Cloudflare Worker secrets |
| Application authority | Preserve existing application ownership of users, sessions, MFA, roles, permissions, and audit records |
| Authentication broker | Keep ClareOS Auth as a separate broker boundary |

**Security rule:** Do not add private credentials, API tokens, or production secrets to Git.

---

## Deployment

ClareOS API is intended to deploy as a separate Cloudflare Worker named:

```text
clareos-api
```

### Deployment checklist

- [ ] Create dedicated API Cloudflare resources if and when persistence is required.
- [ ] Configure production environment variables as Worker secrets/vars.
- [ ] Configure a real JWT/JWKS identity verifier.
- [ ] Test identity verification in the production integration environment.
- [ ] Configure the GitHub App provider.
- [ ] Validate the GitHub App installation ownership model.
- [ ] Run typecheck, tests, and OpenAPI validation.
- [ ] Deploy the independent `clareos-api` Worker.

### Important deployment boundaries

> **Do not:**
>
> - Point this API deployment at the main `clareos` Worker name.
> - Reuse the application's D1 database without an explicit data ownership design.
> - Add private credentials or secrets to Git.
> - Treat the API edge as the authoritative owner of application identity and authorization records.

---

## Documentation

Explore the technical documentation maintained in this repository.

| Document | Description |
|---|---|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Architecture decisions and system boundaries |
| [`docs/API.md`](docs/API.md) | API interface and endpoint reference |
| [`docs/INTEGRATION-CLAREOS-APP.md`](docs/INTEGRATION-CLAREOS-APP.md) | Integration with the existing ClareOS application |
| [`docs/GITHUB-APP.md`](docs/GITHUB-APP.md) | GitHub App integration and ownership model |

For broader ClareOS platform documentation, visit:

- [Official Website](https://clareos.in)
- [Platform](https://clareos.in/platform)
- [Documentation Portal](https://clareos.in/docs)
- [Developer Portal](https://clareos.in/developers)
- [Community](https://clareos.in/community)

---

## ClareOS ecosystem

<div align="center">

  <a href="https://clareos.in">
    <img src="https://clareos.in/brand/clareos-logo.png" alt="ClareOS Logo" width="48" />
  </a>

  **ClareOS**

  *Everything You Need for Cloudflare Development.*

  <br />

  [Website](https://clareos.in) ·
  [Platform](https://clareos.in/platform) ·
  [Developers](https://clareos.in/developers) ·
  [Documentation](https://clareos.in/docs) ·
  [GitHub Organization](https://github.com/ClareOS)

  <br />

  <sub>Private, versioned API edge · Built for the ClareOS platform</sub>

</div>
