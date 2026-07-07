# SPEC.md — Project Specification

> **Status**: `IN_PROGRESS`

## Vision
Port the custom high-fidelity JDM React/Tailwind/Framer prototype for custom titanium automotive components, exhaust systems, and body kits into a production-ready, native Shopify theme based on Dawn. Utilize Alpine.js, GSAP, and custom Liquid sections to maintain speed and achieve 100% layout and interactive design parity.

## Goals
1. **Interactive Configurator Port**: Translate custom React configurators, cabin panning, and material previews into schema-controlled Liquid sections.
2. **Interactive UI Elements**: Deliver native-performing elements such as the Locations WebGL Globe, Chassis hover-expand grids, dynamic FAQ accordions, and pro driver stats.
3. **Optimized JDM Header**: Finalize the JDM-styled header with responsive mobile centering, fluid padding/font scaling for laptops, multi-currency support, slide-down search, and customizer-selectable icon styles.
4. **Active Recolour Integration**: Establish backend connectivity to the local/Vercel serverless Flask image recolouring API.

## Non-Goals (Out of Scope)
- Loading full React build bundles or single-page apps into the theme liquid files.
- Utilizing costly Shopify App subscriptions for features that can be handled natively via Alpine.js/GSAP.

## Users
High-end automotive enthusiasts, performance shops, and professional drift/motorsport drivers customize JDM platforms (e.g. Nissan 350Z and Mazda RX-7 FD3S).

## Constraints
- **Performance**: Retain Dawn's fast initial page loads (Lighthouse performance target > 90 on mobile/desktop) by lazy-loading GSAP and Three.js libraries.
- **Customizability**: Ensure 100% editability of all layout margins, colors, text fields, and icons via Shopify Customizer schemas.
- **Responsiveness**: Support viewport scaling from large widescreen displays down to 320px mobile screens without visual breaks.

## Success Criteria
- [ ] Visual parity (layout, spacing, typography) with local React mockup.
- [ ] Responsive and functional currency switcher dropdown on both desktop and mobile drawer.
- [ ] Switchable utility icon packs (JDM Helmet/Toolbox vs. Dawn Standard) configurable via Customizer.
- [ ] Active car paint recolour API returns transparent images composited cleanly on background shadows.
