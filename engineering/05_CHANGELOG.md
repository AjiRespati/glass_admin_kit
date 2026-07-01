# Glass Admin Kit

> Changelog

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Changelog |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Changelog mencatat perubahan penting yang telah menjadi bagian resmi dari Glass Admin Kit.

Dokumen ini ditujukan untuk membantu seluruh stakeholder memahami perkembangan produk dari waktu ke waktu.

Changelog **bukan** riwayat implementasi.

Riwayat implementasi berada pada Git History.

---

# Changelog Scope

CHANGELOG hanya mencatat perubahan yang telah menjadi bagian dari:

- Milestone
- Release

CHANGELOG **tidak mencatat**:

- Commit
- Pull Request
- Sprint
- Task (GAK)
- Refactor kecil
- Perubahan internal yang tidak menghasilkan capability baru

---

# Changelog Philosophy

Glass Admin Kit mengikuti prinsip:

> Document capabilities, not implementation details.

Yang dicatat adalah:

- capability baru
- perubahan yang berdampak
- perubahan yang terlihat oleh pengguna atau developer framework

Bukan daftar commit.

Contoh yang baik:

```
Added Responsive Layout System.
```

Contoh yang kurang baik:

```
Refactor ResponsiveProvider.
```

---

# Ownership

Product Owner

- menyetujui Release.

Technical Lead

- menyusun Release Notes.
- memperbarui CHANGELOG.

Implementation Engineer

- menyediakan informasi implementasi yang diperlukan.
- tidak memperbarui CHANGELOG secara langsung.

---

# Release Workflow

Perubahan mengikuti alur berikut.

```
Sprint

↓

Sprint Review

↓

Milestone Complete

↓

Prepare Release Notes

↓

Update CHANGELOG

↓

Git Tag

↓

Release
```

CHANGELOG diperbarui hanya pada tahap Release Notes.

---

# Changelog Governance

CHANGELOG diperbarui apabila:

- Milestone selesai.
- Release dipublikasikan.

CHANGELOG tidak diperbarui selama Sprint masih berjalan.

---

# Development Hierarchy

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

Hubungan dengan CHANGELOG.

| Level | Dicatat |
|---------|----------|
| Release | ✅ |
| Milestone | ✅ |
| Sprint | ❌ |
| Task | ❌ |
| Commit | ❌ |

---

# Versioning Policy

Glass Admin Kit menggunakan Semantic Versioning.

```
MAJOR.MINOR.PATCH
```

Contoh.

```
0.0.1

0.1.0

0.5.0

0.9.0

1.0.0
```

---

## Major

Breaking Changes.

---

## Minor

Capability baru.

---

## Patch

Bug Fix.

---

# Release Status

| Version | Codename | Status |
|-----------|-----------|--------|
| v0.0.1 | Foundation | Active Development |
| v0.1.0 | Alpha | Planned |
| v0.5.0 | Beta | Planned |
| v0.9.0 | RC | Planned |
| v1.0.0 | Stable | Planned |

---

# [Unreleased]

Perubahan yang telah selesai namun belum menjadi bagian Release resmi.

Bagian ini digunakan sebagai draft Release Notes.

Ketika Milestone selesai.

Seluruh isi dipindahkan ke versi yang sesuai.

---

# [0.0.1] Foundation

Status

🚧 In Progress

---

## Milestone

Foundation

---

## Goal

Membangun pondasi engineering Glass Admin Kit.

---

## Added

### Engineering Foundation

- Engineering Playbook
- Software Architecture
- Design System
- Product Roadmap
- Product Backlog
- Sprint Guide

---

### Core Foundation

- Project Bootstrap
- Theme System
- Responsive Engine
- Design Tokens
- Glass Scaffold

---

### Development Workflow

- Sprint Based Development
- Milestone Driven Release
- Architecture Decision Records
- Engineering Governance

---

## Changed

None.

---

## Fixed

None.

---

## Removed

None.

---

## Deprecated

None.

---

## Security

None.

---

# Future Releases

## v0.1.0 Alpha

Target Capability.

- Component Library
- Dashboard Experience
- Responsive Demo

---

## v0.5.0 Beta

Target Capability.

- Authentication
- Repository Layer
- Data Layer
- Mock Service

---

## v0.9.0 RC

Target Capability.

- Stabilization
- Bug Fixing
- Performance Improvement

---

## v1.0.0 Stable

Target Capability.

- Production Ready
- Complete Documentation
- Performance Optimization
- Accessibility

---

# Milestone Exit Checklist

Sebelum Milestone dinyatakan selesai.

- [ ] Seluruh Sprint selesai.
- [ ] Deliverable selesai.
- [ ] Sprint Review selesai.
- [ ] Technical Debt diterima.
- [ ] Dokumentasi sinkron.

---

# Release Checklist

Sebelum Release dipublikasikan.

- [ ] Milestone selesai.
- [ ] Build berhasil.
- [ ] flutter analyze bersih.
- [ ] CHANGELOG diperbarui.
- [ ] Version diperbarui.
- [ ] Git Tag dibuat.

---

# Revision Policy

CHANGELOG boleh diperbaiki apabila:

- typo
- formatting
- tautan dokumentasi

Isi Release yang telah dipublikasikan tidak boleh diubah.

Perubahan capability dicatat pada Release berikutnya.

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 04_ROADMAP.md
- 06_DECISIONS.md
- 10_BACKLOG.md
- 11_SPRINT_GUIDE.md

---

# Revision History

## Checkpoint 001

Initial Changelog.

## Checkpoint 001.1

- Changelog mengikuti Milestone.
- Menambahkan Changelog Policy.

## Checkpoint 001.2

### Added

- Changelog Scope
- Changelog Philosophy
- Ownership
- Release Workflow
- Changelog Governance
- Revision Policy

### Changed

- CHANGELOG berfokus pada capability, bukan implementasi.
- Menambahkan Release Candidate (RC).
- Menyesuaikan workflow dengan Sprint Based Development.
- Menyesuaikan referensi dokumentasi ke folder engineering.
