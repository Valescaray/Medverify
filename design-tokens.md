# MedVerify Design Tokens

This document defines the minimal semantic design token system for the MedVerify MVP, extracted from the provided UI designs.

## Color Tokens

### Brand & Core
| Token | Value | Description |
| :--- | :--- | :--- |
| `color.primary` | `#2563EB` | Main brand blue (Buttons, Icons) |
| `color.secondary` | `#0EA5E9` | Accent blue (Interactive elements, tags) |
| `color.background.brand` | `#0A192F` | Dark navy background for login branding |
| `color.background.default` | `#F8FAFC` | Main page background color |
| `color.surface` | `#FFFFFF` | Card, container, and input backgrounds |

### Semantic & Feedback
| Token | Value | Description |
| :--- | :--- | :--- |
| `color.status.warning` | `#D97706` | Warning states (Content ratio limits) |
| `color.status.error` | `#DC2626` | Error messages and critical alerts |
| `color.status.success` | `#16A34A` | Success messages and verified checks |
| `color.border.default` | `#E2E8F0` | Default border for inputs and cards |

### Text
| Token | Value | Description |
| :--- | :--- | :--- |
| `color.text.heading` | `#0F172A` | Primary heading text |
| `color.text.body` | `#475569` | Standard body and label text |
| `color.text.muted` | `#64748B` | Secondary/subtle text |
| `color.text.link` | `#2563EB` | Hyperlinks |
| `color.text.inverse` | `#FFFFFF` | Text on dark backgrounds |

---

## Typography Tokens

### Scale
| Token | Size | Weight | Line Height |
| :--- | :--- | :--- | :--- |
| `text.h1` | `2rem` (32px) | `700` | `1.2` |
| `text.h2` | `1.5rem` (24px) | `700` | `1.3` |
| `text.h3` | `1.25rem` (20px) | `600` | `1.4` |
| `text.body` | `1rem` (16px) | `400` | `1.5` |
| `text.small` | `0.875rem` (14px) | `400` | `1.5` |
| `text.tiny` | `0.75rem` (12px) | `400` | `1.5` |

---

## Spacing Tokens

| Token | Value | Output (px) |
| :--- | :--- | :--- |
| `space.xs` | `0.25rem` | 4px |
| `space.sm` | `0.5rem` | 8px |
| `space.md` | `1rem` | 16px |
| `space.lg` | `1.5rem` | 24px |
| `space.xl` | `2rem` | 32px |
| `space.2xl` | `3rem` | 48px |

---

## Border Radius Tokens

| Token | Value | Description |
| :--- | :--- | :--- |
| `radius.sm` | `4px` | Small elements (tags, subtle cards) |
| `radius.md` | `8px` | Standard cards and modals |
| `radius.lg` | `12px` | Primary inputs and buttons |

---

## Elevation Tokens

| Token | Value | Description |
| :--- | :--- | :--- |
| `shadow.sm` | `0px 1px 2px rgba(0,0,0,0.05)` | Subtle depth for cards |
| `shadow.md` | `0px 4px 6px rgba(0,0,0,0.07)` | Standard elevation for interactive pieces |
