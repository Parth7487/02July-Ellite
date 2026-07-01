# Slide 1: Cover Slide
# ELITE TI — SHOPIFY DEVELOPMENT PROPOSAL
## Complete Scope of Work · Deliverables Breakdown · Delivery Plan

**Prepared by:** Studio Dev Team  
**Client:** Elite Titanium (ETi)  
**Base Theme:** Shopify Dawn — Custom Liquid + Schema Architecture  
**Mockup Reference:** Fully built React prototype (live preview available)  
**Total Investment Range:** $1,800 – $2,000 USD  
**Date:** June 2026

---

# Slide 2: Introduction & Vision
## A Note on Project Transparency & Value

Every line item in this proposal reflects real engineering hours — design thinking, Liquid schema architecture, custom animation engineering, mobile QA, and custom interactivity. 

- **React to Liquid Conversion:** Every section here is built on top of Dawn, converted from our production-ready React prototype, and schema-wired.
- **Full Editor Control:** Your team can edit every word, image, and metric directly from the Shopify theme editor — forever, without touching a single line of code.
- **Market Positioning:** We surveyed 25+ competitor sites in the JDM/performance aftermarket industry. Nothing at this level of interactivity, visual depth, or editorial control exists. 
- **Total Investment:** The complete build lands between **$1,800 and $2,000 USD**.

---

# Slide 3: Homepage — Entrance & Header
## 01 · Pre-loader — "Mechanical Entry Sequence" — **$20**
*   **What it is:** A 0.5–1.0 second branded loading animation that fires before the homepage appears. It plays a tight mechanical/titanium themed reveal — keeping the user engaged during the initial page render.
*   **Why it matters:** First impressions take 50ms. A branded pre-loader signals premium quality before a single product is seen. It also masks any CLS (Cumulative Layout Shift) on slower connections.
*   **Technical scope:** Custom SVG/canvas animation (ETi logo reveal with mechanical sweep); fires only on first load (sessionStorage flag); completely responsive; toggle on/off from theme editor.

## 02 · Navigation & Header System — **$70**
*   **What it is:** A completely custom header built on top of Dawn's header section — redesigned to match the ETi brand identity, extended with intelligent dropdowns, vehicle navigation, and custom announcement bar.
*   **02-A · Custom Announcement Bar:** Fully editable text, background colour, and link; supports rotating ticker messages.
*   **02-B · Logo Integration:** Both variants supported; complete icon upgrade for search, profile, and cart matching the car store layout; updated car make logos throughout. Scroll-triggered auto-switching logo.
*   **02-C · Mega-Menu with Dropdowns:** Shop by Make and Shop by Vehicle (Supra, RX-7, GT-R, NSX, etc.); custom JDM icon pack; keyboard-accessible and mobile-drawer friendly.
*   **Technical scope:** Full Liquid schema conversion; custom CSS/JS animation; sticky header with hide-on-scroll behaviour.

---

# Slide 4: Homepage — Banners & Brand Marquee
## 03 · Hero Banner System — **$100**
*   **What it is:** Two flagship banner modes, both fully schema-editable.
*   **03-A · Video Background Banner:** Full-width video hero with overlay text and CTA; responsive (fitted to mobile screen with multiple layouts); supports Shopify-hosted or external video URL.
*   **03-B · Animated Car Switching Banner (Framer + GSAP):** 7–8 cars cycle through in a cinematic reveal; each card shows make badge, model name, chassis code; smooth transitions (slide, crossfade, or mechanical wipe); mobile vertical format.
*   **Technical scope:** Full GSAP + vanilla JS animation (converted from React); Liquid schema blocks (add/remove cars via theme editor); no third-party apps required.

## 04 · Responsive Marquee Strip — **$15**
*   **What it is:** An infinite-scroll horizontal brand/make ticker displaying logos and names of supported vehicle makes (Toyota, Mazda, Nissan, Honda, etc.).
*   **Schema options:** Add/remove makes, control scroll speed, and toggle visibility on/off.
*   **Technical scope:** Pure CSS infinite scroll animation (no app subscriptions); duplicated item set to prevent gaps on loop; fully responsive.

---

# Slide 5: Homepage — Vehicle Cards & Telemetry
## 05 · Shop by Vehicle — Interactive Card Stack — **$40**
*   **What it is:** 7 chassis cards in a horizontal expand-on-hover layout. On mobile, a two-tap interaction is used — first tap expands to preview, second tap navigates to the collection.
*   **Schema options:** Car image, make label, model name, chassis code, link URL; all slots fully editable/reorderable; separate schema option for mobile view.
*   **Technical scope:** CSS flex animation for expand/collapse; custom mobile touch interaction; Liquid schema driven.

## 06 · Configurable Car Showcase with Telemetry Metrics — **$45**
*   **What it is:** Top 7–8 featured cars displayed in a spec card format showing real performance metrics (HP, torque, weight reduction, boost pressure) styled like a motorsport telemetry readout.
*   **Schema options:** Car image, name, spec metrics (label + value) — all editable per card; add/remove metric rows; CTA link.
*   **Technical scope:** Animated count-up counters; horizontal scroll on mobile. Selected part popup: clicking a part (like a bumper) shows a dedicated detailed pop-up image for a premium experience.

---

# Slide 6: Homepage — Forza Configurator & Hotspots
## 07 · Forza-Style Live Spec Configurator — **$70**
*   **What it is:** Interactive section where users select a car (6–8 supported) and a body kit. Specs update live — before/after upgrade readout styled after the Forza tuning interface. Gamer-style interface featuring top-selling products.
*   **Schema options:** Up to 8 cars editable (manual spec updates per configuration) — name, image, baseline specs; body kit specs/images editable.
*   **Technical scope:** JS state machine; all data sourced from Liquid schema; animated transitions; fully responsive.

## 08 · Interactive Hotspot Layout Explorer — **$80**
*   **What it is:** Drag-scrollable car image with floating hotspots over specific parts (front bumper, side skirt, hood). Hovering/tapping reveals a zoomed image, title, description, and product link.
*   **Schema options:** Main car image; up to 8 hotspots (x/y coordinates fully editable); label, hover image, description, and link.
*   **Technical scope:** Custom JS hotspot rendering; pointer-aware positioning; mobile tap-to-reveal; fully Liquid schema driven.

---

# Slide 7: Homepage — JDM Cockpit & Layout Polish
## 09 · JDM Bespoke Cabin Configurator — **$80**
*   **What it is:** Users select a chassis (Supra / RX-7), click zones on a drag-pannable interior cockpit (steering wheel, dashboard, glove boxes) to select materials (Dry Carbon, Alcantara, etc.) and view weight savings/live pricing. Adds selections directly to cart.
*   **Schema options:** Chassis configurations, zone titles, material options list (name, image, price, weight saving).
*   **Technical scope:** GSAP camera pan; accordion drawers; live price + weight calculator; cart integration. Includes a 360-degree view for a premium in-car feel.

## 10 · ETi Standard Section — Polish & Schema — **$20**
*   **What it is:** A premium brand values section showcasing ETi's manufacturing philosophy.
*   **Improvements:** Mobile spacing and layout corrections; typography refinement; all body text, icons, and titles editable; add/remove value cards via schema blocks.

## 11 · Carbon Catalog Preview Section — **$45**
*   **What it is:** Curated homepage grid of 30-40 products. Selecting a material variant updates the card image dynamically.
*   **Features:** Hover-to-zoom support for material examination. All product/variant images fully replaceable; image swap on variant hover/tap (JS + CSS, no apps).

## 12 · Story Split Reveal Section (004-B) — **$20**
*   **What it is:** Two-column split presentation section with scroll-triggered reveal. Left: editorial image. Right: editable headline, body copy, and CTA. Layout direction toggle.

---

# Slide 8: Homepage — Locations Globe & Footer
## 13 · Our Locations — Interactive Globe — **$60**
*   **What it is:** Custom-built interactive WebGL globe showing ETi's global retail/dealer presence. Locations highlighted with colour-coded markers and tooltips (Active / Dealer Coming Soon).
*   **Schema options:** Add/remove location markers, name, coordinates, status label, color.
*   **Technical scope:** Three.js / Globe.gl (no subscriptions); smooth marker tooltips; responsive (switches to list on mobile).

## 14 · WebGL Newsletter Section — **$30**
*   **What it is:** Email capture section with WebGL particle or fluid background animation. Headline, subheadline, button label editable. Connects to Shopify Customer list or Klaviyo. Static mobile fallback.

## 15 · Footer — Polish & Full Rebuild — **$20**
*   **What it is:** Complete footer rebuild with editable link columns, social icons, both logo variants, copyright line, policy links, newsletter embed, and mobile accordion columns. Gives you complete control over your footer layout and contents.
