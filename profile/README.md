<div align="center">
  <a href="https://clareos.github.io">
    <img src="https://clareos.github.io/brand/clareos-logo.png" alt="ClareOS Logo" width="96" height="96" />
  </a>

  <h1>ClareOS</h1>
  <p><strong>Everything You Need for Cloudflare Development.</strong></p>
  <p>
    Open-source multi-tenant cloud control plane for the Cloudflare ecosystem — orchestrate
    <strong>Workers, DNS, KV, R2, D1, Queues, Pages, Workers AI, Images, Cache, Access &amp; Zero Trust</strong>
    from one transparent, developer-first workflow.
  </p>

  <p>
    <a href="https://clareos.github.io">
      <img src="https://img.shields.io/badge/Website-clareos.github.io-2563eb?style=for-the-badge&logo=cloudflare&logoColor=white" alt="ClareOS Website" />
    </a>
    <a href="https://github.com/ClareOS/ClareOS">
      <img src="https://img.shields.io/github/stars/ClareOS/ClareOS?style=for-the-badge&logo=github&color=0f172a" alt="ClareOS Stars" />
    </a>
    <a href="https://github.com/ClareOS/ClareOS/network/members">
      <img src="https://img.shields.io/github/forks/ClareOS/ClareOS?style=for-the-badge&logo=github&color=334155" alt="ClareOS Forks" />
    </a>
    <a href="https://github.com/ClareOS">
      <img src="https://img.shields.io/github/followers/ClareOS?label=Followers&style=for-the-badge&logo=github&color=0284c7" alt="ClareOS Followers" />
    </a>
    <a href="https://github.com/ClareOS/ClareOS/blob/main/LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Cloudflare-Workers%20%7C%20D1%20%7C%20R2%20%7C%20KV-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Stack" />
    <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" alt="React 19" />
    <img src="https://img.shields.io/badge/Hono-Edge%20API-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono" />
    <img src="https://img.shields.io/badge/Security-AES--256--GCM%20%7C%20WebAuthn-059669?style=flat-square" alt="Zero Trust Security" />
    <a href="mailto:clareos.dev@gmail.com">
      <img src="https://img.shields.io/badge/Contact-clareos.dev%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white" alt="Email ClareOS" />
    </a>
  </p>

  <p>
    <a href="https://clareos.github.io">Website</a> ·
    <a href="https://clareos.github.io/platform">Platform</a> ·
    <a href="https://clareos.github.io/docs">Documentation</a> ·
    <a href="https://clareos.github.io/developers">Developers</a> ·
    <a href="https://clareos.github.io/blog">Engineering Blog</a> ·
    <a href="https://github.com/ClareOS/ClareOS/discussions">Discussions</a> ·
    <a href="https://clareos.github.io/contact">Contact</a>
  </p>
</div>

---

## Live Ecosystem Snapshot

<!-- CLAREOS:METRICS:START -->
| Organization & Maintainer | Public Repos | Stars | Forks | Followers | Open Issues | Portal Version |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| [`github.com/ClareOS`](https://github.com/ClareOS) · Organization | **3** | **5** | **5** | **6** | **5** | `v1.0.0` |
| [`github.com/clareos-dev`](https://github.com/clareos-dev) · Developer & Releases | **1** | — | — | **1** | — | Auto-Synced |

> **Last Auto-Sync:** `2026-11-29 20:23 UTC` · Powered by GitHub Actions (`sync-profile-readme.yml`)
<!-- CLAREOS:METRICS:END -->

---

## What ClareOS Solves

Modern Cloudflare applications rarely stop at a single Worker. Teams quickly accumulate multiple accounts, staging/production zones, KV namespaces, R2 buckets, D1 SQLite databases, Queues, and Access policies.

**ClareOS** brings that entire lifecycle into one unified, MIT-licensed control plane:

- **Multi-Account Orchestration:** Connect 1 to 100+ independent Cloudflare accounts via least-privilege API Tokens or OAuth 2.0 PKCE and synchronize inventories automatically.
- **Immutable Worker Releases:** Package multi-module ES JavaScript & TypeScript Workers into **SHA-256 verified R2 release artifacts** for instant rollbacks.
- **Canary Traffic Waves & Guardrails:** Roll out revisions incrementally (e.g., 10% canary) with automatic rollback triggers on 5xx error spikes.
- **Local-First Edge Parity:** Develop offline with `LocalD1Database` SQLite parity and local `.data/r2` storage that match production Cloudflare bindings.
- **Free & Paid Plan Adaptive:** Automatically uses `DEPLOY_QUEUE` on Workers Paid or falls back gracefully to `ctx.waitUntil` on Workers Free.

---

## Edge Control-Plane Architecture

```mermaid
flowchart LR
    U[Global Users / HTTP/3] --> CF[Cloudflare Anycast & WAF]
    CF --> ZT[Zero Trust Access & Durable Object Rate Limiter]
    ZT --> CO[ClareOS Control Plane & Smart Proxy]
    CO --> W[Cloudflare Workers · V8 Isolates]
    CO --> P[Cloudflare Pages · Static + Functions]
    CO --> KV[Workers KV · Sub-5ms Routing Config]
    CO --> R2[Cloudflare R2 · SHA-256 Artifacts]
    CO --> D1[Cloudflare D1 · Ordered SQL Migrations]
    CO --> Q[Cloudflare Queues · Async Jobs & DLQ]
    CO --> AI[Workers AI · Edge GPU Inference]
```

---

## 12-Service Cloudflare Ecosystem Matrix

| Layer | Services Covered | Key Capabilities Automated by ClareOS |
| :--- | :--- | :--- |
| **Compute & Frontend** | **Workers · Pages · Workers AI** | Multi-module TS/JS bundling, canary traffic waves, Pages preview promotion, AI model bindings & Vectorize quotas |
| **Storage & State** | **KV · R2 · D1 · Queues** | Global hostname routing maps, zero-egress SHA-256 artifact registry, ordered `0001..N` SQL migrations, DLQ job replay |
| **Networking & Media** | **DNS · Cache · Images** | Pre-flight DNS record diffing & orange-cloud toggles, Cloudflare Tunnels, surrogate cache purge, AVIF/WebP image variants |
| **Security & Identity** | **Access · Zero Trust** | Access JWT verification, 24-permission tenant RBAC, AES-256-GCM vault, WebAuthn passkeys & TOTP MFA |

---

## Security & Cryptographic Posture

| Control | Implementation Detail |
| :--- | :--- |
| **Credential Vault** | Write-only Cloudflare API tokens encrypted server-side with **AES-256-GCM**, unique 96-bit IVs, and rotating key IDs |
| **Access Control** | Multi-tenant **24-permission RBAC**, **WebAuthn hardware passkeys**, TOTP MFA, and strict CSRF protection |
| **Egress Hardening** | Smart Proxy upstream validation blocking loopback, link-local metadata (`169.254.169.254`), and private RFC 1918 CIDRs |
| **Supply Chain** | **SHA-256** content-addressed Worker bundles in R2, automated CodeQL analysis, and Dependabot dependency scanning |

---

## Ecosystem Repositories

<!-- CLAREOS:REPOS:START -->
| Repository | Stack | Stars | Forks | Updated | Focus |
| :--- | :--- | :---: | :---: | :---: | :--- |
| [`ClareOS/ClareOS`](https://github.com/ClareOS/ClareOS) | TypeScript | 5 | 5 | 2026-11-29 | Manage connected Cloudflare accounts, Workers, D1, R2, KV, Smart Proxy routes, and Git deployments behind tenant RBAC, MFA, and AES-256-GCM encryption. |
| [`ClareOS/ClareOS.github.io`](https://github.com/ClareOS/ClareOS.github.io) | TypeScript | 0 | 0 | 2026-11-29 | ClareOS is a multi-tenant control plane that connects independent Cloudflare accounts via scoped API Tokens or Cloudflare OAuth 2.0, synchronizes Worker inventories, manages multi-module JS/TS source packages, and orchestrates isolated bulk & canary deployments across 1 to 100+ Cloudflare accounts. |
| [`ClareOS/.github`](https://github.com/ClareOS/.github) | Docs / Config | 0 | 0 | 2026-11-29 | ClareOS ecosystem repository |
<!-- CLAREOS:REPOS:END -->

---

## Recent Engineering Activity & Releases

<!-- CLAREOS:ACTIVITY:START -->
### Recent Engineering Commits

| Commit | Repository | Summary | Author | Date |
| :--- | :--- | :--- | :--- | :---: |
| [`9406c54`](https://github.com/ClareOS/ClareOS/commit/9406c54) | `ClareOS/ClareOS` | Initialize repository documentation including architecture, API reference, contributing  | @shruhood | 2026-11-29 |
| [`46ca7e2`](https://github.com/ClareOS/ClareOS/commit/46ca7e2) | `ClareOS/ClareOS` | Initial commit | @shruhood | 2026-11-29 |
<!-- CLAREOS:ACTIVITY:END -->

---

## Latest Engineering Articles

<!-- CLAREOS:BLOG:START -->
| Article | Category | Published | Read Time |
| :--- | :--- | :---: | :---: |
| [Introducing ClareOS v1.2: Unified DNS, R2 Artifacts, and Zero Trust Workflows](https://clareos.github.io/blog#clareos-v1-2-edge-orchestration) | Releases | November 28, 2026 | 5 min read |
| [Designing Zero-Downtime D1 Schema Migrations for Multi-Tenant Edge Apps](https://clareos.github.io/blog#zero-downtime-d1-migrations-at-scale) | Engineering | November 22, 2026 | 7 min read |
| [Step-by-Step Tutorial: Canary Deployments with Automatic Rollback](https://clareos.github.io/blog#canary-deployments-on-cloudflare-workers) | Tutorials | November 16, 2026 | 6 min read |
| [Benchmarking Edge Proxy Latency with Workers KV and Durable Objects](https://clareos.github.io/blog#sub-millisecond-kv-routing-edge-proxy) | Performance | November 09, 2026 | 5 min read |
<!-- CLAREOS:BLOG:END -->

---

## Public Roadmap

<!-- CLAREOS:ROADMAP:START -->
- **🟢 Current · v1.2 — Multi-Service Cloudflare Orchestration** _(Shipped)_
  - Declarative DNS diff engine and proxy validation
  - Immutable R2 Worker revision history and rollback
  - Zero Trust Access JWT & WebAuthn passkey support
- **🟡 Next · v1.3 — Terraform Provider & Workers AI Pipelines** _(In Progress)_
  - HCL / Terraform state import for existing Cloudflare zones
  - Workers AI model quota & Vectorize index templates
  - Automated GitHub Actions preview-per-PR integration
- **🔵 Planned · v1.4 — Distributed Edge Telemetry & Cost Guardrails** _(Planned)_
  - OpenTelemetry trace export from Worker isolates
  - Per-project R2 / D1 / AI budget alerts
  - Signed SLSA provenance attestations for release bundles
<!-- CLAREOS:ROADMAP:END -->

---

<details>
<summary><strong>Quick Start & Profile Sync Reference</strong></summary>

```bash
git clone https://github.com/ClareOS/ClareOS.git
cd ClareOS && npm install
npm run dev
```

- **Portal & Interactive Wrangler Builder:** [clareos.github.io/platform](https://clareos.github.io/platform)
- **Live Sync Pipeline:** Automatically updated every 6 hours and on `main` pushes via `.github/workflows/sync-profile-readme.yml` in [`ClareOS/ClareOS.github.io`](https://github.com/ClareOS/ClareOS.github.io).

</details>

---

## Maintainers, Community & Contact

| Role | Account / Link | Focus |
| :--- | :--- | :--- |
| **Organization** | [`github.com/ClareOS`](https://github.com/ClareOS) | Core control plane, community RFCs, and open-source governance |
| **Developer & Releases** | [`github.com/clareos-dev`](https://github.com/clareos-dev) | CLI & SDK tooling, Cloudflare Workers backend, CI/CD, and docs automation |
| **Core Architect** | [`github.com/shruhood`](https://github.com/shruhood) — **Suraj Singh** | Platform architecture, edge security vault, and D1/R2 orchestration |
| **Documentation & Guides** | [`clareos.github.io/docs`](https://clareos.github.io/docs) | Interactive Wrangler config builder, API docs, and Cloudflare guides |
| **Direct Contact** | [`clareos.dev@gmail.com`](mailto:clareos.dev@gmail.com) | Security inquiries, partnerships, and contributor support |

<div align="center">
  <sub>Released under the <a href="https://github.com/ClareOS/ClareOS/blob/main/LICENSE"><strong>MIT License</strong></a> · Built with transparency for the Cloudflare developer community.</sub>
</div>
