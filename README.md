# NovaPulse X1 — Product Landing Page

A bold, dark-themed product landing page for a smart health ring - built with vanilla HTML & CSS. Features column-based layouts, CSS Grid, Flexbox, hover animations, and responsive typography.

---

## 📁 Project Structure

```
novapulse-landing-page/
├── index.html
├── styles.css
└── README.md
```

---

## 📄 File Overview

### `index.html`
Contains the full page structure divided into semantic sections:
- **Navbar** - sticky navigation with logo and links
- **Hero** - two-column layout with headline and product image
- **Features** - three-column card grid highlighting key product features
- **Specs** - two-column layout with a clean specification table
- **Reviews** - three-column testimonial grid
- **Buy / CTA** - full-width conversion section
- **Footer** - minimal footer with branding

### `styles.css`
All styling in a single stylesheet, organized by section:
- CSS reset and base styles
- CSS custom properties (variables) for colors, spacing, and radius
- Reusable utility classes (buttons, section titles)
- Section-specific styles with hover animations and pseudo-elements

---

## 🎨 Design Decisions

| Property | Value |
|---|---|
| Background | `#0a0a0a` (near black) |
| Accent | `#e8ff00` (electric yellow-green) |
| Text | `#f0f0f0` |
| Card Background | `#141414` |
| Muted Text | `#888888` |
| Font | Inter (Google Fonts) |
| Border Radius | `12px` |

---

## 🧠 Concepts Practiced

| Section | CSS Concept |
|---|---|
| Navbar | `position: sticky`, `backdrop-filter: blur`, Flexbox |
| Hero | Two-column Flexbox, `object-fit: cover`, `::before` pseudo-element |
| Features | CSS Grid `repeat(3, 1fr)`, `scaleX` hover animation, `overflow: hidden` |
| Specs | Two-column Flexbox, `:last-child` selector |
| Reviews | CSS Grid, `flex-direction: column`, unicode `content`, opacity layering |
| Buy / CTA | Radial gradient glow, `z-index` stacking |

---

## 🚀 Getting Started

No build tools or dependencies needed. Just open in your browser:

```bash
# Clone the repo
git clone https://github.com/amansaikrishna/novapulse-landing-page.git

# Open in browser
cd novapulse-landing-page
open index.html
```

Or drag and drop `index.html` into any browser.

---

## 📝 Notes

- Built as **Task 1** of an internship project
- No frameworks, no libraries — pure HTML & CSS
- Font: [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts
