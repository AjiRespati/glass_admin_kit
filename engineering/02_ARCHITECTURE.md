# Glass Admin Kit

> Software Architecture

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Software Architecture |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Dokumen ini mendefinisikan arsitektur resmi Glass Admin Kit.

Architecture menjadi kontrak engineering yang mengatur:

- struktur project
- pembagian tanggung jawab
- arah dependency
- komunikasi antar layer
- batas antar modul

Dokumen ini tidak menjelaskan implementasi detail.

Implementasi detail dijelaskan pada:

- Design System
- Code Style
- Engineering Handbook

---

# Architecture Goals

Glass Admin Kit dirancang agar:

- mudah dipahami
- mudah dipelihara
- mudah diuji
- mudah dikembangkan
- mudah dipisahkan menjadi package bila diperlukan

---

# Architecture Principles

Seluruh arsitektur mengikuti prinsip berikut.

## Feature First

Project dibagi berdasarkan feature.

Bukan berdasarkan layer global.

---

## High Cohesion

Seluruh file yang saling berhubungan berada dalam feature yang sama.

---

## Low Coupling

Feature tidak bergantung pada feature lain.

Komunikasi dilakukan melalui Core atau Shared.

---

## Composition over Inheritance

Lebih mengutamakan komposisi widget dibanding pewarisan.

---

## Single Responsibility

Setiap class memiliki satu tanggung jawab utama.

---

## Dependency Direction

Dependency selalu mengarah ke bawah.

Core tidak boleh bergantung pada Feature.

Feature tidak boleh saling bergantung.

---

# Architecture Overview

```
Application

↓

Features

↓

Core

↓

Shared Resources
```

---

# Layer Responsibility

## App

Bertanggung jawab terhadap:

- bootstrap
- lifecycle
- routing
- application initialization

Tidak mengandung business logic.

---

## Features

Setiap feature bersifat independen.

Feature berisi:

- pages
- widgets
- providers
- repositories
- models

Feature tidak boleh mengetahui implementasi feature lain.

---

## Core

Core merupakan fondasi project.

Berisi:

- Theme
- Responsive
- Services
- Extensions
- Tokens
- Utilities
- Reusable Widgets

Core dapat digunakan oleh seluruh feature.

Core tidak boleh bergantung pada feature.

---

## Shared

Shared digunakan apabila resource digunakan oleh lebih dari satu feature.

Contoh:

- enums
- models
- mixins
- shared extensions

---

# Dependency Rules

Dependency yang diperbolehkan:

```
Feature

↓

Core
```

```
Feature

↓

Shared
```

Dependency yang tidak diperbolehkan:

```
Feature A

↓

Feature B
```

```
Core

↓

Feature
```

```
Shared

↓

Feature
```

---

# Feature Structure

```
feature/

models/

repositories/

providers/

pages/

widgets/
```

Setiap feature memiliki struktur yang sama.

---

# State Management

State Management menggunakan Riverpod.

Alur data:

```
Repository

↓

Provider

↓

Widget
```

Widget tidak boleh mengakses repository secara langsung.

---

# Routing

Seluruh routing menggunakan GoRouter.

Routing hanya berada pada layer App.

Feature hanya menyediakan Page.

---

# Theme Architecture

Seluruh tampilan menggunakan Theme.

Widget tidak boleh menggunakan warna hardcoded.

Seluruh warna berasal dari:

- Theme
- Theme Extension
- Design Token

---

# Responsive Architecture

Responsive merupakan bagian dari Core.

UI menggunakan abstraction.

Gunakan:

```
context.responsive
```

Hindari penggunaan MediaQuery secara langsung pada Page.

---

# Design Tokens

Seluruh nilai visual berasal dari Design Token.

Contoh:

- spacing
- radius
- opacity
- blur
- elevation
- typography

Magic number tidak diperbolehkan.

---

# Reusable Component Strategy

Reusable component berada pada Core.

Contoh:

- GlassCard
- GlassButton
- GlassSidebar
- GlassDialog

Widget yang digunakan lebih dari satu feature harus dipindahkan ke Core.

---

# Architecture Governance

Perubahan arsitektur tidak boleh dilakukan secara langsung.

Workflow yang digunakan:

```
Discussion

↓

ADR

↓

Architecture Update

↓

Implementation

↓

Review
```

Architecture selalu menjadi acuan implementasi.

---

# Architecture Ownership

Architecture dimiliki oleh Engineering Team.

Seluruh anggota Engineering Team bertanggung jawab menjaga konsistensi arsitektur.

Apabila implementasi membutuhkan perubahan struktur, dependency, atau responsibility, perubahan tersebut harus melalui ADR.

---

# Architecture Review

Architecture direview pada akhir setiap Sprint.

Checklist review:

- Struktur folder tetap konsisten.
- Dependency sesuai aturan.
- Tidak ada circular dependency.
- Feature tetap independen.
- Core tetap bersih.
- Shared tidak berkembang menjadi dumping ground.
- Tidak ada shortcut yang melanggar arsitektur.

Temuan Architecture Review menjadi masukan untuk Sprint berikutnya.

---

# Architecture Evolution

Architecture diperbolehkan berkembang.

Namun seluruh perubahan mengikuti alur berikut.

```
Discussion

↓

ADR

↓

Architecture Update

↓

Implementation

↓

Sprint Review
```

Perubahan arsitektur harus memiliki alasan yang jelas dan terdokumentasi.

---

# Architecture Quality Attributes

Arsitektur dinilai berdasarkan:

- Readability
- Maintainability
- Scalability
- Testability
- Reusability
- Consistency
- Simplicity

---

# Future Architecture

Seiring perkembangan project, arsitektur dapat diperluas dengan:

- Plugin Architecture
- Module System
- Package Extraction
- Offline First Strategy
- Multi Platform Optimization

Perubahan tersebut harus melalui ADR.

---

# Working Agreement

Engineering Team menyepakati:

- Feature First Architecture
- Low Coupling
- High Cohesion
- Documentation First
- Architecture First
- Dependency Direction
- Sprint Based Development

---

# Revision History

## Checkpoint 001

Initial Software Architecture.

## Checkpoint 001.2

### Added

- Architecture Scope
- Architecture Governance
- Architecture Ownership
- Architecture Review
- Architecture Evolution
- Architecture Quality Attributes

### Changed

- Mengganti istilah "Developer" menjadi "Engineering Team".
- Menyesuaikan workflow dengan Sprint Based Development.
- Menyesuaikan referensi dokumentasi ke folder `engineering/`.
