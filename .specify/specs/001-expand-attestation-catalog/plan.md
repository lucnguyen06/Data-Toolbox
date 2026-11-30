# Implementation Plan: Expand Attestation Catalog and Sync VN Banking List

**Branch**: `001-expand-attestation-catalog` | **Date**: 2026-11-29 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `.specify/specs/001-expand-attestation-catalog/spec.md`

## Summary

Expand `data/attestation-catalog.txt` from `176` to `328` verified Android package entries across `BANKING` (+63), `FINANCE` (+8), `EWALLET` (+15), `SECURITIES` (+31), `GOVERNMENT` (+19), `TELECOM` (+9), and `CHECKS` (+7) while preserving `# GOOGLE` and all existing entries/suffixes. Synchronize `data/vn-banking.txt` from `151` to `297` entries (including missing `vn.com.lpbank.digibank?` plus all `145` new Vietnamese entries) with descriptive `# <Institution / App>` annotations matching exact section order and suffixes.

## Technical Context

**Language/Version**: Plain-text catalog files (`UTF-8`); Python 3.12 verification script (sandboxed)

**Primary Dependencies**: None (`specify-cli 1.4.4` for Spec Kit management)

**Storage**: `data/attestation-catalog.txt`, `data/vn-banking.txt`

**Testing**: Sandboxed Python assertion script verifying parser structure, package regex, uniqueness, original entry preservation, and cross-file section parity

**Target Platform**: Android (TrickyStore / Play Integrity catalog asset consumed by Kotlin parser)

**Project Type**: Data catalog repository

**Constraints**: Strict Kotlin parser format in `data/attestation-catalog.txt` (zero inline `#` comments or blank lines after the 4-line header; exact 8 section headers in enum order); preserve `com.revolut.revolut!` (`!` suffix) and all legacy entries

**Scale/Scope**: `328` packages in `data/attestation-catalog.txt`; `297` packages in `data/vn-banking.txt`

## Constitution Check

- **I. Verified Package Integrity**: Pass — all 152 additions pre-verified via Google Play (`hl=vi&gl=VN`) and open-source detector repos; syntax `^[A-Za-z0-9_]+(\.[A-Za-z0-9_]+)+[?!]?$` (plus `android?` in `# GOOGLE`) asserted programmatically.
- **II. Parser-Safe Catalog Formatting**: Pass — zero comments or blank lines inside `data/attestation-catalog.txt` sections; exact 8 `# <SECTION>` markers preserved.
- **III. Non-Destructive Preservation**: Pass — all 176 original packages and exact suffixes (`?` / `!`) verified retained.
- **IV. Cross-File Vietnamese Catalog Parity**: Pass — 6 Vietnamese sections (`297` packages) verified identical in order and suffix across both files.
- **V. Automated Validation & Dual-Axis Review**: Pass — automated verification script + dual-axis `code-review` verified before completion.

## Project Structure

### Documentation (this feature)

```text
.specify/
├── memory/
│   └── constitution.md
└── specs/
    └── 001-expand-attestation-catalog/
        ├── spec.md
        ├── plan.md
        └── tasks.md
```

### Target Data Files (repository root)

```text
data/
├── attestation-catalog.txt   # 328 packages (8 sections, parser-safe)
└── vn-banking.txt            # 297 VN packages (6 sections, annotated)
```

**Structure Decision**: Group sibling apps (Corporate/Biz, SmartOTP/mSign/CA, companion retail apps) directly beneath each institution's existing entries, and append newly added institutions at the end of each corresponding section. Maintain identical package ordering between `data/attestation-catalog.txt` (6 VN sections) and `data/vn-banking.txt`.

## Complexity Tracking

No constitution violations; no deviations required.
