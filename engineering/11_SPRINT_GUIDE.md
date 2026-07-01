# Glass Admin Kit

> Sprint Execution Guide

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Sprint Execution Guide |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Sprint Guide menjelaskan bagaimana Sprint dijalankan pada Glass Admin Kit.

Dokumen ini menjadi panduan operasional seluruh Engineering Team dalam merencanakan, mengeksekusi, mereview, dan menutup Sprint.

Sprint Guide tidak menjelaskan arsitektur ataupun implementasi detail.

---

# Sprint Guide Scope

Sprint Guide mengatur:

- Sprint Planning
- Sprint Execution
- Sprint Review
- Sprint Hardening
- Sprint Closing
- Sprint Report
- Quality Gate

Sprint Guide tidak mengatur:

- Roadmap
- Architecture
- Design System
- Git Workflow

---

# Sprint Philosophy

Glass Admin Kit mengikuti prinsip.

> Deliver capability, not just completed tasks.

Sprint bukan perlombaan menyelesaikan checklist.

Sprint menghasilkan capability yang dapat digunakan.

---

# Sprint Ownership

## Product Owner

Bertanggung jawab terhadap.

- Sprint Goal
- Priority
- Scope
- Sprint Approval

---

## Technical Lead

Bertanggung jawab terhadap.

- Sprint Planning
- Architecture Review
- Quality Gate
- Sprint Review
- Hardening Decision

---

## Implementation Engineer

Bertanggung jawab terhadap.

- Sprint Execution
- Build
- Testing
- Sprint Summary

---

## Reviewer

Bertanggung jawab terhadap.

- Validasi hasil Sprint
- Code Review
- Quality Review

---

# Sprint Lifecycle

```
Roadmap

↓

Product Backlog

↓

Sprint Planning

↓

Sprint Backlog

↓

Sprint Execution

↓

Verification

↓

Sprint Review

↓

Sprint Hardening (Optional)

↓

Sprint Close

↓

Milestone
```

---

# Sprint Inputs

Minimal Sprint memiliki.

- engineering/
- project/
- Sprint Goal
- Sprint Backlog
- Acceptance Criteria

Sprint tidak boleh dimulai apabila input belum lengkap.

---

# Sprint Outputs

Setiap Sprint menghasilkan.

- Source Code
- Build
- Analyze Result
- Sprint Report
- Technical Debt
- Recommendation
- Updated Project

---

# Sprint Planning

Sprint Planning menentukan.

- Sprint Goal
- Deliverable
- Task
- Dependency
- Estimation
- Risk

Sprint dimulai setelah Planning selesai.

---

# Sprint Deliverable

Deliverable berbeda dengan Task.

Task adalah aktivitas.

Deliverable adalah capability.

Contoh.

Task.

```
GlassButton
```

Deliverable.

```
Component Library v1
```

Sprint dianggap berhasil apabila deliverable selesai.

---

# Sprint Execution

Selama Sprint.

Implementation Engineer.

- mengimplementasikan Task
- memastikan Build berhasil
- mengikuti Engineering Playbook
- menjaga kualitas implementasi

---

# Verification

Sebelum Sprint direview.

Minimal jalankan.

```
dart format .

↓

flutter analyze

↓

flutter test

↓

flutter build web

↓

flutter build apk
```

---

# Sprint Quality Gate

Sprint hanya dapat ditutup apabila.

- flutter analyze bersih
- Build berhasil
- Acceptance Criteria terpenuhi
- Review selesai
- Dokumentasi sinkron
- Tidak ada blocker

---

# Sprint Review

Sprint Review memeriksa.

- Deliverable
- Build
- Quality
- Architecture
- Documentation
- Technical Debt

Review menghasilkan rekomendasi.

---

# Sprint Hardening

Sprint Hardening dilakukan apabila Sprint Review menemukan.

- warning
- lint
- architecture smell
- duplicate code
- naming inconsistency
- documentation mismatch
- technical debt yang harus segera diperbaiki

Hardening hanya memperbaiki kualitas.

Tidak menambah feature baru.

---

# Sprint Freeze Rule

Setelah Sprint dimulai.

Task tidak boleh ditambahkan.

Pekerjaan baru masuk ke Product Backlog.

Kecuali.

Critical Issue yang disetujui Product Owner.

---

# Sprint Metrics

Sprint diukur menggunakan.

- Deliverable Completion
- Build Success
- Analyze Result
- Review Findings
- Technical Debt
- Documentation Status

Jumlah commit bukan indikator keberhasilan Sprint.

---

# Sprint Artifacts

Setiap Sprint menghasilkan.

- Sprint Report
- Updated Project
- Technical Debt List
- Recommendation
- Build Result

---

# Sprint Report Template

```
Sprint

Goal

Deliverable

Completed Tasks

Build Result

Analyze Result

Technical Debt

Lessons Learned

Recommendation

Next Sprint
```

---

# Sprint Retrospective

Setelah Sprint selesai.

Engineering Team mengevaluasi.

- Apa yang berjalan baik?
- Apa yang perlu diperbaiki?
- Apa yang dipelajari?
- Apa yang diubah pada Sprint berikutnya?

Retrospective digunakan untuk continuous improvement.

---

# Definition of Ready

Sprint siap dimulai apabila.

- Requirement jelas.
- Sprint Goal tersedia.
- Acceptance Criteria tersedia.
- Dependency selesai.
- Task berada pada Product Backlog.

---

# Definition of Done

Sprint dianggap selesai apabila.

- Deliverable selesai.
- Seluruh Task selesai.
- Build berhasil.
- flutter analyze bersih.
- Dokumentasi sinkron.
- Sprint Review selesai.

---

# Sprint Close

Sprint dapat ditutup apabila.

- Quality Gate lolos.
- Hardening selesai (jika diperlukan).
- Sprint Report selesai.
- Product Owner menyetujui hasil Sprint.

---

# Emergency Rule

Apabila Sprint gagal memenuhi Quality Gate.

```
Stop

↓

Review

↓

Hardening

↓

Verification

↓

Close Sprint
```

Sprint tidak boleh dipaksa selesai.

---

# Sprint Governance

Perubahan Sprint mengikuti.

```
Roadmap

↓

Product Backlog

↓

Sprint Planning

↓

Sprint Execution

↓

Sprint Review

↓

Sprint Close
```

Sprint tidak boleh mengubah Roadmap secara langsung.

---

# Sprint Decision Tree

```
Task selesai?

↓

Ya

↓

Analyze berhasil?

↓

Ya

↓

Build berhasil?

↓

Ya

↓

Review selesai?

↓

Ya

↓

Quality Gate lolos?

↓

Ya

↓

Close Sprint

↓

Tidak

↓

Sprint Hardening
```

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 04_ROADMAP.md
- 05_CHANGELOG.md
- 06_DECISIONS.md
- 09_GIT_WORKFLOW.md
- 10_BACKLOG.md

---

# Working Agreement

Engineering Team menyepakati.

- Sprint menghasilkan capability.
- Sprint mengikuti Product Backlog.
- Quality Gate wajib dipenuhi.
- Sprint Hardening hanya untuk peningkatan kualitas.
- Scope Sprint tidak berubah setelah Sprint dimulai.
- Continuous Improvement dilakukan melalui Sprint Retrospective.

---

# Revision History

## Checkpoint 001

Initial Sprint Guide.

## Checkpoint 001.1

- Menambahkan Sprint Review.
- Menambahkan Sprint Report.
- Menambahkan Sprint Archive.

## Checkpoint 001.2

### Added

- Sprint Guide Scope
- Sprint Ownership
- Sprint Lifecycle 2.0
- Sprint Inputs
- Sprint Outputs
- Sprint Deliverable
- Sprint Hardening
- Sprint Freeze Rule
- Sprint Quality Gate
- Sprint Metrics
- Sprint Artifacts
- Sprint Retrospective
- Emergency Rule
- Sprint Decision Tree

### Changed

- Sprint Guide berkembang dari panduan Sprint menjadi panduan operasional Engineering Team.
- Menyesuaikan seluruh workflow dengan Engineering Playbook.
- Menyesuaikan referensi dokumentasi ke folder `engineering/`.
