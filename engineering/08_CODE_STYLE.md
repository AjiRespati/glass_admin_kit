# Glass Admin Kit

> Code Style Guide

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Code Style Guide |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Dokumen ini mendefinisikan standar penulisan kode Glass Admin Kit.

Tujuan utama:

- meningkatkan readability
- menjaga konsistensi
- mempermudah review
- mempermudah maintenance
- mempermudah kolaborasi manusia dan AI

Code Style berlaku untuk seluruh source code project.

---

# Code Style Scope

Code Style mengatur:

- naming
- formatting
- file organization
- widget style
- readability
- complexity
- comments
- TODO
- error handling

Code Style **tidak mengatur**:

- architecture
- design system
- backlog
- roadmap

---

# Philosophy

Glass Admin Kit mengikuti prinsip berikut.

> Code is written for humans first.

Compiler hanya membutuhkan kode yang benar.

Engineering Team membutuhkan kode yang mudah dipahami.

Readability selalu lebih penting daripada kepintaran implementasi.

---

# Ownership

Engineering Team bertanggung jawab menjaga konsistensi Code Style.

Reviewer memastikan seluruh perubahan mengikuti dokumen ini.

Implementation Engineer mengikuti aturan yang telah ditetapkan.

---

# General Principles

Seluruh implementasi mengikuti prinsip berikut.

- sederhana
- konsisten
- eksplisit
- mudah dibaca
- mudah diuji
- mudah dirawat

---

# Naming Convention

## Folder

Gunakan:

```
snake_case
```

---

## File

Gunakan:

```
snake_case.dart
```

---

## Class

Gunakan:

```
PascalCase
```

---

## Variable

Gunakan:

```
camelCase
```

---

## Constant

Gunakan:

```
camelCase
```

contoh

```dart
const defaultPadding = 16;
```

---

## Private Member

Gunakan prefix.

```dart
_myVariable
```

---

# File Naming

Provider

```
user_provider.dart
```

Repository

```
user_repository.dart
```

Model

```
user_model.dart
```

Service

```
auth_service.dart
```

Extension

```
context_extension.dart
```

---

# Import Order

Urutan import.

```
Dart SDK

↓

Flutter SDK

↓

Third Party

↓

Project Package

↓

Relative Import
```

Gunakan satu baris kosong di antara setiap kelompok.

---

# Widget Style

Prioritaskan.

```
StatelessWidget
```

Gunakan StatefulWidget hanya apabila benar-benar diperlukan.

Component harus kecil dan fokus pada satu tanggung jawab.

---

# Readability Rules

Nama harus menjelaskan maksud.

Baik.

```dart
final primaryColor = ...
```

Kurang baik.

```dart
final c = ...
```

---

Baik.

```dart
if (isAuthenticated)
```

Kurang baik.

```dart
if (ok)
```

---

Hindari singkatan yang tidak umum.

---

# Const & Final

Gunakan:

```
const
```

apabila memungkinkan.

Gunakan:

```
final
```

untuk seluruh object yang tidak berubah.

Hindari penggunaan:

```
var
```

apabila tipe sudah jelas.

---

# Complexity Rules

Function.

Maksimum.

40 baris.

---

Widget.

Maksimum.

150 baris.

---

Nesting.

Maksimum.

3 level.

---

Apabila melebihi.

Lakukan refactor.

---

# Component Composition

Lebih pilih.

```
Small Component

↓

Compose
```

Daripada.

```
Large Component

↓

Many Responsibilities
```

---

# Comment Policy

Komentar menjelaskan:

WHY

Bukan.

WHAT

Contoh yang baik.

```dart
// Delay diperlukan untuk menunggu animasi selesai.
```

Contoh yang buruk.

```dart
// Increment counter.
counter++;
```

Kode yang baik tidak membutuhkan komentar untuk menjelaskan hal yang sudah jelas.

---

# TODO Policy

Gunakan format.

```
TODO(AR):
```

atau.

```
TODO(GAK-021):
```

Jangan menggunakan.

```
TODO
```

tanpa identitas.

TODO harus dapat ditelusuri.

---

# Error Handling

Jangan mengabaikan exception.

Tidak diperbolehkan.

```dart
catch (e) {}
```

Gunakan.

- log
- wrap
- rethrow bila diperlukan

Error harus ditangani secara eksplisit.

---

# Responsive Style

Gunakan abstraction.

```
context.responsive
```

Hindari penggunaan MediaQuery secara langsung pada Page.

---

# Theme Usage

Seluruh warna berasal dari Theme.

Tidak diperbolehkan.

```dart
Colors.red
```

Gunakan.

```dart
context.colorScheme.error
```

atau Theme Extension.

---

# Design Token Usage

Gunakan Design Token.

Contoh.

```
AppSpacing.md

AppRadius.lg

AppBlur.md
```

Magic number tidak diperbolehkan.

---

# Linter Wins

Apabila terjadi perbedaan pendapat mengenai style.

Ikuti aturan linter.

Konsistensi lebih penting daripada preferensi pribadi.

---

# Code Review Checklist

Reviewer memastikan.

- Naming benar.
- Import benar.
- Const digunakan.
- Final digunakan.
- Theme digunakan.
- Token digunakan.
- Responsive benar.
- Complexity sesuai.
- Tidak ada dead code.
- Tidak ada magic number.

---

# Golden Rules

1. Readability over cleverness.

2. Simplicity over complexity.

3. Reusability over duplication.

4. Composition over inheritance.

5. Consistency over personal preference.

---

# Evolution

Perubahan Code Style mengikuti.

```
Discussion

↓

Proposal

↓

Documentation Update

↓

Implementation

↓

Review
```

Code Style tidak berubah melalui implementasi langsung.

---

# Related Documents

- 01_ENGINEERING_HANDBOOK.md
- 02_ARCHITECTURE.md
- 03_DESIGN_SYSTEM.md
- 07_PROJECT_STRUCTURE.md
- 09_GIT_WORKFLOW.md

---

# Working Agreement

Engineering Team menyepakati.

- Readability First
- Small Component Philosophy
- Design Token First
- Theme Driven UI
- Responsive by Default
- Linter Wins
- Continuous Improvement

---

# Revision History

## Checkpoint 001

Initial Code Style Guide.

## Checkpoint 001.2

### Added

- Code Style Scope
- Philosophy
- Ownership
- Readability Rules
- Complexity Rules
- Comment Policy
- TODO Policy
- Error Handling
- Linter Wins
- Golden Rules
- Code Review Checklist
- Evolution

### Changed

- Mengganti istilah "Developer" menjadi "Engineering Team".
- Menyesuaikan referensi dokumentasi ke folder `engineering/`.
- Code Style difokuskan pada aturan yang objektif dan dapat diukur.
