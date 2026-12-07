# 🛡️ Security Policy — ShellGuard

[![Security](https://img.shields.io/badge/Security-Zero_Knowledge_Vault-red?style=for-the-badge)](#)
[![Reporting](https://img.shields.io/badge/Reporting-Responsible_Disclosure-orange?style=for-the-badge)](#)

> A secrets vault is a juicier target than a bookmark manager. This document describes the security model as it actually is — including what the server *can't* protect you from.

---

## 📋 Table of Contents

<details>
<summary>Click to expand</summary>

- [Supported Versions](#-supported-versions)
- [Security Model Overview](#-security-model-overview)
- [Key Types](#-key-types)
- [Security Practices](#-security-practices)
- [Encryption Keys & Database Encryption](#-encryption-keys--database-encryption)
- [OWASP Coverage Checklist](#-owasp-coverage-checklist)
- [Attack Scenarios & Mitigations](#-attack-scenarios--mitigations)
- [Transport Security & the Plain-HTTP Tradeoff](#-transport-security--the-plain-http-tradeoff)
- [Reporting a Vulnerability](#-reporting-a-vulnerability)
- [Self-Hosted Hardening Checklist](#️-self-hosted-hardening-checklist)

</details>

---

## 📦 Supported Versions

Security updates and critical patches are actively provided for the following releases:

| Version | Supported | Security Notes |
|:---|:---|:---|
| `v0.0.3.x (Build 32–34+)` | ✅ Supported | Active release branch (`v0.0.3.2` Build 34 — Modular Identity Separation & Bitwarden Parser Hardening) |
| `v0.0.2.x (Build 26–31)` | ⚠️ Maintenance Only | Upgrade to latest `v0.0.3.x` recommended |
| `< v0.0.2.0` | ❌ End of Life | Legacy pre-migration builds; no patches |

---

## 🔑 Security Model Overview

ShellGuard stacks **three independent layers of encryption**, and only two of them involve the server:

```
┌──────────────────────────────────────────────────────────────┐
│  LAYER 1 — ShellCryption©™ (zero-knowledge, always on)       │
│                                                              │
│    HKDF-SHA-256(hu- key, salt = uuid) → AES-GCM-256 key      │
│    • Derived in YOUR BROWSER, lives in memory for a session  │
│    • Encrypts secret fields client-side:                     │
│      secret, totp_secret, content, key_value, file_data      │
│    • Server stores only {v, alg:"AES-GCM-256", iv, ct, aad}  │
│    • AAD binds table:recordId → blobs can't be shuffled      │
│    • The server CANNOT decrypt your secrets. Ever.           │
│                                                              │
│  LAYER 2 — Per-Row Metadata Encryption (server-side)         │
│                                                              │
│    HKDF-SHA-256(DB_ENCRYPTION_KEY) → AES-256-GCM key         │
│    • Encrypts metadata columns in-place: title, username,    │
│      url, category, notes, file_name                         │
│    • Stored as {v:1, alg:"SG-META", iv, ct} in same columns  │
│    • Backward-compatible: legacy plaintext passes through    │
│    • When DB_ENCRYPTION_KEY is unset → no-op passthrough     │
│    • Agents see decrypted metadata but NEVER see secrets     │
│                                                              │
│  LAYER 3 — SQLCipher at rest (optional defense-in-depth)     │
│                                                              │
│    DB_ENCRYPTION_KEY → whole-file AES-256                    │
│    • Encrypts the entire SQLite database file                │
│    • Strongly recommended for production                     │
│    • Unset ⇒ server WARNS but NEVER BLOCKS — your choice     │
└──────────────────────────────────────────────────────────────┘
```

Identity itself is key-based — there are no passwords or accounts on a remote server.

```
┌──────────────────────────────────────────────────────────┐
│  Identity Key File: shellguard_identity_<username>.json  │
│                                                          │
│  {                                                       │
│    "username":    "your-username",                       │
│    "displayName": "Your Name",                           │
│    "uuid":        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", │
│    "token":       "hu-[64 base62 chars]",                 │
│    "createdAt":   "2026-09-16T00:00:00.000Z"              │
│  }                                                       │
│                                                          │
│  ⚠️  This file IS your password AND your decryption key. │
│  ⚠️  Losing it = permanent lockout of your pearls.       │
│  ⚠️  Never share it. Never commit it to version control. │
└──────────────────────────────────────────────────────────┘
```

### Key Types

| Prefix | Type | Scope | Storage |
|---|---|---|---|
| `hu-` | **ClawKey** (Human Identity Key) | One-Field login lookup; **seeds BOTH authentication AND ShellCryption** — the single most critical piece of data in your vault | Server DB (`key_hash` UNIQUE index, hash only) |
| `lb-` | **LobsterKey** (Agent Key) | Scoped automated access | Server DB (`agent_keys`, **hash-only ledger** — SHA-256 hash + fingerprint only; plaintext returned exactly once at mint; revocable) |
| `api-` | REST Session Token | API session access, TTL-bound | Server DB (`api_tokens`), short-lived |

> [!CAUTION]
> **Your `hu-` key is your identity AND your encryption key. Losing it means ALL encrypted data is permanently unrecoverable.** There is no password reset, no recovery flow, no backdoor. This is by design — zero-knowledge means zero recovery.
>
> **Back up your `hu-` key to at least 2 secure, accessible locations:**
> - Encrypted USB drive stored in a physical safe
> - Printed paper copy in a secure location
> - Your personal password manager (NOT on the server)
>
> Treat it like the master password to your entire digital life — because that's exactly what it is.

> [!TIP]
> ### What Changed in v0.0.1.9 — Key Ledger Hardening (the LobsterKey ledger)

Before v0.0.1.9, `lb-` LobsterKeys were stored **in plaintext** in `agent_keys.api_key` while every spec claimed hashes-only — a docs-vs-runtime contradiction closed by Phase 17. What the ledger looks like now, and why each property exists:

- **Hash-only storage.** Migration `0004_key_ledger` adds `agent_keys.key_hash` + `key_fingerprint` (first 12 chars of the hash — what key cards display; never key material). Every legacy plaintext key was SHA-256 hashed in place by an in-code backfill (`src/server/database/keyLedger.ts` — SQLite has no crypto, so the migration cannot do it in SQL), after which the plaintext column was **retired**. A raw dump of `db.sqlite` contains no `lb-` material.
- **Live keys keep working.** The in-place hash means pre-migration agent keys authenticate without re-minting.
- **Minted exactly once.** A newly minted LobsterKey's plaintext is returned in the mint response and never persisted — lose it, re-mint.
- **Constant-time, hash-to-hash.** The auth sentinel compares `timingSafeEqual(stored_hash, presented_hash)`; agent lookup is `WHERE key_hash = ? AND is_active = 1` — a hash lookup. No code path scans for a plaintext key anymore.
- **Session ledger re-pointed.** `api_tokens.owner_uuid` for agent tokens now holds the agent **row id** (rewritten during migration while the plaintext join still existed) — previously it held the raw `lb-` key itself.
- **Byte-level retirement.** The ledger rebuild + VACUUM means freed pages do not carry the old plaintext either — the retirement is done at the byte level, not just the schema level.

Session `api-` tokens remain intentionally raw in `api_tokens` (short-lived, server-minted, TTL-bound — see [BLUEPRINT.md](./BLUEPRINT.md) §2); the admin plane's backup-honesty note refers to those, not to LobsterKeys, which no longer exist in plaintext anywhere.

See [ARCHITECTURE.md § Key System Architecture](./ARCHITECTURE.md) for full technical details on generation entropy, hashing and rotation, and [ARCHITECTURE.md § The ClawKey Method](./ARCHITECTURE.md) for the ClawStack naming canon (ClawKey / ShellCryption / LobsterKeys).

---

## 🔒 Security Practices

<details>
<summary>Client-Side (Session Memory)</summary>

- Raw `hu-` keys are **never sent to the server**. Only the SHA-256 hash crosses the wire, exchanged via `POST /api/auth/token` for a short-lived `api-` bearer.
- The `api-` token lives in `sessionStorage` under the exported constant `sg_api_token` — it evaporates on tab close, logout, or inactivity lock ("Retract").
- The derived AES-GCM ShellCryption key is non-extractable and held only in session memory; closing the tab destroys it.
- Encryption uses per-field random IVs and AAD bound to `table:recordId`, so ciphertexts cannot be transplanted between rows.
- Custom Fields (`custom_fields`) adhere to the same zero-knowledge invariant: client-side AAD binds the custom-fields blob to a `<table>_custom:{recordId}` namespace (e.g. `vault_pearls_custom:{id}`), ensuring tamper-resistant field integrity.
- Item Password Generation History (`password_history`) is client-side encrypted under Layer 1 ShellCryption with dedicated AAD `vault_pearls_history:{id}`, while secondary login URIs (`uris`) are protected under Layer 2 metadata encryption.
- ShellGuard-TOTP Android Companion interop adheres to zero-knowledge parity; companion keys leverage hardware-backed Android KeyStore / StrongBox enclaves, and backup exports (`sgtotp.bak`) are encrypted end-to-end with AES-256-GCM.
- Generator history stays in `sessionStorage`; preferences synced to the server are non-secret only (theme, generator defaults, pods, security timeout).
- Exports of decrypted vault contents require **re-entering the `hu-` key** even mid-session (Settings → Import/Export).

</details>

<details>
<summary>Server-Side (Express & SQLite)</summary>

- **`requireAuth`**: Validates the bearer `api-` token against `api_tokens` (with expiry), injects identity + permission context.
- **`requirePermission(action)`**: Verb-mapped locks (`GET→canRead`, `POST→canWrite`, `PUT→canEdit`, `DELETE→canDelete`) enforced per agent key.
- **`requireHuman`**: Walls off `/api/settings`, `/api/agent-keys` and `/api/auth/profile` so agent keys can never mutate configuration or mint new keys.
- **Ownership scoping**: Every query filters `owner_uuid`. Cross-owner reads return 404 — no existence leak.
- **Constant-time comparison** (`crypto.timingSafeEqual`) for all key-hash checks; agent lookup is a hash lookup (`WHERE key_hash = ?`) — no plaintext key scan exists anywhere (v0.0.1.9 hash-only ledger).
- **Zod validation** (`validateBody`) on every mutating route before SQL executes.
- **Helmet** security headers with a vault-appropriate CSP (no reader-mode connect-src).
- **Parameterized queries only** — `db.prepare(...).run(?, ?)` across every handler. Never string interpolation.
- **Segregated append-only audit reef** (`audit.sqlite`) records every mutation with an extended redaction list (delta #2): titles, urls, usernames, secrets, tokens and ciphertext are never logged. Retention prunes daily (90-day default, 10k row cap).
- SQLite runs WAL journal mode, `synchronous NORMAL`, enforced foreign keys, and `busy_timeout`.
- `NODE_ENV=production` disables stack traces in error responses.
- **Attachment streaming limits (Phase 19 & 20)**: uploads are multipart with the ciphertext streamed as **already-encrypted bytes** — the server never inspects content, only size and linkage. A **500MB per-file ceiling** (`ATTACHMENT_MAX_MB`) aborts mid-stream (`413`) before buffering past the ceiling; a **1000MB (1 GB) grotto quota** per `owner_uuid` (`GROTTO_QUOTA_MB`) rejects uploads that would exceed the total (`413`, nothing stored). List responses carry metadata only — payload BLOBs leave exclusively via the ownership-scoped streamed download route, so a vault listing never leaks bulk ciphertext and downloads never spike Node's RSS.

</details>

<details>
<summary>Docker & Deployment Security</summary>

- Single multi-stage image on **node:20-alpine**; CI (GitHub Actions) is the only image publisher to GHCR.
- The container drops privileges via `su-exec` after remapping `PUID`/`PGID` and `chown`ing `DATA_DIR` — run as non-root on your host's terms.
- Data lives in a bind mount (`./data:/app/data`); database files get `0600` permissions and `077` umask from the connection layer.
- Only port `6464` is exposed; the frontend never talks to the database directly.
- Container `HEALTHCHECK` hits `/api/health` so orchestrators notice a cracked shell.
- `TRUST_PROXY=false` by default — flip it only behind a proxy you control, so rate limiting sees real client IPs.

</details>

---

## 🗝️ Encryption Keys & Database Encryption

ShellGuard supports **AES-256 whole-file encryption at rest** via SQLCipher (`better-sqlite3-multiple-ciphers`) **and per-row metadata encryption** via AES-256-GCM. The single `DB_ENCRYPTION_KEY` governs both layers — set it once, get both protections.

> [!IMPORTANT]
> **Optionality is a feature, not an oversight.**
>
> - Setting `DB_ENCRYPTION_KEY` is **strongly recommended for production** deployments.
> - It is **never required**: without it the server logs a warning at startup and runs normally — we do not block your self-hosted reef because you chose plaintext.
> - Remember what it does and doesn't cover: your secret fields are already ciphertext thanks to ShellCryption; this key additionally scrambles the *metadata* (title, username, url, category, tags, notes, file_name) via per-row AES-256-GCM encryption, and encrypts the entire database file via SQLCipher. That metadata is more revealing about a vault than most people assume.

### Enabling Encryption

Generate a secure key:

```bash
openssl rand -base64 32
```

**Using Docker:** set it in your compose environment:

```yaml
environment:
  - DB_ENCRYPTION_KEY=your-generated-key-here
```

Then restart:

```bash
docker compose up -d --wait
```

**Using npm:**

```bash
export DB_ENCRYPTION_KEY=your-generated-key-here
npm run start:api
```

### Per-Row Metadata Encryption

When `DB_ENCRYPTION_KEY` is set, ShellGuard additionally encrypts metadata columns (title, username, url, category, notes, file_name) with AES-256-GCM at the field level. This means:

- **Without the key**: An attacker who obtains `db.sqlite` sees only SG-META ciphertext in metadata columns AND ShellCryption blobs in secret columns. Nothing is readable.
- **With the key but without the `hu-` key**: Metadata is readable (server needs this for agent access), but secrets remain opaque ShellCryption blobs.
- **Legacy data**: Existing plaintext metadata is transparently readable. It gets encrypted on the next update, or via the batch encrypt script (`scripts/encrypt-existing-metadata.ts`).

### Re-keying & Rotation

The connection layer includes a `PRAGMA rekey` fallback (better-sqlite3-multiple-ciphers exposes rekey directly — not SQLCipher's `sqlcipher_export`):

1. Set (or change) `DB_ENCRYPTION_KEY`
2. Restart the application
3. An unencrypted or differently-keyed database is transparently re-keyed in place

> [!CAUTION]
> **Key Management**: If you lose `DB_ENCRYPTION_KEY`, the file-level metadata becomes inaccessible — treat the key like a second identity file. Store it separately from your backups (password manager / secrets vault), never in the same directory as `data/`, and never committed to version control. Note that a value placed in `docker-compose.yml` is visible via `docker inspect`; use Docker Secrets on shared systems.

---

## 🦞 SuperLobster Panel (Admin Plane)

The instance admin plane at `/superlobster` (URL-only entry — no UI links anywhere). **Completely disabled unless `ADMIN_TOKEN` is set** (503 on all admin routes). Full threat model and procedures in [ADMIN.md](./ADMIN.md).

**Auth model**: `ADMIN_TOKEN` exchanged for a volatile in-memory session cookie (`sg_admin_session`, httpOnly, `SameSite=Strict`, 20-min sliding expiry) — fully isolated from user Bearer tokens. Dedicated stricter rate limiter on token auth (5 attempts / 10 min, failures only).

**Secrets-aware hardening** (why this is NOT a Vaultwarden-style full-config panel):

| Property | Rationale |
|---|---|
| **Strict metadata only** | The user list exposes identity, counts, and timestamps — never item titles, categories, URLs, or file names. In a secrets vault, a title like "My Bank" is itself security intelligence. |
| **Whitelist-only settings** | Crypto configuration (`DB_ENCRYPTION_KEY`, `ADMIN_TOKEN`, TTLs) is env-owned. A web-panel key editor would be a data-loss path. |
| **No backup download** | A ShellGuard `db.sqlite` contains **plaintext session tokens and Lobster Keys** (unlike Vaultwarden's E2E-encrypted ciphers). An HTTP backup-download channel would be a credential-exfiltration affordance. Backups are server-side writes only. |
| **No HTTP restore** | Restores are offline file swaps at shell trust tier (Vaultwarden's own practice). `audit.sqlite` is never swapped — the append-only forensic reef survives any restore. |
| **Attributable admin actions** | Every admin mutation is audit-logged under the `SUPERLOBSTER` sentinel actor with IP, UA, target, and outcome. |

**The three secrets**: `ADMIN_TOKEN` opens the panel (never decrypts) · `DB_ENCRYPTION_KEY` opens the database file (the failsafe key) · the per-user `hu-` key decrypts vault secrets (lose it = lose that user's vault, same rule as Vaultwarden's master password).

---

## 📊 OWASP Coverage Checklist

| Threat | Status | Implementation | Details |
|---|---|---|---|
| **SQL Injection** | ✅ Mitigated | Parameterized queries via better-sqlite3 | All access through prepared statements; no string concatenation anywhere |
| **Cross-Site Scripting (XSS)** | ✅ Mitigated | React auto-escaping + helmet CSP | No `innerHTML` sinks; strict content-security policy on top |
| **Cross-Site Request Forgery (CSRF)** | ✅ Mitigated | Bearer-token auth (not cookies) | No auth cookies exist to forge; requests require explicit `Authorization` header |
| **Authentication Bypass** | ✅ Mitigated | SHA-256 key hashes + constant-time compare | Timing-safe verification; raw keys never stored server-side |
| **Authorization Bypass** | ✅ Mitigated | `requirePermission()` + `owner_uuid` scoping | Verb-mapped permissions per route; every query owner-filtered; cross-owner reads return 404 |
| **Rate Limiting** | ✅ Mitigated | Three tiers | Global `apiLimiter` (100 req/min), `authLimiter` (10 attempts/15m default — `AUTH_RATE_LIMIT`-tunable, skips successful logins), per-agent LRU limiter honoring each key's configured rate limit (1–10000) |
| **Denial of Service (Storage/Memory)** | ✅ Mitigated | Pre-stream `Content-Length` validation + bounded quota clamps | Rejects oversized uploads (`> MAX_ATTACHMENT_BYTES` or `> GROTTO_QUOTA_BYTES`) with HTTP 413 before multipart buffering into Node RSS; clamps `ATTACHMENT_MAX_MB` (1–2000MB) and `GROTTO_QUOTA_MB` (1–100000MB) |
| **Container Privilege Escalation** | ✅ Mitigated | Non-root `node` user with independent `PUID`/`PGID` remapping | Validates positive integer IDs in `docker-entrypoint.sh` and maps host UID/GID preventing root execution and file ownership corruption |
| **Audit Trail** | ✅ Mitigated | Segregated append-only `audit.sqlite` | Every mutation logged with extended redaction; daily retention prune; tamper-resistant isolation from live data |

### The Auditor's Addendum (Phase 24)

For forensic and operational clarity, the following runtime realities are explicitly declared:

- **In-process rate limiting**: The application utilizes in-memory rate limiters. A process restart (or container recreation) resets all limits to zero. Multi-instance or clustered deployments share no in-memory state; rate limits apply strictly per-node unless an external layer (like Redis or an L7 proxy) is introduced.
- **Per-key LRU eviction**: The in-memory cache for agent key rate limits has a maximum capacity. If the cache exceeds this capacity, older key entries are evicted via Least Recently Used (LRU) policy. Evicted keys fall back safely to SQLite database lookups upon their next request, ensuring no bypass or crash occurs, though throughput drops marginally.
- **Redaction-regex coverage**: Our audit logging mechanism utilizes strict regex patterns to redact sensitive substrings before they hit the `audit.sqlite` file. Tokens (`api-`), identities (`hu-`), and agent keys (`lb-`) are blanket redacted, replacing the sensitive key material with `[REDACTED]`.
- **PBKDF2 iteration count**: Custom passphrase exports and derivation flows use exactly 600,000 iterations of PBKDF2-HMAC-SHA256, strictly matching the OWASP recommended iteration standard for password hashing.

### Key Leakage Vectors

| Key Type | Storage | Risk | Mitigation |
|---|---|---|---|
| `hu-` keys | Client memory/sessionStorage only | Stolen if browser compromised | Never sent unhashed; cleared on tab close; seeds encryption, so theft ≠ decryption without the session |
| `api-` tokens | Server DB with expiry | Replayable until TTL | Short-lived (default 24h); purged periodically; revocable by killing the session |
| `lb-` keys | Server DB, revocable per-agent | Over-scoped or leaked keys | Granular permissions + expiry + rate limits; instant revoke in Settings → Agent Keys; audited usage |

---

## 💀 Attack Scenarios & Mitigations

These are written specifically for a **vault**: assume the attacker wants your pearls, not just your bookmarks.

#### Scenario 1: "Someone stole my `db.sqlite` file" — WITHOUT `DB_ENCRYPTION_KEY`

**Risk**: Attacker has the data file offline.

**Reality check**: Secret fields are still ShellCryption blobs — `{v, alg:"AES-GCM-256", iv, ct, aad}` JSON that is undecryptable without your `hu-`-derived key, which exists nowhere on the server. However, the attacker gets **metadata in plaintext**: item categories/types, entry URLs, attachment names/mime types, timestamps, usernames-as-metadata, settings. For a vault, that inventory alone tells them which bank you use and when you last rotated.

**Note**: If `DB_ENCRYPTION_KEY` was previously set and then removed, metadata columns that were updated while the key was active will appear as SG-META ciphertext envelopes — only columns that were never touched while the key was active remain plaintext.

**Mitigations**:
- Enable `DB_ENCRYPTION_KEY` — this exact scenario is why it exists (see Scenario 2)
- Treat metadata as sensitive; don't put secrets-in-clear into category/url fields
- Keep `DATA_DIR` off shared network volumes

#### Scenario 2: "Someone stole my `db.sqlite` file" — WITH `DB_ENCRYPTION_KEY`

**Risk**: Attacker has an encrypted file they can't open.

**Reality check**: This is where the triple-layer model shines. Even if the attacker somehow defeats SQLCipher (Layer 3), they face per-row SG-META ciphertext in every metadata column (Layer 2). And even if they defeat both server-side layers, every secret field remains an opaque ShellCryption blob (Layer 1) that requires the `hu-`-derived key which exists only in your browser session. An attacker needs **all three keys** to read anything meaningful.

**Mitigations**:
- Without `DB_ENCRYPTION_KEY` the file is inert; brute-forcing AES-256 is not feasible
- Per-row encryption means even a SQLCipher bypass still yields only ciphertext in metadata columns
- They must now steal the file, `DB_ENCRYPTION_KEY`, AND your `hu-` key — store all three apart
- Rotate the key after any suspected host compromise (re-keying is automatic on restart)
- Back up the encrypted file freely; back up the key separately and encrypted

#### Scenario 3: "Someone stole my `api-` session token"

**Risk**: Attacker can impersonate your session over the API within its TTL.

**Mitigations**:
- Tokens expire via `TOKEN_TTL_DEFAULT` (default 24h; set shorter on hostile networks, e.g. `TOKEN_TTL_DEFAULT=480`)
- Expired tokens are purged periodically; a stolen token dies with its TTL
- Always terminate TLS at your reverse proxy (`ENFORCE_HTTPS=true` if terminating in-process) so tokens aren't sniffable in transit
- Session state also lives in `sessionStorage` — closing the tab is a partial kill switch

#### Scenario 4: "A malicious agent abused its over-scoped Lobster Key"

**Risk**: You gave an agent `canDelete` "just for testing". It (or whoever controls it) exfiltrates readable pearls or wrecks the grotto.

**Mitigations**:
- Grant the **minimum claw strength**: a read-only fetcher needs only `canRead`
- Agent keys cannot touch `/api/settings`, `/api/agent-keys`, or your profile (`requireHuman`) — they can never escalate by minting keys
- Per-key rate limits (1–10000 req/min) cap bulk-exfiltration speed; global limits cap total abuse
- Expiration options (`30d`/`90d`/`1y`) auto-retire stale keys
- Revoke instantly in Settings → Agent Keys; the audit reef shows everything that key ever did (timestamped, secret-free)

#### Scenario 5: "Browser memory or clipboard exposure"

**Risk**: Decrypted pearls exist in page memory and your clipboard — malware, shoulder-surfers, or paste-happy mishaps can grab them.

**Mitigations**:
- Inactivity auto-lock ("Retract") clears session state and discards the CryptoKey after your configured timeout — enable it (5/15/30 minutes)
- Copy actions go through the clipboard manager with hygiene rules; paste once and move on
- Run a supported browser, keep extensions minimal, and never install unknown ones on vault machines
- Decrypted exports require fresh `hu-` re-authentication — a locked UI isn't enough to leak a backup

#### Scenario 6: "My backups leaked"

**Risk**: A `data/` copy (cloud sync, NAS snapshot, old USB stick) escaped your control.

**Mitigations**:
- With `DB_ENCRYPTION_KEY` set, leaked backups reveal no metadata and no secrets
- Without it, secrets remain ShellCryption-protected but metadata leaks (Scenario 1) — encrypt the volume holding backups too
- Never co-locate `DB_ENCRYPTION_KEY` and backups in the same store
- Audit logs are segregated precisely so a leaked `db.sqlite` doesn't hand over behavioral history either — back up both files, secure both equally

---

## 🚨 Reporting a Vulnerability

**Do NOT open a public GitHub issue for security vulnerabilities.**

Instead, report privately:

1. **Email**: Reach out to ClawStack Studios directly at `clawstackstudios@protonmail.com`.
2. **Include**:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if known)
3. **Response time**: We aim to acknowledge within 72 hours.
4. **Credit**: Reporters are acknowledged in release notes (anonymity respected on request).

### Safe Harbor
We consider security research conducted under this policy to be:
- **Authorized** in view of relevant anti-hacking laws (such as CFAA).
- **Exempt** from anti-circumvention provisions of the DMCA.
- **Lawful**, helpful to the overall security of the Internet, and conducted in good faith.

If you make a good faith effort to comply with this policy when discovering and reporting a vulnerability, ClawStack Studios will not initiate legal action against you or request law enforcement to investigate. If third-party legal action is initiated against you, we will take steps to make it known that your research was conducted in compliance with this policy.

---

## 🛡️ Self-Hosted Hardening Checklist

Before exposing ShellGuard to anything beyond localhost:

- [ ] Set **`DB_ENCRYPTION_KEY`** (`openssl rand -base64 32`) — activates both SQLCipher and per-row metadata encryption
- [ ] Set **`TLS_ENABLED=true`** for built-in 10-year EC P-256 self-signed LAN HTTPS (or place behind Nginx/Caddy/Cloudflare Tunnel)
- [ ] Set **`DISABLE_SIGNUPS=true`** after creating Genesis User #1 to restrict identity hatching to single-use SuperLobster invites
- [ ] Verify **`DATA_DIR/instance.key`** and **`DATA_DIR/certs/key.pem`** have strict `0o600` permissions (owner read/write only)
- [ ] Set **`TRUST_PROXY=true`** only behind your reverse proxy (correct IPs for rate limiting)
- [ ] Set **`CORS_ORIGIN`** to your specific origin — not wildcard
- [ ] Restrict port `6565` to localhost/LAN or proxy publicly via TLS
- [ ] Keep **`VITE_SHELLCRYPTION_ENABLED=true`** — never ship a plaintext-at-column vault
- [ ] Set a sane **`TOKEN_TTL_DEFAULT`** for your threat model (shorter than 24h on shared networks)
- [ ] Back up **both** `data/db.sqlite` and `data/audit.sqlite` regularly — and keep the encryption key elsewhere
- [ ] Pin **`PUID`/`PGID`** to a non-root host user (Unraid template defaults: `PUID=99`/`PGID=100`)
- [ ] Review audit logs for unusual agent activity; revoke idle Lobster Keys
- [ ] Store your `hu-` identity key offline in a secure vault
- [ ] **Back up your `hu-` identity key to at least 2 secure locations** — losing it means permanent data loss
- [ ] **Verify per-row encryption is active** by checking startup logs for `[FieldEncryption] AES-256-GCM metadata encryption active`

---

## 🌐 Transport Security & the Plain-HTTP Tradeoff

ShellGuard's cryptographic model is independent of transport: secrets are encrypted **in the browser** before any byte hits the network. But the *transport* still matters, and ShellGuard — unlike Bitwarden/AliasVault — deliberately supports plain HTTP on LAN. Here is the honest threat picture.

### Why we don't hard-require HTTPS

Browsers expose the Web Crypto API (`crypto.subtle`) only in **secure contexts** (HTTPS or `localhost`). Bitwarden and AliasVault refuse HTTP largely because their client crypto *cannot run* without it. ShellGuard ships a pure-TypeScript fallback engine (`webCryptoFallback.ts`, v0.0.1.4) providing byte-equivalent SHA-256/HMAC/HKDF/AES-GCM-256, so the vault remains fully functional on bare LAN IPs (e.g. Unraid) where installing certs is awkward.

The ciphers are equally strong either way. What differs is the transport guarantee:

| Transport | Passive sniffing (keyHash / token theft) | Active MITM (code injection) |
|:----------|:-----------------------------------------|:------------------------------|
| Plain HTTP (trusted LAN/VPN) | ⚠️ Possible — a sniffed `SHA-256(hu-)` is replayable to mint sessions | ⚠️ Possible — served JS can be swapped to steal the `hu-` key at login |
| Native TLS (`TLS_ENABLED=true`) | ✅ Defeated | ✅ Defeated* |
| Reverse proxy (Caddy/Traefik/nginx/Tailscale/CF Tunnel) | ✅ Defeated | ✅ Defeated |

\* *Caveat:* a self-signed cert stops passive attackers outright. A **dedicated** LAN attacker who presents their *own* self-signed cert can still MITM a user who blindly accepts any warning. Verify the fingerprint shown at server startup once, or install the cert into your trust store, if your LAN is hostile.

### Recommended postures

- **VPN access is LAN access.** Tailscale/WireGuard already encrypt the tunnel — plain HTTP over a VPN is not plaintext on any wire you don't own.
- **Public exposure always terminates TLS at a proxy.** ShellGuard behind Caddy/Cloudflare never needs its own cert.
- **Bare-LAN HTTP** is acceptable for trusted home networks — the vault ciphertext remains unreadable even if sniffed; the exposure is session hijack + metadata.
- **Native TLS for the middle ground**: set `TLS_ENABLED=true` and ShellGuard generates a persistent 10-year self-signed cert (SANs: localhost + all LAN IPs) to `DATA_DIR/certs/`. Accept the browser warning once; the fingerprint stays stable across restarts. Bring your own PEM pair via `TLS_CERT_PATH`/`TLS_KEY_PATH` if preferred.

### What plain HTTP never exposes (even if sniffed)

- ❌ Vault secrets — ShellCryption AES-256-GCM ciphertext is opaque on the wire
- ❌ The `hu-` key itself (login sends only `SHA-256(hu-)`)
- ❌ Custom fields, TOTP seeds, SSH keys, attachment contents

### What plain HTTP *can* expose

- ⚠️ The `SHA-256(hu-)` login hash — replayable by an on-path attacker to obtain a session token (agent-equivalent access: organize items, read ciphertext, no decryption)
- ⚠️ `api-` bearer tokens on subsequent requests
- ⚠️ Item metadata (titles, categories) when `DB_ENCRYPTION_KEY` is unset
- ⚠️ The application JavaScript itself — tampering here is the catastrophic path (see MITM row above)

---

## 🔗 Cross-References

- **Zero-knowledge invariant details**: See [ARCHITECTURE.md § Hard Constraints](./ARCHITECTURE.md)
- **Full key system technicalities**: See [ARCHITECTURE.md § Key System Architecture](./ARCHITECTURE.md)
- **Deployment instructions**: See [README.md § Running with Docker](./README.md) and [QUICKSTART.md](./QUICKSTART.md)
- **Contribution security standards**: See [CONTRIBUTING.md](./CONTRIBUTING.md)
- **Privacy Policy & Google Play compliance**: See [docs/privacy.md](./docs/privacy.md)
- **Agent Customizations & Security Rules**: See [.agents/](file:///.agents/)
- **Documentation Hygiene & Security Governance**: See [.agents/rules/docs-hygiene.md](file:///.agents/rules/docs-hygiene.md)
- **Documentation Automation Skill**: See [.agents/skills/doc-automation/SKILL.md](file:///.agents/skills/doc-automation/SKILL.md)
- **Interactive Documentation Portal**: See [docs/](file:///docs/)

---

<div align="center">

**Maintained by CrustAgent©™ — Trust the Shell.**

</div>
