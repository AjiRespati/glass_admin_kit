# Glass Admin Kit

> Architecture Decision Records (ADR)

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Architecture Decision Records |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Architecture Decision Records (ADR) mendokumentasikan keputusan engineering yang memiliki dampak jangka panjang terhadap Glass Admin Kit.

ADR menjawab pertanyaan:

- Masalah apa yang dihadapi?
- Keputusan apa yang diambil?
- Mengapa keputusan tersebut dipilih?
- Apa konsekuensinya?

ADR menjadi referensi resmi seluruh Engineering Team.

---

# Decision Scope

ADR digunakan untuk mendokumentasikan keputusan terkait:

- Engineering
- Software Architecture
- Design System
- Development Workflow
- Release Strategy
- Sprint Strategy
- Dependency utama

ADR **tidak digunakan** untuk:

- implementasi detail
- bug fixing
- refactor kecil
- perubahan kosmetik

---

# Decision Philosophy

Glass Admin Kit mengikuti prinsip:

> **Document decisions before implementation.**

Keputusan besar harus didokumentasikan sebelum menjadi implementasi permanen.

---

# Decision Lifecycle

```
Problem

↓

Discussion

↓

Proposal

↓

ADR

↓

Approval

↓

Documentation

↓

Implementation

↓

Review
```

Perubahan besar tidak boleh langsung diimplementasikan.

---

# ADR Status

Setiap ADR memiliki salah satu status berikut.

| Status | Keterangan |
|----------|------------|
| Draft | Sedang disusun |
| Proposed | Menunggu persetujuan |
| Accepted | Disetujui |
| Implemented | Sudah diterapkan |
| Superseded | Digantikan ADR lain |
| Deprecated | Tidak lagi digunakan |

ADR tidak pernah dihapus.

---

# ADR Template

Seluruh ADR menggunakan struktur berikut.

```
ADR-XXX

Title

Status

Context

Decision

Alternatives

Consequences

Review
```

---

# ADR Ownership

## Product Owner

Bertanggung jawab terhadap:

- keputusan yang berdampak pada roadmap
- prioritas produk
- persetujuan perubahan strategis

---

## Technical Lead

Bertanggung jawab terhadap:

- menyusun ADR
- menjaga konsistensi
- melakukan Architecture Review
- memastikan implementasi sesuai ADR

---

## Engineering Team

Bertanggung jawab terhadap:

- mengikuti ADR
- memberikan masukan
- melaporkan apabila ADR tidak lagi sesuai

---

# Decision Governance

Perubahan keputusan mengikuti alur berikut.

```
Problem

↓

Discussion

↓

Proposal

↓

ADR

↓

Approval

↓

Documentation

↓

Implementation

↓

Sprint Review
```

Implementasi tidak boleh mendahului keputusan.

---

# ADR Categories

## Architecture

- ADR-001 Feature First Architecture
- ADR-002 Riverpod
- ADR-003 GoRouter

---

## Design System

- ADR-004 Design Tokens
- ADR-005 Theme First
- ADR-006 Responsive by Default

---

## Engineering

- ADR-007 Reusable Components
- ADR-008 Small Widget Policy
- ADR-009 Documentation First
- ADR-010 Craftsmanship over Speed
- ADR-011 Small Increment Commit
- ADR-012 Documentation Before Implementation
- ADR-013 Milestone-based Changelog

---

## Workflow

- ADR-014 Sprint-based Development
- ADR-015 Role-based Engineering Workflow

---

# Active ADR

| ADR | Title | Status |
|------|-------|--------|
| ADR-001 | Feature First Architecture | Accepted |
| ADR-002 | Riverpod | Accepted |
| ADR-003 | GoRouter | Accepted |
| ADR-004 | Design Tokens | Accepted |
| ADR-005 | Theme First | Accepted |
| ADR-006 | Responsive by Default | Accepted |
| ADR-007 | Reusable Components | Accepted |
| ADR-008 | Small Widget Policy | Accepted |
| ADR-009 | Documentation First | Accepted |
| ADR-010 | Craftsmanship over Speed | Accepted |
| ADR-011 | Small Increment Commit | Accepted |
| ADR-012 | Documentation Before Implementation | Accepted |
| ADR-013 | Milestone-based Changelog | Accepted |
| ADR-014 | Sprint-based Development | Accepted |
| ADR-015 | Role-based Engineering Workflow | Accepted |

---

# ADR Quality Rule

Sebuah ADR dianggap baik apabila menjawab:

1. Masalah apa yang ingin diselesaikan?
2. Keputusan apa yang diambil?
3. Mengapa keputusan tersebut dipilih?
4. Apa konsekuensinya?

---

# ADR-014

## Title

Sprint-based Development

---

## Status

Accepted

---

## Context

Task terlalu kecil untuk dijadikan satu Sprint.

Project memerlukan unit delivery yang menghasilkan capability nyata.

---

## Decision

Glass Admin Kit menggunakan struktur:

```
Release

↓

Milestone

↓

Sprint

↓

Task

↓

Commit
```

Sprint menjadi unit delivery utama.

Satu Sprint terdiri atas beberapa Task dan menghasilkan satu deliverable yang jelas.

---

## Alternatives

### One Task = One Sprint

Tidak dipilih.

Sprint menjadi terlalu kecil dan sulit dievaluasi.

---

### One Milestone = One Sprint

Tidak dipilih.

Milestone kehilangan makna sebagai capability besar.

---

## Consequences

### Positive

- Sprint memiliki tujuan jelas.
- Progress lebih mudah diukur.
- Sprint Review menjadi lebih bernilai.

### Negative

- Membutuhkan Sprint Planning yang disiplin.

---

## Review

Dievaluasi ketika workflow development berubah secara signifikan.

---

# ADR-015

## Title

Role-based Engineering Workflow

---

## Status

Accepted

---

## Context

Project menggunakan kombinasi manusia dan AI.

Workflow tidak boleh bergantung pada tool tertentu.

---

## Decision

Engineering Team dibagi berdasarkan role.

```
Product Owner

↓

Technical Lead

↓

Implementation Engineer

↓

Reviewer
```

Role dapat diimplementasikan oleh manusia, AI, atau kombinasi keduanya.

Dokumentasi hanya mendefinisikan role, bukan nama tool.

---

## Alternatives

### Tool-based Workflow

Tidak dipilih.

Dokumentasi menjadi bergantung pada vendor tertentu.

---

### Single Engineer Workflow

Tidak dipilih.

Tidak memberikan pemisahan tanggung jawab yang jelas.

---

## Consequences

### Positive

- Future-proof.
- Mudah mengganti tool.
- Tanggung jawab lebih jelas.
- Workflow lebih konsisten.

### Negative

- Membutuhkan koordinasi antar role.

---

## Review

Dievaluasi apabila struktur tim atau workflow berubah.

---

# ADR Review

ADR direview:

- setiap Milestone selesai
- sebelum Release besar
- ketika Architecture berubah
- ketika Workflow berubah

Review memastikan ADR tetap relevan.

---

# ADR Numbering Policy

- Nomor ADR bersifat permanen.
- ADR tidak pernah dihapus.
- ADR yang tidak berlaku diubah statusnya menjadi **Superseded** atau **Deprecated**.
- Nomor ADR tidak digunakan kembali.

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 02_ARCHITECTURE.md
- 03_DESIGN_SYSTEM.md
- 04_ROADMAP.md
- 09_GIT_WORKFLOW.md
- 10_BACKLOG.md
- 11_SPRINT_GUIDE.md

---

# Working Agreement

Engineering Team menyepakati:

- Documentation First
- Decision Before Implementation
- Architecture Governance
- Sprint Based Development
- Role-based Engineering Workflow

---

# Revision History

## Checkpoint 001

Initial ADR document.

## Checkpoint 001.1

Added:

- ADR-014 Sprint-based Development
- ADR-015 AI-assisted Development Workflow

## Checkpoint 001.2

### Added

- Decision Scope
- ADR Ownership
- ADR Governance
- ADR Status Lifecycle
- ADR Categories
- ADR Quality Rule
- ADR Review
- ADR Numbering Policy
- Related Documents

### Changed

- ADR-015 diubah menjadi **Role-based Engineering Workflow** agar tidak bergantung pada tool tertentu.
- Menyesuaikan referensi dokumentasi ke folder `engineering/`.
