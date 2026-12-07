# Changelog — ShellGuard

## [0.0.3.2] - 2026-12-06 (Build 34)

### Changed
- **Modular Identity Separation & Web↔Mobile Wire Contract Lock (Issue #49, PR #50):**
  - Extracted canonical pure-TS Identity mapper `src/lib/identityFieldUtils.ts` (`IdentityFormValues`, `IdentityDetail`, `extractIdentityDetails`, `buildIdentityCustomFields`, `resolveIdentityUsernameAndSecret`) locking the 18-field `vault_pearls(type = "identity")` projection and guaranteeing non-empty `secret` fallbacks (`notes -> fullName -> username -> title`) for Web and `ShellGuard-Mobile#35` parity.
  - Extracted `src/components/Vault/IdentityFormSection.tsx` out of `ItemFormModal.tsx` (`-336` lines) and `src/components/Vault/IdentityDetailSection.tsx` out of `ItemDetailPane.tsx` (`-305` lines), preserving the Eye-beside-Copy invariant on masked `SSN`, `Passport Number`, and `License Number` rows.
  - Added `tests/unit/identity-field-mapper.test.ts` verifying 18-field round-trips, Mobile `{ label, "TEXT" | "HIDDEN" }` compatibility, alias resolution, and extra custom field preservation.

### Fixed
- **Bitwarden JSON & CSV Import Parser Hardening (PR #51):**
  - Added `toSafeIsoDate()` guard in `src/lib/bitwarden.ts` preventing `RangeError: Invalid time value` on malformed `creationDate` or `passwordHistory[].lastUsedDate` timestamps.
  - Added Organization `collections` / `collectionIds` Pod fallback when `folderId` is `null`.
  - Preserved non-standard `login.totp` strings (e.g., `steam://...`) as hidden `TOTP (Raw)` custom fields instead of silently dropping them.
  - Updated `parseBitwardenCsv()` to map `card`, `identity`, and `ssh`/`sshkey`/`key` rows to their native ShellGuard variants with matching tags and non-empty `secret` fallbacks on empty CSV notes.
  - Expanded `tests/unit/bitwarden-import.test.ts` to 14 tests covering all regression paths.

### Verified
- All **44 Vitest suites** (**487 passed**, 1 skipped), `tsc --noEmit`, `vite build`, and `vitepress docs:build` pass 100% green on GitHub Actions Cloud CI.

## [0.0.3.1] - 2026-11-22 (Build 33)

### Added
- **Zero-Config Dual-Homed Network Topology & Tailscale MagicDNS Auto-Detection (Issues #21, #25):**
  - Added `src/server/utils/networkTopology.ts` partitioning host interfaces into RFC 1918 LAN IPs (`10/8`, `172.16/12`, `192.168/16`) and Tailscale RFC 6598 CGNAT (`100.64.0.0/10`) / ULA (`fd7a:115c:a1e0::/48`) addresses. When Tailscale is active, both LAN and Tailscale interfaces are treated as concurrently active and MagicDNS `*.ts.net` FQDNs are auto-resolved (LocalAPI Unix socket ➔ `dns.reverse` ➔ optional `TS_CERT_DOMAIN`/`TAILSCALE_MAGIC_DNS` fallback) and injected as `type: 2` TLS SANs in `tlsManager.ts`. When absent, cleanly falls back to standard LAN interfaces with zero probes or warnings.
  - Added unauthenticated `GET /api/public/endpoints` in `src/server/routes/public.ts` returning `{ lan, tailscale, currentHost, port }` in `<2ms` with zero DB overhead.
- **CORS Mesh Authorization for `*.ts.net` (Issue #22):**
  - Extracted `isPrivateNetworkHostname()` in `src/config/corsConfig.ts` authorizing `*.ts.net` MagicDNS subdomains (with or without port) and Tailscale IPv6 in LAN mode with `credentials: true` while strictly rejecting public origins unless explicitly listed in `CORS_ORIGIN`.
- **Client `NetworkResolver`, Auto-Failover & Transport Diagnostics Drawer (Issues #26, #27, #28):**
  - Added `src/lib/networkResolver.ts` racing LAN (`1200ms` timeout) vs Tailscale (`3000ms` timeout) `/api/health` probes in parallel with single-flight coalescing, `auto` / `force-lan` / `force-tailscale` pinning modes, `localStorage` (`sg_transport_config`) persistence, and `'online'` re-race listeners.
  - Wired `networkResolver.getActiveBaseUrl()` into `src/config/apiConfig.ts`, added transparent network-error emergency race failover to `src/services/api/restAdapter.ts` (preserving bearer tokens without failing over on HTTP 4xx/5xx), and added immediate `EventSource` vector migration (retaining `Last-Event-ID`) to `src/hooks/useReactiveRiver.ts`.
  - Built accessible slide-out `src/components/Network/TransportDiagnosticsDrawer.tsx` (Escape dismissal, Tab focus trap, live RTT telemetry cards, pinning mode selector, **Race Now**, and SHA-256 TLS fingerprint), wired to the interactive Header status pill and **Settings ➔ Configuration**.
- **Unified Multi-Domain Bulk Metadata Endpoint (`PATCH /api/vault/bulk-metadata`, Issue #31):** Updates Layer 2 metadata (`category` / `tags`) across `vault_pearls`, `vault_secure_notes`, and `vault_ssh_keys` in a single atomic SQLite transaction without touching or re-encrypting Layer 1 secrets.
- **Standard Rate-Limit Header Exposure & Binary Stream Pacing (Issue #32):**
  - Exposed IETF `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, and `Retry-After` headers across all CORS modes in `src/config/corsConfig.ts`.
  - Added `RateLimitError` and `parseRetryAfterSeconds()` in `src/lib/attachmentUtils.ts`, enabling `AttachmentIngestionQueue` (`habitatImport.ts`) and `fetchAttachmentEnvelope()` to automatically pause and resume on HTTP `429` without failing attachments on large Habitat archives.

### Changed
- **Unified Multi-Domain Bulk Import & Delete (Issue #31):**
  - Extended `POST /api/vault/bulk-import` to transactionally upsert `password`/`card`/`identity` (`vault_pearls`), `note` (`vault_secure_notes`), and `key` (`vault_ssh_keys`) with an optional client-supplied `import_batch_id` so multi-chunk imports (500 items/chunk) form a single Ephemeral Quarantine batch.
  - Extended `DELETE /api/vault/bulk` to delete across `vault_pearls`, `vault_secure_notes`, `vault_ssh_keys`, and `vault_secure_attachments` (including cascaded child attachments) in one atomic transaction.
  - Refactored `src/App.tsx` bulk import, bulk delete, bulk move to pod, bulk tag assignment, pod rename, and pod delete handlers to use 500-item chunked batch requests instead of $O(N)$ per-item HTTP loops.

### Fixed
- **Mobile Backup Interoperability, `CustomField` Normalization, Idempotent Upsert & Layer-2 `uris` Parity (Issue #34):**
  - Added `src/lib/customFieldUtils.ts` (`normalizeCustomFields`, `extractShellGuardBackupItems`) resolving Mobile `{ label, type: "TEXT" | "HIDDEN" | "BOOLEAN" | "LINKED" }` and numeric Bitwarden field shapes across `ItemDetailPane.tsx`, `ItemFormModal.tsx`, `ImportExportView.tsx`, and `App.tsx`, plus camelCase (`customFields`, `totpSecret`) and legacy `{ pearls, notes, sshKeys }` backup envelopes.
  - Updated `POST /api/vault/bulk-import` in `src/server/routes/vault.ts` to owner-scoped `ON CONFLICT(id) DO UPDATE ... WHERE owner_uuid = excluded.owner_uuid` (rejecting cross-owner UUID collisions fail-closed when `changes === 0`).
  - Added Layer-2 `MetadataGuard` `uris` write encryption parity across `POST /api/vault`, `PUT /api/vault/:id`, and `POST /api/vault/bulk-import`.
- **Reactive River SSE Batch Amplification & Client State Resilience (Issue #30):**
  - Coalesced `publishMutation()` in `bulk-import`, `bulk-delete`, `bulk-metadata`, `import-batches/:id/graduate`, and `import-batches/:id` revert to emit **1** SSE frame per batch transaction instead of $N$ frames, preserving the 100-event ring buffer and keeping `apiLimiter` (`100 req/min`) strictly enforced.
  - Wrapped bulk audit log inserts in `auditDb.transaction()` to eliminate $O(N)$ SQLite fsync stalls.
  - Added single-flight deduplication to `scuttleVault()`, `200ms` trailing debounce to `handleRiverMutation()`, preserved prior `vaultItems` on transient fetch errors instead of wiping state to `[]`, and auto-cleared `selectedItemId` when a viewed item is deleted in a bulk batch.

### Verified
- All **43 Vitest suites** (**480 passed**, 1 skipped), `tsc --noEmit`, `vite build`, and `vitepress docs:build` pass 100% green on GitHub Actions Cloud CI.

## [0.0.3.0] - 2026-11-01 (Build 32)

### Added
- **Sync-Native Reactive River SSE Infrastructure (Phase 28 / Sub-Phase 28.4 / Tasks 61 & 62):**
  - **In-Process ReactiveRiverManager Event Bus (`src/server/utils/reactiveRiver.ts`):** High-throughput in-memory mutation pub/sub broadcasting `vault_mutation` events (`{ domain, id, rev, action, timestamp }`) with <50ms commit-to-broadcast latency, tenant isolation by `owner_uuid`, monotonic sequence identifiers (`ev_<seq>`), per-owner 100-event ring buffer cursor replay, and per-item revision maps.
  - **Authenticated Server-Sent Events Route (`src/server/routes/sync.ts`):** `GET /api/sync/events` protected by `queryTokenAdapter` allowing query parameter token authentication (`?token=...`) for native browser `EventSource` clients without custom header limitations. Enforces unbuffered streaming headers (`X-Accel-Buffering: no`, `Cache-Control: no-cache, no-transform`), 25s `: heartbeat` keepalive comments preventing reverse proxy socket timeouts, and `Last-Event-ID` cursor recovery.
  - **Database Mutation Hook Integration:** Wired `publishMutation` into all `vault_pearls`, `vault_secure_notes`, `vault_ssh_keys`, and `vault_secure_attachments` create, update, and delete endpoints.
  - **Client-Side React Consumer Hook (`src/hooks/useReactiveRiver.ts`):** Native EventSource management with multi-tier token extraction fallback (`customToken` -> `getSessions()` -> `sessionStorage`), monotonic cursor tracking, and jittered exponential backoff auto-reconnect (1s to 16s).
  - **Header Bioluminescent Connection Status Pill (`src/components/Layout/Header.tsx`):** Real-time status pill rendering emerald (`River Live`), amber pulsing (`Reconnecting…` / `Connecting…`), and slate (`Offline`).
  - **Non-Destructive In-Memory State Reconciliation (`src/App.tsx`):** Dispatches live mutations to `scuttleVault` refreshing in-memory vault state while preserving active pane selection and folder tree position.
  - **Technical Reference & Delta #35:** Complete wire specification in `docs/reference/sync-events.md` and Delta #35 in `ARCHITECTURE.md`.
  - **Falsifiable Test Suite (`tests/sync-events.test.ts`):** 9 automated integration tests verifying SSE frame delivery, tenant isolation across multiple users, heartbeat intervals, and cursor replay from `ev_0`.

- **Storage Ceilings, Attachment Quotas & Container User Isolation (Phase 28 / Sub-Phase 28.3 / Tasks 59 & 60):**
  - **Pure Storage Quota Engine (`src/server/config/storageConfig.ts`):** Clamped safe bounds for `ATTACHMENT_MAX_MB` (1–2000 MB, default 500) and `GROTTO_QUOTA_MB` (1–100,000 MB, default 1000). Pre-stream `Content-Length` validation in `routes/attachments.ts` fast-rejects oversized uploads with HTTP 413 prior to multipart buffering.
  - **Container User Isolation (`docker-entrypoint.sh`):** Independent POSIX integer validation and remapping for `PUID` and `PGID`, with sanitized `DATA_DIR` fallback resolving whitespace/empty paths to `./data`.
  - **Dynamic Container Healthcheck (`Dockerfile`):** Dynamic probe querying `localhost:${PORT:-6464}/api/health`.
  - **Zero-Knowledge Alert Banner (`src/components/ZeroKnowledgeWarningBanner.tsx`):** Persistent crimson warning banner rendered across all views when `VITE_SHELLCRYPTION_ENABLED === 'false'`.
  - **Unit Test Battery (`tests/storage-container-isolation.test.ts`):** 17 tests proving quota clamps, fast 413 rejection, and envar validation.

- **Network Topology, Fail-Safe TLS State & Rate Limiter Hardening (Phase 28 / Sub-Phase 28.2 / Tasks 57 & 58):**
  - **Fail-Safe TLS State Tracking (`src/server/utils/tlsManager.ts`):** Dynamic `isTlsServerActive` tracking preventing 301 redirection self-bricks and admin cookie lockouts on certificate fallback to HTTP.
  - **Health Probe Redirection Exemption:** `/api/health` exempted from HTTPS redirection to protect Docker container health probes.
  - **Multi-Proxy Chain Support:** Multi-proxy comma-separated `X-Forwarded-Proto` chain parsing and `TRUST_PROXY` integer hop counts (`TRUST_PROXY=2`).
  - **Rate Limiter Hardening:** Added `'h'` and `'d'` unit support to `parseWindow()` fixing `'1h'` parsing bug, and clamped rate limiters `> 0` preventing self-DoS `max: 0` lockouts.
  - **BYO Certificate Overwrite Guard:** Added `400 Bad Request` guard on `/api/admin/tls/generate` when custom certs are loaded.
  - **Runtime Environment Inspector:** Reef Modernist diagnostic card in `SuperLobsterStatus.tsx`.
  - **Test Suite (`tests/unit/envar-network-tls.test.ts`):** 20 tests verifying TLS fallback, rate limiters, and proxy hop counts.

- **Core Crypto, Admin Plane & Identity Envar Hardening (Phase 28 / Sub-Phase 28.1 / Tasks 55 & 56):**
  - **Centralized Boot Validator (`src/server/config/envValidator.ts`):** Validates all 24 environment variables on startup and prints formatted security diagnostic banner.
  - **Entropy & Rekey Hardening (`src/server/database/connection.ts`):** Enforces >= 32 byte decoded entropy for `DB_ENCRYPTION_KEY` across Base64 and Base64URL. Inspects 16-byte plaintext SQLite magic header ("SQLite format 3\0") before executing PRAGMA rekey, preventing wrong-key database corruption.
  - **Admin Token Hardening:** Whitespace trimming, >= 16 char length guard, and rejection of weak/boolean-confused tokens.
  - **Signup Policy Lockout Detection:** Detects Catch-22 lockout when `DISABLE_SIGNUPS=true` and `ADMIN_TOKEN` is unset.
  - **TTL Parser Date Overflow Guard:** Added weeks support and date overflow guard to `tokenExpiry.ts` with safe fallback to `1440`.
  - **Unit Test Suite (`tests/unit/env-validator.test.ts`):** 17 tests verifying crypto entropy and envar validator behavior.

## [0.0.2.9] - 2026-10-28 (Build 31)

### Added
- **Built-in Zero-Command TLS Engine (Phase 27 / Task 53):**
  - **Automated Certificate Generation (`src/server/utils/tlsManager.ts`):** Generates and persists a 10-year EC P-256 self-signed leaf certificate in `DATA_DIR/certs/cert.pem` and `key.pem` with `0o600` permissions when `TLS_ENABLED=true`. Computes Subject Alternative Names (SANs) dynamically for `localhost`, `127.0.0.1`, and all host LAN interface IPs.
  - **Immutable Root Host Key (`src/server/utils/instanceKey.ts`):** Generates a persistent EC P-256 keypair in `DATA_DIR/instance.key` with strict `0o600` permissions on first boot. Anchors instance identity across leaf renewals and signs rotation manifests (`manifest.json`) via ECDSA-SHA256.
  - **Zero-Downtime Socket Context Hot-Reloading (`src/server.ts`):** Dynamic in-memory certificate replacement via `registerTlsReloadListener` and `httpsServer.setSecureContext({ key, cert })`, evicting idle connections via `closeIdleConnections()` and issuing `Connection: close` on regeneration responses without restarting the Node server.
  - **Edge Proxy Parity Mode:** When `TLS_ENABLED=false`, boots cleanly into plain HTTP on port 6565, omitting HSTS headers and stripping the `Secure` cookie flag for homelab reverse proxies (Cloudflare Tunnel, Caddy, Nginx).
  - **BYO Certificate Support:** Supports custom certificates via `TLS_CERT_PATH` and `TLS_KEY_PATH` environment variables.
- **Decoupled Share Signups & SuperLobster Transport Hub (Phase 27 / Task 54):**
  - **Zero-Migration Invite Engine (`src/server/routes/admin.ts`, `auth.ts`, `public.ts`):** Reuses existing `api_tokens` table (`owner_type = 'invite'`) to mint cryptographically secure single-use invite tokens (`inv_<32 base62 chars>`) with configurable TTLs (1h, 6h, 24h, 7d). Tokens are hashed via SHA-256 at rest.
  - **Atomic Single-Use Burn:** Enforces single-use token consumption inside a transactional boundary (`DELETE FROM api_tokens` concurrently with `INSERT INTO lobsters`), completely eliminating race conditions and replay attacks.
  - **Genesis User #1 Immunity Rule:** Unconditionally permits registration when `SELECT COUNT(*) FROM lobsters === 0`, ensuring server operators can never be locked out of a fresh installation even if `DISABLE_SIGNUPS=true`.
  - **SuperLobster Transport & Pairing Hub (`src/components/Admin/TlsManagementTab.tsx`):** Real-time TLS status indicator, SHA-256 certificate fingerprint with 1-click copy, live certificate regeneration, leaf cert PEM download, and interactive Share Card with instant vector QR Code generation and 1-click Copy URL and Copy Token buttons.
  - **Client Gateway Hygiene & Address Bar Scrubber (`src/App.tsx`, `SetupView.tsx`, `LandingView.tsx`):** Scrubs `?invite=...` parameter from the address bar via `window.history.replaceState` immediately on mount. Gates client rendering with `isMolting` until signup status resolves, and unconditionally locks the registration form with an error banner when an invite is burned or invalid.
- **Interactive Docker Environment Variables Catalog & EnvarList Component:**
  - **Dynamic Envar Catalog (`docs/.vitepress/theme/components/EnvarList.vue`):** Reactive VitePress component featuring real-time keyword search, category filter pills (Security, Network, TLS, Storage, Admin, Rate Limits, Frontend), dual one-click copy buttons for variable names and syntax-valid assignments with emerald checkmark feedback, and a master `.env` template export.
  - **Authoritative Envar Reference (`docs/deployment/envars.md`):** Complete guide covering all 24 ShellGuard environment variables with crypto invariants, OpenSSL generation recipes, and production Compose templates, integrated into sidebar navigation and cross-linked across deployment guides.
- **Reef Modernist Documentation Portal UI & Theme Alignment:**
  - **Interactive Bouncy Brand (`docs/.vitepress/theme/components/BouncyBrand.vue`):** Dual-tone **Shell** (`#e4048a`) and **Guard** (`#06b6d4`) logotype with per-letter cubic-bezier spring hover physics, superscript `©™`, and `DOCS V4.1` version badge.
  - **View Transitions 950ms Circular Theme Reveal (`docs/.vitepress/theme/index.ts`):** Smooth circular clip-path wipe animation expanding outward from the user's cursor click coordinates upon toggling appearance, with `prefers-reduced-motion` safety checks.
  - **Signature 2px Horizon Seam (`docs/.vitepress/theme/custom.css`):** Top navigation bar anchored with ShellGuard Purple (`#7e22ce`) in Light Mode and glowing Bioluminescent Pink (`#e4048a`) in Dark Mode.
  - **Three-Font Typography Matrix & Soft CaraBase Geometry:** Bound `Outfit` (display headlines), `Inter` (body prose), and `JetBrains Mono` (code & telemetry), paired with 24px squircle CaraBase cards (`VPFeature` / `Card.vue`) and soft pill action buttons (`rounded-full` / `border-radius: 9999px`).
  - **Living Brand Identity Memory (`.agents/brain/project/brandIdentity.md`):** Crystallized Reef Modernist color tokens, typographic hierarchy, component DNA, voice, and motion rules.

### Changed
- **Default Port Alignment:** Aligned default standalone execution and container exposure port to `6565`.
- **Admin API Client Routing:** Updated SuperLobster invite endpoints to use `adminApi` targeting `/api/admin/invites` with cookie session credentials.

## [0.0.2.8] - 2026-10-24 (Build 30)

### Added
- **Import Lifecycle & Ephemeral Quarantine Engine (Phase 26 / Tasks 51 & 52):**
  - **Database Migration 0010 (`0010_import_lifecycle.up.sql` / `.down.sql`):** Added indexed relational columns `import_batch_id TEXT DEFAULT NULL` and `imported_at TEXT DEFAULT NULL` across `vault_pearls`, `vault_secure_notes`, and `vault_ssh_keys` with dedicated indices (`idx_pearls_import_batch`, `idx_notes_import_batch`, `idx_keys_import_batch`), keeping columns out of `METADATA_COLUMNS` to maintain indexed SQLite search performance.
  - **Atomic Batch Stamping:** Updated `POST /api/vault/bulk-import` to generate `imp_<uuid>` and stamp UTC timestamp across all inserted records atomically within the transaction.
  - **Auto-Graduation on Edit:** `PUT /api/vault/:id`, `PUT /api/notes/:id`, and `PUT /api/keys/:id` automatically clear `import_batch_id` and `imported_at` to `NULL`, promoting modified records to permanent status.
  - **Batch Operations REST API:**
    - `POST /api/vault/import-batches/:id/graduate`: Atomically clears import flags across all records for the authenticated owner (`IMPORT_BATCH_GRADUATED`).
    - `DELETE /api/vault/import-batches/:id`: Transactionally purges imported items, cascades to associated attachments in `vault_secure_attachments`, and records `IMPORT_BATCH_REVERTED` in `audit_logs`.
  - **Progressive Disclosure Vault UI:**
    - `ItemListPane.tsx`: Dynamic `Quarantined (N)` filter chip rendered exclusively when active quarantined records exist in state, alongside bioluminescent status badges.
    - `VaultShell.tsx`: Centered floating batch action bar with `Graduate All` and `ConfirmDialog`-guarded `Revert Import`, preserving clearance from the bottom-right `AbyssalIngestionDock`.
    - `ItemDetailPane.tsx`: Inline quarantine banner with one-click graduation and batch revert confirmation modal.
    - `ConfigSettingsView.tsx`: System preferences for retention window (30m/60m/90m/manual) and auto-graduation rules with dedicated sidebar navigation.
  - **Integration Test Battery (`tests/vault-imported-tracking.test.ts`):** 9 new test cases covering batch stamping, auto-graduation on edit, cross-owner isolation, attachment cascade deletion, and permission gates.
- **ShellGuard Mobile Zero-Knowledge Vault Client Documentation Portal (`/mobile/`):** 6-chapter VitePress guide covering onboarding, system Autofill Co-Presence Gate, Credential Provider (Passkeys), offline-first SQLCipher 4.6.1, `.sgvault.bak` backup ingestion, and Google Play Data Safety Fast-Card (`docs/privacy.md`).

### Fixed
- **VitePress Mobile Navigation & Responsive Containment:** Resolved mobile hamburger menu containing-block trap (`backdrop-filter` retargeted from `.VPNav` to `.VPNavBar`), consolidated Mobile nav items into a grouped dropdown, and added touch-momentum horizontal scroll containment for Mermaid diagrams and comparison tables.
- **Forensic Audit Documentation Parity:** Synchronized `docs/deployment/forensic-auditing.md` and `docs/reference/blueprint-schema.md` with exact `audit_logs` and Migration 0010 schema ground truth.

## [0.0.2.7] - 2026-10-20 (Build 29)

### Added
- **Habitat Full-Archive Mobility Engine (Task 49):** Streaming zero-knowledge ZIP generator bounded to $O(\text{largest single file})$ memory footprint using Web Streams and `client-zip` async generators, preventing browser RAM exhaustion. Includes ClawKey challenge verification and deterministic, collision-proof path formatting (`attachments/<pod>/<item_title>__[<id_short>]/<file_name>`).
- **Two-Stage Ingestion Pipeline (Task 50):** Built universal archive sniffer (`sniffHabitatArchive`) and Abyssal Dropzone in `ImportExportView.tsx`. Stage 1 delivers instantaneous `<2s` primary records extraction and atomic database commitment via `POST /api/vault/bulk-import`.
- **Abyssal Ingestion Dock (Task 50):** Floating background queue processor in `VaultShell.tsx` for massive attachment restores, featuring real-time UI tracking, expand/collapse inspection, queue pause, resume, cancel-all, and per-item retry ergonomics.
- **Reactive In-Flight State Chips (Task 50):** Bioluminescent progress indicators (`📎 Uploading 45%...` -> `📎 Verified`) across item detail and list views that update reactively without requiring a page reload. Added `beforeunload` protection against data loss during active uploads.
- **Auditor Battery Additions (Classes L2 & L6):** Automated build gates in `tests/build-gates.test.ts` verifying database schema tables match active migrations (L2) and asserting storage limit parity (500MB per-file, 1000MB grotto quota) between code and docs (L6).

### Fixed
- **Container Inotify EMFILE Exhaustion:** Configured `server.watch.usePolling: true` (with 1,000ms stat poll interval and binary/git directory exclusions) in `vite.config.ts`, eliminating `EMFILE: too many open files` crashes under container inotify instance limits.
- **Deterministic Path Sanitization:** Preserved spaces in `sanitizePathComponent` while normalizing cleanTitle spaces to underscores in `buildHabitatAttachmentRelativePath` to ensure 100% path safety and predictability.

## [0.0.2.6] - 2026-10-18

### Added
- **WebCrypto Fallback Vector Parity (Task 47):** Unskipped `tests/unit/webCryptoFallback.test.ts` (skipped since v0.0.1.2) and verified pure-TypeScript cryptographic engine against published standards vectors: FIPS 180-4 SHA-256, RFC 2104 HMAC-SHA256, RFC 5869 HKDF-SHA256, and NIST SP 800-38D AES-256-GCM. Confirmed byte-identical parity with Node.js native `crypto`.
- **Mechanized Constant-Time Comparison Sweep (Task 47):** Introduced `constantTimeCompare(a, b)` utility in `src/server/utils/crypto.ts` utilizing `crypto.timingSafeEqual` with dummy comparison buffering on length mismatch. Refactored `auth.ts`, `admin.ts`, and `auth.ts` middleware to eliminate raw `===` and timing leaks on sensitive tokens and passwords. Added an automated AST/regex CI gate in `tests/build-gates.test.ts` scanning for raw equality checks on secrets.
- **The Auditor's Claim Battery (Task 48):** Added executable Docs-as-Code assertions in `tests/build-gates.test.ts` verifying that documentation 100% bows to code truth across rate limiter counts (L1), key prefixes (L3), permission masks (L4), and AAD namespaces (L5).
- **Threat Model Addendum (Task 48):** Updated `SECURITY.md` and `docs/architecture/threat-model.md` documenting runtime operational realities: in-process rate limiting container reset behavior, per-key LRU cache eviction with database fallback, and credential redaction-regex coverage. Documented the honest functional LAN side-channel boundary in `project/encryption-layers-spec.md` §5.

## [0.0.2.5] - 2026-10-17

### Added
- **Attachment Relational Cascade (Sub-Stage 25.1):** Expanded the `DELETE /api/attachments/:id` endpoint to cleanly and transactionally remove the deleted attachment's ID from its parent item's (`vault_pearls`, `vault_secure_notes`, `vault_ssh_keys`) `attachments` JSON array.
- **Runtime Sweeper & Pre-Flight Quota Validation (Sub-Stage 25.1):** Exposed `POST /api/attachments/quarantine/sweep` for on-demand isolation of unparented attachments without needing a reboot. Exposed `GET /api/attachments/quota` pre-flight endpoint returning `{ used_bytes, quota_bytes, remaining_bytes }` capacity stats based on `GROTTO_QUOTA_MB` limits.
- **Attachment Item Integrity:** Completed Migration 0009 `0009_attachment_integrity` aligning the database schema strictly with the Bitwarden Item Integrity Model. Attachments are now strictly enforced as child components of primary vault items (Passwords, Cards, Identities, Notes, SSH Keys) and require explicit `parent_id` and `parent_type` fields upon creation. Standalone attachment creation is forbidden and returns 400 Bad Request.
- **Attachment Orphan Quarantine:** Built `quarantineOrphanAttachments()` engine that runs at boot, sweeping any legacy unparented or orphaned attachments into safe quarantine (`is_quarantined = 1`). Quarantined attachments are hidden from API lists and UI downloads but never deleted to prevent accidental data loss. Logs `ATTACHMENT_QUARANTINED` to `audit.sqlite`.
- **Note Validation Invariants:** Secure Note endpoints now structurally reject payloads containing standard credential fields (such as `secret`), guaranteeing Notes remain purely document/markdown ledgers.
- **Root AGENTS.md Governance Contract:** Established canonical repository root `AGENTS.md` articulating project meaning, top-level invariables, immutable operating rules, core patterns, navigation, and skill bindings.

### Changed
- **Dashboard Type Truth:** Polished the Vault Dashboard to strictly reflect the Item Integrity Model. The Add-Item `+` dropdown menu removed the `attachment` item, and all primary lists (`ItemListPane`, `VaultShell`) are now deterministically sorted by type: Passwords -> Credit Cards -> Identities -> Secure Notes -> SSH Keys.

## [0.0.2.4] - 2026-09-23

### Added
- **Phase 22: Reef Polish Pass — Unified Search & Control Ergonomics (Tasks 43 & 44)**:
  - **Robust Unified Vault Search Engine (`src/lib/vaultSearch.ts`)**: Pure client-side zero-knowledge search matching across already-decrypted in-memory items (`vaultItems`): item titles, usernames, primary URLs, secondary URIs, login notes, decrypted Secure Note markdown content, custom field names and values (across text, hidden, checkbox, and linked types), attachment filenames, and assigned tag names.
  - **Zero-Knowledge Lock Purge**: Search terms and result state execute in browser RAM only (never sent across the network) and automatically purge when `isLocked` flips to `true` or upon logout.
  - **Search Surface Consolidation**: Pruned 358 lines of redundant search markup and state by removing the top-right search bar and dropdown from `Header.tsx` and the top search bar from `Sidebar.tsx`.
  - **Ergonomic Pod-Scoped Search**: Retained the dedicated "Search Pods..." input in `SidebarFolderTree.tsx` for high-speed local filtering of large pod hierarchies directly where the user looks.
  - **Eye-beside-Copy Ergonomics Verified**: Verified unmask toggle (Eye/EyeOff) remains strictly positioned immediately to the left of Copy across all masked rows (password, SSH private key, hidden custom fields) with full `••••••••••••••••` masking invariants.
  - **Unit Test Suite (`tests/unit/vaultSearch.test.ts`)**: 10 dedicated unit tests covering multi-field querying, case-insensitivity, secondary URIs, decrypted notes, custom fields, attachment filenames, tags, and malformed JSON resilience.

## [0.0.2.3] - 2026-09-22

### Added
- **Phase 21 Sub-Phase: Bitwarden Ingestion Parity, Item Password History & Dual Export Suite (Sub-Phases 21.1, 21.2, 21.3)**:
  - **Universal Bitwarden Ingestion Pipeline (`src/lib/bitwarden.ts`)**: Supports both unencrypted Bitwarden JSON and CSV exports; normalizes folders to pods (`normalizePod`); translates custom fields (text, hidden, checkbox, linked); serializes compound SSH keypairs; sniffs encrypted Bitwarden exports to provide clear user guidance to export unencrypted or use CLI.
  - **Dynamic RFC 6238 TOTP Engine (`src/lib/totpUtils.ts`)**: Pure-TS parser, formatter (`otpauth://`), and live generator supporting SHA1/SHA256/SHA512 algorithms, 6 or 8 digits, and custom refresh intervals (15s, 30s, 60s); tested against published RFC 6238 test vectors; synchronizes dynamic TOTP interoperability in `compatibility_layer.md`.
  - **Item Password Generation History**: Client-side password revision tracking on every generator trigger; migration `0007_composite_item_features.{up,down}.sql` adds `uris` and `password_history` columns to `vault_pearls`. `password_history` is client-side encrypted under Layer 1 ShellCryption (`vault_pearls_history:{id}` AAD) and `uris` is encrypted under Layer 2 metadata encryption (`MetadataGuard`); history drawer in item form and detail panes with instant restore button.
  - **Multi-URI Row Support**: Support for multiple login URIs per item with domain extraction, launch action buttons, and Layer 2 metadata encryption.
  - **Dual Export Suite (`src/lib/vaultExport.ts`)**: Zero-knowledge AES-256-GCM encrypted backup envelopes (`v: 1`) sealed with ClawKey (HKDF-SHA256) or custom user passphrase (PBKDF2-SHA256, 100,000 iterations), enforcing CSPRNG without fallback; RFC 4180 CSV spreadsheet export with toggleable password sanitization audit controls.
  - **Modernized Settings UI (`ImportExportView.tsx`)**: Safe format sniffer routing Bitwarden JSON/CSV, ShellGuard encrypted backups, sgtotp.bak, and plain JSON; encrypted backup decryption modal; rich batch import preview modal with record counts and badge breakdown.
  - **Test Coverage**: Dedicated test suites across `tests/unit/bitwarden-import.test.ts`, `tests/unit/vault-export.test.ts`, and `tests/unit/totpUtils.test.ts` (bringing total suites to 24).
- **Phase 21: Bulk Import Endpoint & Batch Operations (Tasks 41 & 42)**:
  - **High-Throughput Bulk Import Engine (`POST /api/vault/bulk-import`)**: Atomic transaction ingestion supporting up to 1000 items per request, scoped 10MB JSON body parser, per-record Zod schema validation (`VaultSchemas.bulkImportItem.safeParse`), and HTTP 207 Multi-Status partial failure handling (`{ inserted: string[], errors: [{ index, reason }] }`). Full success returns `201 Created` with ID array.
  - **Batch Deletion (`DELETE /api/vault/bulk`)**: Atomically deletes multiple pearls in a single query with cascading attachment deletion, ownership scoping, and audit logging.
  - **Reef Modernist Batch Selection UI**: Tri-state header selection checkbox (`none`, `some`, `all`), individual item checkboxes in list pane, and floating action bar in `VaultShell.tsx` guarded by `!isLocked`.
  - **Batch Operations**: Bulk move to pod (with metadata field preservation — tags are never cleared), bulk tag assignment (appending new tags without clobbering existing), and batch delete with accessible custom modal confirmation dialog (`ConfirmDialog`).
  - **Import Partial Failure Reporting**: `ImportExportView.tsx` surfaces granular error resolution chips for 207 Multi-Status responses displaying line number and rejection cause.
  - **Test Suite**: Dedicated integration test suite `tests/vault-bulk-import.test.ts` (11 tests) verifying 100 items / 2 malformed / 98 inserted 207 Multi-Status, cascading attachment deletes, and owner isolation.
- **Phase 21 Sub-Phase 21.4: Post-Verification Hardening & UI Seams**:
  - **Note Attachments Parity (Migration 0008)**: Applied `0008_note_attachments.{up,down}.sql` adding `attachments TEXT DEFAULT '[]'` column to `vault_secure_notes`. Secure Notes now share 100% attachment feature parity with Vault Pearls under the Reference Model.
  - **Cascade Deletion Parity (`DELETE /api/notes/:id`)**: Deleting a secure note now discovers and cascade-deletes all linked binary attachment records in `vault_secure_attachments`, mirroring pearl deletion and maintaining grotto quota accuracy.
  - **Ghost Pod Purging & Lifecycle Cleanup**: Background cleanup routines purge orphaned files and expired share pods without leaving phantom records.
  - **Detail Pane Sticky Selection & State Preservation**: Item Details pane preserves active selection (`selectedType`, `selectedId`) on item edit and save, eliminating jarring list-reset jumps.
  - **UI Label Clarification**: Explicitly clarified attachment upload limits in `ItemFormModal.tsx` to read `Attachments (max 500MB per attachment)`.
  - **Tiered Verification Canvases**: Established formal verification templates (`.agents/templates/verification/`) with simple, standard, and complex tiers to institutionalize human live-testing handshakes.
  - **Test Suite Expansion**: Added `tests/uiSeams.test.ts` (25 unit tests) and `tests/vaultDelete.test.ts` (7 integration tests), bringing total coverage to 26 test suites and 313 passing tests.
- **CaraBase Woodcut Vector Mascot Alignment (`feat/brand-assets-refresh`)**: Redesigned 1:1 thumbnail (`shellguard-thumbnail.png`) and 16:9 presentation logo card (`shellguard-logo.png`) in CaraBase woodcut vector engraving aesthetic. Mascot crab body turned 180° forward/downward with eyestalks, mouthparts, and front claws clasping the vault safe door with 3D 'S' crest atop stacked server blade nodes.
- **Web Server Favicon Distinction**: Created a server-distinct favicon (`favicon.svg`) featuring a notched carapace crest shield enclosing a multi-grid Web Globe. Center Web Globe themed to the ShellGuard purple/pink palette (`#e4048a` Lobster Fuchsia, `#ec4899` Hot Pink equator, `#ffffff` high-contrast prime meridian, `#c026d3` Royal Purple meridians, `#f472b6` light pink latitudes).
- **Web Application Feature Graphic Banner**: Authored high-res 1024x500 panoramic showcase banner (`shellguard-feature-graphic.png`) with glowing Web Globe carapace shield on left and floating dark glassmorphic credential card on right.
- **Twin Asset Parity**: Synchronized all assets 1:1 across web root (`public/`) and VitePress documentation portal (`docs/public/assets/`).

## [0.0.2.2] - 2026-09-19

### Added
- **Vault Tagging System & Granular Filter Bar** — Multi-dimensional categorization alongside hierarchical pods (Phase 20, Tasks 39/40):
  - Migration `0006_vault_tags` adds `tags TEXT DEFAULT '[]'` column and owner indices across `vault_pearls`, `vault_secure_notes`, and `vault_ssh_keys`.
  - Layer 2 metadata encryption via `MetadataGuard` for all tag payloads stored on disk.
  - API list routes support `?tags=a,b` intersection filtering with forensic audit logging.
  - `TagSelectorInput` with autocomplete chip suggestions, keyboard creation, and inline color palette selection.
  - Unified bioluminescent color engine (`podUtils.ts`) sharing palette between pods and tags with deterministic string hashing and headless-safe storage.
  - Collapsible sidebar tag cloud with active counts and granular multi-tag filter bar with `AND` / `OR` intersection logic.
- **Attachment Storage Ceiling Elevation** — Per-file upload ceiling raised from 50MB to 500MB (`ATTACHMENT_MAX_MB`) and grotto quota from 500MB to 1000MB (`GROTTO_QUOTA_MB`) with Busboy streaming validation and client dropzone alignment (Phase 20 Sub-task).
- **SSH Key Dual-Key Management & Terminal Ergonomics**:
  - Dual-key serialization architecture `{ publicKey, privateKey }` sealed under Layer 1 ShellCryption, with transparent backward compatibility for raw legacy PEM keys (`parseSshKeySecret`).
  - Strict RFC 7468 PKCS#8 private key framing (`-----BEGIN PRIVATE KEY-----` / `-----END PRIVATE KEY-----`) preserving clean multiline formatting for OpenSSH and GUI clients.
  - Dedicated private key code block with unmask toggle immediately left of Copy, plus direct in-browser **Download .pem** file action.
  - OpenSSH public key card featuring algorithm badge, one-click **Copy Public Key**, and instant **Copy `authorized_keys` Command** (`echo "<pub>" >> ~/.ssh/authorized_keys`) for remote terminal paste.
  - Decoupled form modal fields providing independent inputs for private key PEM and public key string, preventing JSON serialization leaks.

### Fixed
- **Vault master-detail header flush:** the item-list (search) header and the Item Details header are pinned to a shared 64px height (`h-16`), so their bottom borders form one continuous line across the dashboard T-junction instead of stepping (left bar rendered ~59px vs right ~64px).
- **Version resolver test de-hardcoded:** `tests/unit/version.test.ts` asserted a literal `'0.0.1.8'`, which silently failed after every version bump (latent failure shipped in v0.0.1.9). The invariant is now package.json ground truth + `X.Y.Z.N` shape only.

## [0.0.2.1] - 2026-09-18
### Added
- **Attachment BLOB storage** — native SQLite BLOB column for encrypted file payloads (migration 0005, in-code idempotent backfill of legacy TEXT rows); base64 storage inflation eliminated (Phase 19, Tasks 37/38)
- **Streaming wire contract** — multipart (Busboy) uploads of already-encrypted bytes; metadata-only list responses; chunked 1MB BLOB downloads via `GET /api/attachments/:id/file`
- **Storage limits, fail-closed** — 50MB per-file ceiling (`ATTACHMENT_MAX_MB`) and 500MB grotto quota per owner (`GROTTO_QUOTA_MB`), both yielding `413` and storing nothing on breach
- **Streaming attachment UI** — real-time upload progress bars with cancel, on-demand streamed decryption (client-side; the server never sees plaintext), and encrypted inline previews for images and PDFs (Blob object URLs)
- **Eye-beside-Copy ergonomics** — Unmask toggle immediately LEFT of Copy on every masked field row (folded forward from Phase 22 Task 44; full-value mask invariant intact)

### Changed
- Attachment PUT is metadata-only — file replacement re-uploads; the scoped 32mb JSON body parser is retired with the base64 wire contract it served

## [0.0.2.0] - 2026-09-17
### Added
- In-browser SSH keypair generation (WebCrypto Ed25519 / RSA-4096) with ssh-keygen-verified output, public-key copy + PKCS#8 private download; private keys sealed client-side (Phase 18, Tasks 35/36)
- SSH private-key input in the item form (previously API/drag-drop only) + public-key display in the detail pane; extra fields extended to SSH keys
- Pod-tally decoupling locked by tests (attachments never inflate folder badges)
- Mermaid diagram rendering: VitePress plugin + GitHub-parseable labels; navigation-link integrity suite

### Changed
- README reorganized to the TOTP discipline (grouped features, merged encryption sections, collapsible references)
- Roadmap queue chain includes Phase 24; cryptologist's lens sealed into long-term memory

## [0.0.1.10] - 2026-09-16

### Changed
- **The Auditable Corpus** — 34-commit documentation-and-governance arc with zero runtime changes: genome chronology restored (spine `Stage N = Phase N−1`, TOTP decimal-interlude pattern, 26/26 roadmap links), ROADMAP reorganized top-down chronological (frontmatter `current_position`, inline hotfix interlude, Completed Releases 15→16→17), and the docs/ portal truth-synced to migration 0004.
- **The ClawStack Canon** — ClawKey / ShellCryption / LobsterKeys written into ARCHITECTURE (§ The ClawKey Method) and the UI (14 user-facing strings renamed ShellKey™ → ClawKey™); web and Android now say the same word.
- **Bidirectional docs↔code audit** — 8 docs-lies corrected against verified code (PRAGMA rekey, limiter counts, identity-file shape, phantom customFields.ts, tlsManager.ts, shipped crypto exports, the fifth `canMove` mask, `_custom` AAD namespaces); privacy policy corrected (`db.sqlite`/`audit.sqlite`, base62 alphabet, user-UUID HKDF salt).
- **Phase 24 queued** — Cryptographic Audit Hardening & Third-Party Auditability (Tasks 47/48, provisional v0.0.2.6/Build 26): fallback vector parity, constant-time sweep, the claim battery as a CI gate, and the auditor's threat-model addendum. Documentation Impact blockquotes embedded in every queued phase (18–24).
- **Decision Log adopted** — `.clinerules/memory-bank/decision-log.md` (episodic navigation record, 20-entry window); the lens entered the bank declaratively (Third-party-auditable standard in projectBrief, Auditability Invariants in systemPatterns).

## [0.0.1.9] - 2026-09-13

### Changed
- **Lobster Keys Card UI — CaraBase 1:1 Key Row:** the card's key display row now matches CaraBase exactly (masked by default with the verbatim `maskKey()` algorithm — first 6 + •••••••••••• + last 4 — Eye/EyeOff toggle, Copy with 2s Copied feedback). The row operates over the SHA-256 fingerprint (hash ledger intact — the plaintext key appears exactly once, in the wizard). Tab heading/subtitle and delete-confirmation wording aligned to CaraBase verbatim.
- **Root Documentation Systemic Alignment:** Reconciled `ARCHITECTURE.md`, `BLUEPRINT.md`, `SECURITY.md`, `README.md`, `CONTRIBUTING.md`, `ROADMAP.md`, `ADMIN.md`, and `docs/superlobster/management.md` to reflect runtime schema truth (`agent_keys`, `lobsters`, `(owner_uuid, key)`, `custom_fields`), 14 Vitest suites (204 unit tests), Bitwarden-style Custom Fields, Native LAN TLS, pure-TS WebCrypto fallback engine, `sgtotp.bak` Android backup imports, and Zero-Waste Release Automation.
- **Dead Link Remediation:** Replaced legacy/broken references to `CRUSTSECURITY.md` and relative `CRUSTAGENT.md` across root documentation with canonical links to `docs/`, `docs/privacy.md`, `.agents/`, and `src/CRUSTAGENT.md`.
- **Dynamic Application Version Resolver:** Introduced `src/server/utils/version.ts` (`getAppVersion()`) dynamically resolving from `package.json` with multi-tier fallback, replacing fragile environment variable reads in `src/server/routes/admin.ts`, `src/server/utils/backupManager.ts`, and `server.ts` to ensure consistent `v0.0.1.8` presentation in the SuperLobster Admin Panel.
- **Package Lockfile Parity:** Synchronized top-level package version in `package-lock.json` to `0.0.1.8`.

### Added
- **ShellCryption Client-Side Encryption Oracle (`project/shellcryption-spec.md`):** 10th spec oracle — HKDF derivation (ikm=`hu-` key, salt=userUuid, info=`clawchives-shellcryption-v1`), envelope format, AAD namespace registry, decrypt passthrough ladder, engine selector, and the zero-knowledge invariants. Resolves the last dangling reference in the genome.
- **Phase 17 Implemented — Key Ledger Hardening & Pod Purity (Tasks 33/34) [SECURITY]:** `lb-` agent keys are now stored as SHA-256 hashes only — the plaintext `api_key` column is retired via migration 0004 + in-place backfill (legacy keys keep authenticating; live agent tokens re-pointed from raw-key owner_uuid to agent row id; ledger VACUUMed so no plaintext ghost pages remain). Mint returns plaintext exactly once; every list response carries only the fingerprint; the key card shows the `HASHED` fingerprint. The hardcoded `DEFAULT 'Personal'` is purged from all four category columns and the `category || 'Personal'` fallback removed from vault/notes/sshKeys/attachments — uncategorized items persist as `""`. Proven by `tests/agent-key-hash.test.ts` (6 tests: DB byte-scan, raw exchange, sentinel, revoke, uncategorized, legacy-backfill unit oracle) — all suites green.
- **Version Resolver Unit Tests:** Added `tests/unit/version.test.ts` asserting semver compliance and package ground-truth matching.

## [0.0.1.8] - 2026-09-04

### Added
- **Full Documentation Bridge Parity & Missing Index Hubs:** Built and integrated missing top-level index pages across the canonical documentation portal:
  - `docs/vault-features/index.md`: Hub for zero-knowledge vault features, Grotto pod hierarchy, Bitwarden-style custom fields, file attachments, generator, and import/export.
  - `docs/deployment/index.md`: Hub for self-hosting infrastructure, unified container runtime, production environment variables matrix, and health check monitoring.
  - `docs/reference/index.md`: Hub for database schemas, design tokens, terminology glossary, mobile companion, and legal compliance.
- **Bitwarden-Style Custom Fields Documentation:** Documented in `docs/vault-features/the-grotto.md` covering all 4 field types (`Text`, `Hidden`, `Checkbox`, `Linked`) and client-side ShellCryption AAD namespaces (`vault_pearls_custom:{id}`).
- **Native LAN TLS & WebCrypto Fallback Documentation:** Documented in `docs/deployment/reverse-proxy.md` and `docs/deployment/unraid.md` covering persistent self-signed EC P-256 certificate generation (`TLS_ENABLED=true`) and pure TypeScript WebCrypto fallback for insecure HTTP LAN IPs.
- **ShellGuard-TOTP Android Backup Import Documentation:** Documented in `docs/vault-features/import-export.md` covering client-side format sniffing, interactive passphrase prompt, HKDF-SHA256/AES-GCM-256 decryption, AAD verification, and pod normalization.
- **ShellGuard-TOTP Native Companion Documentation Suite:** Published comprehensive documentation portal for the Android 2FA companion under `docs/companion/`:
  - `docs/companion/index.md`: System topology, One-Way Mirror Sync architecture, Mermaid dataflow, and key capabilities.
  - `docs/companion/security.md`: Android KeyStore (TEE / StrongBox Keymaster), `BiometricPrompt` zero-exposure biometrics, `FLAG_SECURE` window screenshot protection, and in-memory cryptographic zeroization.
  - `docs/companion/sync-and-backups.md`: Encrypted `.sgtotp.bak` (`shellguard-totp-backup-v1`) wire format, HKDF-SHA256, AES-GCM-256 with AAD verification, and client-side web vault import walkthrough.
  - `docs/companion/totp-engine.md`: RFC 6238 mathematical computation model (HMAC-SHA1/256/512), RFC 4648 Base32 sanitization, `otpauth://` URI parameter decoding, and CameraX + ML Kit real-time barcode scanning.
- **VitePress Portal Integration:** Added top-level `Mobile Companion` navigation item and sidebar group to `docs/.vitepress/config.ts`, added companion card to `docs/index.md`, and cross-linked privacy disclosures.
- **Official Privacy Policy & Google Play Store Compliance:** Established canonical `docs/privacy.md` with explicit regulatory and technical disclosures (zero data collection, zero telemetry, local in-memory CameraX QR scanning, hardware Keystore biometric isolation, Storage Access Framework backups, and `FLAG_SECURE` window protection).
- **Dedicated ShellGuard-TOTP Android Companion Specification:** Added Section 5 in the privacy policy with a direct deep-link anchor (`#shellguard-totp-android-companion`) and a Google Play Data Safety Fast-Card table for app store submission.
- **VitePress & UI Navigation Touchpoints:** Integrated Privacy Policy into VitePress Reference sidebar, route mapping (`/privacy`), documentation footer, and the web application `LandingView` footer.

### Fixed
- **Genome Coherence Audit:** repointed 50 dangling `project/ROADMAP.md` references to the roadmap system (root sliding window + `ROADMAP-HISTORY.md` archive); corrected key-material alphabet claims (hex → base62) in `ARCHITECTURE.md` and `key-hierarchy-spec.md`; removed stale token-storage wording from `routes-and-contracts.md`; genome README/meta-prompt updated for the 10-oracle, 17-phase state.
- **Database Schema Ground Truth Correction:** Fully reconciled `docs/reference/blueprint-schema.md` with actual migrations and runtime database tables: corrected `lobsters` table name (previously mislabeled `users`), primary keys (`id` vs `uuid`), `agent_keys` table name (previously `lobster_keys`), added `custom_fields` column, added indexes, and documented `audit_logs` in `audit.sqlite`.
- **Health Check Documentation Parity:** Updated `docs/getting-started/quickstart.md` and `docs/deployment/index.md` with the exact JSON payload returned by `GET /api/health` from `server.ts`.

### Changed
- **Test Engine Sequential Stability:** Configured `fileParallelism: false` in `vitest.config.ts` to prevent Express port and SQLite migration lock contention across full-suite test runs.

## [0.0.1.7] - 2026-09-03

### Added
- **`sgtotp.bak` Import Compatibility Layer:** Built `src/lib/sgtotpBackup.ts` supporting full client-side parsing and decryption of ShellGuard-TOTP Android backups. Handles encrypted `shellguard-totp-backup-v1` envelopes (HKDF-SHA256, AES-GCM-256 with AAD `totp_backup:{ownerUuid}` verification and enforced byte-exact SHA-256 integrity checksums), `shellguard-totp-plain-export-v1` plaintext files, and bare JSON arrays.
- **Client-Side Export Key Decryption Modal:** Extended `ImportExportView.tsx` with dynamic format sniffing and an interactive prompt modal for decrypting encrypted `.bak` files without transmitting plaintext keys or seeds to the server.
- **Base32 Normalization & Pod Mapping:** Automatically sanitizes Base32 secret seeds (stripping spaces/hyphens and uppercasing), assigns fresh web UUIDs, and normalizes category pods using `normalizePod()`.
- **Cross-Ecosystem Topology & Links:** Documented the One-Way Mirror Sync architecture in `ARCHITECTURE.md` and `compatibility_layer.md`, and linked directly to [ShellGuard-TOTP Releases](https://github.com/ClawStackStudios/ShellGuard-TOTP/releases) in `README.md`.
- **Identity & Architectural Constraints:** Integrated `AGENTS.md` defining Antigravity/Gemini operational posture, memory bank invariants, and verification loop rules.
- **22 Dedicated Vitest Tests:** Implemented comprehensive unit test suite in `tests/unit/sgtotpBackup.test.ts` verifying cryptographic roundtrips, wrong-key rejection, checksum verification, AAD defense, and parser edge cases.

### Fixed
- **TypeScript Type Invariants:** Resolved compiler errors in `src/lib/sgtotpBackup.ts` and `src/components/Settings/ImportExportView.tsx` by adding `ParsedSgTotpBackup` and propagating `created_at` timestamps on candidate imports.

## [0.0.1.6] - 2026-08-30

### Added
- **Native LAN TLS (self-signed):** `TLS_ENABLED=true` generates a persistent 10-year EC P-256 certificate on first boot (`DATA_DIR/certs/`, `0o600`) with SANs covering localhost + every detected LAN interface — one browser warning, accepted once, valid across restarts. Bring-your-own PEM pair via `TLS_CERT_PATH`/`TLS_KEY_PATH`. HTTPS-only listener (plain HTTP refused when enabled), HSTS activated, Docker healthcheck TLS-aware, graceful fallback to HTTP with a warning if TLS materials fail. New dependency: `selfsigned` (pure JS). Documented in SECURITY.md § Transport Security and QUICKSTART § LAN HTTPS.

## [0.0.1.5] - 2026-08-29

### Added
- **Bitwarden-Style Custom Fields:** Implemented client-side ShellCrypted custom fields supporting all 4 standard field types (`Text`, `Hidden`, `Checkbox`, and dynamic `Linked` properties to username/password/url/notes/totp).
- **Custom Field AES-GCM Zero-Knowledge Namespaces:** Custom fields are encrypted in-memory with separate AAD namespaces (`vault_pearls_custom:{id}`, `vault_secure_notes_custom:{id}`, `vault_ssh_keys_custom:{id}`). Server DB migration `0003_custom_fields.up.sql` stores opaque ciphertext across vault pearls, secure notes, and SSH keys.

### Changed
- **Unified "Add Extra Field" Dropup:** Consolidated the separate custom field action button into the primary "+ Add Extra Field" selection menu with an animated upward dropup menu and click-outside dismissal.
- **Master-Detail ItemFormModal Layout Polish:** Enhanced item create/edit modal with pinned header, pinned action footer, fixed `max-w-3xl` spacious width, and sleek internal element scrolling.

## [0.0.1.4] - 2026-08-29

### Fixed
- **Pure TypeScript WebCrypto Fallback Engine:** Built zero-dependency implementations of SHA-256, HMAC-SHA256, HKDF, and AES-GCM-256 in `src/lib/webCryptoFallback.ts`, transparently polyfilling `crypto.subtle` when accessing ShellGuard over plain HTTP LAN origins (e.g. Unraid LAN IPs) where `window.crypto.subtle` is undefined.
- **Global Drag-and-Drop Shield:** Attached global `window` `dragover` and `drop` `e.preventDefault()` handlers to prevent browsers from accidentally navigating away when files are dropped outside active dropzones.
- **TOTP QR Code Blob Downloads:** Swapped raw `data:` URI link downloads with in-memory Blob streams in `GeneratorToolView.tsx`.

## [0.0.1.3] - 2026-08-29

### Changed
- **Iconography & Favicon:** Integrated official `shellguard-icon.svg` as root `public/favicon.svg`, linked into `index.html`, and updated `shellguard-unraid-template.xml` Icon URL.

### Fixed
- **Documentation Hygiene:** Purged obsolete legacy breaking-change warnings and legacy data-wiping migration text; re-aligned all references in `ROADMAP.md`, `README.md`, `QUICKSTART.md`, `ARCHITECTURE.md`, `CRUSTAGENT.md`, and docs to `v0.0.1`.

## [0.0.1.2] - 2026-08-29

### Fixed
- **Insecure Origin UUID & Entropy Fallback** — Added multi-tier RFC 4122 v4 UUID generator and secure entropy fallback in `src/lib/crypto.ts` for non-secure HTTP browser origins where `window.crypto.randomUUID` is undefined.
- **LAN HTTP Insecure File Downloads** — Replaced raw `data:` URI links with in-memory `Blob` and `URL.createObjectURL(blob)` in `downloadIdentityFile` and `downloadAttachment` to eliminate Chromium insecure-connection download blocks.

## [0.0.1] - 2026-08-29

### Added
- **Bitwarden-Style Master-Detail Vault Dashboard** — Completely overhauled the primary vault interface from monolithic tabs to a responsive, two-pane master-detail layout (`VaultShell`, `ItemListPane`, `ItemDetailPane`, and unified `ItemFormModal`).
- **Reactive ShellKey Lifecycle & Memory Purging** — Integrated automatic item decryption on login/unlock/restore and immediate in-memory credential purging on lock/logout.
- **Vault Lock Hardening & Mutation Denial** — Strict enforcement of `isLocked` guards across all pod management (`handleRenamePod`, `handleDeletePod`, `SidebarFolderTree`, `PodModal`), item mutations (`lockTheClaw`, `updateTheClaw`, item deletion), live search dropdowns, and header `+` add action menus.
- **Unified & State-Aware Navigation (`NavIntent`)** — Explicit `NavIntent` state tracking (`sg_nav_intent` in `sessionManager.ts`), preserving `"landing"` intent across reloads on manual logout ("Claw Out"), and preserving `"dashboard"` intent with quick unlock modal on lock/reload.
- **Zero Hardcoded Default Pods** — Completely user-driven pod model with zero hardcoded defaults (`DEFAULT_ROOT_PODS = []`, `INITIAL_DEFAULT_COLORS = {}`). Pods are only displayed when explicitly created by the user or when assigned to vault items.
- **Desktop Sidebar Collapse / Expand Toggle** — Added desktop sidebar toggle button with `PanelLeftOpen` and `PanelLeftClose` icons in the header.
- **Custom In-Modal Pod Deletion Flow** — Replaced browser native `window.confirm` with an animated, themed in-modal confirmation screen in `PodModal.tsx`.
- **Hierarchical Category Normalization & Cascading** — Normalized pod matching (`normalizePod`) across all mutations and queries, with sub-pod cascade support (`targetPod + "/"`).
- **SuperLobster Instance Administration Plane** — Token-gated `/superlobster` dashboard with strict metadata metrics, cascade lobster deletions, read-only reef diagnostics, and fail-safe SQLite backups with rotation.
- **Encrypted Attachment Reference Architecture** — Standalone ShellCrypted files stored in `vault_secure_attachments` referenced by JSON arrays, complete with drag-and-drop uploads and client-side decrypted streaming downloads.
- **CaraBase-Aligned Modernist Design System** — Integrated BouncyBrand header, custom SVG favicons, live 30s TOTP countdown circles, and unified design token palettes.

### Changed
- **Header Breadcrumb Alignment** — Removed constrained `max-w-7xl` wrapper, aligning breadcrumb navigation flush with the left sidebar boundary.
- **Pod Deletion Cascade** — When a pod is deleted, items inside it are moved to uncategorized (`""`) instead of falling back to `"Personal"`.
- **Dynamic Pod Inputs & Suggestions** — `FolderInputGroup.tsx` now dynamically switches to custom input mode if no pods exist, and offers user-defined pod chips when available.
- **Batched Server Synchronization** — Batch category mutations use `skipScuttle=true` during item iteration with a single final `scuttleVault()` call to eliminate network race conditions.
- **Bitwarden-style Locked Dashboard** — `handleLogout` and session expiry now drop users into a locked dashboard state rather than a blank landing page. Users can seamlessly switch between known accounts or unlock the current one.
- **Initial Load Routing** — Reloading the app while completely logged out now properly selects the first known account and defaults to the locked dashboard view.

### Fixed
- **Pod Deletion & React Tree Desync** — Fixed pod deletion persistence and optimistic local state updates so deleted pods immediately disappear from the tree without server overwrite.
- **Agent Rate Limiter Execution Order** — Corrected middleware execution order in `createAgentKeyRateLimiter` so agent keys are authenticated before rate limits apply.
- **Typecleanliness & Generics** — Added generic typing (`<T>`) to `restAdapter.ts` HTTP helpers and fixed `Buffer` return in `deriveMetadataKey`.
- **State Hydration on Mount** — Fixed unhydrated vault state on initial login with reactive `useEffect` on `shellKey`.


### Added
- Per-row AES-256-GCM metadata encryption (title, username, url, category, notes, file_name)
- Triple-layer encryption model documentation across all project docs
- Security boundary table showing what each actor can access
- ClawKey backup guidance (2+ secure locations, lose key = lose everything)
- AGPL-3.0 license
- Per-row encryption and multi-user architecture ROADMAP items
- `fieldEncryption.ts` — core crypto module (HKDF + AES-256-GCM, native Node crypto)
- `metadataGuard.ts` — column registry + prepareWrite/prepareRead helpers
- `metadata-encryption.test.ts` — 13 tests in 3 groups (unit, API, backward-compat)
- Batch encrypt/decrypt scripts for legacy data migration
- Migration 0002 (no-op version tracker)

### Changed
- Port migration: 4545→5353, 4646→5454 across all config, Docker, tests, docs
- All vault routes (vault, notes, sshKeys, attachments) now async with metadata encrypt/decrypt
- `DB_ENCRYPTION_KEY` now governs both SQLCipher AND per-row metadata encryption
- README, SECURITY, ARCHITECTURE, BLUEPRINT, QUICKSTART updated for triple-layer model
- npm audit vulnerabilities fixed

### Fixed
- Integration fixes: test wiring, schema validation, import paths
- Test isolation: per-suite DATA_DIR and PORT allocation

[Unreleased]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.6...HEAD
[0.0.2.6]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.5...v0.0.2.6
[0.0.2.5]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.4...v0.0.2.5
[0.0.2.4]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.3...v0.0.2.4
[0.0.2.3]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.2...v0.0.2.3
[0.0.2.2]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.1...v0.0.2.2
[0.0.2.1]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.2.0...v0.0.2.1
[0.0.2.0]: https://github.com/ClawStackStudios/ShellGuard/compare/v0.0.1.9...v0.0.2.0

