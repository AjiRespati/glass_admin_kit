# Glass Admin Kit

> Product Backlog

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Product Backlog |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Product Backlog merupakan sumber resmi seluruh pekerjaan Glass Admin Kit.

Backlog menjelaskan:

- apa yang harus dikerjakan
- prioritas pekerjaan
- dependency
- acceptance criteria
- sprint planning
- technical debt
- spike

Backlog adalah **Single Source of Work**.

Seluruh pekerjaan project harus berasal dari Product Backlog.

---

# Backlog Scope

Backlog mengatur:

- Product Backlog
- Sprint Backlog
- Task
- Priority
- Estimation
- Acceptance Criteria
- Technical Debt
- Spike

Backlog tidak mengatur:

- Architecture
- Design System
- Code Style
- Git Workflow

---

# Product Backlog Philosophy

Glass Admin Kit mengikuti prinsip.

> Work only from the Backlog.

Pekerjaan yang tidak berada pada Backlog tidak boleh diimplementasikan.

---

# Ownership

## Product Owner

Bertanggung jawab terhadap.

- Prioritas.
- Value.
- Scope.
- Approval.

---

## Technical Lead

Bertanggung jawab terhadap.

- Dependency.
- Estimation.
- Review.
- Sprint Planning.

---

## Implementation Engineer

Bertanggung jawab terhadap.

- Implementasi.
- Penyelesaian Task.
- Pelaporan hasil Sprint.

---

# Backlog Lifecycle

```
Idea

↓

Proposal

↓

Approved

↓

Product Backlog

↓

Ready

↓

Sprint Backlog

↓

Implementation

↓

Review

↓

Done
```

---

# Backlog Categories

Task dikelompokkan menjadi.

- Foundation
- UI
- Core
- Infrastructure
- Documentation
- Testing
- Performance
- Security

---

# Priority

| Level | Description |
|--------|-------------|
| P0 | Critical |
| P1 | High |
| P2 | Medium |
| P3 | Low |

---

# Estimation

Glass Admin Kit menggunakan ukuran T-Shirt.

| Size | Description |
|------|-------------|
| XS | Sangat kecil |
| S | Kecil |
| M | Sedang |
| L | Besar |
| XL | Sangat besar |

Estimasi digunakan untuk Sprint Planning.

---

# Task Template

Seluruh Task minimal memiliki.

- ID
- Title
- Goal
- Category
- Priority
- Estimation
- Dependencies
- Acceptance Criteria
- Deliverable
- Definition of Done

---

# Acceptance Criteria

Acceptance Criteria menjelaskan kapan Task dianggap selesai.

Minimal meliputi.

- Build berhasil.
- flutter analyze bersih.
- Theme digunakan.
- Responsive.
- Design Token digunakan.
- Dokumentasi diperbarui bila diperlukan.

Acceptance Criteria harus dapat diverifikasi.

---

# Dependency Management

Task dapat bergantung pada Task lain.

Contoh.

```
GAK-003

↓

depends on

↓

GAK-002
```

Task tidak boleh dimulai apabila dependency belum selesai.

---

# Product Backlog

## Foundation

| ID | Title | Priority | Size | Status |
|----|-------|----------|------|--------|
| GAK-001 | Project Bootstrap | P0 | M | Todo |
| GAK-002 | Theme Foundation | P0 | M | Todo |
| GAK-003 | Design Tokens | P0 | M | Todo |
| GAK-004 | Theme Extension | P0 | S | Todo |
| GAK-005 | Responsive Engine | P0 | L | Todo |
| GAK-006 | Responsive Extension | P0 | M | Todo |
| GAK-007 | Glass Scaffold | P0 | M | Todo |

---

## Component Library

| ID | Title | Priority | Size | Status |
|----|-------|----------|------|--------|
| GAK-008 | GlassCard | P1 | M | Todo |
| GAK-009 | GlassButton | P1 | M | Todo |
| GAK-010 | GlassSection | P1 | M | Todo |
| GAK-011 | GlassSidebar | P1 | L | Todo |
| GAK-012 | GlassDialog | P1 | M | Todo |

---

## Dashboard

| ID | Title | Priority | Size | Status |
|----|-------|----------|------|--------|
| GAK-013 | Dashboard Layout | P1 | L | Todo |
| GAK-014 | Dashboard Header | P1 | M | Todo |
| GAK-015 | KPI Cards | P1 | M | Todo |
| GAK-016 | Activity Timeline | P2 | M | Todo |
| GAK-017 | User Menu | P2 | S | Todo |

---

# Sprint Backlog

Sprint Backlog merupakan subset dari Product Backlog.

---

## Current Sprint

Sprint

001

Goal

Foundation

Deliverable

Project Foundation

Tasks

- GAK-001
- GAK-002
- GAK-003
- GAK-004
- GAK-005
- GAK-006
- GAK-007

---

## Next Sprint

Sprint

002

Deliverable

Component Library

Status

Planned

---

# Ready Queue

Task bergerak melalui status berikut.

```
Icebox

↓

Product Backlog

↓

Ready

↓

Sprint Backlog

↓

Done
```

---

# Technical Debt Backlog

Technical Debt diperlakukan sebagai backlog resmi.

Gunakan format.

| ID | Description | Priority | Status |
|----|-------------|----------|--------|
| TD-001 | Example Technical Debt | P2 | Todo |

Technical Debt direncanakan pada Sprint berikutnya.

---

# Spike Backlog

Spike digunakan untuk riset.

Format.

| ID | Title | Goal | Status |
|----|-------|------|--------|
| SPIKE-001 | Example Spike | Investigate ... | Todo |

Output Spike adalah knowledge.

Bukan implementasi.

---

# Sprint Capacity

Idealnya.

Satu Sprint.

5–8 Task.

Apabila lebih.

Pertimbangkan memecah Sprint.

---

# Backlog Review

Backlog direview pada setiap Sprint.

Checklist.

- Priority masih relevan.
- Dependency benar.
- Acceptance Criteria lengkap.
- Technical Debt terkendali.
- Spike selesai.
- Scope tetap sesuai Roadmap.

---

# Backlog Governance

Perubahan Backlog mengikuti.

```
Discussion

↓

Proposal

↓

Approval

↓

Product Backlog

↓

Sprint Planning

↓

Implementation
```

Task tidak boleh ditambahkan langsung ke Sprint tanpa melalui Product Backlog.

---

# Backlog Decision Tree

```
Bug?

↓

Bugfix

↓

Feature?

↓

Product Backlog

↓

Need Research?

↓

Spike

↓

Technical Debt?

↓

Technical Debt Backlog
```

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 04_ROADMAP.md
- 05_CHANGELOG.md
- 06_DECISIONS.md
- 09_GIT_WORKFLOW.md
- 11_SPRINT_GUIDE.md

---

# Working Agreement

Engineering Team menyepakati.

- Backlog adalah Single Source of Work.
- Sprint hanya mengambil Task dari Product Backlog.
- Technical Debt masuk Product Backlog.
- Spike digunakan untuk riset.
- Acceptance Criteria wajib untuk setiap Task.
- Sprint menghasilkan capability, bukan sekadar Task selesai.

---

# Revision History

## Checkpoint 001

Initial Product Backlog.

## Checkpoint 001.1

- Menambahkan Sprint Planning.
- Menambahkan Sprint Deliverables.

## Checkpoint 001.2

### Added

- Backlog Scope
- Ownership
- Backlog Lifecycle
- Backlog Categories
- Estimation
- Task Template
- Acceptance Criteria
- Dependency Management
- Sprint Backlog
- Ready Queue
- Technical Debt Backlog
- Spike Backlog
- Sprint Capacity
- Backlog Review
- Backlog Governance
- Backlog Decision Tree

### Changed

- Product Backlog berkembang dari daftar Task menjadi pusat eksekusi Engineering Team.
- Menetapkan Product Backlog sebagai **Single Source of Work**.
- Menambahkan T-Shirt Size sebagai metode estimasi.
