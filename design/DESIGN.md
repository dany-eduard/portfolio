---
name: Architectural Noir
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#b3c5ff'
  on-secondary: '#1b2e5e'
  secondary-container: '#354779'
  on-secondary-container: '#a5b7f0'
  tertiary: '#ffffff'
  on-tertiary: '#002b75'
  tertiary-container: '#dbe1ff'
  on-tertiary-container: '#005ae3'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b3c5ff'
  on-secondary-fixed: '#011849'
  on-secondary-fixed-variant: '#334576'
  tertiary-fixed: '#dbe1ff'
  tertiary-fixed-dim: '#b3c5ff'
  on-tertiary-fixed: '#001849'
  on-tertiary-fixed-variant: '#003fa4'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
  surface-border: '#262626'
  surface-card: '#111111'
  surface-badge: '#1A1A1A'
  text-muted: '#A1A1A1'
  text-primary: '#EDEDED'
typography:
  display-lg:
    fontFamily: Geist
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Geist
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  caption:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 2rem
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 3rem
  section-gap: 8rem
  container-max: 1200px
---

## Brand & Style

Architectural Noir is a design system built for high-end technical portfolios and developer tools. It blends **Minimalism** with subtle **Glassmorphism** and **Brutalist** structural cues. The aesthetic is "Engineering as Art"—clean, high-contrast, and hyper-precise. 

The brand personality is authoritative yet understated, evoking a sense of reliability and technical mastery. It uses a deep obsidian background contrasted with crisp white typography and a cool blue-indigo accent to signify intelligence and "active" states. Visual interest is generated through geometric patterns (linear grids), cinematic photography, and micro-interactions rather than heavy ornamentation.

## Colors

The palette is rooted in a "True Dark" philosophy. The primary background (`#0A0A0A`) provides a void-like canvas that makes white text and vibrant blue accents pop with high legibility. 

- **Primary (`#FFFFFF`)**: Reserved for high-priority text, icons, and primary action buttons.
- **Secondary (`#B3C5FF`)**: A soft, desaturated blue used for highlights, focus states, and secondary information.
- **Tertiary (`#0266FF`)**: A high-intensity blue for interactive elements and brand accents.
- **Neutral**: A tiered system of dark greys (`#111111`, `#1A1A1A`) used to create container depth without breaking the dark aesthetic.
- **Border (`#262626`)**: A critical functional color used for the ubiquitous thin borders that define the layout structure.

## Typography

The system utilizes **Geist** for its sans-serif needs, providing a technical, clean, and highly readable foundation. **JetBrains Mono** is used as a functional secondary font for metadata, labels, and "code-like" details, reinforcing the engineering theme.

Tight letter spacing (`-0.04em`) is applied to large display type to create a dense, editorial feel. Content follows a strict hierarchy where Mono labels always act as anchors for larger Geist headlines.

## Layout & Spacing

The layout utilizes a **Fixed Grid** approach with a maximum container width of 1200px. It relies on generous vertical "section gaps" (8rem) to create distinct mental breaks between content types.

- **Grid**: 12-column system for desktop, collapsing to 1-column for mobile.
- **Rhythm**: A 4px/8px baseline is used for micro-spacing, while "stacks" (0.5rem to 3rem) manage vertical relationships within components.
- **Safe Areas**: 2rem gutters ensure content never touches the screen edges on mobile.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Glassmorphism** rather than traditional shadows.

1.  **Base Layer**: `#0A0A0A` (The canvas).
2.  **Surface Layer**: `#111111` for cards and sections, defined by a 1px `#262626` border.
3.  **Floating Layer**: Navigation bars use a `0.8` opacity background with a `12px` backdrop blur to stay visually separated from content.
4.  **Interactive Glow**: Subtle, low-opacity radial gradients (secondary color at 3% opacity) are used on hover to suggest depth without creating a heavy lift.

## Shapes

The shape language is primarily **Sharp** to **Soft**. Standard components like cards and primary buttons use a minimal `0.125rem` (rounded-sm) radius to maintain a precise, technical look. 

Full pill shapes (rounded-full) are reserved exclusively for "Status Badges" or small "Chip" elements to create a clear visual distinction between static metadata and interactive blocks.

## Components

### Buttons
- **Primary**: Solid `#FFFFFF` background with `#0A0A0A` text. No border. Sharp corners.
- **Secondary/Outline**: 1px border using `#FFFFFF` or `#262626`, transparent background.
- **Interaction**: All buttons should scale down slightly (`scale-95`) on click to provide tactile feedback.

### Cards
- **Project Card**: `#111111` background, 1px `#262626` border. Image should have a grayscale filter by default, transitioning to color on hover.
- **Glass Card**: Used for navigation; semi-transparent background with `backdrop-filter: blur()`.

### Badges & Chips
- **Tech Badge**: `#1A1A1A` background, 1px border. Uses `JetBrains Mono` for text. Includes a small colored dot to categorize technology stacks (e.g., Blue for Backend, Green for Frontend).

### Input Fields
- Dark background (`#0A0A0A`), 1px border (`#262626`). Focus state should transition the border to `#FFFFFF` or the secondary blue.

### Linear Grid Background
- A decorative 40px x 40px grid created with linear gradients, masked by a radial gradient to fade toward the edges.