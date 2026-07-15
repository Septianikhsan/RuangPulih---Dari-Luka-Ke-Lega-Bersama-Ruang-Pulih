---
name: Ruang Pulih
colors:
  surface: '#fef7ff'
  surface-dim: '#e0d6e9'
  surface-bright: '#fef7ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f9f0ff'
  surface-container: '#f4eafd'
  surface-container-high: '#eee4f8'
  surface-container-highest: '#e9dff2'
  on-surface: '#1e1927'
  on-surface-variant: '#574145'
  inverse-surface: '#332e3c'
  inverse-on-surface: '#f7edff'
  outline: '#8a7175'
  outline-variant: '#ddbfc3'
  surface-tint: '#aa2f55'
  primary: '#a72c53'
  on-primary: '#ffffff'
  primary-container: '#c7466b'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb1c0'
  secondary: '#694fa2'
  on-secondary: '#ffffff'
  secondary-container: '#c0a4ff'
  on-secondary-container: '#4f3587'
  tertiary: '#625a5c'
  on-tertiary: '#ffffff'
  tertiary-container: '#7b7274'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9df'
  primary-fixed-dim: '#ffb1c0'
  on-primary-fixed: '#3f0017'
  on-primary-fixed-variant: '#8a143e'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d1bcff'
  on-secondary-fixed: '#24005b'
  on-secondary-fixed-variant: '#513789'
  tertiary-fixed: '#ebe0e2'
  tertiary-fixed-dim: '#cfc4c6'
  on-tertiary-fixed: '#201a1c'
  on-tertiary-fixed-variant: '#4c4547'
  background: '#fef7ff'
  on-background: '#1e1927'
  surface-variant: '#e9dff2'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.25'
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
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
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system is centered on the concept of a "Sanctuary for the Soul." It targets individuals seeking emotional support and a non-judgmental space to share their thoughts. The brand personality is deeply empathetic, warm, and professional—balancing the intimacy of a close friend with the reliability of a professional service.

The design style leverages **Minimalism** with a **Tactile** touch. It uses generous whitespace to reduce cognitive load and provide a "breathing room" effect. Subtle gradients and organic layering are used to avoid the coldness often found in modern tech, ensuring the UI feels human-centric and approachable.

## Colors
The color palette is built on a "Warm Dusk" theme. 
- **Primary (Soft Pink):** Represents empathy and compassion. Used for key CTAs and accents.
- **Secondary (Deep Purple):** Evokes trust, wisdom, and professional depth. Used for headings and navigation.
- **Tertiary (Blush Cream):** A soft background tint used to replace harsh pure whites, creating a gentler reading experience.
- **Neutral:** A warm charcoal rather than pure black, ensuring high legibility while maintaining a soft visual tone.

All combinations for text and interactive elements must adhere to WCAG AA standards, specifically ensuring the Deep Purple and Soft Pink meet contrast requirements against the Blush Cream background.

## Typography
This design system utilizes **Plus Jakarta Sans** for headings to provide a modern yet friendly character with its slightly rounded geometric shapes. **Inter** is chosen for body text and labels due to its exceptional clarity and accessibility, ensuring that users in emotional distress can process information effortlessly.

The hierarchy emphasizes a "Comfort-First" reading experience. Line heights are intentionally generous to prevent the text from feeling cramped. For mobile devices, headline sizes scale down to maintain balance and prevent overwhelming the viewport.

## Layout & Spacing
The layout follows a **Fluid Grid** model with a strict 8px baseline rhythm. This ensures harmony across all components.

- **Desktop:** 12-column grid with 24px gutters and wide 64px outer margins to create a focused, centered "safe space" for content.
- **Mobile:** Single column with 20px margins to maximize readability on smaller screens.
- **Spacing Philosophy:** Use "Generous Padding." Interactive elements and sections should have more breathing room than typical enterprise apps to lower user anxiety levels.

## Elevation & Depth
Elevation in this design system is achieved through **Tonal Layers** and **Ambient Shadows**. 

Avoid sharp, high-contrast shadows. Instead, use soft, multi-layered shadows with a slight tint of the secondary color (Deep Purple) at very low opacity (5-10%). This makes cards feel like they are gently resting on the surface. Surfaces should use the Tertiary color or pure white to create a clear but soft distinction between the background and interactive components.

## Shapes
The shape language is defined by **Softness**. Square corners are entirely avoided. The default radius is 0.5rem (8px), but for primary containers and cards, the system uses a `rounded-2xl` (1rem / 16px) standard to evoke a feeling of friendliness and safety. Buttons and chips may use even higher roundedness to appear "pill-shaped" and touch-friendly.

## Components
- **Buttons:** Primary buttons use a solid Soft Pink fill with white text. For WhatsApp CTAs, use a specific variant incorporating the brand secondary (Deep Purple) or a gentle Green to signify the platform, always with a pill-shaped "rounded-full" radius and a clear chat icon.
- **Cards:** Used for service offerings and testimonials. These must have a `16px` border radius, a subtle 1px border in a pale pink tint, and a soft ambient shadow. Testimonial cards should feature "quote" iconography in a muted tertiary color.
- **Sticky Header:** The header remains fixed during scroll to provide constant access to "Emergency" or "Book Now" actions. Use a backdrop-blur (glassmorphism) effect with 90% opacity of the background color to maintain context while scrolling.
- **Input Fields:** Use thick 2px borders in a light neutral color that transitions to the primary color on focus. Ensure labels are always visible (not just placeholder text) for accessibility.
- **Chips:** Small, rounded-pill indicators used for "Categories of Listening" (e.g., Relationship, Career, Personal Growth).