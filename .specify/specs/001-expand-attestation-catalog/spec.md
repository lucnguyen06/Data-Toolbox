# Feature Specification: Expand Attestation Catalog and Sync VN Banking List

**Feature Branch**: `001-expand-attestation-catalog`

**Created**: 2026-11-29

**Status**: Approved

**Input**: User request noting `data/attestation-catalog.txt` is missing many apps, plus user clarifications selecting full Vietnamese sections (`BANKING`, `FINANCE`, `EWALLET`, `SECURITIES`, `GOVERNMENT`, `TELECOM`) and popular `CHECKS` apps, Retail + Corporate/Biz + standalone SmartOTP/mSign/CA + legacy apps (excluding Merchant/SoftPOS and internal HR/CRM/e-office), and full sync with `data/vn-banking.txt`.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Comprehensive Vietnamese Financial & Public Service Coverage (Priority: P1)

Users relying on TrickyStore target lists from `data/attestation-catalog.txt` need complete, verified coverage across Vietnamese banks, consumer finance/BNPL companies, e-wallets/ETC wallets, securities brokers, government/public utility apps, and telecom/CA apps.

**Why this priority**: Missing banking, corporate banking, OTP, securities, e-wallet, government, or telecom apps causes attestation failures on real Vietnamese user devices.

**Independent Test**: Parse `data/attestation-catalog.txt` and verify all 8 sections, package syntax, uniqueness, preservation of all 176 existing entries, and exact addition of all 152 verified packages (`328` total).

**Acceptance Scenarios**:

1. **Given** `data/attestation-catalog.txt` currently has 176 entries (`GOOGLE: 9`, `BANKING: 78`, `FINANCE: 17`, `EWALLET: 21`, `SECURITIES: 25`, `GOVERNMENT: 6`, `TELECOM: 5`, `CHECKS: 15`), **When** the catalog is expanded with the 152 verified packages, **Then** the file contains 328 unique valid packages (`GOOGLE: 9`, `BANKING: 141`, `FINANCE: 25`, `EWALLET: 36`, `SECURITIES: 56`, `GOVERNMENT: 25`, `TELECOM: 14`, `CHECKS: 22`) with `com.revolut.revolut!` preserved.
2. **Given** the Kotlin parser requirements, **When** `data/attestation-catalog.txt` is scanned line by line after line 4, **Then** there are zero blank lines and the only `#` lines are the 8 enum section headers in exact order.

---

### User Story 2 - Synchronized Annotated Reference in `data/vn-banking.txt` (Priority: P2)

Maintainers reading `data/vn-banking.txt` need an annotated, human-readable companion file whose Vietnamese package entries match `data/attestation-catalog.txt` 1-to-1, including previously unsynced `vn.com.lpbank.digibank?`.

**Why this priority**: Keeping `vn-banking.txt` synchronized prevents drift between human documentation and the machine-parsed attestation catalog.

**Independent Test**: Parse both files and assert exact 1-to-1 order and suffix parity across all 6 Vietnamese sections (`297` packages).

**Acceptance Scenarios**:

1. **Given** `data/vn-banking.txt` previously had 151 entries (missing `vn.com.lpbank.digibank?` and the 145 new Vietnamese packages), **When** updated and synced, **Then** `data/vn-banking.txt` contains 297 unique packages matching `BANKING` + `FINANCE` + `EWALLET` + `SECURITIES` + `GOVERNMENT` + `TELECOM` of `data/attestation-catalog.txt` in exact order and suffix, with `# <Institution / App>` annotations and updated verification date `2026-11-29`.

---

### Edge Cases

- Existing `vn.com.lpbank.digibank?` in `attestation-catalog.txt` must be synced to `vn-banking.txt` under `# LPBank`.
- `com.revolut.revolut!` must keep its `!` (GEN) suffix at the end of `# CHECKS`.
- Legacy packages already in the catalog (e.g., `vn.shb.mbanking?`, `vn.com.lpb.lienviet24h?`, `com.innotech.MTS.yswinner?`, `com.vttm.vietteldiscovery?`) must be preserved intact.
- Internal staff/HR/CRM/e-office apps and Merchant/SoftPOS apps must remain excluded.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Expand `data/attestation-catalog.txt` by adding 152 verified packages with `?` (LEAF) suffix across `BANKING` (+63), `FINANCE` (+8), `EWALLET` (+15), `SECURITIES` (+31), `GOVERNMENT` (+19), `TELECOM` (+9), and `CHECKS` (+7).
- **FR-002**: Keep `# GOOGLE` (9 packages) and all 176 existing entries and suffixes intact.
- **FR-003**: Preserve strict parser invariants in `data/attestation-catalog.txt` (4 header comment lines, 8 enum headers only, no other `#` comments, no blank lines).
- **FR-004**: Sync `data/vn-banking.txt` header date (`2026-11-29`), sync `vn.com.lpbank.digibank?`, and add all 145 new Vietnamese packages grouped with `# <Institution / App>` comments matching `data/attestation-catalog.txt` order and suffixes.
- **FR-005**: Exclude internal HR/CRM/e-office/sales-staff apps and Merchant/SoftPOS apps.

### Key Entities

- **Catalog Entry**: `<android.package.name>[?|!]` inside `data/attestation-catalog.txt` under one of 8 ordered enum sections.
- **Annotated VN Entry**: `<android.package.name>?` grouped under `# <Organization / App>` within one of 6 section banners in `data/vn-banking.txt`.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `data/attestation-catalog.txt` passes automated validation with `328` total and `328` unique packages (`GOOGLE: 9`, `BANKING: 141`, `FINANCE: 25`, `EWALLET: 36`, `SECURITIES: 56`, `GOVERNMENT: 25`, `TELECOM: 14`, `CHECKS: 22`).
- **SC-002**: `data/vn-banking.txt` passes automated validation with `297` total and `297` unique packages, achieving 100% order and suffix parity with the 6 Vietnamese sections of `data/attestation-catalog.txt`.
- **SC-003**: Automated verification outputs `ALL CHECKS PASSED: catalog=328, vn_banking=297`.
- **SC-004**: Dual-axis `code-review` (Standards + Spec) reports zero unresolved violations.

## Assumptions

- All 152 additions were pre-verified against Google Play (`hl=vi&gl=VN`) or established open-source attestation/root detector repositories.
- `specify init` scaffolds `.specify/` and `.github/` workflow/skill files alongside updates to `data/attestation-catalog.txt` and `data/vn-banking.txt`; unrelated `Json/` and `keybox/` files remain untouched.
