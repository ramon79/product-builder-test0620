---
name: Aura Stylist
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5d5f5c'
  on-secondary: '#ffffff'
  secondary-container: '#e2e3df'
  on-secondary-container: '#636562'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e2e3df'
  secondary-fixed-dim: '#c6c7c3'
  on-secondary-fixed: '#1a1c1a'
  on-secondary-fixed-variant: '#454745'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e3e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

The design system is built on the philosophy of **Sophisticated Minimalism**, blending the heritage of high-fashion editorial design with the precision of advanced artificial intelligence. The target audience is discerning individuals who value time, curation, and a seamless digital experience that mirrors the exclusivity of a private atelier.

The visual language evokes an emotional response of **trust, mastery, and personalized luxury**. It avoids the clutter of traditional e-commerce, opting instead for a "digital concierge" aesthetic. The interface uses heavy whitespace to allow high-quality garment imagery to breathe, while high-tech elegance is introduced through subtle micro-interactions and refined, razor-thin UI elements.

## Colors

This design system utilizes a high-contrast, limited palette to reinforce a premium positioning. 

- **Deep Charcoal (#1A1A1A):** Used for primary text, structural borders, and high-impact backgrounds. It provides the "anchor" for the brand's authority.
- **Soft Sand (#F5F5F1):** The primary canvas color. It is warmer and more inviting than pure white, reducing eye strain and evoking the feel of luxury stationery.
- **Accent Gold (#D4AF37):** Used sparingly for interactive highlights, premium status indicators, and call-to-action details.
- **Neutral (#717171):** Employed for secondary metadata, placeholder text, and subtle dividers to maintain hierarchy without adding visual noise.

## Typography

The typography strategy relies on a classic serif/sans-serif pairing. **Playfair Display** provides an editorial, authoritative voice for headlines, while **Inter** ensures maximum legibility for functional data and body copy. 

Key principles include:
- **Optical Sizing:** Large display titles should use tighter letter spacing to feel "locked" and intentional.
- **Hierarchy:** Use the `label-caps` style for small headers or category tags to create a distinct rhythmic break from body text.
- **Readability:** Maintain a generous line height for body text to preserve the feeling of "whitespace" even within content-heavy sections.

## Layout & Spacing

The layout philosophy follows a **fixed-fluid hybrid grid**. Content is constrained to a maximum width of 1280px on desktop to ensure line lengths remain readable and imagery feels curated.

- **Desktop (1024px+):** 12-column grid with 64px outer margins.
- **Tablet (768px - 1023px):** 8-column grid with 40px outer margins.
- **Mobile (<767px):** 4-column grid with 20px outer margins.

Spacing follows an 8px base unit. Component-internal spacing (padding) should be generous—favoring "too much" space over "too little" to maintain the minimalist aesthetic. Use larger vertical gaps (80px+) between major sections to define a rhythmic "breath" in the user journey.

## Elevation & Depth

Depth in this design system is achieved through **ambient shadows** and **tonal layering**, rather than aggressive physical metaphors.

1.  **Surfaces:** The base layer is always `Soft Sand`. Cards and elevated containers use white (#FFFFFF) with an extremely subtle 1px border in a slightly darker sand or 5% opacity charcoal.
2.  **Shadows:** Use large-radius, low-opacity shadows (e.g., `box-shadow: 0 10px 40px rgba(26, 26, 26, 0.04)`). This creates a "looming" effect that suggests a soft, physical presence without looking "tech-heavy."
3.  **Interaction:** Elements should subtly lift on hover using a slightly more pronounced shadow and a 1-2px vertical translation.

## Shapes

The shape language is **Soft (0.25rem)**. This choice strikes a balance between the precision of sharp-edged luxury branding and the approachable nature of a personal service. 

- **Primary Elements:** Buttons and input fields use a 4px (0.25rem) radius.
- **Feature Cards:** Larger containers use an 8px (0.5rem) radius to feel slightly more substantial and grounded.
- **Imagery:** Product and fashion photography should always maintain sharp corners or the 4px radius; never use pill-shapes for imagery, as it diminishes the editorial quality.

## Components

- **Buttons:** Primary buttons are `Deep Charcoal` with white text. Secondary buttons use a 1px `Deep Charcoal` border with no fill. The `Accent Gold` is reserved for "Premium/Pro" conversion points or specific "Stylist Recommended" labels.
- **Input Fields:** Minimalist design with only a bottom border of 1px `Deep Charcoal`. Upon focus, the border thickens to 2px or transitions to a subtle `Accent Gold` glow.
- **Cards:** White backgrounds against the `Soft Sand` page. Cards should have no visible border, relying instead on the soft ambient shadows defined in Elevation.
- **Chips/Tags:** Used for "Style Tags" (e.g., *Bohemian, Minimalist*). These should use a light-charcoal outline with `label-caps` typography and 2px rounded corners.
- **Progress Indicators:** For AI processing states, use thin, elegant "stepping" lines rather than heavy circular spinners, maintaining the sophisticated aesthetic.
- **Lists:** Clean, spacious lists with 1px horizontal dividers in 10% opacity charcoal.