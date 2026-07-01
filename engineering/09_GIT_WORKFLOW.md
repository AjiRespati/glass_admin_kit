# Glass Admin Kit

> Git Workflow

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Git Workflow |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Dokumen ini mendefinisikan workflow Git resmi Glass Admin Kit.

Tujuan utama:

- menjaga histori project
- mempermudah kolaborasi
- menjaga kualitas merge
- mendukung Sprint Based Development
- menghasilkan histori engineering yang jelas

---

# Git Workflow Scope

Git Workflow mengatur:

- Branch Strategy
- Commit Convention
- Merge Policy
- Tagging
- Release
- Repository History

Git Workflow tidak mengatur:

- Architecture
- Design System
- Backlog
- Sprint Planning

---

# Workflow Philosophy

Git bukan sekadar tempat menyimpan kode.

Git merupakan histori resmi engineering project.

Setiap commit harus menceritakan perubahan yang dilakukan.

Histori Git harus mudah dibaca beberapa tahun kemudian.

---

# Ownership

## Product Owner

Bertanggung jawab terhadap:

- persetujuan Release

---

## Technical Lead

Bertanggung jawab terhadap:

- review
- merge approval
- release approval
- repository quality

---

## Implementation Engineer

Bertanggung jawab terhadap:

- implementasi
- commit
- push
- branch management

---

# Branch Strategy

Repository menggunakan branch berikut.

```
main

develop

feature/*

release/*

hotfix/*
```

---

## main

Berisi kode production.

Branch ini harus selalu stabil.

---

## develop

Branch integrasi.

Seluruh feature selesai akan digabungkan ke develop.

---

## feature/*

Digunakan untuk implementasi Sprint.

Contoh.

```
feature/gak-001-bootstrap

feature/gak-002-theme

feature/gak-008-glass-card
```

---

## release/*

Digunakan ketika mempersiapkan Release.

Contoh.

```
release/v0.1.0
```

---

## hotfix/*

Digunakan untuk perbaikan production.

Contoh.

```
hotfix/login-crash
```

---

# Branch Lifecycle

```
main

↓

develop

↓

feature/gak-001

↓

Review

↓

Merge

↓

develop

↓

release/v0.1.0

↓

main
```

---

# Branch Naming

Gunakan format berikut.

Feature.

```
feature/gak-001-bootstrap
```

Bug.

```
bugfix/login
```

Hotfix.

```
hotfix/navigation
```

Release.

```
release/v0.1.0
```

---

# Commit Philosophy

Satu commit.

↓

Satu tujuan.

Commit harus dapat dipahami tanpa membaca seluruh project.

---

# Commit Convention

Glass Admin Kit menggunakan Conventional Commits.

Contoh.

```
feat(theme): implement design tokens

fix(router): prevent redirect loop

refactor(core): simplify responsive engine

docs(architecture): update dependency rules

test(repository): add repository tests
```

---

# Commit Rules

Commit tidak boleh mencampurkan beberapa perubahan besar.

Hindari.

- feature baru
- refactor
- bug fix

dalam satu commit.

---

# Merge Policy

Merge hanya diperbolehkan apabila.

- build berhasil
- flutter analyze bersih
- review selesai
- dokumentasi tetap konsisten
- tidak ada blocker

---

# Pull Request Checklist

Sebelum merge.

Pastikan.

- [ ] Build berhasil.
- [ ] flutter analyze bersih.
- [ ] Test berhasil.
- [ ] Dokumentasi sinkron.
- [ ] Code Review selesai.
- [ ] Tidak ada conflict.

---

# Release Workflow

```
Sprint

↓

Sprint Review

↓

Merge

↓

Milestone

↓

Update CHANGELOG

↓

Git Tag

↓

Release
```

---

# Tag Policy

Tag dibuat hanya setelah.

- Milestone selesai.
- CHANGELOG diperbarui.
- Release siap dipublikasikan.

Format.

```
v0.0.1

v0.1.0

v0.5.0

v0.9.0

v1.0.0
```

---

# Repository History

Repository harus memiliki histori yang:

- konsisten
- mudah dibaca
- mudah ditelusuri
- mudah di-review

Histori Git merupakan bagian dari dokumentasi engineering.

---

# Recovery Strategy

Apabila terjadi kesalahan.

Gunakan.

```
git revert
```

Hindari.

```
git push --force
```

Force push hanya diperbolehkan pada kondisi darurat dan dengan persetujuan Technical Lead.

---

# Never Rewrite Published History

Commit yang telah dipublikasikan tidak boleh diubah.

Gunakan:

- revert
- commit baru

Jangan mengubah histori yang telah digunakan anggota tim lain.

---

# Git Anti-pattern

Hindari commit seperti.

```
update

fix

test

aaaa

123
```

Gunakan pesan commit yang deskriptif.

---

# Commit Decision Tree

```
Feature Baru?

↓

feat

↓

Bug Fix?

↓

fix

↓

Refactor?

↓

refactor

↓

Documentation?

↓

docs

↓

Testing?

↓

test

↓

Style?

↓

style

↓

Build?

↓

build

↓

CI/CD?

↓

ci

↓

Chore?

↓

chore
```

---

# Repository Review

Repository direview setiap Sprint.

Checklist.

- Branch tetap bersih.
- Commit mudah dipahami.
- Merge sesuai workflow.
- Tag sesuai Release.
- Tidak ada force push.
- Dokumentasi sinkron.

---

# Git Workflow Evolution

Perubahan Git Workflow mengikuti.

```
Discussion

↓

ADR

↓

Documentation Update

↓

Implementation

↓

Review
```

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 04_ROADMAP.md
- 05_CHANGELOG.md
- 06_DECISIONS.md
- 10_BACKLOG.md
- 11_SPRINT_GUIDE.md

---

# Working Agreement

Engineering Team menyepakati.

- Small Commit Philosophy
- Conventional Commits
- Review Before Merge
- Never Rewrite Published History
- Sprint Based Development
- Release Through Milestone

---

# Revision History

## Checkpoint 001

Initial Git Workflow.

## Checkpoint 001.2

### Added

- Git Workflow Scope
- Workflow Philosophy
- Ownership
- Branch Lifecycle
- Branch Naming
- Commit Philosophy
- Merge Policy
- Pull Request Checklist
- Repository Review
- Recovery Strategy
- Never Rewrite Published History
- Git Anti-pattern
- Commit Decision Tree
- Git Workflow Evolution

### Changed

- Git Workflow berkembang dari panduan penggunaan Git menjadi bagian dari Engineering Workflow.
- Menyesuaikan referensi dokumentasi ke folder `engineering/`.
