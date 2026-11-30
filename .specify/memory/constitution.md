# Data-Toolbox Constitution

## Core Principles

### I. Verified Package Integrity (NON-NEGOTIABLE)
Every Android package identifier added to `data/` MUST be an authentic, verified package identifier matching `^[A-Za-z0-9_]+(\.[A-Za-z0-9_]+)+$` with an explicit TrickyStore mode suffix (`?` = LEAF, `!` = GEN, no suffix = AUTO). Unverified or guessed package identifiers MUST NOT be added.

### II. Parser-Safe Catalog Formatting (`data/attestation-catalog.txt`)
`data/attestation-catalog.txt` is consumed directly by Kotlin (`app/src/main/assets/attestation_catalog.txt`).
- Lines 1–4 are the file header comments.
- Thereafter, the **only** lines beginning with `#` MUST be the exact 8 enum section headers in order: `# GOOGLE`, `# BANKING`, `# FINANCE`, `# EWALLET`, `# SECURITIES`, `# GOVERNMENT`, `# TELECOM`, `# CHECKS`.
- **Zero** inline `#` comments, **zero** organization `#` comments, and **zero** blank lines are permitted anywhere inside or after `# GOOGLE`.

### III. Non-Destructive Preservation
Existing package entries and their exact mode suffixes (including `com.revolut.revolut!` and legacy/migrating applications still installed on user devices) MUST NOT be removed or modified without explicit deprecation approval.

### IV. Cross-File Vietnamese Catalog Parity (`data/vn-banking.txt`)
`data/vn-banking.txt` MUST maintain exact 1-to-1 package parity (set, order, and suffix) with the 6 Vietnamese sections (`BANKING`, `FINANCE`, `EWALLET`, `SECURITIES`, `GOVERNMENT`, `TELECOM`) of `data/attestation-catalog.txt`, annotated with `# <Institution / App>` comments and section banners for human readability.

### V. Automated Validation & Dual-Axis Review
Every catalog update MUST be validated via automated syntax, uniqueness, parser-invariant, and cross-file parity assertions, and reviewed for both Standards and Spec compliance before completion.

## Governance

- Constitution invariants supersede ad-hoc formatting preferences.
- Amendments require updating this file alongside corresponding Spec Kit artifacts.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
