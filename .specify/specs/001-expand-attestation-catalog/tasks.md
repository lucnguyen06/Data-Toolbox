---
description: "Ordered task list for expanding attestation-catalog.txt and syncing vn-banking.txt"
---

# Tasks: Expand Attestation Catalog and Sync VN Banking List

**Input**: Design documents from `.specify/specs/001-expand-attestation-catalog/`
**Prerequisites**: `constitution.md`, `spec.md`, `plan.md`

## Phase 1: Setup & Spec Kit Artifacts

- [x] T001 Initialize GitHub Spec Kit in `.specify/` (`specify init --here --force --non-interactive --script ps --ignore-agent-tools`)
- [x] T002 Author project constitution in `.specify/memory/constitution.md`
- [x] T003 [P] Author feature specification in `.specify/specs/001-expand-attestation-catalog/spec.md`
- [x] T004 [P] Author implementation plan in `.specify/specs/001-expand-attestation-catalog/plan.md`
- [x] T005 [P] Author task checklist in `.specify/specs/001-expand-attestation-catalog/tasks.md`

## Phase 2: User Story 1 - Expand `data/attestation-catalog.txt` (Priority: P1)

- [x] T006 [US1] Preserve 4-line header, `# GOOGLE` (9 entries), and all 176 existing packages/suffixes in `data/attestation-catalog.txt`
- [x] T007 [US1] Insert 63 verified packages into `# BANKING` (78 -> 141) in `data/attestation-catalog.txt`
- [x] T008 [US1] Insert 8 verified packages into `# FINANCE` (17 -> 25) in `data/attestation-catalog.txt`
- [x] T009 [US1] Insert 15 verified packages into `# EWALLET` (21 -> 36) in `data/attestation-catalog.txt`
- [x] T010 [US1] Insert 31 verified packages into `# SECURITIES` (25 -> 56) in `data/attestation-catalog.txt`
- [x] T011 [US1] Insert 19 verified packages into `# GOVERNMENT` (6 -> 25) in `data/attestation-catalog.txt`
- [x] T012 [US1] Insert 9 verified packages into `# TELECOM` (5 -> 14) in `data/attestation-catalog.txt`
- [x] T013 [US1] Insert 7 verified packages into `# CHECKS` before `com.revolut.revolut!` (15 -> 22) in `data/attestation-catalog.txt`

## Phase 3: User Story 2 - Sync `data/vn-banking.txt` (Priority: P2)

- [x] T014 [US2] Update verification date header to `2026-11-29` and sync `vn.com.lpbank.digibank?` in `data/vn-banking.txt`
- [x] T015 [US2] Add all 145 new Vietnamese packages under annotated `# <Institution / App>` groups across the 6 VN sections in `data/vn-banking.txt` (151 -> 297) matching exact order and suffixes of `data/attestation-catalog.txt`

## Phase 4: Verification & Review

- [ ] T016 Run automated sandboxed Python verification asserting parser invariants, syntax, uniqueness, preservation, section counts, and exact 1-to-1 parity (`ALL CHECKS PASSED: catalog=328, vn_banking=297`)
- [ ] T017 Update this task list with completed checkboxes and run dual-axis `code-review` (Standards + Spec) against `git diff data/`
