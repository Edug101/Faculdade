---
name: The Architect's Ledger
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#bbcabf'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#86948a'
  outline-variant: '#3c4a42'
  surface-tint: '#4edea3'
  primary: '#4edea3'
  on-primary: '#003824'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#006c49'
  secondary: '#bec6e0'
  on-secondary: '#283044'
  secondary-container: '#3f465c'
  on-secondary-container: '#adb4ce'
  tertiary: '#7bd0ff'
  on-tertiary: '#00354a'
  tertiary-container: '#19aee8'
  on-tertiary-container: '#003e55'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#c4e7ff'
  tertiary-fixed-dim: '#7bd0ff'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004c69'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  label-mono:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1200px
  gutter: 24px
  margin-mobile: 16px
  section-gap: 128px
---

## Brand & Style

This design system is built for a senior-level developer presence that prioritizes logic, clarity, and technical depth. The brand personality is "The Sophisticated Engineer"—someone who values the invisible architecture as much as the visible interface. 

The aesthetic leverages **Minimalism** with subtle **Glassmorphism** to create a sense of layering and digital craftsmanship. By focusing on high-quality typography and a restricted color palette, we evoke a feeling of professional reliability. The interface should feel like a high-end IDE or a dashboard for a mission-critical system: precise, focused, and free of unnecessary decoration.

## Colors

The palette is anchored in a deep, nocturnal base to emphasize the backend nature of the work. 

- **Primary (Emerald Green):** Used sparingly for success states, active syntax highlighting, and primary calls to action. It represents growth and "system online" status.
- **Secondary (Deep Navy):** The core background color, providing a stable and "heavy" feel that suggests solid infrastructure.
- **Tertiary (Cyber Blue):** Used for links and subtle interactive highlights, bridging the gap between the dark background and the vibrant primary green.
- **Surface Colors:** Utilize shades of slate and zinc to create depth without relying on pure blacks.

## Typography

The system utilizes a dual-font strategy. **Space Grotesk** is used for headings and UI labels to provide a technical, geometric edge that reflects "web trends" and futuristic engineering. **Inter** is the workhorse for all body copy, ensuring maximum readability for long-form technical descriptions or project case studies.

Scale emphasizes hierarchy: headlines are tight and bold, while body copy is generously spaced to ensure a comfortable reading experience against the dark background.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to maintain a controlled, editorial feel, transitioning to a fluid model for tablet and mobile. 

The spacing rhythm is strictly based on a 4px baseline grid. Section vertical padding is intentionally generous (128px+) to allow the minimalist elements room to breathe. Components should be grouped using logical stacks—smaller gaps for related metadata (8-12px) and larger gaps for distinct content blocks (32-48px). Use a 12-column grid for project showcases, allowing images to span 7-8 columns while text occupies the remaining 4-5.

## Elevation & Depth

Depth is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. 

- **Level 0 (Background):** The deepest navy.
- **Level 1 (Cards/Surfaces):** A slightly lighter navy/slate with a 1px border of 10% white opacity.
- **Level 2 (Modals/Popovers):** Surface with a subtle backdrop blur (glassmorphism) and a very soft, diffused 20% black shadow to lift it from the UI.

This approach creates a "HUD" (Heads-Up Display) effect, common in high-end tech tools.

## Shapes

The shape language is **Soft (0.25rem)**. This provides a professional, "engineered" look that isn't as aggressive as sharp corners but avoids the playfulness of fully rounded UI. 

Small components like chips or tags may use a slightly higher radius (rounded-lg) to distinguish them from structural containers like cards or image wrappers.

## Components

- **Buttons:** Primary buttons use a solid Emerald Green background with dark navy text. Secondary buttons use a ghost style with a thin border and Cyber Blue text. Use a subtle "glow" hover effect (box-shadow with primary color at low opacity).
- **Cards:** Project cards should feature a 1px border and a subtle gradient background that lightens slightly toward the top-left corner.
- **Chips/Badges:** Used for tech stacks. Small, monospaced text in Space Grotesk, using a low-opacity emerald or blue background with high-contrast text.
- **Input Fields:** Darker than the card surface, with the primary color used for the focus border.
- **Code Snippets:** Integrated syntax highlighting using the primary green and tertiary blue. Use a distinct container with a "Copy" button appearing on hover.
- **Status Indicators:** Small, pulsing dots in Emerald Green to signify "Available for work" or "System Live."