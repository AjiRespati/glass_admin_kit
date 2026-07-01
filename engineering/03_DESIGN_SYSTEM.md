# Glass Admin Kit

> Design System

---

| Item | Value |
|------|-------|
| Project | Glass Admin Kit |
| Document | Design System |
| Version | Checkpoint 001.2 |
| Project Version | v0.0.1 |
| Codename | Foundation |
| Status | Active Development |
| Last Updated | 2026-07-02 |

---

# Purpose

Design System mendefinisikan bahasa visual resmi Glass Admin Kit.

Dokumen ini menjadi acuan seluruh Engineering Team dalam membangun antarmuka yang:

- konsisten
- modern
- reusable
- scalable
- responsive
- mudah dipelihara

---

# Design System Scope

Design System mengatur:

- Visual Language
- Design Tokens
- Theme
- Typography
- Color
- Spacing
- Radius
- Elevation
- Blur
- Motion
- Responsive Behavior
- Component Guideline

Design System **tidak menjelaskan implementasi Flutter**.

Implementasi dijelaskan pada:

- Architecture
- Code Style

---

# Design Philosophy

Glass Admin Kit menggunakan filosofi berikut.

> Beautiful by Design.
>
> Consistent by Default.
>
> Reusable by Architecture.

Visual yang baik bukan berasal dari kreativitas setiap halaman.

Visual yang baik berasal dari sistem yang konsisten.

---

# Design Principles

Seluruh Design System mengikuti prinsip berikut.

## Consistency

Seluruh halaman menggunakan aturan visual yang sama.

---

## Reusability

Component digunakan kembali.

Duplikasi visual dihindari.

---

## Simplicity

Lebih memilih visual sederhana daripada dekorasi berlebihan.

---

## Accessibility

Design harus dapat digunakan oleh sebanyak mungkin pengguna.

---

## Responsive First

Seluruh layout dirancang untuk:

- Mobile
- Tablet
- Desktop
- Web

---

## Theme Driven

Visual berasal dari Theme.

Bukan dari hardcoded color.

---

# Design Tokens

Seluruh nilai visual berasal dari Design Token.

Kategori token.

```
Color

Typography

Spacing

Radius

Opacity

Elevation

Blur

Duration

Breakpoint
```

Magic number tidak diperbolehkan.

---

# Token Ownership

Seluruh Design Token dimiliki oleh Core.

Feature tidak boleh membuat token sendiri.

Jika token baru diperlukan.

Lakukan:

```
Discussion

↓

Design Review

↓

Design System Update

↓

Implementation
```

---

# Color System

Seluruh warna berasal dari Theme.

Dilarang menggunakan:

```dart
Colors.blue
Colors.red
Colors.white
```

Gunakan:

```dart
context.colorScheme.primary
```

atau

```dart
GlassTheme.of(context)
```

---

# Typography

Typography mengikuti hirarki.

```
Display

Headline

Title

Body

Label
```

Font ditentukan melalui Theme.

---

# Spacing

Gunakan token.

Contoh.

```
AppSpacing.xs

AppSpacing.sm

AppSpacing.md

AppSpacing.lg

AppSpacing.xl
```

Tidak diperbolehkan.

```dart
SizedBox(height: 17)
```

---

# Radius

Gunakan.

```
AppRadius.sm

AppRadius.md

AppRadius.lg

AppRadius.xl
```

---

# Blur

Glass effect menggunakan token.

```
AppBlur.sm

AppBlur.md

AppBlur.lg
```

---

# Elevation

Elevation menggunakan token.

Hardcoded elevation tidak diperbolehkan.

---

# Motion

Animasi mengikuti prinsip.

- ringan
- halus
- konsisten
- tidak mengganggu

Seluruh durasi berasal dari token.

---

# Responsive Design

Seluruh layout mengikuti breakpoint resmi.

```
Mobile

Tablet

Desktop

Large Desktop
```

UI menggunakan abstraction.

```
context.responsive
```

---

# Glass Language

Glass Admin Kit menggunakan karakter visual.

- translucent
- layered
- soft shadow
- subtle blur
- rounded corner
- restrained animation

Glass effect digunakan untuk meningkatkan hierarchy, bukan sebagai dekorasi.

---

# Component Classification

Component dibagi menjadi beberapa level.

```
Foundation

↓

Primitive

↓

Composite

↓

Layout

↓

Feature
```

---

## Foundation

Contoh.

- Color
- Typography
- Radius
- Spacing
- Blur

---

## Primitive

Reusable component dasar.

Contoh.

- GlassButton
- GlassCard
- GlassChip
- GlassBadge

---

## Composite

Gabungan beberapa primitive.

Contoh.

- Sidebar
- Navigation Rail
- Toolbar
- Dashboard Tile

---

## Layout

Mengatur struktur halaman.

Contoh.

- GlassScaffold
- DashboardLayout
- ResponsiveLayout

---

## Feature

Component khusus feature.

Contoh.

- UserMenu
- StatisticsCard
- ActivityTimeline

---

# Component Promotion Rule

Apabila sebuah component digunakan oleh lebih dari satu feature.

Lakukan evaluasi.

```
Feature Component

↓

Used by Multiple Features

↓

Promote

↓

Core Component
```

Tujuan utama.

- mengurangi duplikasi
- meningkatkan konsistensi

---

# Design Governance

Perubahan Design System mengikuti alur.

```
Proposal

↓

Discussion

↓

ADR

↓

Design System Update

↓

Implementation
```

Design tidak boleh berubah langsung melalui implementasi.

---

# Design Review

Design direview pada setiap Sprint.

Checklist.

- Theme digunakan?
- Token digunakan?
- Typography konsisten?
- Responsive benar?
- Glass effect konsisten?
- Component reusable?
- Tidak ada hardcoded value?

---

# Accessibility

Glass Admin Kit mempertimbangkan.

- Contrast
- Font Scaling
- Touch Target
- Keyboard Navigation
- Focus State

Accessibility merupakan bagian dari kualitas.

Bukan fitur tambahan.

---

# Design Evolution

Design System dapat berkembang.

Namun seluruh perubahan mengikuti.

```
Discussion

↓

ADR

↓

Design System Update

↓

Implementation

↓

Sprint Review
```

---

# Future Design System

Area yang akan dikembangkan.

- Iconography
- Illustration
- Motion Guideline
- Loading State
- Empty State
- Skeleton
- Charts
- Data Visualization

---

# Working Agreement

Engineering Team menyepakati.

- Theme Driven UI
- Token First
- Responsive First
- Accessibility First
- Reusable Component
- Design Governance

---

# Revision History

## Checkpoint 001

Initial Design System.

## Checkpoint 001.2

### Added

- Design System Scope
- Token Ownership
- Component Classification
- Component Promotion Rule
- Design Governance
- Design Review
- Accessibility
- Design Evolution

### Changed

- Mengganti istilah "Widget" menjadi "Component" pada konteks Design System.
- Menyesuaikan referensi ke folder `engineering/`.
- Design System berkembang dari kumpulan token menjadi Visual Governance.
