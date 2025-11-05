# 🎨 Figma Pixel Standard Document

**Version:** 1.0  
**Owner:** Design Systems Team  
**Last Updated:** November 2025  

---

## 🧭 Purpose

This document defines the **Figma pixel and coding standards** for all enterprise design projects.  
It ensures that every design created in Figma is **pixel-perfect**, **consistent**, and **developer-ready** for accurate implementation across platforms.

---

## 🧩 1. Pixel Definition & Alignment

### Rules
- All UI components must align to a **4px** or **8px** grid.  
- All dimensions (width, height, padding, margins) must be multiples of the base grid unit.  
- Avoid fractional pixels — all measurements must be integers.

### Examples

| Element | Grid Multiple | Example Sizes |
|----------|----------------|----------------|
| Icons | 4px | 24×24, 32×32 |
| Buttons | 8px | 40×40, 48×48 |
| Spacing | 4px / 8px | 8, 12, 16, 20, 24 |
| Borders | 1px | 1px solid |

**Figma Setup:**  
- Enable “Snap to Pixel Grid”  
- Use “Pixel Preview” for final checks (`View → Pixel Preview`)

---

## 🎨 2. Color Standards

### Rules
- Use only **approved brand color tokens**.  
- Colors must pass **WCAG 2.1 AA** contrast requirements.

### Palette

| Token | HEX | Usage |
|--------|------|-------|
| `--color-primary` | `#2563EB` | Buttons, links |
| `--color-secondary` | `#64748B` | Secondary text |
| `--color-bg` | `#FFFFFF` | Page background |
| `--color-border` | `#E5E7EB` | Dividers, strokes |

### Figma Best Practices
- Define all colors under **Color Styles**.  
- Use descriptive names: `Primary/Default`, `Text/Muted`, etc.  
- Validate accessibility using the **Contrast plugin**.

---

## 🧱 3. Typography System

### Rules
Use standardized text tokens for consistent type hierarchy.

| Token | Font | Size (px) | Line Height | Weight |
|--------|------|------------|--------------|--------|
| `--text-h1` | Inter | 32 | 40 | 700 |
| `--text-h2` | Inter | 24 | 32 | 600 |
| `--text-body` | Inter | 16 | 24 | 400 |
| `--text-small` | Inter | 14 | 20 | 400 |

### Figma Tips
- Create and reuse **Text Styles**.  
- Ensure line heights follow the 4px baseline grid.  
- Avoid arbitrary font weights or sizes.

---

## ⚙️ 4. Border Radius, Shadows, and Effects

| Token | Value | Usage |
|--------|--------|--------|
| `--radius-sm` | 4px | Input fields |
| `--radius-md` | 8px | Buttons, cards |
| `--radius-lg` | 12px | Modals |
| `--shadow-md` | 0px 4px 10px rgba(0,0,0,0.1) | Floating elements |

### Guidelines
- Use consistent corner radii across components.  
- Stick to approved **elevation tiers** for shadows — do not create new ones.  

---

## 🧭 5. Layout & Auto Layout

### Rules
- Use **Auto Layout** for all components and screens.  
- Avoid fixed positioning unless necessary.  
- Use **Constraints** for responsive design behavior.

### Checklist
- ✅ Spacing set with Auto Layout  
- ✅ Padding consistent across elements  
- ✅ Components responsive on resize  
- ✅ Alignment grid visible and active  

---

## 🖥️ 6. Developer Handoff Standards

### Requirements
Design must be **implementation-ready**.

| Check | Description |
|--------|--------------|
| Layout | Follows grid, Auto Layout applied |
| Sizes | Integer pixels, device-specific frames |
| Styles | All colors and text linked to styles |
| Inspect Panel | Code values visible (CSS/iOS/Android) |

### Code Mapping Example

| Figma Property | Example Value | CSS Equivalent |
|----------------|----------------|----------------|
| Fill | #2563EB | `background-color: #2563EB;` |
| Corner Radius | 8 | `border-radius: 8px;` |
| Font | Inter 16px / 24px | `font: 400 16px/24px Inter;` |

---

## 🧰 7. File & Component Organization

### File Structure

```
📁 Project
 ├── 📄 Style Guide
 │     ├── Colors
 │     ├── Typography
 │     ├── Components
 ├── 🧩 Components
 │     ├── Buttons
 │     ├── Inputs
 │     ├── Modals
 ├── 📱 Screens
 │     ├── Home
 │     ├── Dashboard
 │     ├── Settings
```

### Naming Conventions
```
btn/primary/filled
text/h1
icon/arrow/left
```

Use consistent, lowercase, slash-separated names for searchability and design token mapping.

---

## 🔍 8. Quality Assurance (Pixel Perfect Validation)

### Pre-Handoff Checklist
- [ ] All layers aligned to grid  
- [ ] Text uses shared styles  
- [ ] Colors use approved tokens  
- [ ] No rasterized text or images  
- [ ] Pixel grid alignment verified  
- [ ] Figma → live product match validated  

### Plugins to Use
| Purpose | Plugin |
|----------|--------|
| Pixel comparison | **Pixel Perfect**, **Overlay** |
| Design token sync | **Figma Tokens**, **Design Lint** |
| Accessibility | **Contrast**, **Able**, **Stark** |

---

## 💼 9. Accessibility & Compliance

### Standards
- WCAG 2.1 AA contrast ratio compliance  
- Minimum target size: **44×44px** for touch devices  
- Provide focus states and hover states for all interactive elements  
- Use semantic component naming for assistive tech integration

---

## ✅ 10. Review & Approval Workflow

| Step | Reviewer | Description |
|------|-----------|--------------|
| 1 | Designer | Visual QA, style adherence |
| 2 | Developer | Inspect handoff, code mapping |
| 3 | Design Lead | Pixel grid, responsiveness check |
| 4 | QA Engineer | Implementation validation |

All designs must pass this review cycle before release.

---

## 📅 Version Control

All design files should be versioned with changelogs:
```
v1.0 — Initial setup
v1.1 — Added typography updates
v1.2 — Refined grid & spacing standards
```

---

## 🧾 References
- [Figma Design Tokens Plugin](https://www.figma.com/community/plugin/843461159747178978/Figma-Tokens)
- [WCAG Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Figma Auto Layout Guide](https://help.figma.com/hc/en-us/articles/5731480150679-Create-dynamic-designs-with-Auto-layout)

---

## 🏁 Summary

Following this **Figma Pixel Standard** ensures:
- Design consistency across all projects  
- Pixel-perfect developer handoffs  
- Accessible, scalable, and high-quality user interfaces  
- Faster delivery with fewer QA reworks  
