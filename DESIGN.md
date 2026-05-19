---
name: International Academic Consultant
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf1'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fa'
  on-surface: '#111c2c'
  on-surface-variant: '#45464e'
  inverse-surface: '#263142'
  inverse-on-surface: '#ebf1ff'
  outline: '#76767f'
  outline-variant: '#c6c6cf'
  surface-tint: '#515d84'
  primary: '#000317'
  on-primary: '#ffffff'
  primary-container: '#0f1c3f'
  on-primary-container: '#7984ad'
  inverse-primary: '#b9c5f1'
  secondary: '#bb001c'
  on-secondary: '#ffffff'
  secondary-container: '#e41f2d'
  on-secondary-container: '#fffbff'
  tertiary: '#020406'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1e20'
  on-tertiary-container: '#838689'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b9c5f1'
  on-primary-fixed: '#0c193c'
  on-primary-fixed-variant: '#3a456a'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3ae'
  on-secondary-fixed: '#410004'
  on-secondary-fixed-variant: '#930014'
  tertiary-fixed: '#e0e3e6'
  tertiary-fixed-dim: '#c4c7ca'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#44474a'
  background: '#f9f9ff'
  on-background: '#111c2c'
  surface-variant: '#d8e3fa'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The design system is engineered for a premier educational consultancy specializing in international transitions. The brand personality is authoritative and prestigious, yet accessible and forward-thinking. It bridges the gap between traditional academic excellence and modern global mobility.

The visual style follows a **Corporate / Modern** aesthetic. It prioritizes clarity and confidence through structured layouts, generous white space, and high-contrast accents. By blending the institutional stability of traditional universities with the sleek efficiency of modern technology platforms, the UI evokes a sense of "Global Readiness." The interface is designed to feel like a premium concierge service—clean, professional, and contemporary.

## Colors
The palette utilizes a "Power Contrast" strategy to evoke a patriotic and academic feel common across Western and East Asian educational hubs.

*   **Deep Blue (Primary):** A rich, institutional navy that represents authority, trust, and the depth of academic heritage.
*   **Bold Red (Secondary):** A vibrant, energetic red used sparingly for calls-to-action, success states, and key highlights. This color nods to the flags and institutional colors of the USA, UK, South Korea, and China.
*   **Slate Grey (Neutral):** Used for body text and secondary information to maintain high legibility without the harshness of pure black.
*   **Foundation White/Grey (Backgrounds):** Clean, cool-toned backgrounds keep the interface feeling contemporary and airy.

## Typography
The typography system uses a pairing of **Montserrat** for impact and **Inter** for utility.

**Montserrat** is used for all headings and display text. Its geometric construction feels modern and confident, reflecting the ambitious nature of international students. Use "Bold" or "Semi-Bold" weights for primary headings to establish a clear information hierarchy.

**Inter** is utilized for body copy and UI elements. Its high x-height and neutral character ensure maximum readability for long-form advisory content and complex application data. For labels and small caps, a slightly increased letter spacing is applied to enhance clarity.

## Layout & Spacing
The layout follows a **Fixed Grid** model on desktop, centering content within a 1280px max-width container to maintain focus. On mobile, the system transitions to a fluid single-column layout.

*   **The 8px Rule:** All margins and paddings must be multiples of 8px to ensure a consistent rhythmic scale.
*   **Desktop (1200px+):** 12-column grid with 24px gutters. Content should be grouped logically to prevent eye strain.
*   **Tablet (768px - 1199px):** 8-column grid with 20px gutters. 
*   **Mobile (Under 768px):** 4-column grid with 16px gutters and 16px side margins.

Use white space aggressively to separate distinct advisory sections (e.g., "University Search" vs "Visa Requirements").

## Elevation & Depth
Depth in this design system is achieved through **Tonal Layers** and subtle **Ambient Shadows**. 

Avoid heavy, dark shadows. Instead, use soft, diffused shadows with a slight blue tint (`#0F1C3F` at 5-10% opacity) to lift cards and modals off the background. Backgrounds should use subtle shifts in grey (from white to `#F5F7FA`) to define sections without needing physical borders.

Interactive elements (like hover states) should use a slight increase in shadow spread or a subtle vertical "lift" (Y-axis translation) to provide tactile feedback to the user.

## Shapes
The design system adopts a **Soft** shape language. 

Corner radii are kept tight (0.25rem / 4px) to maintain a professional, sharp look that feels more aligned with "official" documents and prestigious institutions. Large buttons and cards use a slightly increased radius (0.5rem / 8px) to feel more inviting, but the system strictly avoids pill-shapes or overly rounded edges, which can appear too casual for an educational consultancy.

## Components
Consistent component styling reinforces the brand’s professional reliability.

*   **Buttons:** Primary buttons are Solid Deep Blue with white text. Secondary buttons use a Deep Blue outline. The "Call to Action" (e.g., "Apply Now") uses the Bold Red to create immediate visual urgency.
*   **Cards:** Use a white background, a 1px border in Light Grey, and a very soft shadow on hover. Cards are the primary vehicle for "Country Guides" or "University Profiles."
*   **Input Fields:** Clean, rectangular fields with 4px rounded corners. Use Deep Blue for active/focus borders and Bold Red for error states.
*   **Chips/Badges:** Use these for "Country Tags" (e.g., USA, UK). Use subtle background tints of the primary colors with high-contrast text.
*   **Progress Indicators:** Essential for application tracking. Use a clean, horizontal step-indicator using Deep Blue for completed steps and Bold Red for the "Current" step.
*   **Lists:** Use custom icon bullets (like a small globe or a graduation cap) instead of standard dots to reinforce the academic theme.