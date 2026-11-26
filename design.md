---
version: alpha
name: OnePlus Minimal Tech
description: A crisp, product-forward ecommerce system with stark contrast, restrained color, and clean, modern typography.
colors:
  primary: "#000000"
  secondary: "#1A1A1A"
  tertiary: "#E5E7EB"
  neutral: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#000000"
  error: "#D92D20"
typography:
  headline-display:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: 0px
  headline-lg:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 32px
    letterSpacing: 0px
  headline-md:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  headline-sm:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "OnePlus Sans Regular, Roboto, sans-serif"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
  label-md:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-sm:
    fontFamily: "OnePlus Sans Regular, Helvetica Neue, Helvetica, Arial, sans-serif, system-ui"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0px
rounded:
  none: 0px
  sm: 4px
  md: 8px
  lg: 12px
  xl: 24px
  full: 9999px
spacing:
  xs: 4px
  sm: 12px
  md: 20px
  lg: 32px
  xl: 64px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: "0px 16px"
    height: "40px"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.neutral}"
    typography: "{typography.label-lg}"
    rounded: "{rounded.full}"
    padding: "0px 16px"
    height: "40px"
  button-link:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.none}"
    padding: "0px"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.md}"
    padding: "16px"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: "12px 16px"
## Overview
OnePlus presents a sharp, product-first ecommerce experience that feels premium, fast, and technically confident. The visual tone is minimal and highly controlled, with large hero imagery, concise messaging, and very little decorative noise. It is professional rather than playful, and the spacing feels generous enough to let product visuals dominate the page.

## Colors
- **Primary (#000000):** The core ink tone used for text, strong call-to-action buttons, icons, and the most important UI edges. It creates the brand’s crisp, high-contrast signature.
- **Secondary (#1A1A1A):** A slightly softened dark neutral for secondary dark treatments and subtle contrast variation when pure black would feel too heavy.
- **Tertiary (#E5E7EB):** A light neutral border and divider tone for quiet separation on white surfaces without introducing visual weight.
- **Neutral (#FFFFFF):** The primary light tone for page backgrounds, card surfaces, and button text reversal.
- **Surface (#FFFFFF):** Alias of the clean white base used for elevated content areas and default containers.
- **On-surface (#000000):** The default readable foreground color on light backgrounds, matching the brand’s black-first identity.
- **Error (#D92D20):** Reserved for destructive actions, validation states, or system feedback; it should remain sparingly used in this otherwise restrained palette.

## Typography
The typography system is built around OnePlus Sans Regular, with Helvetica Neue, Helvetica, Arial, and system sans fallbacks to preserve a clean, contemporary sans-serif voice. Headlines range from 32px down to 18px and stay visually calm, using mostly regular weight with a bold 700 display treatment for the most prominent hero copy. Body text is compact and highly legible at 16px/24px, while labels and CTA copy are slightly smaller and often medium-weight to feel precise and product-oriented. Letter spacing is neutral and there is no visible uppercase branding convention; the style relies on weight and scale rather than case transformations.

## Layout
The layout is spacious and center-aligned in the hero areas, with content stacked vertically over full-bleed product imagery. Sections use strong visual separation, often with broad horizontal bands and substantial whitespace above and below calls to action. The rhythm follows a simple scale: 4px for fine adjustments, then 12px, 20px, 32px, and 64px for larger structural spacing. Cards and controls should generally use compact internal padding, while page sections should remain generous to keep the product photography dominant.

## Elevation & Depth
The system is mostly flat, with almost no reliance on layered shadows for hierarchy. Depth comes from tonal contrast, dramatic photography, soft gradients, and subtle border lines rather than floating surfaces. When elevation is needed, it should be restrained and functional; the default card treatment is a 1px border with no shadow, keeping the interface crisp and editorial.

## Shapes
The shape language is clean and understated, with small to medium radii on containers and strong pill shapes for primary buttons. Cards use an 8px radius, while interactive CTAs are fully rounded for a friendly but still engineered feel. The overall impression is smooth but not soft; corners should never become overly expressive or organic.

## Components
Buttons are compact and minimal. `button-primary` and `button-secondary` should use a 40px height, pill radius, and 16px horizontal padding, with medium-weight 12px label text. Primary buttons use black backgrounds with white text; secondary buttons keep the same pill geometry but can use darker neutral fills when placed on light imagery. `button-link` is a text-only action with no fill, no border, and underlined styling for secondary navigation such as “Learn More.”

Cards should remain white, bordered with `tertiary`, and lightly padded, with `card` acting as a quiet container rather than a prominent lifted surface. Inputs should follow the same understated geometry as cards: white background, 8px radius, clear black text, and medium padding for comfortable typing without visual bulk. Icon buttons in the header should stay monochrome and lightweight, with simple line icons and no ornamental framing. If chips or tags are needed, they should inherit the same black/white or white/black contrast logic and avoid saturated color unless communicating state.

## Do's and Don'ts
- Do keep hero sections spacious so product imagery can feel cinematic and premium.
- Do use black, white, and light gray as the primary system palette.
- Do prefer compact pill CTAs with clear contrast and minimal decoration.
- Do use OnePlus Sans for all text, with weight changes instead of decorative styling.
- Don't introduce heavy shadows, glassmorphism, or skeuomorphic effects.
- Don't use bright accent colors unless they serve a clear status or alert purpose.
- Don't over-round cards or inputs; reserve the fullest radius for buttons.
- Don't crowd layouts with dense multi-column content when a single strong focal point will work.