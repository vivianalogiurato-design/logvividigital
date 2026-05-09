---
name: Vividigital Festive Ledger
colors:
  surface: '#f4fafd'
  surface-dim: '#d4dbdd'
  surface-bright: '#f4fafd'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eef5f7'
  surface-container: '#e8eff1'
  surface-container-high: '#e2e9ec'
  surface-container-highest: '#dde4e6'
  on-surface: '#161d1f'
  on-surface-variant: '#4a4455'
  inverse-surface: '#2b3234'
  inverse-on-surface: '#ebf2f4'
  outline: '#7b7487'
  outline-variant: '#ccc3d8'
  surface-tint: '#732ee4'
  primary: '#630ed4'
  on-primary: '#ffffff'
  primary-container: '#7c3aed'
  on-primary-container: '#ede0ff'
  inverse-primary: '#d2bbff'
  secondary: '#ae2f34'
  on-secondary: '#ffffff'
  secondary-container: '#ff6b6b'
  on-secondary-container: '#6d0010'
  tertiary: '#005854'
  on-tertiary: '#ffffff'
  tertiary-container: '#00736d'
  on-tertiary-container: '#7ff9ef'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#eaddff'
  primary-fixed-dim: '#d2bbff'
  on-primary-fixed: '#25005a'
  on-primary-fixed-variant: '#5a00c6'
  secondary-fixed: '#ffdad8'
  secondary-fixed-dim: '#ffb3b0'
  on-secondary-fixed: '#410006'
  on-secondary-fixed-variant: '#8c1520'
  tertiary-fixed: '#7cf6ec'
  tertiary-fixed-dim: '#5dd9d0'
  on-tertiary-fixed: '#00201e'
  on-tertiary-fixed-variant: '#00504c'
  background: '#f4fafd'
  on-background: '#161d1f'
  surface-variant: '#dde4e6'
typography:
  h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  h2:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  cta:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The design system for log.vividigital centers on the intersection of celebration and professional e-commerce efficiency. It targets a dual audience: the sentimental planner looking for baby shower or religious templates, and the sophisticated host organizing high-end weddings or milestone birthdays. 

The visual style is a **Modern-Glassmorphic** hybrid. It utilizes clean whitespace and structured grids to maintain professionalism, while employing soft translucent layers and vibrant accents to evoke a "festive" atmosphere. The emotional response is intended to be aspirational yet accessible—conveying that creating a high-end invitation is both simple and joyful.

## Colors
The palette is categorized by event type to guide the user's emotional journey. 
- **Core Action:** A deep, vibrant Violet (`primary`) is used for primary brand elements and 'Edit' triggers, while a high-contrast Watermelon Red (`secondary`) is reserved exclusively for 'Buy' and 'Checkout' actions to ensure high conversion.
- **Atmospheric Pastels:** The system uses a range of low-saturation backgrounds. Soft Blue and Cream are utilized for religious and baby event sections, while a more sophisticated Rose and Neutral-Gray serve wedding and milestone birthday contexts. 
- **UI Neutral:** A deep Charcoal is used for text to maintain legibility against the light, airy background tones.

## Typography
This design system employs a high-contrast typographic pair. **Noto Serif** is the voice of the celebration; it is used for all major headings to provide an editorial, premium feel that echoes traditional printed invitations. **Plus Jakarta Sans** is the functional workhorse; its soft, rounded terminals complement the festive theme while remaining exceptionally legible for pricing, forms, and technical UI labels. All labels and buttons use the sans-serif to ensure the interface feels modern and "app-like" despite the traditional serif headings.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop (1200px max-width) to ensure the high-quality invitation previews remain the focal point without over-stretching. 
- **Grid:** A 12-column grid with 24px gutters.
- **Rhythm:** An 8px linear scale drives all padding and margins. 
- **Sectioning:** Content sections are separated by large 'xl' vertical spacing to allow the different "event moods" (e.g., Baby vs. Wedding) room to breathe without visual clashing.
- **Product Gallery:** Uses a 3 or 4-column responsive grid specifically for the card previews.

## Elevation & Depth
Depth is created through **Tonal Glassmorphism**. Rather than heavy drop shadows, this design system uses:
- **Surface Layering:** The main background is a very light pastel. Cards sit on top of this with a pure white background and a subtle 1px border in a slightly darker version of the pastel.
- **Active Elevation:** When a user hovers over an invitation card, a soft, diffused "Ambient Shadow" (15% opacity of the Primary color) is applied to make the card appear to lift.
- **Overlays:** Modals and "Edit" drawers use a backdrop blur (12px) to keep the context of the shop visible while focusing on the task.

## Shapes
The shape language is consistently **Rounded**. The 0.5rem (8px) base radius ensures that the UI feels friendly and safe, matching the joyful nature of the events. 
- **Buttons:** Use the `rounded-xl` (24px) or full pill-shape to contrast against the rectangular invitation previews.
- **Cards:** Use `rounded-lg` (16px) to frame the digital templates.
- **Inputs:** Use the base `rounded` (8px) for a clean, professional form appearance.

## Components
- **Invitation Cards:** The hero component. Features a large image container with a 2:3 aspect ratio, a small 'floating' tag for the category (e.g., "Wedding"), and a dual-button footer.
- **Dual Buttons:** Every product card features a split-action or stacked-action: a secondary-styled "Edit Template" button (Ghost or Outline) and a primary-styled "Buy Now" button (Solid).
- **Category Chips:** Pill-shaped, using the pastel color logic (e.g., Light Blue for "Baptism", Light Pink for "Quinceañera").
- **Progress Steppers:** For the checkout and customization flow, using thin lines and serif numbers to maintain the elegant aesthetic.
- **Price Badges:** High-contrast, circular badges that overlap the corner of the invitation preview, using the secondary color for maximum visibility.
- **Canva Integration Alert:** A specific informational banner that clearly explains the product is a Canva template, styled with a soft Primary-tinted background and an icon.