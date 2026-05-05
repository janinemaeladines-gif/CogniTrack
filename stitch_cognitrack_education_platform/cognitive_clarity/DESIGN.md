---
name: Cognitive Clarity
colors:
  surface: '#faf8ff'
  surface-dim: '#d9d9e5'
  surface-bright: '#faf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3fe'
  surface-container: '#ededf9'
  surface-container-high: '#e7e7f3'
  surface-container-highest: '#e1e2ed'
  on-surface: '#191b23'
  on-surface-variant: '#434655'
  inverse-surface: '#2e3039'
  inverse-on-surface: '#f0f0fb'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#505f76'
  on-secondary: '#ffffff'
  secondary-container: '#d0e1fb'
  on-secondary-container: '#54647a'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#d3e4fe'
  secondary-fixed-dim: '#b7c8e1'
  on-secondary-fixed: '#0b1c30'
  on-secondary-fixed-variant: '#38485d'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#faf8ff'
  on-background: '#191b23'
  surface-variant: '#e1e2ed'
typography:
  h1:
    fontFamily: Manrope
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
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
    lineHeight: '1.5'
    letterSpacing: '0'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.02em
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
    letterSpacing: '0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  unit-1: 4px
  unit-2: 8px
  unit-4: 16px
  unit-6: 24px
  unit-8: 32px
  unit-12: 48px
  unit-16: 64px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is anchored in the concept of "Cognitive Clarity." It aims to minimize friction for learners by removing visual noise and focusing on essential information. The brand personality is professional, intelligent, and supportive—acting as a quiet partner in the user's educational journey. 

The aesthetic follows a **Modern Minimalist** movement. It utilizes high-quality whitespace to reduce cognitive load and treats interface elements as containers for knowledge. By avoiding heavy illustrations and choosing subtle iconography, the system ensures that the student's progress and the learning content remain the primary focus. The result is an environment that feels smart and productivity-driven, mimicking the efficiency of a high-end AI assistant.

## Colors
The color palette is restrained to maintain a calm, academic atmosphere. 
- **Primary Blue:** A deep, professional blue used for primary actions, progress indicators, and active states. It signals reliability and focus.
- **Neutrals:** A range of soft greys (Slate) are used for typography and borders. 
- **Backgrounds:** The primary background is pure white to maximize contrast and readability, while a very soft grey-blue is used for "Surface" areas like dashboard sidebars or secondary sections to create subtle containment.
- **Semantic Colors:** Success and warning colors are desaturated to ensure they provide feedback without being alarming.

## Typography
This design system utilizes two sans-serif typefaces to balance personality with utility. 
- **Headlines (Manrope):** Chosen for its modern, refined geometric structure, giving the app a "smart" and contemporary feel. 
- **Body & UI (Inter):** A utilitarian workhorse that ensures maximum legibility in dense learning materials, quiz questions, and data tables. 

Hierarchy is established primarily through weight and size rather than color. Large headings are bold and tightly tracked for impact, while body text uses generous line heights to facilitate long-form reading without eye strain.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a 12-column structure for dashboard views and a centered, fixed-width model for focused tasks like quizzes (max 800px). 

A 4px base unit drives the spacing rhythm. Components and sections are separated by large gaps (24px to 48px) to emphasize the minimalist aesthetic and prevent the UI from feeling "cramped," which is essential for a high-focus education tool. Internal component padding should be generous—at least 16px for cards and 12px for inputs—to maintain a modern, airy feel.

## Elevation & Depth
Depth is conveyed through **Ambient Shadows** and tonal layering rather than heavy borders.
- **Level 0 (Base):** Pure white background.
- **Level 1 (Cards/Sections):** A very soft, diffused shadow (Blur: 15px, Y: 4px, Opacity: 4%) on a white surface. This makes elements appear to float subtly above the base.
- **Level 2 (Dropdowns/Modals):** A more defined shadow (Blur: 30px, Y: 10px, Opacity: 8%) to draw immediate attention.
- **Interactive Depth:** When a user hovers over an interactive element like a quiz card, the shadow should slightly expand (Y: 8px, Blur: 20px) to provide tactile feedback without using intense color shifts.

## Shapes
The design system employs a **Rounded** shape language to appear approachable and smart. 
- **Atoms (Buttons, Inputs):** Use a standard radius of 8px.
- **Molecules (Cards, Banners):** Use a radius of 12px.
- **Organisms (Dashboard containers):** Use a radius of 16px on large sections to soften the overall structure of the page.
- **Pill Shapes:** Used exclusively for status tags (e.g., "In Progress," "Completed") to distinguish them from interactive buttons.

## Components
- **Buttons:** Primary buttons use the calm blue background with white text. Secondary buttons use a light grey background (#F1F5F9) with dark text. Shadows are applied only to primary buttons to give them visual weight.
- **Inputs:** Clean, outlined fields with a 1px border (#E2E8F0). On focus, the border transitions to the primary blue with a soft blue outer glow (3px spread).
- **Progress Indicators:** Linear bars with rounded ends. Use a desaturated background track and a vibrant primary blue for the fill. Small percentage labels should sit top-right.
- **Quiz Cards:** White surfaces with 12px rounded corners and a soft Level 1 shadow. Include a subtle "focus mode" where all other UI elements fade to 50% opacity.
- **Notification Items:** Horizontal layouts with small, monochromatic icons. Avoid "red" for general alerts; use the primary blue or soft grey to keep the user from feeling stressed.
- **Analytics Graphs:** Minimalist line and bar charts. Remove all non-essential grid lines. Use the primary blue for the data line and soft grey for axes labels.