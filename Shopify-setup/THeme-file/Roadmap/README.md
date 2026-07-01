# 🏎️ ELITE TI — SHOPIFY MIGRATION & DEVELOPMENT ROADMAP
## Technical Feasibility · Execution Accuracy · Phase-by-Phase Timeline

This roadmap outlines the exact engineering strategy for converting the custom React/Tailwind/Framer prototype into a production-ready, native Shopify theme using raw **Shopify Dawn** as the base. 

By leveraging the pre-built architectural utilities in **`Liquidn`** (combining **Alpine.js** for lightweight reactivity, **GSAP** for animations, and **Lucide** for icon packs), we can achieve a 100% visually perfect, fast-loading, and completely schema-customizable store without expensive app subscriptions or performance-killing React bundles.

---

## 📊 1. ARCHITECTURE FLOW: REACT TO NATIVE LIQUID/ALPINE
Below is the technical translation of how interactive components from our React codebase will map directly into Shopify's Liquid architecture.

```mermaid
graph TD
    A[React State & Hooks] -->|Translated to| B[Alpine.js x-data States]
    C[Framer Motion Animations] -->|Translated to| D[GSAP CSS Timelines]
    E[Component Props] -->|Translated to| F[Shopify Liquid Schema Variables]
    G[Local Asset URLs] -->|Translated to| H[Shopify Content CDN Filters]
    I[Custom JS Cart Handler] -->|Translated to| J[Shopify Ajax Cart API]
    
    style B fill:#9cce00,stroke:#333,stroke-width:2px,color:#000
    style D fill:#9cce00,stroke:#333,stroke-width:2px,color:#000
    style F fill:#9cce00,stroke:#333,stroke-width:2px,color:#000
    style J fill:#9cce00,stroke:#333,stroke-width:2px,color:#000
```

---

## 🧠 2. THEME STRUCTURE MIND MAP
The directory structure of the custom theme, extending raw Shopify Dawn to support the high-fidelity JDM interactive features:

```mermaid
mindmap
  root((Shopify Dawn Theme))
    Layouts
      theme.liquid
        Alpine.js integration
        GSAP core script
        Tailwind global base CSS
    Sections
      Hero Banner
        Video Banner config
        GSAP Car Switcher
      Vehicle Selectors
        Expandable Card Stack
        Forza Configurator
      Interactive Visualizers
        Bespoke Cabin Configurator
        Parts Hotspot Explorer
      Global Elements
        Locations WebGL Globe
        Dual Form Contact page
        WebGL Newsletter capture
    Snippets
      Telemetry specs counter
      Carbon swatch variants
      AI Installation Drawer
      Cart AJAX slideout
    Assets
      custom-gsap-animations.js
      custom-cabin-engine.js
      theme-tailwind-compiled.css
```

---

## 🛠️ 3. FEASIBILITY & DEVELOPMENT ASSESSMENT

### 💡 How Easy is it to Build? (Using `OG-Repos/Liquidn` Utilities)
Converting a high-fidelity React mockup to standard Liquid can be complex due to Shopify's lack of standard state management. However, by using the **Liquidn** template engine utilities (`Alpine.js` + `GSAP`), the process is **highly feasible and streamlined**:
*   **Alpine.js for Telemetry & Configs:** Instead of writing complex raw Javascript or loading heavy React bundles, Alpine.js allows us to bind state directly inside standard HTML/Liquid code (`x-data`, `x-on:click`, `x-text`). This keeps the code clean and maintains high Lighthouse speed scores.
*   **GSAP for Complex Animations:** The cinematic car switcher and interior panning features will be powered by GSAP, which has been pre-configured in the `Liquidn` repository. We can port our existing animation timelines from the React prototype in a matter of hours.
*   **100% Theme Editor Integration:** Every single header text, spec metric, image variant, and hotspot location will be linked to Shopify's `{% schema %}` blocks. The client will have full editability inside the customizer.

### 🎯 Accuracy & Responsiveness Execution
*   **Visual Accuracy:** **100%**. Because Tailwind's tokens and CSS classes can be compiled directly into Dawn's global assets, the visual layout will look identical to the React prototype across all screen resolutions.
*   **Mobile-First Swipe Gestures:** Testimonial sliders, accordion dropdown descriptions, and chassis card stacks are all engineered with touch-aware pointer events (using custom Alpine directives) to ensure a flawless mobile user experience.

---

## 📅 4. PHASED ROADMAP & TIMELINE (4-WEEK SPRINT)

```mermaid
gantt
    title Shopify Store Migration & Integration Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1: Core Setup
    Dawn Theme Auditing & Alpine/GSAP Setup   :active, p1, 2026-07-01, 4d
    Asset Compilation & CSS variables mapping  : p2, after p1, 3d
    section Phase 2: Navigation & Hero
    Mega-Menu Vehicle Dropdowns & Header Setup : p3, after p2, 4d
    Cinema Hero (Video + GSAP Switcher)        : p4, after p3, 4d
    section Phase 3: Interactive Sections
    Forza Configurator & Telemetry Showcase    : p5, after p4, 5d
    Bespoke Cabin & Hotspot Explorer           : p6, after p5, 6d
    section Phase 4: Shop & Product Page
    Catalog Filters & Tag Setup                : p7, after p6, 4d
    One-Page Bundle Builder & Color Visualiser : p8, after p7, 6d
    section Phase 5: Inner Pages & Launch
    Inner Pages, Globe & Dual Forms            : p9, after p8, 4d
    Full Store QA, Speed Audit & Handover      : p10, after p9, 4d
```

---

## 📈 5. DETAILED WORK & TIME BREAKDOWN

| Phase | Description & Features Covered | Est. Effort (Hours) | Accuracy Level |
| :--- | :--- | :---: | :---: |
| **Phase 1: Core Theme Setup** | Clean Dawn theme installation, integrating Alpine.js core, GSAP core libraries, compiling custom Tailwind variables into `theme.liquid`, and configuring global color theme settings. | **24 Hours** | **100%** |
| **Phase 2: Navigation & Hero Banners** | Custom mega-menu vehicle categories, responsive sticky header, rotating announcement tickers, and high-fidelity video background / animated car switcher banner. | **32 Hours** | **100%** |
| **Phase 3: Interactive Sections** | Shop-by-vehicle stacks, spec cards with telemetry telemetry, Forza configurator section, parts hotspot layout explorer, and the 360° cabin cockpit selector. | **48 Hours** | **100%** |
| **Phase 4: Catalog & Product Pages** | Catalog reorganisation, AJAX faceted filters, AJAX bundle builders, product swatches material visualiser with zoom-in, and integration of the PhotoRoom colour API. | **40 Hours** | **98%** *(Dependent on API limits)* |
| **Phase 5: Inner Pages & Launch** | Dual contact forms, motoring blog masonry grids with auto-capture, locations globe, Notion/Drive integrations, speed optimisation, mobile QA, and domain launch. | **32 Hours** | **100%** |
| **Total Project Effort** | **176 Engineering Hours** | | |

---

## ⚠️ 6. CRITICAL QA & PERFORMANCE GATEWAYS

To ensure the custom components do not slow down the Shopify Dawn base theme (which has a 95+ speed score out of the box), the following rules will be strictly enforced during development:

> [!IMPORTANT]
> **Performance Rules**
> 1. **Lazy Loading Interactive JS:** JS assets like Three.js (for the Globe) and GSAP/Alpine libraries will only load on scroll entry for pages using them. This keeps the initial homepage render fast.
> 2. **Shopify-Hosted CDN Assets:** All car graphics, transparent PNGs, and videos will be hosted on Shopify's media CDN using `| image_url` filters for automatic file formatting and compression.
> 3. **No Heavy Script Files:** Avoid loading bulky third-party libraries. If a script exceeds 20KB, it must be split and defer-loaded.

> [!TIP]
> **Client Handover & Maintenance**
> Because everything is written in clean, native Liquid sections with Shopify schemas, future maintenance is extremely simple. The client can edit, swap, or delete sections without breaking the code layout.
