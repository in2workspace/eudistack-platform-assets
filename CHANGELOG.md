# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Changed

- **CGCOM support link (hotfix/cgcom-ux-improvements)** — the `supportUrl` of `tenants/cgcom/theme.json`
  is `/issuance-portal/incidents`, the contact form of the issuance portal, instead of
  `https://docs.eudistack.net/`. It is a path, not a URL, because the same file is published to DEV,
  STG and PRO: the Login (`eudistack-mfe-login`) is served on the same tenant host as the portal, so
  each environment opens its own form. The Wallet only takes an `https` URL and keeps its default,
  `https://docs.eudistack.net/`, as before.
- **DOME PWA icon margin** — `tenants/dome/` and `tenants/dome-dev2/`: new `pwa-icon.png` (512×512, opaque
  white, the DOME symbol centred with a margin, inside the `maskable` safe zone) and `theme.json` points
  `pwaIconUrl` to it instead of `favicon.png`, whose symbol almost reached the edge of the icon on the
  phone. `favicon.png` does not change.
- **DOME PWA icon** — `tenants/dome/` and `tenants/dome-dev2/`: `favicon.png` goes from 500×500 to 512×512
  (the same image centred on a transparent canvas, not rescaled) and `theme.json` sets `pwaIconUrl` to it.
  The installed Wallet now shows the DOME icon instead of the generic one; the Wallet declares that icon as
  192×192, 512×512 and maskable, so it must really be 512×512.
- **DOME DEV2 issuance types (EUD-392)** — `tenants/issuance-ui.json` gets a `dome-dev2` entry with the
  same `allowedCredentials` as `dome` (LEARCredentialEmployee and LEARCredentialMachine, W3C and SD-JWT).
  Without it, `dome-dev2` fell back to `default` and only offered LEARCredentialEmployee.
- **DOME DEV2 domains (EUD-392)** — in `tenants/custom-domain.json`, `issuer.`, `wallet.` and
  `verifier.dome-marketplace-dev2.org` resolve to the `dome-dev2` tenant instead of `dome`, and their
  URL block (`env.dev`) moves from `tenants.dome` to `tenants["dome-dev2"]`. They are only used once
  DOME points its DNS to STG; the SBX and PRO entries of `dome` do not change.
- **CGCOM favicon (EUD-341)** — `tenants/cgcom/favicon.png` is now the whole CGCOM logo scaled
  to 180 px high and centred on a white 180x180 square, about 30 KB. The previous file was the
  same logo at 2019x2219 px and 420 KB, far too heavy for a favicon. A single file serves
  as favicon and Apple touch icon, since the theme has one `faviconUrl`; `theme.json` already
  points to `favicon.png` and does not change. It shows in every interface that reads the theme
  (Wallet, Login, issuance portal, administration portal).

### Added

- **CGCOM email logo (hotfix/cgcom-ux-improvements)** — `tenants/cgcom/email/logo.png` (531x108,
  transparent, about 40 KB), the logo the issuer and EBW emails load for `cgcom`, whose
  `email-branding.yaml` block sets `logo: true`. The emails show it 54 px high.
- **DOME DEV2 tenant brand (EUD-392)** — `tenants/dome-dev2/`, a copy of `tenants/dome/` (theme,
  logos, favicon and the email images) whose `walletUrl` is `https://wallet.dome-marketplace-dev2.org`.
  `dome-dev2` is the STG tenant that serves DOME's DEV2 environment.
- **EUDIStack email images** — `tenants/eudistack/email/logo.png` and `header-bg.png`
  (transparent, 640x190), the images the issuer and EBW emails load for a tenant whose
  `email-branding.yaml` block sets `logo` / `header-background`. `sandbox` and `platform`
  point to `eudistack`, so this is also what they show; without such a block nothing changes.
- **Issuance UI policy** — `tenants/issuance-ui.json`, a single document declaring which
  credentials the Issuer UI (`eudistack-mfe-credential-manager`) offers a form for, per
  tenant. It narrows what the issuer already allows: everything a tenant's
  `tenant_credential_profile` enables stays issuable through the API, while some credentials
  are meant to be issued through the API only.
  - Entries are lineages — `<type>.<format-family>`, a configuration id **without** its
    trailing version (`learcredential.employee.w3c`). The format is part of what is allowed,
    so a credential can be offered in one format and withheld in another. The version is
    chosen by the UI, which always offers the newest the issuer declares.
  - `default` applies to every tenant with no entry under `tenants`; a per-tenant entry
    replaces it entirely (it does not merge). An entry of `[]` is a valid policy meaning
    "this tenant issues only through the API".
  - The UI is **fail-closed**: if this document is unreachable or malformed, no credential
    can be issued from the UI and the screen says the catalogue is unavailable. Treat it as
    production configuration — a typo in a lineage silently removes it from the form.
  - The initial contents reproduce the restrictions the UI applied from hardcoded lists
    before this document existed: the LEAR Machine credential is reserved to `dome` plus the
    two operator tenants (`sandbox`, `platform`), and every other tenant is offered the LEAR
    Employee credential only. Doctor ID (`cgcom`) and the Gaia-X Label credential (`dome`)
    were restricted the same way, but they have no issuance form in the UI at all, so they
    are not listed here — this document says what the UI OFFERS, not what a tenant may issue.

## [1.0.1] - 2026-07-02

### Added

- **DOME embedded footer** — `footerEmbedCode` added to `tenants/dome/theme.json`.
- **Tenant URLs** — `supportUrl` added across all tenants; wallet / custom-domain URLs updated.

### Changed

- **DOME colors** — updated secondary and auth background/gradient colors.

## [1.0.0] - 2026-03-24

### Added

- **Multi-tenant asset system** — Per-tenant directories under `tenants/` with
  branding assets (logo, favicon, theme.json) for each organization
- **Altia tenant** — Logo (SVG, dark variant), favicon, and theme configuration
- **DOME tenant** — Logo (PNG), issuer logo, favicon, and theme configuration
- **CGCOM tenant** — Logo, favicon, and theme configuration
- **RFEF tenant** — Logo and favicon
- **ISBE tenant** — Logo (SVG) and favicon (SVG)
- **Legacy tenant directories** — Top-level `Altia/`, `DOME/`, `ISBE/`, `OMC/`,
  `RFEF/` preserved for backward compatibility during migration

[Unreleased]: https://github.com/in2workspace/eudistack-platform-assets/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/in2workspace/eudistack-platform-assets/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/in2workspace/eudistack-platform-assets/releases/tag/v1.0.0
