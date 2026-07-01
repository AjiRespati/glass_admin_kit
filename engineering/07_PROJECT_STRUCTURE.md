# Glass Admin Kit

> Project Structure and Organization

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Project Structure and Organization |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Dokumen ini mendefinisikan struktur organisasi project Glass Admin Kit.

Tujuan utama:

- menjaga struktur project tetap konsisten
- mempermudah navigasi source code
- memperjelas tanggung jawab setiap folder
- mencegah coupling antar module
- menjaga scalability jangka panjang

Dokumen ini menjelaskan **organisasi project**, bukan implementasi detail.

---

# Project Scope

Project Structure mengatur:

- organisasi folder
- ownership
- dependency
- module boundary
- file placement
- naming convention

Implementasi detail mengikuti:

- Engineering Handbook
- Architecture
- Design System
- Code Style

---

# Structure Philosophy

Struktur project dibuat untuk:

- mempermudah maintenance
- mempermudah onboarding
- meminimalkan coupling
- meningkatkan reusability
- memudahkan scaling

Folder bukan sekadar tempat menyimpan file.

Folder merepresentasikan tanggung jawab.

---

# Project Root

```
project/

android/

ios/

web/

macos/

linux/

windows/

assets/

engineering/

lib/

test/

tool/

scripts/
```

---

# Source Structure

```
lib/

app/

core/

features/

shared/
```

---

# Folder Responsibilities

## app/

Berisi:

- bootstrap
- routing
- application initialization
- dependency registration

Owner

Application Layer

---

## core/

Berisi resource yang digunakan seluruh project.

Contoh:

- theme
- tokens
- responsive
- services
- reusable components
- extensions
- utilities

Owner

Engineering Team

---

## features/

Berisi implementasi setiap feature.

Setiap feature berdiri sendiri.

Owner

Feature Team

---

## shared/

Berisi resource lintas feature.

Contoh:

- enums
- shared models
- mixins
- constants

Owner

Engineering Team

---

# Feature Structure

Setiap feature menggunakan struktur yang sama.

```
feature/

models/

repositories/

providers/

pages/

widgets/
```

Tidak diperbolehkan membuat struktur berbeda tanpa ADR.

---

# Folder Ownership

| Folder | Owner |
|----------|-------|
| app | Application Layer |
| core | Engineering Team |
| features | Feature Team |
| shared | Engineering Team |
| engineering | Engineering Team |
| test | Engineering Team |

Ownership menentukan siapa yang bertanggung jawab menjaga kualitas folder tersebut.

---

# Folder Rules

## app

Tidak mengandung business logic.

---

## core

Tidak boleh bergantung pada Feature.

---

## features

Tidak boleh saling bergantung.

---

## shared

Tidak boleh berisi business logic.

---

## engineering

Berisi seluruh dokumentasi engineering.

Tidak berisi source code.

---

# Module Boundary

Dependency yang diperbolehkan.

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

Dependency yang tidak diperbolehkan.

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

# Promotion Rule

Resource yang digunakan lebih dari satu feature harus dievaluasi.

Contoh.

Widget

↓

Digunakan dua feature

↓

Promote

↓

Core Component

---

Model

↓

Digunakan banyak feature

↓

Shared Model

---

Service

↓

Digunakan seluruh project

↓

Core Service

---

# File Placement Decision Tree

```
Digunakan satu Feature?

↓

Ya

↓

features/

↓

Tidak

↓

Digunakan seluruh project?

↓

Ya

↓

core/

↓

Tidak

↓

shared/
```

Apabila masih ragu.

Diskusikan sebelum implementasi.

---

# Naming Convention

Folder.

```
snake_case
```

File.

```
snake_case
```

Widget.

```
PascalCase
```

Provider.

```
xxx_provider.dart
```

Repository.

```
xxx_repository.dart
```

Model.

```
xxx_model.dart
```

---

# Package Strategy

Apabila suatu module memenuhi seluruh syarat berikut.

- reusable
- independen
- minim dependency
- digunakan banyak project

Module dapat dipisahkan menjadi package terpisah.

Contoh.

```
glass_design_tokens

glass_components

glass_responsive
```

---

# Project Growth Strategy

Pertumbuhan project mengikuti.

```
Feature

↓

Module

↓

Package

↓

Reusable Framework
```

Perubahan dilakukan secara bertahap.

---

# Structure Review

Structure direview pada setiap Sprint.

Checklist.

- Folder tetap konsisten.
- Tidak ada dumping folder.
- Dependency benar.
- Feature tetap independen.
- Core tetap bersih.
- Shared tidak membesar tanpa alasan.

---

# Structure Evolution

Perubahan struktur project mengikuti.

```
Discussion

↓

ADR

↓

Project Structure Update

↓

Implementation

↓

Sprint Review
```

Perubahan struktur tidak dilakukan langsung pada implementasi.

---

# Anti-pattern

Hindari folder berikut.

```
misc/

helper/

temp/

new/

backup/
```

Folder tersebut biasanya menjadi indikasi struktur mulai kehilangan arah.

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 02_ARCHITECTURE.md
- 03_DESIGN_SYSTEM.md
- 06_DECISIONS.md
- 08_CODE_STYLE.md

---

# Working Agreement

Engineering Team menyepakati.

- Feature First Organization
- Single Responsibility
- Low Coupling
- High Cohesion
- Reusable Components
- Promotion Rule
- Structure Governance

---

# Revision History

## Checkpoint 001

Initial Project Structure.

## Checkpoint 001.2

### Added

- Project Scope
- Structure Philosophy
- Folder Ownership
- Folder Rules
- Module Boundary
- Promotion Rule
- File Placement Decision Tree
- Package Strategy
- Structure Review
- Structure Evolution
- Anti-pattern

### Changed

- Dokumen berkembang dari "struktur folder" menjadi "Project Structure and Organization".
- Menambahkan folder `engineering/` sebagai pusat dokumentasi engineering.
- Menyesuaikan seluruh istilah agar konsisten dengan Engineering Playbook.
