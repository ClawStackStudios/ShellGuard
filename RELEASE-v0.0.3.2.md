# 🦞 ShellGuard — Release v0.0.3.2 (Build 34)
> **"Modular Identity Separation, Web↔Mobile Wire Contract Lock & Bitwarden Import Hardening"** — Canonical 18-Field `Identity` Extraction (`identityFieldUtils.ts`), Dedicated Form & Detail Components, and Zero-Drop Bitwarden JSON/CSV Parser Hardening

```text
███████╗██╗   ██╗███████╗ ██╗     ██╗        ██████╗    ██╗   ██╗   █████╗    ██████╗    ██████╗ 
██╔════╝██║   ██║██╔════╝ ██║     ██║        ██╔═══╝    ██║   ██║  ██╔══██╗  ██╔══██╗    ██╔═══██╗
███████╗███████║ █████╗   ██║     ██║        ██║ ███╗   ██║   ██║  ███████║  ██████╔╝    ██║   ██║
╚════██║██╔══██║██╔══╝   ██║     ██║        ██║  ██║   ██║   ██║  ██╔══██║  ██╔══██╗    ██║   ██║
███████║██║   ██║███████╗ ███████╗███████╗   ╚██████╝   ╚██████╝   ██║  ██║  ██║   ██║   ██████╔╝
╚══════╝╚═╝   ╚═╝╚══════╝ ╚══════╝╚══════╝    ╚═════╝    ╚═════╝   ╚═╝  ╚═╝  ╚═╝   ╚═╝   ╚═════╝ 
                                              ~ **ClawStack Studios©™** ~
```

---

## 🚀 The Core Summary

Welcome to **v0.0.3.2 (Build 34)** of **ShellGuard**! This release locks the **Web ↔ Mobile Identity Wire Contract** ahead of `ShellGuard-Mobile#35` and hardens the **Bitwarden JSON & CSV Ingestion Engine** so every imported and cross-platform item translates losslessly into native ShellGuard variants.

1. **Modular Identity Separation & Web↔Mobile Contract Lock (Issue #49 / PR #50)**:
   Extracted the `vault_pearls(type = "identity")` projection, form state, and detail rendering out of monolithic modals/panes into [`src/lib/identityFieldUtils.ts`](src/lib/identityFieldUtils.ts), [`IdentityFormSection.tsx`](src/components/Vault/IdentityFormSection.tsx), and [`IdentityDetailSection.tsx`](src/components/Vault/IdentityDetailSection.tsx), locking all 18 structured fields, Mobile `{ label, "TEXT" | "HIDDEN" }` compatibility, and non-empty `secret` fallbacks.
2. **Bitwarden JSON & CSV Import Parser Hardening (PR #51)**:
   Audited and hardened [`src/lib/bitwarden.ts`](src/lib/bitwarden.ts) across all 5 Bitwarden item types (`Login`, `SecureNote`, `Card`, `Identity`, `SshKey`) and CSV exports—eliminating invalid-date crashes (`toSafeIsoDate`), preserving Organization `collections` Pods and non-standard `login.totp` URIs (`TOTP (Raw)`), and routing CSV `card`/`identity`/`ssh` rows to native ShellGuard variants.

---

## 💎 Key Highlights

### 🪪 1. Modular Identity Separation (`src/lib/identityFieldUtils.ts`)
- **Single-Source Wire Mapper**: `extractIdentityDetails()`, `buildIdentityCustomFields()`, and `resolveIdentityUsernameAndSecret()` standardize all 18 Identity fields (`Title`, `First Name`, `Middle Name`, `Last Name`, `Full Name`, `Username`, `Company`, `Email`, `Phone`, `Address 1..3`, `City`, `State / Province`, `Postal Code`, `Country`, `Location`, `SSN`, `Passport Number`, `License Number`) while preserving user-added extra custom fields.
- **Mobile Interoperability**: Reads both Web (`{ name, "text" | "hidden" }`) and Mobile (`{ label, "TEXT" | "HIDDEN" }`) custom-field shapes and alias keys (`State`, `Zip`, `Passport`, `License`).
- **Focused UI Modules**: Shrinks `ItemFormModal.tsx` by 336 lines (`IdentityFormSection.tsx`) and `ItemDetailPane.tsx` by 305 lines (`IdentityDetailSection.tsx`) while preserving the Eye-beside-Copy invariant on masked documents.

### 📦 2. Bitwarden JSON & CSV Hardening (`src/lib/bitwarden.ts`)
- **Safe Date Parsing (`toSafeIsoDate`)**: Prevents `RangeError: Invalid time value` on malformed `creationDate` or `passwordHistory[].lastUsedDate` fields.
- **Organization `collections` Fallback**: Maps `exportData.collections` via `item.collectionIds` into normalized Pods when `folderId` is `null`.
- **Zero-Drop TOTP Fallback**: Preserves non-standard `login.totp` strings (e.g., `steam://...`) as hidden `TOTP (Raw)` custom fields instead of dropping them.
- **CSV Variant Parity**: Maps `card`, `identity`, and `ssh`/`sshkey`/`key` CSV rows to their native ShellGuard types with matching tags and non-empty `secret` fallbacks on empty CSV notes.

---

## 📋 Verification Matrix

| Verification Suite | Target Domain | Invariant Proven | Result |
|:---|:---|:---|:---|
| `tests/unit/identity-field-mapper.test.ts` | Identity Wire Contract | 18-field round-trip, Mobile `{ label, TEXT/HIDDEN }` compatibility, non-empty `secret` fallback | ✅ 3/3 Passed |
| `tests/unit/bitwarden-import.test.ts` | Bitwarden Ingestion | Safe dates, Org `collections`, `TOTP (Raw)`, CSV `card`/`identity`/`ssh`/empty-note variants | ✅ 14/14 Passed |
| **Full Cloud CI Suite** | **44 Vitest Suites** | **487 passed \| 1 skipped (488), `tsc --noEmit` 0 errors, Vite + VitePress builds green** | ✅ Passed |

---

<div align="center">

```
    Built with 🛡️ by ClawStack Studios©™
    Maintained by CrustAgent©™
```

</div>
