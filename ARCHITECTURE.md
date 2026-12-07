# 🏗️ System Blueprint: ShellGuard

[![Blueprint](https://img.shields.io/badge/Architecture-Blueprint-blue?style=for-the-badge)](#)
[![Pattern](https://img.shields.io/badge/Security-Zero_Knowledge-red?style=for-the-badge)](#)
[![Twin](https://img.shields.io/badge/Twin_Codebase-ClawChives%20v3.4.0-purple?style=for-the-badge)](#-appendix-shellguard-deltas-vs-clawchives)

> ASCII Construction Blueprint — the authoritative structural reference for ShellGuard v0.0.3.2. This document covers architecture, patterns, constraints, and implementation details.

---

## 📖 Table of Contents

<details>
<summary>Expand to navigate sections</summary>

- [📂 Complete Directory Structure](#-complete-directory-structure)
- [📊 Data Flow & Architecture](#-data-flow--architecture)
- [🏗️ Architectural Tenets](#️-architectural-tenets)
- [📱 Cross-Ecosystem Topology: ShellGuard-TOTP Companion](#-cross-ecosystem-topology-shellguard-totp-companion)
- [🔑 Key System Architecture](#-key-system-architecture)
- [🔐 Hard Constraints & Stability Locks](#-hard-constraints--stability-locks)
- [🔌 API Routes & Endpoints](#-api-routes--endpoints)
- [🧪 Test Architecture](#-test-architecture)
- [Appendix: ShellGuard Deltas vs ClawChives](#-appendix-shellguard-deltas-vs-clawchives)
- [Cross-References](#cross-references)

</details>

---

## 📂 Complete Directory Structure

```text
ShellGuard/
│
├── 📄 server.ts                       # Express 5 entrypoint — exports `app` for the test seam
├── 📄 package.json                    # NPM dependencies & scripts (name "shellguard", v0.0.3.2)
├── 📄 vite.config.ts                  # Vite :6464 strictPort, /api proxy → :6565, "@" alias
├── 📄 tsconfig.json / tsconfig.node.json  # Strict TypeScript rules
├── 📄 .env.example                    # Environment variable reference (openssl hint included)
├── 📄 compatibility_layer.md          # ShellGuard-TOTP Android sgtotp.bak format & 1-way sync bridge spec
│
├── 🐳 Dockerfile                      # Multi-stage node:20-alpine single image (UI + API)
├── 🐳 docker-compose.yml              # Production reef (build locally, ./data bind mount)
├── 🐳 docker-compose.dev.yml          # Pull-and-run reef (ghcr.io/clawstackstudios/shellguard:main)
├── 🐳 docker-entrypoint.sh            # PUID/PGID remap, chown DATA_DIR, su-exec privilege drop
├── 📄 .dockerignore                   # Excludes node_modules/.git/dist/data — keeps the lockfile IN
├── 📄 shellguard-unraid-template.xml  # Community Applications template
│
├── ⚙️ .github/workflows/
│   ├── docker-publish.yml             # Container build & publish to GHCR
│   ├── release.yml                    # Zero-waste release pipeline with chained mirror synchronization
│   └── deploy-docs.yml                # Automated VitePress docs deployment to GitHub Pages
│
├── 📚 docs/                           # Canonical VitePress Documentation Portal
│   ├── .vitepress/config.ts           # Navigation, sidebar hierarchies, and theme tokens
│   ├── index.md                       # Documentation landing & 3-step rapid onboarding
│   ├── privacy.md                     # Official Privacy Policy (Google Play compliant)
│   ├── getting-started/               # Quickstart & setup guides
│   ├── vault-features/                # Grotto, Custom Fields, Attachments, Generator, Imports
│   ├── deployment/                    # Docker, Unraid, Reverse Proxy & Native LAN TLS
│   ├── reference/                     # Blueprint schema, design system, glossary
│   └── companion/                     # ShellGuard-TOTP Android Companion Documentation Suite
│
├── 🤖 .agents/                        # Antigravity Agent Customization Architecture
│   ├── memory-bank/                   # Persistent architectural context, progress, and learnings
│   ├── rules/                         # Behavioral guardrails, git hygiene, docs hygiene
│   ├── skills/                        # Procedural capabilities (e.g. ui-webdev)
│   ├── templates/                     # Standardized scaffolds (e.g. release-template.md)
│   └── workflows/                     # Interactive protocols (draft-release, version-update, start-task)
│
├── 🗄️ migrations/
│   ├── 0001_initial.up.sql            # Schema v1 baseline (lobsters, vault_*, agent_keys, settings…)
│   ├── 0001_initial.down.sql          # Rollback
│   ├── 0002_metadata_encryption.up.sql   # Per-row metadata encryption support
│   ├── 0002_metadata_encryption.down.sql # Rollback metadata encryption
│   ├── 0003_custom_fields.up.sql      # Bitwarden-style Custom Fields (TEXT default '[]')
│   ├── 0003_custom_fields.down.sql    # Rollback custom fields
│   ├── 0004_key_ledger.up.sql         # Phase 17 (v0.0.1.9): agent key hash ledger columns
│   │                                  #   + category DEFAULT 'Personal' purge (4 table rebuilds)
│   ├── 0004_key_ledger.down.sql       # Rollback (see keyLedger.ts for the in-code backfill)
│   ├── 0005_attachment_blobs.up.sql   # Phase 19 (v0.0.2.1): migration to native SQLite BLOB storage
│   ├── 0005_attachment_blobs.down.sql # Rollback attachment BLOB migration
│   ├── 0006_vault_tags.up.sql         # Phase 20 (v0.0.2.2): vault item tags column and indexing
│   ├── 0006_vault_tags.down.sql       # Rollback vault tags column
│   ├── 0007_composite_item_features.up.sql   # Phase 21 (v0.0.2.3): secondary uris & password_history columns
│   ├── 0007_composite_item_features.down.sql # Rollback composite item features (safe no-op)
│   ├── 0008_note_attachments.up.sql          # Phase 21 Post-Verification: note attachments column
│   ├── 0008_note_attachments.down.sql        # Rollback note attachments (safe no-op)
│   ├── 0009_attachment_integrity.up.sql      # Phase 23 (v0.0.2.5): attachment parent enforcement & quarantine
│   ├── 0009_attachment_integrity.down.sql    # Rollback attachment parent integrity
│   ├── 0010_import_lifecycle.up.sql          # Phase 26 (v0.0.2.8): imported_at, import_batch_id & batch indices
│   └── 0010_import_lifecycle.down.sql        # Rollback import lifecycle tracking
│
├── 🔧 scripts/
│   ├── scuttle-reset.ts               # Scuttles data-dev/ or data/ (--env production|development)
│   ├── encrypt-existing-metadata.ts   # Batch encrypt plaintext metadata (migration helper)
│   └── decrypt-existing-metadata.ts   # Batch decrypt metadata for downgrade
├── 🤖 skills/shellguard/SKILL.md      # Agent API reference — served at GET /skill.md
├── 🧪 tests/                          # 44 Vitest + supertest suites (487 passed), per-suite DATA_DIR isolation
│   ├── helpers/                       # testDb, testFactories, testAuth
│   ├── auth-flow.test.ts
│   ├── security.test.ts               # Cross-owner isolation + permission bypass attempts
│   ├── vault-crud.test.ts             # Envelope shapes + opacity invariant
│   ├── vault-bulk-import.test.ts      # Phase 21 bulk import (207 Multi-Status) & bulk delete
│   ├── vault-imported-tracking.test.ts # Phase 26 import batch stamping, auto-graduation & cascade revert
│   ├── attachment-integrity.test.ts   # Phase 23 attachment parent enforcement & orphan quarantine
│   ├── agent-key-hash.test.ts         # Hash-only LobsterKey ledger invariant
│   ├── attachments-blob.test.ts       # Phase 19 BLOB streaming, 500MB ceiling, 1000MB quota
│   ├── vault-tags.test.ts             # Phase 20 tag filtering, metadata encryption & API CRUD
│   ├── settings.test.ts               # Per-user KV read/write & human-only enforcement
│   ├── metadata-encryption.test.ts    # Per-row AES-256-GCM unit crypto & API round-trip
│   ├── admin.test.ts                  # SuperLobster Panel auth, session & backup gates
│   ├── tls.test.ts                    # Native LAN TLS generation & redirect checks
│   ├── tls-admin.test.ts              # Phase 27 TLS control plane, cert hot-reload & share signups
│   ├── build-gates.test.ts            # Asserts Dockerfile/config shape before CI does
│   └── unit/                          # Isolated unit test suites
│       ├── bitwarden-import.test.ts   # Phase 21 Bitwarden JSON/CSV parser & folder-to-pod sniffer
│       ├── cardUtils.test.ts          # Payment card spacing, brand detection & masking
│       ├── customFields.test.ts       # 4 custom field types & client AAD namespaces
│       ├── docsLinks.test.ts          # Documentation link validation CI gate
│       ├── habitat-export.test.ts     # Phase 25 Habitat streaming ZIP export & manifest
│       ├── habitat-import.test.ts     # Phase 25 Two-Stage Habitat sniffer & attachment queue
│       ├── keyGen.test.ts             # In-browser Ed25519 & RSA-4096 SSH keypair generator
│       ├── mermaidDiagrams.test.ts    # Mermaid diagram syntax integrity CI gate
│       ├── sessionManager.test.ts     # Multi-account session & reload navigation intent
│       ├── sgtotpBackup.test.ts       # ShellGuard-TOTP backup decryption & pod mapping
│       ├── totpUtils.test.ts          # RFC 6238 published test vectors & dynamic OTP URI engine
│       ├── uiSeams.test.ts            # 25 unit tests covering UI action seams & ghost pod filtering
│       ├── vault-export.test.ts       # Encrypted backup envelopes & sanitized CSV export
│       ├── vaultDelete.test.ts        # Single & bulk item deletion routing parity
│       ├── vaultSearch.test.ts        # Client-side zero-knowledge search engine
│       ├── version.test.ts            # Ground-truth version resolver test
│       ├── webCryptoFallback.test.ts  # Pure TS WebCrypto primitives for plain-HTTP LAN
│       └── middleware/errorHandler.test.ts # Zod, UNIQUE, FK, and prod masking gates
│
└── src/
    ├── config/                        # ◀ Server-side configuration
    │   ├── apiConfig.ts               #   PORT/HOST resolution, prod vs dev binding
    │   └── corsConfig.ts              #   Env-aware origin policy (TypeScript, unlike CC's .js)
    │
    ├── server/                        # ◀ Backend Source (modular, twin of ClawChives layout)
    │   ├── database/
    │   │   ├── connection.ts          #   better-sqlite3-multiple-ciphers, WAL/NORMAL pragmas,
    │   │   │                          #   umask 077 + 0o600 sidecars, PRAGMA rekey fallback
    │   │   ├── migrationRunner.ts     #   Transactional runner tracking schema_migrations
    │   │   ├── keyLedger.ts           #   Phase 17 in-code ledger backfill (SQLite has no SHA-256):
    │   │   │                          #   1) rewrite agent api_tokens owner refs to agent row id
    │   │   │                          #   2) hash legacy plaintext keys in place → key_hash
    │   │   │                          #   3) retire the plaintext column; order is load-bearing
    │   │   ├── attachmentBlobs.ts     #   Phase 19 in-code attachment BLOB backfill & quota migration
    │   │   ├── schema.ts              #   audit.sqlite DDL (segregated append-only logs)
    │   │   └── index.ts               #   Runs migrations at load; exports {db, auditDb, audit,
    │   │                              #     purgeExpiredTokens}
    │   ├── middleware/
    │   │   ├── auth.ts                #   detectKeyType, HUMAN_PERMISSIONS, requireAuth,
    │   │   │                          #   requirePermission, requireHuman
    │   │   ├── requireAdmin.ts        #   SuperLobster session-cookie authentication gate
    │   │   ├── attachmentUpload.ts    #   Busboy multipart streaming limiter (500MB ceiling)
    │   │   ├── rateLimiter.ts         #   authLimiter (10/15m), adminAuthLimiter (5/10m), apiLimiter (100/min),
    │   │   │                          #   per-key LRU limiter honoring agent rate_limit
    │   │   ├── errorHandler.ts        #   zod parse→400, UNIQUE→409, FK→400, prod-safe 500
    │   │   ├── validate.ts            #   Zod validateBody middleware
    │   │   └── httpsRedirect.ts       #   ENFORCE_HTTPS redirect behind TRUST_PROXY awareness
    │   ├── routes/
    │   │   ├── auth.ts                #   register/token/validate (+ SG-only me/profile)
    │   │   ├── vault.ts               #   Pearl logins CRUD (with custom_fields, tags, and ?tags= query)
    │   │   ├── notes.ts               #   Secure notes CRUD (with custom_fields, tags, and ?tags= query)
    │   │   ├── sshKeys.ts             #   SSH key CRUD (with custom_fields, tags, and ?tags= query)
    │   │   ├── attachments.ts         #   Attachment multipart streaming CRUD (BLOB, quota, 413)
    │   │   ├── agentKeys.ts           #   LobsterKeys©™ lifecycle (create/revoke/delete)
    │   │   ├── settings.ts            #   Per-user KV preferences
    │   │   ├── admin.ts               #   SuperLobster Panel API (ADMIN_TOKEN cookie-session; ADMIN.md)
    │   │   └── sync.ts                #   Reactive River SSE stream (GET /api/sync/events)
    │   ├── utils/
    │   │   ├── auditLogger.ts         #   audit.log() with extended redaction list (delta #2)
    │   │   ├── crypto.ts              #   generateString/generateId/constantTimeCompare
    │   │   ├── tokenExpiry.ts         #   TTL parser: 30m/12h/24h/7d/never/ISO/bare-minutes
    │   │   ├── parsers.ts             #   Row mappers (incl. parseAgentKey)
    │   │   ├── fieldEncryption.ts     #   Per-row AES-256-GCM metadata encryption,
    │   │   │                          #   HKDF key derivation, singleton fieldCipher
    │   │   ├── metadataGuard.ts       #   Column registry, prepareWrite/prepareRead/
    │   │   │                          #   prepareReadAll helpers
    │   │   ├── tagUtils.ts            #   Tag parser, normalization, and deduplication utility
    │   │   ├── version.ts             #   Ground-truth application version resolver
    │   │   ├── backupManager.ts       #   SQLCipher Online Backup API atomic snapshots & manifest
    │   │   ├── tlsManager.ts          #   Native EC P-256 LAN TLS self-signed cert engine
    │   │   └── reactiveRiver.ts       #   In-process event bus, ring buffer replay & revision map
    │   └── validation/schemas.ts      #   AuthSchemas + entity schemas (title ≤255, url ≤2048…)
    │
    ├── lib/                           # ◀ Client crypto & utilities
    │   ├── shellCryption.ts           #   HKDF(hu-, uuid) → AES-GCM-256; {v,alg,iv,ct,aad} blobs
    │   ├── (custom-field AAD: `<table>_custom:{id}` namespaces constructed at call sites)
    │   ├── crypto.ts                  #   generateUUID/generateHumanKey/generateLobsterKey,
│   │                              #   hashToken (SHA-256), identity-file download
    │   ├── generator.ts               #   Password generator, complexity scoring, TOTP helpers
    │   ├── keyGen.ts                  #   In-browser Ed25519 & RSA-4096 SSH keypair generator
    │   ├── attachmentUtils.ts         #   Multipart upload streaming, progress tracking, MIME validation
    │   ├── podUtils.ts                #   Nested pod (folder) tree, colors, counts
    │   ├── clipboardManager.ts        #   Clipboard hygiene for copied secrets
    │   ├── sgtotpBackup.ts            #   ShellGuard-TOTP sgtotp.bak parser, decryptor & mapper
    │   └── webCryptoFallback.ts       #   Pure TS WebCrypto primitives for plain-HTTP LAN origins
    │
    ├── components/                    # ◀ Reef Modernist UI
    │   ├── Vault/                     #   PasswordVaultView, VaultTabView, PodModal, folder tree
    │   ├── Generator/                 #   GeneratorToolView, GeneratorOptions
    │   ├── Settings/                  #   ImportExportView (CSV metadata / JSON re-auth / sgtotp.bak import)
    │   ├── Layout/                    #   Header, Sidebar
    │   ├── Theme/                     #   ThemeToggle
    │   ├── Branding/                  #   InteractiveBrand
    │   ├── LoginView.tsx / SetupView.tsx / LandingView.tsx
    │
    ├── services/api/restAdapter.ts    # ◀ HTTP adapter: unwraps {success,data}, Bearer injection,
    │                                  #   exported ApiError + SESSION_KEYS constants
    ├── types.ts                       #   Shared interfaces (VaultItem, SecureNote, SshKey, CustomField…)
    ├── App.tsx                        #   Root view router (~25 REST call sites)
    └── main.tsx                       #   React mount point
```

> **Deleted in this release:** `src/services/database/db.ts` (inline-DDL singleton), `src/services/auth/*`, `src/services/vault/*Routes.ts`, `src/services/agents/agentRoutes.ts`, all `patch_*.cjs` scaffolding, `metadata.json`, `bun.lock`, and the root `shellguard.db` file itself.

---

## 📊 Data Flow & Architecture

### Request-Response Pipeline

Every mutation follows the same gauntlet. There are no shortcuts — a handler that skips a stage is a bug.

```mermaid
graph LR
    subgraph Browser ["🌐 Browser"]
        V["View Component"] --> SC["ShellCryption©™<br/>encrypt fields<br/>AAD = table:recordId"]
        SC --> RA["RestAdapter<br/>Bearer api-* · unwrap envelope"]
    end

    subgraph MW ["Middleware Chain (ordered)"]
        M1["TRUST_PROXY"] --> M2["httpsRedirect"] --> M3["helmet CSP"]
        M3 --> M4["cors"] --> M5["json body limit<br/>1mb global"]
        M5 --> M6["cookie-parser + request logger"]
        M6 --> M7["apiLimiter + per-key LRU"]
        M8["requireAuth"] --> M9["requirePermission / requireHuman"]
        M9 --> VB["zod validateBody"]
    end

    subgraph Handler ["Route Handler"]
        H1["ownership-scoped SQL<br/>WHERE owner_uuid = ?"] --> H2["audit.log()"]
        H2 --> H3["{success, data} envelope"]
    end

    subgraph Storage ["🗄️ Bedrock"]
        DB[("db.sqlite")]
        AUDIT[("audit.sqlite")]
    end

    RA --> MW
    VB --> Handler
    H1 --> DB
    H2 --> AUDIT
```

**Static serving (production):** `dist/` assets ship with immutable cache headers, `index.html` is no-cache, and a regex catch-all — `/^(?!\/api\/)(?!\/assets\/)(?!\/skill\.md).*/` — falls through to the SPA. Express 5's path-to-regexp v8 rejects the old `app.get("*")`; the regex literal is required. Unknown `/api/*` paths return a JSON 404, never an HTML page.

### Auth State Machine

```
┌─────────────────────────────────────────────────────────────┐
│                AUTHENTICATION FLOW                          │
└─────────────────────────────────────────────────────────────┘

  SETUP (First Run)                 LOGIN (Returning Lobster)
  ─────────────────                 ─────────────────────────

  SetupView                         LoginView
      ↓                                 ↓
  Generate hu- key                  Paste hu- or lb- key
  (crypto.getRandomValues)              ↓
      ↓                             SHA-256 → keyHash (client)
  SHA-256 → keyHash (client)            ↓
      ↓                             POST /api/auth/token
  POST /api/auth/register           {uuid?, keyHash}
  {username, keyHash, uuid}             ↓
      ↓                             api- token issued (TTL via
  Identity stored:                  TOKEN_TTL_DEFAULT)
  lobsters.key_hash (UNIQUE)            ↓
      ↓                             sessionStorage "sg_api_token"
  One-Field Login                       ↓
  POST /api/auth/token ↓            RestAdapter: ALL requests
  …same as right column →           Authorization: Bearer api-*
      ↓                                 ↓
  HKDF(hu-, uuid) → AES-GCM-256     HKDF(hu-, uuid) → AES-GCM-256
  ShellCryption key mounted in memory            ↓
      ↓                             Grotto (authenticated)
  Grotto (authenticated)


  EXPIRY / LOCK
  ─────────────
  Inactivity timeout ("Retract") or token TTL reached
      ↓
  sessionStorage cleared · CryptoKey discarded from memory
      ↓
  LoginView — re-authentication required
```

The raw `hu-` key never crosses the network — only its SHA-256 hash is transmitted, and the derived ShellCryption key lives exclusively in browser memory for the session.

---

## 🏗️ Architectural Tenets

<details>
<summary>View Core Principles</summary>

1. **Zero-Knowledge First** — The client encrypts; the server stores ciphertext. If a feature requires the server to see plaintext, the design is wrong.
2. **Server-First Data** — All persistence flows through the Express API into SQLite. No client-side database, no shadow copies of truth.
3. **Twin Verbatim** — Server modules mirror ClawChives file-for-file so fixes diff cleanly across both reefs. Deliberate deviations must be documented in the deltas appendix.
4. **Ownership Scoping Everywhere** — Every query filters `owner_uuid`. A missing scope clause is a security bug, not a style issue.
5. **Audit on Mutation** — Every write emits an `audit.log()` event to the segregated `audit.sqlite`, redacted per delta #2.
6. **Validate at the Gate** — Every mutating route runs `validateBody` against a Zod schema before touching SQL.
7. **Envelope Contract** — All responses use `{success, data}`; the RestAdapter unwraps centrally so views never parse envelopes.
8. **Fresh Migrations Only** — Schema changes land as new `migrations/NNNN_*.up/down.sql` files. Inline DDL and try/catch ALTERs are forbidden.
9. **Reef Modernist Lock-in** — UI integrates within established shells; visual placement is frozen (see [DESIGN.md](./DESIGN.md)).
10. **Mechanical Client Edits** — Client refactors during parity work touch wiring, not structure. Decomposition is a separate roadmap effort.

</details>

---

## 📱 Cross-Ecosystem Topology: ShellGuard-TOTP Companion

ShellGuard maintains an intentional cross-ecosystem boundary with the standalone native Android companion application, [**ShellGuard-TOTP**](https://github.com/ClawStackStudios/ShellGuard-TOTP/releases).

### One-Way Mirror Sync Architecture

To balance zero-knowledge security with operational simplicity and prevent write-lockouts or merge race conditions, ShellGuard and ShellGuard-TOTP operate on a strict **One-Way Mirror Sync** architecture:

```text
┌─────────────────────────────────────────────────────────────┐
│                 ShellGuard Web Vault (:6464)                │
│       • Sovereign single-source-of-truth for vault pearls   │
│       • Master ShellCryption key (hu-) in browser memory     │
│       • Full CRUD on logins, notes, SSH keys, attachments   │
└──────────────────────────────┬──────────────────────────────┘
                               │
            ☁️ Read-Only Mirror│ (GET /api/vault)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│              📱 ShellGuard-TOTP (Android Client)            │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ "☁️ Synced from ShellGuard" (Read-Only Mirror Group)   │  │
│  │   • Downstream mirror of web vault TOTP records       │  │
│  │   • Offline cache in SQLCipher Room DB               │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ "📱 Local Vault" (On-Device Codes, isLocalOnly = true) │  │
│  │   • Scanned QR codes & manual additions on device     │  │
│  │   • Hardware-backed Android KeyStore protection       │  │
│  │   • NEVER pushed upstream directly                    │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────────────┬──────────────────────────────┘
                               │
              📦 sgtotp.bak    │ (Export Local Codes Only)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│             Web Vault Import Compatibility Layer            │
│       • Format sniffing: encrypted / plain / bare array     │
│       • Client-side HKDF + AES-GCM-256 decryption           │
│       • Enforced SHA-256 payload checksum verification      │
│       • Base32 sanitization, fresh UUIDs, pod normalization │
│       • Encrypted into vault_pearls (mirrors downstream)    │
└─────────────────────────────────────────────────────────────┘
```

1. **Remote Connection (Read-Only Mirror)**:
   The Android app mirrors the user's web vault by querying `GET /api/vault`. Items with a `totp_secret` are decrypted on the mobile client using the mobile-derived ShellCryption key and displayed in a dedicated `"☁️ Synced from ShellGuard"` dashboard group. The mobile app never mutates or deletes remote vault items.

2. **Local Creation (Zero-Upstream Pollution)**:
   New 2FA seeds scanned via camera or imported from screenshot galleries on Android are tagged with `isLocalOnly = true` and stored in the local Room database. They are completely isolated from upstream API sync, ensuring offline autonomy and avoiding remote synchronization conflicts.

3. **Interoperability Bridge (`sgtotp.bak`)**:
   When backing up codes on Android, `BackupManager.kt` exports *only* local codes to avoid duplicating remote items. The exported `sgtotp.bak` file is encrypted client-side using `ShellCryptionEngine` (HKDF-SHA256 with salt `ownerUuid`, info `"clawchives-shellcryption-v1"`, AES-GCM-256 with AAD `totp_backup:{ownerUuid}`).

4. **Web Vault Ingestion**:
   In `ImportExportView.tsx`, the web client sniffs the backup format, prompts for the user's export PIN/passphrase if encrypted, decrypts and validates the SHA-256 integrity checksum client-side via `src/lib/sgtotpBackup.ts`, assigns fresh UUIDs, normalizes pod categories with `normalizePod()`, and commits the items as standard `vault_pearls`. On the subsequent Android sync cycle, these items mirror back down into the `"☁️ Synced from ShellGuard"` group.

See [**compatibility_layer.md**](./compatibility_layer.md) for the complete byte-level envelope specification and test fixtures.

---

## 🔑 Key System Architecture

### The ClawKey Method — ClawStack Canon

These three terms are ClawStack Studios house vocabulary and are used consistently across every app in the ecosystem (web vault, ShellGuard-TOTP companion, and beyond). Use them exactly as defined — a change to what they mean is a deliberate spec violation, not a wording tweak.

| Canon Term | Definition | Key Material |
|:--|:--|:--|
| **ClawKey©™** | The `hu-` human identity key — the JSON key users authenticate with (`shellguard_identity_<username>.json`). One artifact is BOTH the login identity AND the ShellCryption seed. Never sent to the server unhashed. | `hu-` + 64 base62 chars |
| **ShellCryption©™** | The client-side zero-knowledge encryption engine: HKDF-SHA-256(ClawKey, user uuid) → AES-256-GCM. Seals secrets, notes, TOTP seeds, SSH key material, attachment bytes, and custom fields as `{v, alg, iv, ct, aad}` blobs. Distinct from SQLCipher (Layer 3, server-side at-rest encryption). | derived CryptoKey, memory-only |
| **LobsterKeys©™** | The `lb-` agent keys users create, scope, and revoke in Settings → Agent Keys. Hash-only ledger since v0.0.1.9 — the server never holds the plaintext. | `lb-` + 64 base62 chars |

> **Naming note:** internal identifiers (`deriveShellKey`, the `shellKey` state variable, `ShellKeyFallback`) are cross-project contracts pinned by `project/shellcryption-spec.md §2` and the companion's `crypto-spec.md`. Do not rename them casually — the *house term* for the artifact they handle is ClawKey; the *derived AES key* they produce is "the ShellCryption key."

**How the method works end-to-end:**

```
1. SETUP     Browser generates the ClawKey (crypto.getRandomValues, 64 base62 chars)
             → user downloads shellguard_identity_<username>.json
             { username, displayName, uuid, token: "hu-…", createdAt }
2. REGISTER  Only SHA-256(hu-) crosses the wire → POST /api/auth/register → lobsters.key_hash (UNIQUE)
3. DERIVE    HKDF-SHA-256(ikm = hu- key, salt = uuid, info = "clawchives-shellcryption-v1")
             → AES-256-GCM ShellCryption key, non-extractable, browser memory ONLY
4. SESSION   POST /api/auth/token (hash only) → short-lived api- bearer (sessionStorage, TTL-bound)
5. SEAL      Every secret field is ShellCrypted client-side with AAD table:recordId before upload
6. RETRACT   Lock/logout/tab-close: sessionStorage purged, CryptoKey discarded, nothing persists
```

The server is a cipher-keeper, never a key-holder: it stores the ClawKey's hash, opaque ShellCryption blobs, and LobsterKey hashes — and can decrypt none of them. The full auth state machine (setup / login / expiry-lock) is diagrammed in [Data Flow & Architecture](#-data-flow--architecture) above; the security posture and threat scenarios live in [SECURITY.md](./SECURITY.md).

### Key Types & Metadata

```mermaid
classDiagram
    class Lobster {
        +string username
        +string displayName
        +string uuid
        +string key_hash [SHA-256 of hu-*]
    }
    class AgentKey {
        +string id
        +string name
        +string key_hash [SHA-256 hex — NEVER plaintext]
        +string key_fingerprint [first 12 chars of hash]
        +Permissions permissions
        +string expiration_type
        +number rate_limit [1–10000]
        +boolean is_active
    }
    class ApiToken {
        +string key [api-xxxxxxxx × 32]
        +string owner_uuid
        +string owner_type
        +string expires_at
    }

    Lobster --> ApiToken : can issue
    AgentKey --> ApiToken : can issue
```

### Key Types Reference

| Prefix | Type | Length | Usage |
|---|---|---|---|
| `hu-` | **ClawKey** (Human Identity Key) | 64 chars (67 total) | Personal identity, delivered as the `shellguard_identity_<username>.json` file. One-Field Login. Seeds the ShellCryption key via HKDF — identity and crypto seed in one artifact. |
| `lb-` | **LobsterKey** (Agent Key) | 64 chars (67 total) | Delegated access for AI agents. Granular permissions, expiry (`never`/`30d`/`90d`/`1y`), rate limits (1–10000 req/min). Hash-only ledger since v0.0.1.9: plaintext returned exactly once at mint. |
| `api-` | **Session Token** | 32 chars (36 total) | Short-lived bearer issued by `/api/auth/token`. TTL from `TOKEN_TTL_DEFAULT` (default 24h). |

### Entropy & Generation Rules

```
✓ hu- keys MUST use browser crypto.getRandomValues()
  └─ 64 base62 chars (A–Z a–z 0–9) via crypto.getRandomValues;
      Math.random last-resort fallback on insecure origins (Phase 9)
  └─ Stored ONLY as SHA-256 hash in lobsters.key_hash (UNIQUE index)

✓ lb- keys MUST use browser crypto.getRandomValues()
  └─ Same entropy profile, generated in Settings → Agent Keys
  └─ HASH-ONLY LEDGER (v0.0.1.9): only SHA-256 key_hash + key_fingerprint
     persist in agent_keys — the plaintext is returned exactly once at mint
     and never stored (tests/agent-key-hash.test.ts proves it)

✓ api- tokens MUST use server crypto.randomInt() (no modulo bias)
  └─ 32 base62 chars, prefixed "api-"
  └─ Issued per session, expires_at enforced on every request

✓ Key comparison ALWAYS constant-time (XOR accumulator / timingSafeEqual)

✓ ShellCryption key derivation (client-only):
  HKDF-SHA-256(
    ikm  = hu- key,
    salt = user uuid,
    info = "clawchives-shellcryption-v1"
  ) → AES-GCM 256-bit key, non-extractable
```

### Permission Model

Agent keys carry a granular permission set. Route guards map HTTP verbs onto it:

| Verb | Required Permission |
|---|---|
| `GET` | `canRead` |
| `POST` | `canWrite` |
| `PUT` / `PATCH` | `canEdit` |
| `DELETE` | `canDelete` |

`requireHuman` additionally walls off configuration surfaces (`/api/settings`, `/api/agent-keys`, `/api/auth/profile`) so a scoped Lobster Key can never mint new keys or rewrite system preferences — regardless of which permissions you granted it.

Capabilities are five flags — `canRead`, `canWrite`, `canEdit`, **`canMove`**, `canDelete` — validated in the zod schema and surfaced in the LobsterKey wizard as presets (READ / WRITE / EDIT / MOVE / ECOSYSTEM / FULL / CUSTOM). A MOVE-level key can organize the vault (move items between pods) without ever deleting; `canMove` is never verb-mapped — it gates pod-move mutations only.

---

## 🔐 Hard Constraints & Stability Locks

### The Zero-Knowledge Invariant (LOAD-BEARING — DO NOT WEAKEN)

```
📌 THE SERVER IS A CIPHER-KEEPER, NEVER A KEY-HOLDER.

✓ Secret material (titles, secrets, note content, key values, TOTP seeds,
  attachment bytes) reaches the server ONLY as ShellCryption blobs:

      {"v":1,"alg":"AES-GCM-256","iv":"<b64>","ct":"<b64>","aad":"table:recordId"}

✓ AAD BINDS table:recordId — a ciphertext lifted from one row and planted
  in another fails GCM authentication. The server cannot shuffle blobs.

✓ The decryption key is derived client-side per session:
  HKDF(hu- key, salt=user uuid) → AES-GCM-256.
  It NEVER leaves browser memory. The server holds no key material and
  therefore CANNOT decrypt anything, even under compulsion.

✓ DB_ENCRYPTION_KEY (SQLCipher + Per-Row) is OPTIONAL defense-in-depth:
  - SQLCipher: whole-file AES-256 encryption of the SQLite database
  - Per-Row: AES-256-GCM encryption of metadata columns (title, username,
    url, category, notes, file_name) stored as {v:1, alg:"SG-META", iv, ct}
    in the same TEXT columns — no schema changes needed
  - Both layers activate together when DB_ENCRYPTION_KEY is set
  - When unset the server WARNS but NEVER BLOCKS startup; enabling
    encryption remains the operator's choice
  - Legacy plaintext metadata is backward-compatible (passes through on read)

⛔ FORBIDDEN:
  - Decrypting or re-encrypting secrets server-side
  - Decrypting or re-encrypting metadata columns without DB_ENCRYPTION_KEY
  - Logging ciphertext, titles, urls, usernames, secrets or tokens
    (delta #2 redaction list)
  - Storing secret material outside the {v,alg,iv,ct,aad} blob shape
  - Changing AAD semantics without a migration + breaking-change notice
```

### Ownership Isolation Rules

```
📌 CRITICAL: Every row in every user-data table includes owner_uuid

(owner_uuid replaces ClawChives' user_uuid — delta #5)

owner_uuid guarantees:
  ✓ Lobsters cannot see other lobsters' pearls
  ✓ Agents can only reach records owned by their creator
  ✓ Settings are per-identity
  ✓ Cross-owner reads return 404, not 403 (no existence leak)

Query Pattern (LOCKED):
  SELECT * FROM vault_pearls
  WHERE owner_uuid = :uuid AND id = :id

  ⛔ FORBIDDEN:
  SELECT * FROM vault_pearls WHERE id = :id
  (missing owner_uuid filter = security bug, tests will scuttle it)
```

### Pod Purity at the Bedrock (v0.0.1.9 — LOAD-BEARING)

```
📌 ZERO HARDCODED PODS ALL THE WAY DOWN.

✓ Category columns on vault_pearls, vault_secure_notes, vault_ssh_keys and
  vault_secure_attachments carry NO DEFAULT 'Personal' — migration 0004
  rebuilt all four tables to purge it. The default is '' (uncategorized).

✓ normalizePod() client semantics and Bedrock semantics now agree:
  an unassigned item is '', never a phantom pod name.

⛔ FORBIDDEN:
  - Re-introducing a hardcoded default category in any route
    (the old `category || 'Personal'` fallback is PURGED from
    vault.ts / notes.ts / sshKeys.ts / attachments.ts)
  - Hardcoding suggested pods, colors or names anywhere server-side
```

### Session State Invariants

```
✓ LOCKED: sg_api_token (sessionStorage, exported SESSION_KEYS constant)
  - Cleared on logout, inactivity lock and tab close
  - Never persisted to localStorage

✓ LOCKED: Preferences split
  - localStorage = first-paint cache only (theme must apply pre-auth)
  - Server settings = source of truth for non-secret prefs
  - Generator history = sessionStorage only, never synced

✓ LOCKED: Raw hu- key + derived CryptoKey never leave the browser
  - Not in telemetry, not in error reports, not in exports without
    explicit re-authentication (ImportExportView gate)

✓ LOCKED: Every mutation audited
  - AUTH_*, AGENT_KEY_CREATED/REVOKED/DELETED, VAULT_ITEM_*,
    ATTACHMENT_UPLOADED, SETTINGS_UPDATED, SYSTEM_*
  - Retention: 90 days default (system_settings), daily prune, 10k cap
```

### Database Connection Rules

```
✓ Driver: better-sqlite3-multiple-ciphers (SQLCipher support)
✓ Dual databases: db.sqlite (data) + audit.sqlite (append-only logs)
✓ Pragmas: WAL journal · synchronous NORMAL · foreign_keys ON · busy_timeout
✓ File mode: umask 077, 0o600 on sidecar files
✓ PRAGMA rekey fallback re-keys transparently when DB_ENCRYPTION_KEY
  is added or removed
✓ Migrations run transactionally at module load; version tracked in
  schema_migrations; startup logs "Applied version N"
✓ Per-row field encryption initialized at startup via initFieldCipher()
  - Reads DB_ENCRYPTION_KEY, derives AES-256 key via HKDF-SHA256
  - Singleton fieldCipher used by all vault routes for encrypt/decrypt
  - Null when DB_ENCRYPTION_KEY is not set (passthrough mode)
⚠ KNOWN TRAP (fixed here): SQLite CURRENT_TIMESTAMP and JS ISO strings do
  NOT compare correctly — token expiry uses JS ISO comparison, never raw
  SQL predicate `expires_at > CURRENT_TIMESTAMP`
```

---

## 🔌 API Routes & Endpoints

All endpoints live in `src/server/routes/`. Responses use the `{success, data}` envelope.

### Health & Auth

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | ✗ Public | Health check + record counts |
| `GET` | `/api/public/signup-status` | ✗ Public | Public signup availability check and optional invite token validation (`?invite=...`) |
| `GET` | `/api/public/tls-manifest` | ✗ Public | Public TLS rotation proof signed by persistent root host key (`instance.key`) |
| `POST` | `/api/auth/register` | ✗ Public | Register identity (username, SHA-256 keyHash, uuid) — 409 on duplicate, supports single-use invite tokens |
| `POST` | `/api/auth/token` | ✗ Public | Issue `api-` token from `hu-`/`lb-` keyHash (constant-time compare) |
| `GET` | `/api/auth/validate` | ✓ Bearer | Validate current bearer token |
| `GET` | `/api/auth/me` | ✓ Bearer | Current profile *(ShellGuard-only)* |
| `PUT` | `/api/auth/profile` | ✓ Bearer | Update display name *(ShellGuard-only)* |

### Vault Pearls (`routes/vault.ts`)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/vault` | canRead | List pearl logins (newest first, owner-scoped; supports `?tags=a,b`) |
| `POST` | `/api/vault` | canWrite | Create login — title ≤255, url ≤2048, notes ≤10000, optional TOTP seed |
| `POST` | `/api/vault/bulk-import` | canWrite | Multi-domain batch upsert (pearls, notes, SSH keys; up to 1000 items, atomic owner-scoped `ON CONFLICT(id) DO UPDATE ... WHERE owner_uuid = excluded.owner_uuid` with per-record validation, fail-closed cross-tenant collision guard, optional shared `import_batch_id`, returns HTTP 201 or 207 Multi-Status with `{ inserted, errors }`) |
| `PATCH` | `/api/vault/bulk-metadata` | canEdit | Multi-domain batch Layer 2 metadata update (`category` / `tags`) across pearls, notes, and SSH keys in 1 transaction without touching Layer 1 secrets |
| `PUT` | `/api/vault/:id` | canEdit | Update login |
| `DELETE` | `/api/vault/bulk` | canDelete | Multi-domain batch delete across pearls, notes, SSH keys, and attachments (`{ ids: string[] }`, owner-scoped, cascades linked attachments) |
| `DELETE` | `/api/vault/:id` | canDelete | Delete login |

### Secure Notes (`routes/notes.ts`)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/notes` | canRead | List secure notes (supports `?tags=a,b`) |
| `POST` | `/api/notes` | canWrite | Create note (content encrypted client-side) |
| `PUT` | `/api/notes/:id` | canEdit | Update note |
| `DELETE` | `/api/notes/:id` | canDelete | Delete note |

### SSH Keys (`routes/sshKeys.ts`)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/keys` | canRead | List SSH keys (supports `?tags=a,b`) |
| `POST` | `/api/keys` | canWrite | Store SSH key material (encrypted client-side) |
| `PUT` | `/api/keys/:id` | canEdit | Update SSH key |
| `DELETE` | `/api/keys/:id` | canDelete | Delete SSH key |

### Secure Attachments (`routes/attachments.ts`)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/attachments` | canRead | Metadata-only list — the payload BLOB is NEVER included |
| `GET` | `/api/attachments/:id/file` | canRead | Streamed ciphertext download (1MB `substr` chunks — never loads the whole BLOB into RSS) |
| `POST` | `/api/attachments` | canWrite | Multipart upload (Busboy) — ciphertext streamed as already-encrypted bytes; 500MB per-file ceiling (`ATTACHMENT_MAX_MB`), 1000MB grotto quota per owner (`GROTTO_QUOTA_MB`), `413` mid-stream abort on breach |
| `PUT` | `/api/attachments/:id` | canEdit | Metadata-only update (title/file_name/mime_type/category) — file replacement re-uploads |
| `DELETE` | `/api/attachments/:id` | canDelete | Delete attachment (frees grotto quota) |

Passwords reference attachments by ID: `vault_pearls.attachments` holds a JSON array of `vault_secure_attachments` IDs (no sensitive data). Unlimited attachments per login, one file each, 500 MB max per file, 1000 MB grotto quota. Deleting a pearl cascade-deletes its linked attachments (ownership-scoped).

### Reactive River SSE Stream (`routes/sync.ts`)

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/sync/events` | requireAuth | Server-Sent Events stream for real-time vault mutation sync (<50ms delivery); supports query token `?token=...` for browser `EventSource`, 25s keepalive `: heartbeat`, and `Last-Event-ID` cursor replay via per-owner ring buffer |

### Agent Keys (`routes/agentKeys.ts`) — human-only

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/agent-keys` | human-only | List active Lobster Keys |
| `POST` | `/api/agent-keys` | human-only | Create key (permissions, expirationType enum, rateLimit 1–10000) |
| `PATCH` | `/api/agent-keys/:id/revoke` | human-only | Revoke immediately (irreversible) |
| `DELETE` | `/api/agent-keys/:id` | human-only | Permanently delete record |

### Settings (`routes/settings.ts`) — human-only

| Method | Endpoint | Permission | Description |
|---|---|---|---|
| `GET` | `/api/settings/:key` | human-only | Read synced preference (`appearance/theme`, `generator`, `pods`, `security`) |
| `PUT` | `/api/settings/:key` | human-only | Write preference (JSON ≤ 256KB); audited by key name only |

### SuperLobster Panel (`routes/admin.ts`) — ADMIN_TOKEN cookie-session

Token-gated instance admin plane. **Disabled entirely when `ADMIN_TOKEN` is unset** (503 on auth routes). Session auth is a volatile in-memory store + `sg_admin_session` cookie (httpOnly, SameSite=Strict, 20-min sliding) — fully isolated from user Bearer tokens. Full threat model in [ADMIN.md](./ADMIN.md).

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/admin/auth` | ADMIN_TOKEN → session cookie (stricter rate limit: 5/10min) |
| `GET` | `/api/admin/verify` | Session handshake |
| `POST` | `/api/admin/logout` | Destroy session |
| `GET` | `/api/admin/users` | Lobsters overview — **strict metadata only** (uuid, username, display_name, created_at, per-type counts, active agent keys, last login); never vault payload columns |
| `DELETE` | `/api/admin/users/:uuid` | Cascade delete lobster + all owned data across 8 tables (transactional; requires `expect` body matching username/uuid; audited with before-counts) |
| `GET` | `/api/admin/status` | Read-only instance fingerprint — encryption flags, version, retention (no secrets) |
| `GET`/`PATCH` | `/api/admin/settings` | Whitelist-only: retention days + backup config. Non-whitelisted keys silently ignored |
| `GET` | `/api/admin/uptime` | Uptime sessions from audit reef |
| `GET` | `/api/admin/audit` | Recent ADMIN*/AUTH*/BACKUP* events |
| `POST` | `/api/admin/backup` | One-shot Online Backup API snapshot of db.sqlite + audit.sqlite → `DATA_DIR/backups/` (server-side write; **no download**) |
| `GET` | `/api/admin/backups` | List backup sets (names/sizes/timestamps only) |
| `GET` | `/api/admin/invites` | List active single-use share signup invites with expiration countdowns |
| `POST` | `/api/admin/invites` | Mint a single-use invite token (`inv_<base62>`) with configurable TTL (`ttlHours`: 1, 6, 24, 168) |
| `DELETE` | `/api/admin/invites/:keyHash` | Revoke an unredeemed single-use invite immediately |
| `GET` | `/api/admin/tls/status` | Read TLS engine status, active cert validity, SANs, and SHA-256 fingerprint |
| `POST` | `/api/admin/tls/generate` | Hot-regenerate self-signed TLS cert and update in-memory secure context without restarting Node |

**No HTTP restore endpoint exists** — restores are offline file swaps at shell trust tier (ADMIN.md §5). `audit.sqlite` is never swapped by a restore (append-only reef survives).

### Public Discovery, Static & Skill (`routes/public.ts`)

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/public/endpoints` | ✗ Public | Dual-homed reachability vector manifest (`lan`, `tailscale`, `tls.enabled`, `tls.fingerprint`) for `NetworkResolver` auto-discovery and companion pairing |
| `GET` | `/skill.md` | ✗ Public | Agent skill document from `skills/shellguard/SKILL.md` |
| `*` | SPA catch-all | ✗ Public | Regex fallback to `index.html` (excludes `/api`, `/assets`, `/skill.md`) |

> Prior to Phase 13 (v0.0.1.3) there were **no admin endpoints**. The SuperLobster Panel (v0.0.1.3) ships with its own secrets-aware threat model in [ADMIN.md](./ADMIN.md) — strict metadata, whitelist settings, no downloads, no HTTP restore.

### Audit Taxonomy

Events written to the segregated `audit.sqlite` (never to `db.sqlite`):

| Event Family | Examples | Redaction Rule |
|---|---|---|
| `AUTH_*` | `AUTH_REGISTERED`, `AUTH_TOKEN_ISSUED`, `AUTH_LOGIN_FAILED` | Actor uuid + outcome only; never hashes or tokens |
| `AGENT_KEY_*` | `AGENT_KEY_CREATED`, `AGENT_KEY_REVOKED`, `AGENT_KEY_DELETED` | Key id/name only; never the `lb-` value |
| `VAULT_ITEM_*` | `VAULT_ITEM_CREATED/UPDATED/DELETED` | type + id + category only — **never title/url/username/secret/ciphertext** |
| `IMPORT_BATCH_*` | `IMPORT_BATCH_GRADUATED`, `IMPORT_BATCH_REVERTED` | Batch id + item count + cascaded attachment count only |
| `ATTACHMENT_UPLOADED` | byte size + mime type | Never filename contents beyond metadata, never blob |
| `SETTINGS_UPDATED` | key name only | Never values |
| `SYSTEM_*` | retention prune, startup | Operational metadata |

Retention defaults to 90 days (tunable via `system_settings.audit_retention_days`), pruned daily, hard-capped at 10,000 rows.

---

## 🧪 Test Architecture

Vitest + supertest. Isolation follows the twin pattern exactly: each suite sets a distinct `tests/data-*/` `DATA_DIR` inside `vi.hoisted()` **before** dynamically importing the server — the database singleton evaluates at module load, so hoisting order is load-bearing.

| Suite | Focus |
|---|---|
| `auth-flow.test.ts` | Duplicate register 409, token issuance/expiry (TTL `1m` → 401 after 60s), wrong hash 401, revoked key |
| `security.test.ts` | **Cross-owner isolation (highest-value invariant)**, permission-bypass attempts, `hu-`/`lb-`/`api-` format enforcement, entropy assertions, 6 bad logins → 429 |
| `vault-crud.test.ts` | Envelope shapes, **opacity invariant** (server stores client blob byte-for-byte, decryptable by nobody server-side), attachment size rejection |
| `agent-key-hash.test.ts` | Hash-only LobsterKey ledger: minted-once, pre-migration keys keep authenticating, zero plaintext at rest |
| `attachments-blob.test.ts` | Phase 19 BLOB streaming: multipart uploads, 500MB per-file ceiling, 1000MB grotto quota, chunked downloads |
| `vault-tags.test.ts` | Phase 20 tag filtering (`?tags=a,b` intersection), metadata encryption round-trip, tag updates, and audit logs |
| `settings.test.ts` | Per-user KV read/write, human-only enforcement |
| `metadata-encryption.test.ts` | Per-row AES-256-GCM: unit crypto, API round-trip, backward-compat passthrough |
| `admin.test.ts` | SuperLobster Panel auth, session cookie lifecycle, whitelist settings, and backup gates |
| `tls.test.ts` | Native LAN TLS self-signed certificate generation, SAN validation, and HTTP-to-HTTPS redirect |
| `build-gates.test.ts` | Dockerfile/config shape gates before CI publishes |
| `unit/middleware/errorHandler.test.ts` | Parse→400, UNIQUE→409, FK→400, prod-safe 500 |
| `unit/customFields.test.ts` | 4 custom field types (text, hidden, boolean, linked), validation, and AAD binding |
| `unit/keyGen.test.ts` | In-browser Ed25519 & RSA-4096 SSH keypair generation, dual-key serialization/parsing, OpenSSH/RFC-4716 format conversion, and `authorized_keys` command formatting |
| `unit/docsLinks.test.ts` | Automated crawl verifying zero broken links or missing anchors across VitePress docs |
| `unit/mermaidDiagrams.test.ts` | Automated parser verifying all Mermaid code blocks render syntax-clean |
| `unit/sessionManager.test.ts` | Multi-account session management, key switching, and page reload navigation persistence |
| `unit/sgtotpBackup.test.ts` | ShellGuard-TOTP Android companion backup container decryption, payload validation, and pod mapping |
| `unit/webCryptoFallback.test.ts` | Pure TypeScript WebCrypto fallback engine (HKDF, PBKDF2, AES-256-GCM, SHA-256) for non-secure HTTP LAN |
| `unit/version.test.ts` | Dynamic ground-truth version resolution and semver structure validation |
| `unit/bitwarden-import.test.ts` | Universal Bitwarden JSON and CSV ingestion engine, folder-to-pod normalization, and custom field conversion |
| `unit/vault-export.test.ts` | Dual export suite: RFC 4180 CSV with password sanitization audit controls, and AES-256-GCM encrypted backup envelopes via HKDF/PBKDF2 |
| `unit/totpUtils.test.ts` | RFC 6238 published reference test vectors (SHA1/SHA256/SHA512, 6/8 digits), dynamic period calculations, and otpauth URI parser |
| `vault-bulk-import.test.ts` | High-volume multi-record JSON ingestion, scoped 10MB parser, 207 Multi-Status partial error arrays, and transactional rollback |
| `unit/vaultDelete.test.ts` | Bulk item deletion API, ownership filtering, linked attachment cascading, and audit log generation |
| `unit/uiSeams.test.ts` | Post-verification seam hardening: note attachment arrays, ghost pod purging, decoupled banner persistence, and view selection focus |
| `unit/vaultSearch.test.ts` | Pure client-side zero-knowledge search engine matching titles, usernames, URLs, secondary URIs, decrypted notes, custom fields, attachment filenames, and tags |
| `attachment-integrity.test.ts` | Phase 23 Bitwarden Item Integrity: mandatory parent linkage, standalone creation rejection, boot & runtime orphan quarantine, cascade deletion, pre-flight quota inspection, and note credential rejection |
| `unit/cardUtils.test.ts` | Native payment card spacing (Amex 4-6-5, standard 4-4-4-4), brand auto-detection, proportional masking, and digit extraction |
| `unit/habitat-export.test.ts` | Phase 25 Habitat streaming ZIP export, Web Streams client-zip packing, attachment manifest embedding, and path traversal sanitization |
| `unit/habitat-import.test.ts` | Phase 25 Two-Stage Habitat ZIP & directory sniffer, central directory extraction via `fflate`, and reactive Abyssal Ingestion Dock queue orchestration |
| `vault-imported-tracking.test.ts` | Phase 26 Import Lifecycle Tracking: batch stamping, auto-graduation on edit, mass graduation, transactional batch revert with attachment cascade, and permission gates |
| `tls-admin.test.ts` | Phase 27 SuperLobster TLS Control Plane: 10-year EC P-256 self-signed certs, dynamic SANs, immutable root host key (`instance.key` `0o600`), ECDSA rotation proofs, Genesis User #1 immunity, gateway lockdown, atomic single-use invite burn transaction, and edge proxy parity |

Run them: `npm test` (all 33 suites sequential via `fileParallelism: false`), `npm run test:integration`, `npm run test:security`, `npm run test:build-gates`, `npm run test:full`.

---

## 📎 Appendix: ShellGuard Deltas vs ClawChives

ShellGuard ports the ClawChives v3.4.0 server **file-for-file** (the twin-verbatim policy) so future fixes diff cleanly across both repos. The following deltas are **deliberate**, reviewed, and documented — anything not listed here should be treated as a drift bug:

| # | Delta | Why |
|---|---|---|
| 1 | Fixed `TOKEN_TTL_DEFAULT` parser (`30m`/`12h`/`24h`/`7d`/`never`/ISO/bare-minutes) | CC's parser breaks on its own documented `1440` value; fixed here, to be upstreamed back |
| 2 | Extended audit redaction (never log titles/urls/usernames/secrets/tokens/ciphertext) | CC's redaction list is insufficient for a secrets vault |
| 3 | Helmet CSP without jina/microlink `connect-src` | ShellGuard has no reader-mode feature |
| 4 | Global 1mb body limit; dedicated 32mb only on `/api/attachments` | CC's default 100kb breaks base64 attachments; a flat 50mb is DoS surface |
| 5 | Column `owner_uuid` everywhere (not CC's `user_uuid`); routes `/api/agent-keys` and `/api/vault\|notes\|keys\|attachments` | Consistent schema naming in the ShellGuard domain |
| 6 | Keep SG-only `GET /api/auth/me`, `PUT /api/auth/profile`; drop `POST /api/auth/lookup` | Profile UI needs them; lookup is redundant via the token endpoint |
| 7 | sessionStorage key stays `sg_api_token` (exported constant) | Product identity |
| 8 | Drop CC's migrationRunner legacy-seed hook | Fresh start — no pre-existing DB ever exists |
| 9 | `src/config/corsConfig.ts` in TypeScript (CC ships `.js`) | Strict-TS codebase |
| 10 | Lockfile kept out of `.dockerignore`; `npm ci` in images | CC's exclusion is a reproducibility bug worth not inheriting |
| 11 | PUT→`canEdit`, POST→`canWrite`, DELETE→`canDelete`, GET→`canRead` | CC permission convention; safe due to fresh start |
| 12 | SuperLobster Admin Panel (`/admin`, `ADMIN_TOKEN`, cookie session, whitelist-only settings, zero plaintext vault access) | Production administration and database backups without exposing client secrets — see [ADMIN.md](./ADMIN.md) |
| 13 | Per-row metadata encryption (AES-256-GCM) of title/username/url/category/notes/file_name via DB_ENCRYPTION_KEY | Defense-in-depth: agents see decrypted metadata but never secrets; stolen DB files have encrypted metadata even without SQLCipher |
| 14 | Bitwarden-Style Custom Fields (4 types: text, hidden, boolean, linked) encrypted client-side in `custom_fields` | Extensible key-value and secret metadata per item without compromising zero-knowledge isolation |
| 15 | Native LAN TLS Engine (`TLS_ENABLED=true`, automatic EC P-256 self-signed certificate generation with SANs, fallback HTTP redirect) | Out-of-the-box browser WebCrypto support on home LAN IPs without mandatory reverse proxy setup |
| 16 | Pure TypeScript WebCrypto Fallback (`webCryptoFallback.ts` implementing HKDF, PBKDF2, AES-GCM, SHA-256) | Guarantees zero-knowledge vault decryption functions even when accessed over plain HTTP on LAN |
| 17 | ShellGuard-TOTP Android Companion Import (`sgtotp.bak` backup container decryption, pod tree mapping, multi-account import) | Seamless ecosystem interop with the offline Android companion app |
| 18 | Zero-Waste Release Automation (`.github/workflows/release.yml` with tag/`--release` filtering, automated mirror of `RELEASE.md` into GitHub releases) | CI/CD cost efficiency and synchronized release notes across repository and GitHub Releases |
| 19 | Hash-only LobsterKey ledger (`agent_keys.key_hash`/`key_fingerprint`, in-code SHA-256 backfill via `keyLedger.ts`, plaintext column retired, `api_tokens.owner_uuid` re-pointed to agent row id) | Docs-vs-runtime contradiction closed in Phase 17: the server now holds NO agent key material — a stolen `db.sqlite` cannot mint or replay agent sessions |
| 20 | Pod purity at the Bedrock: `DEFAULT 'Personal'` dropped from all four category columns (table rebuilds); default is `''` (uncategorized) matching `normalizePod()` | The Phase-8 zero-hardcoded-pods invariant finally reaches the schema — no phantom pods on fresh boots |
| 21 | Composite Items & In-Browser Keypair Generation (`custom_fields` decoupled form layout, live TOTP tickers in login view, in-browser Ed25519 & RSA-4096 keypair generator via WebCrypto API) | Bitwarden-parity master item composition (Phase 18, v0.0.2.0) allowing arbitrary secret payloads and instant SSH keypair generation without external CLI tools |
| 22 | Attachment SQLite BLOB Migration & Streaming Architecture (Busboy multipart streaming, 500MB per-file ceiling, 1000MB grotto quota, chunked BLOB downloads via `GET /api/attachments/:id/file`, migration 0005) | Replaced legacy 10MB base64 JSON payload model with high-throughput native SQLite BLOB storage (Phase 19, v0.0.2.1), preventing RSS memory exhaustion and enforcing strict per-owner storage quotas |
| 23 | Vault Tagging System & Granular Filter Bar + SSH Key Dual-Key Management (multi-dimensional `tags` column, metadata encryption in `metadataGuard.ts`, `?tags=a,b` intersection queries across pearls/notes/keys, `TagSelectorInput` chip autocomplete, unified pod/tag bioluminescent color engine in `podUtils.ts`, migration 0006, dual-key `{ publicKey, privateKey }` serialization in `keyGen.ts` with clean PKCS#8 PEM display, `.pem` download, and `authorized_keys` command generation) | Rich multi-dimensional categorization and instant filtering across vault items (Phase 20, v0.0.2.2), decoupling discovery from hierarchical pods while maintaining Layer 2 AES-256-GCM encryption, paired with terminal-ergonomic SSH key management |
| 24 | Bulk Operations & 207 Multi-Status Import (`POST /api/vault/bulk-import` with up to 1000 items, scoped 10MB parser, per-record Zod validation, HTTP 207 Multi-Status partial success envelope `{ inserted, errors }`, `DELETE /api/vault/bulk` with cascade attachment deletion and audit logging, floating action bar in `VaultShell.tsx` guarded by `!isLocked`, multi-select batch pod/tag operations, and import error resolution chips) | High-volume vault migration and mass item management without single-record HTTP request roundtrips or silent tag loss (Phase 21, v0.0.2.3, Tasks 41 & 42) |
| 25 | Bitwarden Universal Ingestion, Composite Item Ergonomics & Dual Export Suite (Bitwarden JSON/CSV parser with folder-to-pod normalization, dynamic RFC 6238 TOTP engine, secondary login URIs with Layer 2 metadata encryption, client-side password generation history sealed with `vault_pearls_history` AAD, migration 0007, zero-knowledge AES-256-GCM encrypted backup envelopes via HKDF/PBKDF2, and RFC 4180 CSV export with password sanitization audit controls) | Enterprise-grade interoperability, credential migration fidelity, and sovereign backup archival (Phase 21 Sub-Phase, v0.0.2.3) |
| 26 | Note Attachments Parity, Ghost Pod Purging & Post-Verification Seam Hardening (Migration 0008 adding `attachments TEXT DEFAULT '[]'` to `vault_secure_notes`, `NoteSchemas` validation with cascade child deletion in `notes.ts`, `podUtils.ts` case-insensitive pod sanitization eliminating ghost `Attachment` pod, lifted `selectedItemId` and decoupled progress/error banners from view-routing `<AnimatePresence mode="wait">` preserving item selection focus, tiered verification templates `verificationChecklist-basic.md`/`verificationChecklist-advanced`, and 25-test `uiSeams.test.ts` suite) | Closes operational seams discovered during physical human verification, establishing 1:1 attachment parity across notes and logins while solidifying the live verification handshake protocol (Phase 21 Post-Verification Hardening, v0.0.2.3) |
| 27 | Unified Search Engine & Ergonomic Control Surfaces (Pure client-side zero-knowledge search in `vaultSearch.ts` querying in-memory decrypted `vaultItems` across titles, usernames, URLs, secondary URIs, decrypted notes, custom field names/values, attachment filenames, and tags; automatic search term purge upon lock/logout; consolidation of search topology removing redundant Header and Sidebar global search bars while preserving dedicated pod tree search in `SidebarFolderTree.tsx`; verified Eye-beside-Copy unmask positioning across all masked rows; 10 unit tests in `vaultSearch.test.ts`) | Consolidates search into a single high-speed client-side engine with zero-network leakage and cleans up duplicate UI controls without sacrificing granular pod navigation (Phase 22, v0.0.2.4, Tasks 43 & 44) |
| 28 | Bitwarden-Model Item Integrity & Attachment Relational Cascade (Migration 0009 enforcing mandatory parent linkage on `vault_secure_attachments`, strict rejection of standalone attachment creation via 400 Bad Request, boot-time & on-demand orphan quarantine `quarantineOrphanAttachments()` flagging unparented rows `is_quarantined = 1` with `audit.sqlite` logging, cascade cleanup removing deleted attachment IDs from parent `attachments` JSON arrays, `GET /api/attachments/quota` pre-flight capacity stats, and Secure Note credential rejection invariant preventing `secret` payloads in notes; paired with Vault Dashboard Add-Menu correction removing attachment creation and deterministic type ordering) | Establishes strict Bitwarden Item Integrity across data layer and UI surfaces, preventing orphaned attachment bloat while preserving user data through non-destructive quarantine (Phase 23, v0.0.2.5, Tasks 45 & 46 + Sub-Stage 25.1) |
| 29 | Cryptographic Audit Hardening & Auditor's Battery (Pure-TS WebCrypto fallback parity proven against official NIST SP 800-38D, FIPS 180-4, RFC 2104, and RFC 5869 standards vectors with unskipped `webCryptoFallback.test.ts`; mechanized constant-time comparison sweep using `constantTimeCompare()` across `auth.ts`, `admin.ts`, and `auth.ts` middleware with automated AST/regex CI gate in `build-gates.test.ts`; standing Docs-as-Code claim battery verifying L1-L5 classes; and formalized threat model addendum for in-process rate limiting, LRU eviction, and redaction coverage) | Elevates cryptographic security from declarative assertions to executable mathematical proof, eliminates timing side-channel leaks, and binds documentation truth directly to code reality (Phase 24, v0.0.2.6, Tasks 47 & 48) |
| 30 | Habitat Full-Archive Mobility & Reactive Ingestion Dock (streaming zero-knowledge ZIP generator with client-zip bounded to memory ceiling, deterministic collision-proof path sanitization, Two-Stage Ingestion Pipeline with Abyssal Dropzone, and background Abyssal Ingestion Dock in VaultShell with reactive chips) | Eliminates memory crashes on large vault exports and prevents UI freezing during massive attachment restores (Phase 25, v0.0.2.7, Tasks 49 & 50) |
| 31 | Import Lifecycle Tracking & Ephemeral Quarantine (Migration 0010 adding indexed `import_batch_id` and `imported_at` across `vault_pearls`, `vault_secure_notes`, and `vault_ssh_keys`; atomic batch stamping on `POST /api/vault/bulk-import`; auto-graduation on edit clearing import metadata on `PUT /:id`; Batch Operations API with `POST .../:id/graduate` and `DELETE .../:id` cascading linked attachments and logging `IMPORT_BATCH_REVERTED`; progressive disclosure quarantine filter tab in `ItemListPane.tsx`, centered floating batch action bar in `VaultShell.tsx`, and inline quarantine banner with revert dialog in `ItemDetailPane.tsx`) | Prevents silent clutter from bulk credential imports, enforces transparent batch traceability, and provides instant, atomic rollback with attachment cascade (Phase 26, v0.0.2.8, Tasks 51 & 52) |
| 32 | SuperLobster TLS Control Plane & Decoupled Share Signups (Zero-command built-in TLS engine in `tlsManager.ts` forging 10-year EC P-256 self-signed leaf certificates with dynamic LAN interface SAN reflection; persistent immutable root host key `DATA_DIR/instance.key` with `0o600` permissions signing rotation manifest `manifest.json` via ECDSA-SHA256; zero-downtime socket context hot-reloading in `server.ts` via `registerTlsReloadListener`, `httpsServer.setSecureContext({ key, cert })`, `closeIdleConnections()`, and `Connection: close`; edge proxy parity mode when `TLS_ENABLED=false`; SuperLobster Transport & Pairing Hub tab with live SHA-256 fingerprint, `.pem` download, and interactive Reef Handshake QR pairing card; Decoupled Share Signups architecture in `admin.ts` and `auth.ts` reusing `api_tokens` table with `owner_type = 'invite'`, configurable TTLs, and atomic single-use burn inside `db.transaction()`; Genesis User #1 immunity rule guaranteeing registration when lobsters count is 0; client shell address bar scrubber in `App.tsx` via `window.history.replaceState`; and unconditional form lockout in `SetupView.tsx` on invalid or burned tokens; verified by 9 integration tests in `tests/tls-admin.test.ts`) | Provides native zero-command transport encryption without external proxies, establishes mobile pairing with auto-healing trust rotation, and enables private, invite-only onboarding with atomic replay prevention (Phase 27, v0.0.2.9, Tasks 53 & 54) |
| 33 | Envar Network Topology, Fail-Safe TLS Fallback & Rate Limiter Hardening (Live `isTlsServerActive` tracker preventing 301 loops and admin cookie lockouts on TLS fallback; `/api/health` redirect exemption; multi-proxy comma-separated `X-Forwarded-Proto` chain parsing; `TRUST_PROXY` integer hop counts; `parseWindow()` expansion with `'h'` and `'d'` unit support fixing `'1h'` parsing bug; rate limiter max clamping preventing `max: 0` HTTP 429 lockouts; BYO certificate parity with `400 Bad Request` overwrite guard on `/api/admin/tls/generate`; and SuperLobster Runtime Environment & Guardrails Diagnostic Card; verified by `tests/unit/envar-network-tls.test.ts`) | Eliminates edge-case self-bricking on misconfigured TLS, multi-hop proxy chains, rate limiter parsing traps, and provides live operator configuration observability (Stage 28.2, v0.0.3.0, Tasks 57 & 58) |
| 34 | Storage Ceiling Bounds, Pre-Stream Quota Protection, Container User Remapping & Zero-Knowledge Warning Banner (`resolveDataDir` sanitization in `connection.ts` defaulting empty/whitespace strings to `path.resolve(process.cwd(), 'data')`; safe bounded quota clamps in `storageConfig.ts` clamping `ATTACHMENT_MAX_MB` between 1–2000MB and `GROTTO_QUOTA_MB` between 1–100000MB with grotto exhaustion warnings; pre-stream `Content-Length` header check in `attachments.ts` fast-rejecting oversized uploads via HTTP 413 prior to multipart buffering; `docker-entrypoint.sh` positive integer regex validation for `PUID` and `PGID` with independent user/group remapping and `DATA_DIR` fallback; `Dockerfile` dynamic healthcheck probe `localhost:${PORT:-6464}`; `envValidator.ts` storage diagnostics and runtime detection of build-time `VITE_*` variables; client `ZeroKnowledgeWarningBanner` component rendering persistent high-visibility warning banner across landing, auth, and vault views when `VITE_SHELLCRYPTION_ENABLED === 'false'`; verified by `tests/storage-container-isolation.test.ts`) | Hardens storage and container infrastructure against denial-of-service, file permission corruption on Unraid/NFS, container healthcheck false failures, and alerts operators when zero-knowledge client encryption is disabled (Stage 28.3, v0.0.3.0, Tasks 59 & 60) |
| 35 | Reactive River SSE Stream Engine & Live Client State Reconciliation (In-process event bus `reactiveRiver.ts` with <50ms broadcast of `vault_mutation` events, monotonic sequence IDs `ev_<seq>`, per-owner bounded 100-event ring buffer, and per-item revision counters; `GET /api/sync/events` route in `sync.ts` with `queryTokenAdapter` allowing query param `?token=...` for native browser `EventSource`, unbuffered streaming headers `X-Accel-Buffering: no`, `Cache-Control: no-cache, no-transform`, 25s keepalive `: heartbeat` comments, and `Last-Event-ID` cursor replay; `publishMutation` wired into pearls, secure notes, SSH keys, and attachments CRUD; client hook `useReactiveRiver.ts` with jittered exponential backoff auto-reconnect 1s–16s; bioluminescent status indicator in `Header.tsx` rendering emerald, amber, or slate status pill; non-destructive in-memory state reconciliation in `App.tsx` preserving active selection; technical reference documentation in `docs/reference/sync-events.md`; verified by `tests/sync-events.test.ts`) | Enables real-time reactive state synchronization across multi-tab, multi-device, and autonomous agent operations with zero data loss on reconnection and zero plaintext leakage (Stage 28.4, v0.0.3.0, Tasks 61 & 62) |
| 36 | Multi-Domain Bulk Transactions, Reactive River SSE Batch Coalescing & Binary Attachment Rate-Limit Pacing (Coalesced `publishMutation()` to 1 SSE event per bulk transaction across `bulk-import`, `bulk-delete`, `bulk-metadata`, `graduate`, and `revert` in `vault.ts`, eliminating the 4N SSE feedback loop and preserving the 100-event ring buffer; wrapped batch audit logs in `auditDb.transaction()`; added `200ms` trailing debounce to `handleRiverMutation`, single-flight deduplication and transient-error state preservation to `scuttleVault`, and auto-clear of deleted `selectedItemId` in `App.tsx`; unified `POST /api/vault/bulk-import` across `vault_pearls`, `vault_secure_notes`, and `vault_ssh_keys` with optional shared `import_batch_id` and 500-item client chunking; unified `DELETE /api/vault/bulk` across all 4 tables; added `PATCH /api/vault/bulk-metadata` updating Layer 2 `category`/`tags` in 1 transaction without touching Layer 1 secrets; exposed IETF `RateLimit-*` & `Retry-After` headers in `corsConfig.ts`; added `RateLimitError` & automatic `429` backpressure pacing to `AttachmentIngestionQueue` and `fetchAttachmentEnvelope`; verified by `tests/vault-bulk-import.test.ts` and `tests/unit/habitat-import.test.ts`) | Keeps strict `100 req/min` `apiLimiter` security intact while reducing 300-item human imports, deletes, pod moves/renames, and tagging from >1,200 HTTP requests down to 5 HTTP requests, and prevents $>90$-attachment Habitat streams from failing under rate limits (Stage 29A, v0.0.3.1, Issues #30–#32) |
| 37 | Dual-Homed Network Resolution Engine, MagicDNS Mesh & Mobile Backup Interop (Server-side RFC 1918 LAN vs RFC 6598/fd7a Tailscale classification and 3-tier MagicDNS resolution via LocalAPI socket ➔ `dns.reverse` ➔ env hint in `src/server/utils/networkTopology.ts`; zero-config `*.ts.net` `type: 2` DNS SAN reflection in `tlsManager.ts` and dual-vector `shellguard://pair?v=1&lan=...&ts=...` QR URI in `admin.ts`; `isPrivateNetworkHostname()` authorizing `*.ts.net` and `fd7a:115c:a1e0::/48` in LAN-mode CORS in `corsConfig.ts`; unauthenticated reachability manifest `GET /api/public/endpoints` in `routes/public.ts`; client `NetworkResolver` engine (`src/lib/networkResolver.ts`) with parallel `1200ms` LAN / `3000ms` Tailscale `AbortController` races, single-flight coalescing, `auto`/`force-lan`/`force-tailscale` pinning persisted in `sg_transport_config`, and `'online'` event re-racing; dynamic base URL switching in `apiConfig.ts`, transparent emergency failover on network error in `restAdapter.ts`, and `EventSource` vector migration retaining `Last-Event-ID` in `useReactiveRiver.ts`; accessible `TransportDiagnosticsDrawer.tsx` wired to the interactive Header River pill and Settings; plus Mobile Backup Interop via `src/lib/customFieldUtils.ts` (`normalizeCustomFields`, `extractShellGuardBackupItems`), owner-scoped idempotent `ON CONFLICT(id) DO UPDATE ... WHERE owner_uuid = excluded.owner_uuid` with fail-closed collision guard in `POST /api/vault/bulk-import`, and Layer-2 `MetadataGuard` `uris` write-path parity across `POST /`, `PUT /:id`, and `POST /bulk-import`; verified by `network-topology.test.ts`, `cors-magicdns.test.ts`, `networkResolver.test.ts`, `restAdapter-failover.test.ts`, `mobile-backup-interop.test.ts`, and `bulk-import-idempotency.test.ts`) | Eliminates manual LAN-vs-Tailscale URL juggling with sub-second zero-config failover and ensures lossless, idempotent cross-platform backup restoration between ShellGuard Mobile and Web (Stage 29B & Issue #34, v0.0.3.1, Issues #21, #22, #25–#28, #34) |
| 38 | Modular Identity Separation, Web↔Mobile Wire Contract Lock & Bitwarden Parser Hardening (Extracted canonical pure-TS Identity mapper `src/lib/identityFieldUtils.ts` (`IdentityFormValues`, `IdentityDetail`, `extractIdentityDetails`, `buildIdentityCustomFields`, `resolveIdentityUsernameAndSecret`) locking the 18-field `vault_pearls(type = "identity")` projection and non-empty `secret` fallbacks; extracted `IdentityFormSection.tsx` out of `ItemFormModal.tsx` and `IdentityDetailSection.tsx` out of `ItemDetailPane.tsx`; hardened `src/lib/bitwarden.ts` with `toSafeIsoDate()` invalid-date guard, Organization `collections`/`collectionIds` Pod fallback, hidden `TOTP (Raw)` preservation for non-standard `login.totp`, and native `card`/`identity`/`ssh`/empty-note mapping in `parseBitwardenCsv()`; verified by `tests/unit/identity-field-mapper.test.ts` and `tests/unit/bitwarden-import.test.ts`) | Locks the canonical Web↔Mobile Identity `CustomField` wire contract ahead of `ShellGuard-Mobile#35` and eliminates silent drops or crashes across all 5 Bitwarden JSON/CSV variants (v0.0.3.2, Issue #49, PRs #50 & #51) |

---

## Cross-References

**For contribution rules & development workflow:**
→ See [CONTRIBUTING.md](./CONTRIBUTING.md)

**For security model, vulnerability reporting, and vault threat scenarios:**
→ See [SECURITY.md](./SECURITY.md)

**For privacy policy and Google Play compliance:**
→ See [docs/privacy.md](./docs/privacy.md)

**For agent customization architecture, rules, and workflows:**
→ See [.agents/](file:///.agents/)

**For schema v1 data reefs, migrations, and topology map:**
→ See [BLUEPRINT.md](./BLUEPRINT.md)

**For project roadmap and future development:**
→ See [.agents/skills/project/ROADMAP-ERA2.md](./.agents/skills/project/ROADMAP-ERA2.md)

**For administrator panel threat model and operational guide:**
→ See [ADMIN.md](./ADMIN.md)

**For quick-start instructions and environment setup:**
→ See [QUICKSTART.md](./QUICKSTART.md) and [README.md](./README.md)

**For the full interactive documentation portal:**
→ See [docs/](file:///docs/)

---

<div align="center">

```
    Built with 🛡️ by ClawStack Studios©™
    Maintained by CrustAgent©™
```

</div>
