# Abigail Studio Space — Complete Project Documentation & Handover

> **Central Project Reference (Android-Friendly Markdown)**
> **Project:** Abigail Studio Space Official Website (6-Page Static Multi-Page Site)
> **Positioning:** Shopify & E-Commerce Development Agency
> **Last Updated:** 2026-12-12
> **Document Role:** Complete handover, architecture, design, content, decision log, and deployment reference for continuing development across sessions and devices.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Complete Website Structure](#2-complete-website-structure)
   - [2.1 Home](#21-home)
   - [2.2 About Us](#22-about-us)
   - [2.3 Services](#23-services)
   - [2.4 Ecommerce](#24-ecommerce)
   - [2.5 Portfolio](#25-portfolio)
   - [2.6 Contact](#26-contact)
3. [Design System](#3-design-system)
4. [Animations and Interactions](#4-animations-and-interactions)
5. [Portfolio Documentation](#5-portfolio-documentation)
6. [About Us and Team](#6-about-us-and-team)
7. [Client Testimonials](#7-client-testimonials)
8. [Contact Information](#8-contact-information)
9. [Technical Project Information](#9-technical-project-information)
10. [Outstanding Corrections and Tasks](#10-outstanding-corrections-and-tasks)
11. [Conversation Decisions and Project Instructions](#11-conversation-decisions-and-project-instructions)
12. [Source of Truth and Verification Boundary](#12-source-of-truth-and-verification-boundary)

---

## 1. Project Overview

### Agency Name and Positioning

**Abigail Studio Space** is a **Shopify and e-commerce development agency**.

- **Primary specialization:** Shopify development (storefront builds, custom themes, Liquid functionality, third-party integrations, optimization, and technical improvements).
- **Broader capability:** General e-commerce and web development centered on the technical systems connecting the customer-facing storefront to business operations.
- **Positioning boundary:** Do **not** describe Abigail Studio Space as a generic creative studio or marketing agency.

### Target Audience

Businesses building, improving, or extending an online storefront or e-commerce platform, including brands that need:

- A new Shopify store build
- Custom theme development or structural customization
- Custom e-commerce features and third-party/API integrations
- Technical troubleshooting, repairs, and performance optimization
- Ongoing technical support and platform improvements

### Main Business Objectives

1. Present Abigail Studio Space as a credible, technically capable Shopify development partner.
2. Clearly communicate the agency's systems-oriented development approach and service scope.
3. Showcase selected live e-commerce/web portfolio work and owner-approved client testimonials.
4. Provide frictionless enquiry pathways via direct email (`mailto:`) and the Contact page's structured email-compose flow.

### Brand Identity

- **Tone & Personality:** Professional, technical, considered, and commerce-focused. Copy emphasizes real engineering and e-commerce systems rather than vague creative or marketing hype.
- **Visual Direction:** Dark charcoal (`#09090d`) and soft light-neutral (`#f6f5f3`) foundations paired with restrained **orange, pink, violet, and electric blue** accent gradients and clearly recognizable **glassmorphism**.
- **Brand Mark:** Circular, transparent **AS** monogram logo displayed in the shared header and footer.

### Website Purpose and Architecture Summary

The website is a **six-page static multi-page website** designed to introduce the agency, explain its development methodology and services, dedicate a full page to Shopify/e-commerce capabilities, present selected portfolio projects and client reviews, and capture project enquiries via email.

| # | Navigation Label | Public Route | Source Entry File |
|---|---|---|---|
| 1 | Home | `/` | `index.html` |
| 2 | About Us | `/about/` | `about/index.html` |
| 3 | Services | `/services` | `services/index.html` |
| 4 | Ecommerce | `/shopify-ecommerce` | `shopify-ecommerce/index.html` |
| 5 | Portfolio | `/work` (also `/work/`) | `work/index.html` |
| 6 | Contact | `/contact` | `contact/index.html` |

---

## 2. Complete Website Structure

All six pages share the sticky header navigation (`Home`, `About Us`, `Services`, `Ecommerce`, `Portfolio`, `Contact`, theme toggle, **Email Us** link, and project CTA), collapsible mobile menu, and shared footer (brand mark, page links, get-in-touch links, and **Email Us** `mailto:` action).

### 2.1 Home

- **Public Route & Source File:** `/` → `index.html`
- **Purpose:** Establish core agency positioning, outline services and development process, preview portfolio work and client reviews, and guide visitors toward enquiry or deeper exploration.
- **Sections, Headings, and Content:**
  1. **Hero:** *"Your storefront is only as strong as the system behind it."* — Supporting copy on building and refining Shopify storefronts and broader e-commerce systems; CTAs to discuss a project and explore the portfolio; animated headline and portrait/halo hero visual.
  2. **Intro:** *"Commerce requires more than a storefront that looks good."*
  3. **Services:** *"Development that addresses the details behind commerce."* — Service cards covering Shopify store development, custom theme development, e-commerce functionality and integrations, and store optimization/technical improvements.
  4. **Capabilities:** *"The storefront is one part of a larger system."*
  5. **Approach:** *"Development decisions should serve the business, not just the interface."*
  6. **Process:** *"A considered process from requirements to implementation."* — Four stages: **Discovery**, **Planning**, **Development**, and **Review & Handover**.
  7. **Work Preview:** *"A closer look at what we build."* — Preview cards linking to live portfolio destinations and the full Portfolio page.
  8. **Reviews Preview:** *"What Our Clients Say."* — Three concise previews drawn from the eight approved reviews on About Us, with a **Read All Client Reviews** CTA.
  9. **Site Exploration:** *"Explore Abigail Studio Space."* — Direct pathways to the site's main pages.
  10. **Closing CTA:** *"Have a Shopify project that needs the right development approach?"*
- **Visual Composition:** Two-column hero on desktop (copy + CTAs paired with portrait/halo visual), alternating tonal section surfaces, frosted glass cards and panels, structured grids for services, process, work preview, and reviews.
- **Interactions:** Primary/outline CTA buttons, clickable service/work cards, external preview links, **Read All Client Reviews** deep link, theme toggle, sticky header navigation, and mobile drawer menu.
- **Animations:** Typewriter-style headline cycling inside a fixed-height container (prevents layout shift), subtle hero portrait/halo float and fine-pointer parallax, IntersectionObserver scroll-triggered reveals with staggered entry, animated circular AS logo sweep/glow/shimmer, glass hover borders, and button hover highlights.
- **Navigation Links:** Shared top nav and footer links; hero CTAs to Contact (`/contact`) and Portfolio (`/work`); work previews linking to live **Epione Skincare** (`https://epioneskincare.com/`) and **Dialed Coffee** (`https://www.dialedcoffee.com/products`) destinations plus `/work`; reviews link to `/about/#client-reviews`; site exploration links to main pages.
- **Responsive Behaviour:** Two-column hero and multi-column card grids collapse cleanly into stacked layouts at mobile/tablet breakpoints (`~360px`–`1050px`); desktop nav switches to collapsible mobile menu; previously verified at desktop and narrow mobile widths for zero horizontal overflow.

---

### 2.2 About Us

- **Public Route & Source File:** `/about/` → `about/index.html`
- **Purpose:** Communicate the agency's systems-first commerce perspective, introduce the six-person team, and host the full client testimonials section.
- **Sections, Headings, and Content:**
  1. **Hero:** *"Building the systems behind better commerce experiences."*
  2. **Agency Story:** *"A commerce development studio with a systems perspective."*
  3. **Systems Perspective:** *"Good development considers what happens beyond the screen."* — Covers experience and functionality, architecture and integration, and practical implementation.
  4. **Principles:** *"Clear thinking. Considered execution."* — Covers purpose before implementation, intentional functionality, technical detail, and communication.
  5. **Founder Section:** *"Led by a focused on development perspective."* *(Exact current heading in source — do **not** silently rewrite approved copy during unrelated work unless the owner requests a copy edit.)*
  6. **Team:** *"The people behind the work."* — Six portrait slots displaying the six restored team photographs with names and roles (see [Section 6](#6-about-us-and-team)).
  7. **Full Client Reviews (`#client-reviews`):** *"What Clients Say."* — Complete set of eight approved client testimonials (see [Section 7](#7-client-testimonials)).
  8. **Working Process:** *"Every project starts with understanding what needs to work."* — Four steps: **Understand**, **Define**, **Implement**, **Review**.
  9. **Closing CTA:** *"Let's discuss what your commerce business needs next."*
- **Visual Composition:** Editorial narrative blocks, structured principles/process cards, six-card team portrait grid (strictly on About Us, never on Contact), glassmorphic testimonial cards, closing CTA, shared header/footer.
- **Interactions:** Deep-link anchor target `#client-reviews` from Home, CTA navigation to Contact, theme toggle, header/mobile navigation, email `mailto:` links.
- **Animations:** Shared AS logo animation, scroll-triggered section/card reveals via IntersectionObserver, subtle glass/card hover border lighting, button hover transitions. (No testimonial carousel or auto-rotation.)
- **Navigation Links:** Shared header/footer routes, anchor `#client-reviews`, closing CTA to `/contact`.
- **Responsive Behaviour:** Editorial multi-column sections, six-person team grid, and testimonial cards collapse into compact grids or single-column stacks on narrow viewports with no horizontal overflow.

---

### 2.3 Services

- **Public Route & Source File:** `/services` → `services/index.html`
- **Purpose:** Explain the agency's broader web and e-commerce development services while keeping Shopify highlighted as its primary specialization.
- **Sections, Headings, and Content:**
  1. **Hero:** *"Development that addresses the work your website needs to do."*
  2. **Services Overview:** *"The right development work starts with understanding what needs to function better."* — Covers website design and development, custom functionality, API and third-party integrations, performance and optimization, troubleshooting and repairs, and maintenance/technical improvements.
  3. **Diagnosis:** *"The visible issue is not always the actual problem."* — Three diagnostic phases: diagnosing behavior, finding underlying issues, and correcting appropriately.
  4. **Approach:** *"Development decisions should follow the requirements, not the other way around."* — Four stages: **Understand**, **Define**, **Develop**, **Review and Handover**.
  5. **Client / Project Fit:** *"For businesses building, improving or extending their digital platforms."*
  6. **Shopify Specialty:** *"Specialized development for Shopify and online commerce."*
  7. **Closing CTA:** *"Tell us what your website needs to do better."*
- **Visual Composition:** Service capability cards, diagnostic/process glass panels, Shopify specialization highlight block, closing CTA, alternating light/dark tonal contrast, shared header/footer.
- **Interactions:** Service/CTA navigation links, theme toggle, sticky desktop nav, collapsible mobile menu, email `mailto:` actions.
- **Animations:** Shared AS logo sweep/glow/shimmer, IntersectionObserver scroll-triggered reveals, card/panel glass border hover effects, button transitions.
- **Navigation Links:** Shared header/footer routes, Shopify specialty link to `/shopify-ecommerce` *(exact link destination requires verification in `services/index.html`)*, CTAs to `/contact`.
- **Responsive Behaviour:** Service grids and diagnostic panels stack cleanly across mobile and tablet breakpoints; shared mobile menu and theme behavior apply.

---

### 2.4 Ecommerce

- **Public Route & Source File:** `/shopify-ecommerce` → `shopify-ecommerce/index.html`
- **Purpose:** Serve as the dedicated Shopify and e-commerce specialization page explaining storefront development alongside backend commerce systems.
- **Sections, Headings, and Content:**
  1. **Hero:** *"Shopify development built around how your business sells. More than a storefront. A system that works."* — Supporting copy details Shopify storefront development and customization, custom themes, advanced Liquid functionality, integrations, and technical improvements.
     - **Hero CTAs:** **Discuss Your Shopify Project** and **Explore Our Capabilities**.
     - **Removed Copy Note:** The earlier small helper line (*"Storefront development considered alongside the systems that support it."*) was **removed** at the owner's request. Do not reintroduce it.
  2. **Connected-Commerce Visual Diagram:** Positioned beside the hero copy; built natively in **HTML/CSS/SVG** (not a static screenshot), illustrating four connected nodes: **Storefront**, **Custom Functionality**, **Integrations**, and **Commerce Operations**.
  3. **Capabilities & Additional Sections:** Dedicated Shopify/e-commerce capability sections following the hero *(exact secondary section headings below the hero should be verified in `shopify-ecommerce/index.html` when source files are open)*.
- **Visual Composition:** Split desktop hero (copy + dual CTAs alongside custom HTML/CSS/SVG connected-commerce diagram), glass-styled capability panels, shared header/footer.
- **Interactions:** Hero CTAs (**Discuss Your Shopify Project** → `/contact`; **Explore Our Capabilities** → in-page capabilities section), theme toggle, header/mobile nav, email `mailto:` links.
- **Animations:** Shared AS logo animation, scroll-triggered reveals, glass reflection/hover borders, button transitions. *(Verify whether SVG diagram nodes include subtle CSS pulse/float animations directly in `shopify-ecommerce/index.html`.)*
- **Navigation Links:** Shared header/footer routes, hero CTA to `/contact`, in-page jump link to capabilities section.
- **Responsive Behaviour:** Hero split layout and HTML/CSS/SVG connected-commerce diagram scale and stack cleanly on smaller viewports without breaking layout bounds.

---

### 2.5 Portfolio

- **Public Route & Source File:** `/work` (also `/work/`) → `work/index.html`
- **Purpose:** Showcase eight live e-commerce and web projects with project-specific visuals, factual descriptions, and direct external links.
- **Sections, Headings, and Content:**
  1. **Header / Hero:** *"Digital experiences, made tangible."*
  2. **Live Portfolio Grid (8 Cards):**
     - **8848 Herbs**
     - **Torna Gris**
     - **Plastickart**
     - **HODL.swiss**
     - **Dialed Coffee**
     - **Epione Skincare**
     - **Nama Well**
     - **Céragrès**
     *(Full URLs, verified descriptions, and distinction from the three Framer reference URLs are documented in [Section 5](#5-portfolio-documentation).)*
- **Visual Composition:** Asymmetric multi-card portfolio grid featuring real project screenshots/visuals, frosted glass framing, subtle gradient overlays, and luminous borders.
- **Interactions:** External links opening each live project website, hover card states revealing overlay/arrow affordances, theme toggle, shared nav/footer, **Email Us** link.
- **Animations:** Portfolio card image hover zoom, gradient overlay and arrow reveal, luminous border and shadow elevation transitions on hover, scroll-triggered entrance reveals, shared AS logo animation.
- **Navigation Links:** Shared header/footer routes (`/`, `/about/`, `/services`, `/shopify-ecommerce`, `/work`, `/contact`) plus the eight external live project URLs.
- **Responsive Behaviour:** Asymmetric grid reflows smoothly into smaller column counts / single column on mobile viewports; lazy-loaded imagery maintains aspect ratios without overflow.

---

### 2.6 Contact

- **Public Route & Source File:** `/contact` → `contact/index.html`
- **Purpose:** Allow prospective clients to submit structured project details via a client-side email composer (`mailto:`) or reach the agency directly by email.
- **Sections, Headings, and Content:**
  1. **Hero:** *"Let's discuss what your e-commerce business needs next."*
  2. **Project Enquiry Form:** *"Tell us about your project."*
     - **Fields:**
       - Full Name *(required)*
       - Business Email *(required)*
       - Company or Brand Name *(required — verify optional/required attribute in `contact/index.html`)*
       - Current Website URL *(optional)*
       - Service Required *(required)*
       - Estimated Project Budget *(required — verify exact select options in `contact/index.html`)*
       - Expected Project Timeline *(required — verify exact select options in `contact/index.html`)*
       - Project Details *(required, **20-character minimum**)*
  3. **Direct Enquiry Info & Service Chips:** Clickable agency email address, enquiry context, and service tags/chips.
  4. **Closing Section:** *"Have a project in mind? Let's talk about what's possible."*
  5. **Important Exclusion:** **No team photographs** appear on Contact. The six team portraits belong strictly on About Us.
- **Visual Composition:** Contact hero, glassmorphic form container alongside enquiry details/service chips, direct email CTA, closing CTA block, shared header/footer.
- **Interactions:** Client-side HTML form validation (including 20-char minimum on Project Details), dynamic `mailto:` link construction with URL-encoded subject (**Website Project Enquiry**) and prefilled body that launches the visitor's default email app, honest copy clarifying that the visitor reviews and sends the email themselves (no server submission claimed), direct clickable `mailto:` address, theme toggle, mobile nav.
- **Animations:** Shared AS logo animation, scroll-triggered reveals, glass borders, button hover states, form focus transitions.
- **Navigation Links:** Shared header/footer routes, clickable `mailto:` email links, CTA actions.
- **Responsive Behaviour:** Two-column form/info composition collapses into single-column stacked layout on mobile; inputs, chips, and submit buttons remain comfortably tappable without horizontal overflow.

---

## 3. Design System

### Brand Color Tokens

| CSS Variable | Dark Theme (Default) | Light Theme | Usage |
|---|---|---|---|
| `--bg` | `#09090d` | `#f6f5f3` | Page foundation background |
| `--surface` | `#111117` | `#ffffff` | Cards, panels, elevated surfaces |
| `--text` | `#f5f4f8` | `#191820` | Primary headings and body copy |
| `--muted` | `#aaa9b5` | `#62616d` | Secondary/supporting copy |
| `--accent` | `#ff805d` | Shared brand accent (contrast-adjusted) | Primary warm brand highlight |

### Brand Gradients (Orange, Pink, Violet, Electric Blue)

- Accent gradients combine **orange, pink, violet, and electric blue** in restrained, cohesive blends.
- Used selectively for hero gradient text emphasis, logo edge sweep/glow, ambient lighting, and subtle glass surface reflections.
- **Rule:** Preserve the existing palette; do not introduce unrelated accent hues. *(Exact CSS linear/radial gradient hex stops should be verified directly in each page's embedded `<style>` block when making color edits.)*

### Typography and Font Hierarchy

- **Primary Interface & Body Font:** `Inter` (self-hosted WOFF2 in `assets/fonts/`, with system sans-serif fallbacks).
- **Display & Editorial Emphasis Font:** `Manrope` (self-hosted WOFF2 in `assets/fonts/`, with system fallbacks).
- **Hierarchy Rules:**
  - Responsive `clamp()` sizing on display and section headings with tight letter-spacing (`tracking`).
  - Body text uses `--muted` color with comfortable line height for legibility on both desktop and mobile.
  - No unnecessary decorative eyebrow labels or introductory filler tags above headings.

### Light Mode and Dark Mode

- **Default Mode:** Dark mode (`#09090d` background) is the initial presentation.
- **Toggle & Persistence:** Header theme toggle switches between dark and light themes and persists the user's choice in `localStorage` under the key:
  ```text
  ass-theme
  ```
- **Implementation:** Driven by CSS custom properties across backgrounds, surfaces, typography, borders, glass opacity, and component accents.
- **Quality Gate:** Always verify WCAG-friendly text contrast in **both** modes after any CSS change.

### Glassmorphism, Frosted Glass & Reflective Borders

Glassmorphism is a core visual signature of the site—it must be **visibly recognizable** rather than plain flat transparency:

- **Frosted Glass Surfaces:** Translucent layered backgrounds blended with theme tokens plus noticeable `backdrop-filter` blur and saturation (`blur()` + `saturate()`).
- **Reflective Borders:** Thin luminous borders paired with subtle inset top/edge highlights (`box-shadow: inset ...`).
- **Color Reflections:** Controlled white, pink, violet, and electric-blue sheen/reflections across glass edges and surfaces.
- **Selective Application:** Applied intentionally to sticky navigation, hero/floating panels, service & feature cards, portfolio frames, testimonial cards, form panels, and selected CTA containers.
- **Balance Rule:** Borders and reflections must remain refined—never overly bright or harmful to text readability.

### Backgrounds, Shadows, Lighting & Spacing

- **Background Treatments:** Deep charcoal (dark mode) and warm soft neutral (light mode) foundations with layered tonal and gradient section contrasts.
- **Alternating Composition:** Retain alternating light/dark or tonally distinct section rhythms where designed—do not flatten sections into a uniform background.
- **Shadows & Lighting:** Multi-layered depth shadows combined with subtle ambient glow tinted by brand hues; hover states subtly illuminate card borders and lift elevation.
- **Spacing:** Page-specific vertical section rhythm and internal card padding defined in existing CSS. Do not perform a global spacing overhaul.

### Core UI Components

- **Buttons:** Primary (filled/accent) and outline variants with rounded corners, crisp labels, smooth elevation/border hover response, and a subtle passing highlight sweep.
- **Cards:** Rounded corners, fine luminous/subtle borders, frosted glass or elevated surface fills, consistent internal padding, and intentional hover elevation.
- **Navigation (Header):** Sticky bar with circular transparent **AS** logo, 6 page links, theme toggle, **Email Us** `mailto:` button/link, and primary project CTA. Collapses to an accessible drawer/dropdown menu on mobile with Escape-key close support.
- **Footer:** Shared across all 6 pages; includes animated circular **AS** logo, page navigation links, get-in-touch links, and **Email Us** `mailto:` link.

### Responsive Design Rules

- Breakpoints span roughly `360px` to `1050px` across page stylesheets.
- Multi-column heroes, cards, team grids, and contact layouts reflow to stacked or compact grids on smaller screens.
- Desktop nav transitions into an accessible mobile menu.
- Minimum verification targets after any layout change: **desktop**, **tablet** *(recommended)*, and **narrow mobile (`~360px–390px`)** checking for zero horizontal overflow.

---

## 4. Animations and Interactions

### Feature Status Matrix

| Feature / Interaction | Status | Implementation Summary & Notes |
|---|---|---|
| **Animated AS Logo** | **Implemented** | Circular transparent AS monogram in header & footer with subtle rotating conic-edge sweep, ambient glow/halo, and brief brightness shimmer. Logo artwork itself stays upright (never rotated or distorted). |
| **Homepage Typewriter Headline** | **Implemented** | Cycles phrases inside a fixed-dimension text slot to prevent layout shift (CLS). Respects `prefers-reduced-motion: reduce`. |
| **Animated Hero Visual & Floating Elements** | **Implemented** | Subtle portrait/halo floating motion and restrained depth. Pointer-based parallax activates only in fine-pointer contexts (`hover: hover` / `pointer: fine`) using GPU-friendly `transform` properties. |
| **Scroll-Triggered Animations** | **Implemented** | `IntersectionObserver` reveals selected sections and cards with a short upward fade and subtle stagger. Avoids perpetual/distracting animation on every element. |
| **Glass Reflections & Hover Borders** | **Implemented** | Static reflective surface highlights plus subtle hover border illumination and lighting shifts on eligible glass cards. |
| **Portfolio Hover Effects** | **Implemented** | Smooth image zoom, gradient overlay and arrow indicator reveal, and luminous border/shadow transitions on hover. |
| **Testimonial Interactions** | **Implemented (Static Cards)** | Displayed as clean, readable glass cards with scroll reveal and subtle card styling. **No carousel or auto-rotation** is implemented (intentionally static). Home CTA deep-links to `/about/#client-reviews`. |
| **Button Animations** | **Implemented** | Smooth elevation, color/border shift, and subtle passing light sweep on hover. |
| **Navigation Interactions** | **Implemented** | Active-page and hover link states, sticky header blur, mobile menu toggle, outside/link close behavior, and `Escape` key dismissal. |
| **Theme Switching** | **Implemented** | Instant light/dark mode toggle stored in `localStorage` (`ass-theme`). |
| **Mobile Interactions** | **Implemented** | Collapsible mobile menu with direct **Email Us** link, touch-safe cards, no pointer-parallax interference on touchscreens, verified against horizontal overflow. |
| **Contact Form Mailto Flow** | **Implemented** | Client-side validation (including 20-char minimum) + prefilled `mailto:` email draft launch. **No backend API or automatic email delivery** is implemented. |
| **Reduced-Motion Accessibility** | **Implemented — Verify after future edits** | `@media (prefers-reduced-motion: reduce)` disables logo sweep, hero float/parallax, and reveal/hover motion where specified. Re-verify before public launch. |

### Motion Principles & Guardrails

- Use GPU-composited properties (`transform`, `opacity`) to avoid layout thrashing.
- Keep motion restrained, purposeful, and touch-device friendly.
- Never apply continuous looping movement to every component on the page.
- Always preserve `prefers-reduced-motion: reduce` fallbacks.

---

## 5. Portfolio Documentation

### A. Current Live Portfolio Grid (8 Projects on `/work`)

All descriptions below come strictly from verified project copy. **Do not invent client metrics, sales lifts, conversion rates, or unverified achievements.**

| # | Project Name | Live Website URL | Verified Project Description |
|---|---|---|---|
| 1 | **8848 Herbs** | [https://8848herbs.com/](https://8848herbs.com/) | Sea Buckthorn with Shilajit and Organic Delay Cream in a product-led wellness storefront; product details, sourcing story, ingredients, and customer stories. |
| 2 | **Torna Gris** | [https://tornagris.com/](https://tornagris.com/) | Spanish-language shop by a Mexican artist offering books, journals, printable products, conversation games, and a mail club. |
| 3 | **Plastickart** | [https://plastickart.com/](https://plastickart.com/) | Retail storefront for homeware, waste bins, and industrial product categories; product variations/details, cart actions, and bulk enquiries. |
| 4 | **HODL.swiss** | [https://hodl.swiss/](https://hodl.swiss/) | Swiss retailer focused on hardware wallets and secure seed-phrase storage, with product/brand collections and educational resources. |
| 5 | **Dialed Coffee** | [https://www.dialedcoffee.com/products](https://www.dialedcoffee.com/products) | Colombian cold-brew products and flavors, product formats, shopping links, subscription information, and product questions. |
| 6 | **Epione Skincare** | [https://epioneskincare.com/](https://epioneskincare.com/) | Signature Series skincare, individual products and sets, routine discovery, and ingredient/product information. |
| 7 | **Nama Well** | [https://namawell.com/en-ng](https://namawell.com/en-ng) | Nigeria storefront for cold-press juicers and plant-based milk makers, with product education, recipes, and guides. |
| 8 | **Céragrès** | [https://www.ceragres.ca/](https://www.ceragres.ca/) | Architectural materials and interior inspiration across tiles, countertops, plumbing, installation products, façades, pools, and project references. |

> **Homepage Work Preview Mapping:** The Home page preview section links directly to **Epione Skincare** (`https://epioneskincare.com/`), **Dialed Coffee** (`https://www.dialedcoffee.com/products`), and the full `/work` Portfolio page. *(Verify exact preview card count and labels in `index.html` if editing Home.)*

---

### B. Additional Replacement / Reference Portfolio URLs (Not in Current Live Grid)

These three Framer URLs were provided during the project as additional visual/replacement references and have local image assets saved in `assets/portfolio/`. They are **NOT** currently displayed as cards in the 8-project live grid on `/work`.

| Reference Name | Reference URL | Local Asset Path | Current Live Status |
|---|---|---|---|
| **Safah** | [https://safah.framer.website/](https://safah.framer.website/) | `assets/portfolio/safah-visual.jpg` | Stored reference only — not in live 8-card grid |
| **Horizone** | [https://horizone-visuvate.framer.website/](https://horizone-visuvate.framer.website/) | `assets/portfolio/horizone-visual.jpg` | Stored reference only — not in live 8-card grid |
| **Dermaglow** | [https://dermaglow.framer.website/](https://dermaglow.framer.website/) | `assets/portfolio/dermaglow-visual.jpg` | Stored reference only — not in live 8-card grid |

**Rule:** Preserve the distinction between the 8 current live portfolio projects and these 3 replacement/reference URLs. Do **not** swap or add them into `/work` unless the owner explicitly approves the replacement mapping and provides verified project copy.

---

## 6. About Us and Team

### Agency Introduction and Story

On `/about/`, Abigail Studio Space is introduced as a **commerce development studio with a systems perspective**—looking beyond visual storefronts to examine experience and functionality, architecture and integrations, practical implementation, purposeful decisions, technical detail, and clear communication.

### Placement Rule (Critical)

- The six-member team portrait section (**"The people behind the work."**) belongs **exclusively on the About Us page (`/about/`)**.
- **Do NOT place team photographs on the Contact page (`/contact`).**

### Team Roster and Restored Portrait Assets

| # | Name | Role | Portrait File Path |
|---|---|---|---|
| 1 | **Daniel Okafor** | Lead Shopify Developer | `assets/team/team-portrait-01.png` |
| 2 | **Michael Adeyemi** | Ecommerce Developer | `assets/team/team-portrait-02.png` |
| 3 | **David Bennett** | Frontend Developer | `assets/team/team-portrait-03.png` |
| 4 | **Samuel Carter** | Technical Solutions Specialist | `assets/team/team-portrait-04.png` |
| 5 | **Amara Williams** | UI and UX Designer | `assets/team/team-portrait-05.png` |
| 6 | **Sophie Morgan** | Project Coordinator | `assets/team/team-portrait-06.png` |

### Team Image Requirements

- Keep all six supplied portrait PNGs inside `assets/team/`.
- Preserve exact image-to-person pairing, display order, framing/crop, and About Us placement.
- Do not replace portraits or alter team names/roles without explicit owner instruction.
- Verify natural image dimensions and clean loading in browser after any asset or path change.

---

## 7. Client Testimonials

### Placement and Functional Rules

- **Full Reviews Section:** Hosted on **About Us** (`/about/#client-reviews`) under the heading **"What Clients Say."**
- **Maximum Count:** **8 testimonials** (currently 8 approved reviews published).
- **Homepage Preview:** Home (`/`) shows **3 concise previews** drawn from the approved set (within the 2–3 preview requirement).
- **Deep Link:** The Home preview button/link (**"Read All Client Reviews"**) navigates directly to `/about/#client-reviews`.
- **Authenticity Rule:** The owner explicitly confirmed that all eight supplied testimonials are **genuine client feedback** approved for publication. Do **not** invent new endorsements, fabricate client names, or add star ratings/client avatars.
- **No Disclaimer Banner:** Do **not** display any "sample content" or placeholder disclaimer on the published website.
- **Display Format:** Clean static cards—no carousel or automatic slide rotation.

### Approved Client Reviewers (8 Total)

1. **Danielle Brooks** — Founder, Maison Belle Living
2. **Marcus Bennett** — CEO, Northline Goods
3. **Olivia Carter** — Founder, Élan Beauty Co.
4. **Ethan Mitchell** — Director, Oak & Ember Home
5. **Sophia Reynolds** — Owner, Pure Form Skincare
6. **Alexander Hayes** — Founder, Meridian Supply Co.
7. **Chloe Anderson** — Creative Director, Willow & Sage
8. **James Richardson** — Managing Director, Atelier Commerce

> **Copy Preservation Note:** Full verbatim quote text resides in `about/index.html`. Always keep `about/index.html` as the single source of truth for full testimonial quotes and avoid rewriting them during technical edits.

---

## 8. Contact Information

### Agency Email Address (Important Discrepancy Note)

| Address | Status | Notes |
|---|---|---|
| [`abigailstudiospace@gmail.com`](mailto:abigailstudiospace@gmail.com) | **Currently Implemented & Active** | Explicitly corrected by the owner during website development and wired across header, mobile menu, footer, and Contact page. Matches the active agency Gmail account (`abigailstudiospace@gmail.com`). |
| [`adabigeal@gmail.com`](mailto:adabigeal@gmail.com) | **Superseded / Conflicting Brief Address** | Appears in the documentation brief prompt. **Do not revert the website code to `adabigeal@gmail.com` without explicit owner confirmation.** |

### Clickable `mailto:` Integration

- Accessible clickable `mailto:` links appear in:
  - Sticky desktop header (**Email Us**)
  - Mobile navigation drawer (**Email Us**)
  - Shared footer (**Email Us**)
  - Contact page direct email block and form action
- Default mailto subject: **`Website Project Enquiry`**

### Contact Form Requirements

- **Fields:** Full Name, Business Email, Company or Brand Name, Current Website URL *(optional)*, Service Required, Estimated Project Budget, Expected Project Timeline, Project Details *(minimum 20 characters)*.
- **Behavior:** Validates required inputs and minimum text length, then opens the visitor's local email client with a prefilled draft addressed to the agency.
- **Honest UX Copy:** Clearly communicates that the visitor reviews and sends the email from their own mail application. Do **not** claim automatic server-side delivery or show a fake Gmail inbox/submission confirmation.
- **Security:** Never expose passwords, Gmail app passwords, OAuth tokens, private credentials, or API keys in client code, documentation, or GitHub repositories.

---

## 9. Technical Project Information

### Technology Stack

- **Architecture:** Static multi-page website (no SPA router, no SSR, no CMS).
- **Framework:** **None** (not React, Next.js, Vue, Vite, or TypeScript).
- **Languages:** HTML5, CSS3, vanilla JavaScript, and inline SVG (e.g., Ecommerce connected-commerce diagram and icons).
- **Styling & Scripts:** Page-specific CSS and JS are embedded directly inside each page's `index.html` file *(verify whether any shared external `.css`/`.js` files were added in the latest ZIP export)*.
- **Package Manager / Dependencies:** None (`package.json` / `node_modules` not required).
- **Fonts:** Self-hosted `Inter` and `Manrope` WOFF2 font files + license files inside `assets/fonts/`.

### Folder Structure and Entry Points

```text
/ (project root)
├── index.html                        # Home (/)
├── about/
│   └── index.html                    # About Us, 6 team portraits, 8 full reviews (/about/)
├── services/
│   └── index.html                    # Services (/services)
├── shopify-ecommerce/
│   └── index.html                    # Ecommerce / Shopify (/shopify-ecommerce)
├── work/
│   └── index.html                    # Portfolio (/work and /work/)
├── contact/
│   └── index.html                    # Contact form & mailto flow (/contact)
├── assets/
│   ├── abigail-studio-space-logo.png # Circular transparent AS logo
│   ├── abigail-portrait.png          # Homepage hero visual
│   ├── fonts/                        # Self-hosted Inter & Manrope WOFF2 + licenses
│   ├── portfolio/                    # Portfolio visuals (8 live + 3 Framer reference visuals)
│   └── team/                         # team-portrait-01.png through team-portrait-06.png
├── vercel.json                       # Static extensionless route rewrites
└── README.md                         # Setup and deployment notes
```

### Routing and `vercel.json`

- Internal links use root-relative paths (`/`, `/about/`, `/services`, `/shopify-ecommerce`, `/work`, `/contact`).
- `vercel.json` configures static rewrites so extensionless routes (`/services`, `/shopify-ecommerce`, `/work`, `/contact`) resolve cleanly to their respective `*/index.html` files on direct load and browser refresh. *(Verify exact JSON rules inside `vercel.json` before deploying.)*

### Environment Variables

- **Required Environment Variables:** **None.**
- Because this is a pure static site using client-side `mailto:`, no `.env` file, backend keys, or API secrets are required.

### Build Commands and Local Preview

- **Install Command:** None
- **Build Command:** None
- **Local Development Preview Command:**

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser to preview locally.

### Verification / Smoke Test Notes

Because there is no framework build step, verification was performed via local browser smoke testing:
- All 6 routes loaded cleanly.
- Self-hosted fonts (`Inter`, `Manrope`) resolved.
- Lazy-loaded images loaded properly after scrolling.
- Zero runtime page errors and zero horizontal overflow observed at tested desktop and narrow mobile widths.
- Light/dark theme toggle and mobile email navigation verified.

### GitHub Account & Repository State (Verified 2026-12-12)

Inspection of the public GitHub account **`abigailstudiospace-sudo`** shows three repositories:

| Repository | Visibility | Current State | Notes |
|---|---|---|---|
| `abigailstudiospace-sudo/abigail-studio-spacewebsite` | Public | Empty (`0 KB`, created 2026-12-12) | Newly created target repository—ready to receive the extracted static site files. |
| `abigailstudiospace-sudo/abigail-studio-space` | Public | Empty (`0 KB`, created 2026-12-09) | Empty repository. |
| `abigailstudiospace-sudo/abigail-studio-space2` | Public | Contains an **older prototype** (`22 KB`, pushed 2026-12-09) | **Do NOT confuse with the current build.** Contains older flat `.html` files (`about.html`, `process.html`, `styles.css`, `site.js`) with fictional concepts—not the approved 6-page `*/index.html` build. |

### GitHub Upload Instructions

Extract the flat-root website ZIP archive first—**never upload the `.zip` file itself into GitHub** (GitHub and Vercel will not unpack a ZIP automatically). Commit the **extracted contents** directly to the repository root so `index.html`, `about/`, `assets/`, and `vercel.json` sit at top level:

```bash
# Inside the extracted project root folder:
git init -b main
git add .
git commit -m "Add Abigail Studio Space 6-page static website"
git remote add origin https://github.com/abigailstudiospace-sudo/abigail-studio-spacewebsite.git
git push -u origin main
```

*(Confirm whether you want to push to `abigail-studio-spacewebsite` or `abigail-studio-space`, and verify repository visibility is acceptable before pushing.)*

### Vercel Deployment Configuration

1. Log in to **Vercel** and click **Add New → Project**.
2. Import the GitHub repository containing the extracted static website root (e.g., `abigailstudiospace-sudo/abigail-studio-spacewebsite`).
3. Configure Build & Output settings:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./` (project root)
   - **Install Command:** *(leave empty / none)*
   - **Build Command:** *(leave empty / none)*
   - **Output Directory:** `.`
4. Click **Deploy**.
5. After deployment completes, run the live verification checks in [Section 10](#10-outstanding-corrections-and-tasks).

---

## 10. Outstanding Corrections and Tasks

Statuses below distinguish **Completed**, **Pending**, and **Requires Verification** based on actual verified project records.

### Core Website Features (Implemented in Current Static Build)

- [x] **Logo refinement and animation** — *Completed.* Circular transparent AS monogram with subtle rotating conic-edge sweep, ambient glow, and brief shimmer in header/footer without rotating the logo mark.
- [x] **Hero animations** — *Completed.* Homepage typewriter headline in fixed-size slot, subtle hero visual/halo motion, and fine-pointer parallax with reduced-motion fallback.
- [x] **Stronger visible glassmorphism** — *Completed.* Recognizable frosted `backdrop-filter` surfaces blended with dark/light theme tokens across nav, cards, panels, and CTAs.
- [x] **Reflective glass effects** — *Completed.* Thin luminous borders, inset highlights, controlled white/pink/violet/blue reflections, and selective hover border lighting.
- [x] **Team photograph restoration** — *Completed.* Six supplied portraits restored in `assets/team/` and paired accurately on About Us only (removed/excluded from Contact).
- [x] **Client review placement** — *Completed.* Full 8 approved testimonials on About Us (`#client-reviews`), 3 concise previews on Home, direct link to `/about/#client-reviews`, no sample-content disclaimer.
- [x] **Homepage navigation and portfolio links** — *Completed.* All 6 internal routes plus Epione Skincare, Dialed Coffee, and `/work` links wired.
- [x] **Ecommerce helper-line removal** — *Completed.* Removed *"Storefront development considered alongside the systems that support it."* from Ecommerce hero.
- [x] **Accurate contact form copy** — *Completed.* Replaced old no-email disclaimer with honest client-side email-compose explanation.
- [x] **Flat-root source archive prepared** — *Completed.* Exported static ZIP generated and archive integrity checked in prior session.

### Pending Tasks & Items Requiring Verification

- [ ] **Gmail / Contact email integration confirmation** — *Requires Verification.* Client-side `mailto:` links and form compose flow are implemented using `abigailstudiospace@gmail.com`. Confirm whether to **keep `abigailstudiospace@gmail.com`** (current code + active agency Gmail) or change to `adabigeal@gmail.com` (mentioned in brief). Also confirm whether client-side `mailto:` is sufficient for launch or if a backend form service (e.g., Formspree/Resend/Vercel Serverless Function) is desired later.
- [ ] **GitHub upload** — *Pending.* Push the extracted static site files (`index.html`, `about/`, `services/`, `shopify-ecommerce/`, `work/`, `contact/`, `assets/`, `vercel.json`) to the chosen GitHub repo (`abigailstudiospace-sudo/abigail-studio-spacewebsite` is currently empty and ready). Archive or delete the outdated Dec 9 prototype repo `abigail-studio-space2` if no longer needed to prevent confusion.
- [ ] **Vercel deployment** — *Pending.* Connect the populated GitHub repo to Vercel using Framework Preset `Other` and deploy.
- [ ] **Light and dark mode verification (live deploy)** — *Requires Verification.* Previously smoke-tested locally; re-verify contrast, glass borders, gradients, and `localStorage` (`ass-theme`) persistence across all 6 pages on the live Vercel URL.
- [ ] **Mobile responsiveness verification (live deploy)** — *Requires Verification.* Previously checked locally at narrow width with no horizontal overflow; re-test on an actual Android phone (and tablet width) across all 6 routes, mobile menu, contact form, and `/about/#client-reviews` anchor scroll.
- [ ] **Reduced-motion & live routing verification** — *Requires Verification.* After Vercel deployment, test direct URL loads and browser refreshes on `/`, `/about/`, `/services`, `/shopify-ecommerce`, `/work`, `/work/`, `/contact`, verify all images/fonts load over HTTPS, and confirm `prefers-reduced-motion: reduce` behavior.
- [ ] **Portfolio Framer references decision** — *Pending (Optional).* Decide whether Safah, Horizone, and Dermaglow remain unused visual references or should eventually replace/expand cards on `/work` (requires owner approval and verified copy).

---

## 11. Conversation Decisions and Project Instructions

Follow these non-negotiable guardrails in all future development sessions:

1. **Preserve Agency Identity:** Always present Abigail Studio Space as a **Shopify and e-commerce development agency**—never a generic creative studio or marketing agency.
2. **No Unnecessary Labels or Filler:** Do **not** add unnecessary introductory phrases, eyebrow labels above headings, buzzwords, or generic filler copy.
3. **No Unnecessary Redesigns:** Preserve all approved page layouts, section order, typography (`Inter` / `Manrope`), color palette, orange/pink/violet/electric-blue gradients, footer, light/dark modes, routes, images, and project descriptions unless specifically instructed to change them.
4. **Scoped Changes Only:** Make targeted edits; never silently rewrite approved copy (including exact existing headings such as *"Led by a focused on development perspective."* on About Us) or remove approved content without permission.
5. **Alternating Tonal Rhythm:** Maintain alternating light/dark or tonally distinct section compositions where appropriate; do not flatten section visual hierarchy.
6. **Recognizable Yet Readable Glassmorphism:** Keep frosted glass, reflections, and luminous borders visibly distinct while preserving high text contrast in both light and dark modes.
7. **Intentional, Accessible Motion:** Keep animations restrained and GPU-friendly; respect `prefers-reduced-motion: reduce`; do not animate every element continuously.
8. **Team Section Rules:** Keep all six team photographs on **About Us** only; never place them on Contact.
9. **Testimonial Rules:** Keep all eight owner-confirmed genuine reviews on About Us (`#client-reviews`), max three previews on Home linking directly to `/about/#client-reviews`, no fabricated endorsements, no star/avatar embellishments, no carousel, and no visible sample-content disclaimer.
10. **Portfolio Integrity:** Keep the 8 live portfolio cards separate from the 3 Framer replacement references (`safah.framer.website`, `horizone-visuvate.framer.website`, `dermaglow.framer.website`) unless the owner explicitly approves changes; never fabricate client stats or case-study metrics.
11. **Honest Contact Behavior:** Do not build fake Gmail inboxes, fake sent confirmations, or claim automatic delivery from a `mailto:` form. Never commit secrets, passwords, or API keys.
12. **Email Address Rule:** Keep `abigailstudiospace@gmail.com` unless the owner explicitly directs switching to `adabigeal@gmail.com`.

---

## 12. Source of Truth and Verification Boundary

### What Was Verified Directly in This Session

- **Uploaded Project Handover Documentation:** `/home/user/workspace/uploads/ABIGAIL-STUDIO-SPACE-PROJECT-DOCUMENTATION.md` (documenting the approved 6-page static website implementation, exact copy/headings, tokens, team roster, testimonials, portfolio mapping, and local browser smoke tests).
- **Connected Agency Email Account:** Verified active Gmail address `abigailstudiospace@gmail.com`.
- **Public GitHub Account (`abigailstudiospace-sudo`):** Verified via GitHub API on 2026-12-12 that `abigail-studio-space` and `abigail-studio-spacewebsite` are currently empty (`0 KB`), and `abigail-studio-space2` contains an older Dec 9 prototype rather than the current 6-page `*/index.html` build.

### What Was NOT Directly Inspected Here (Requires Source File Check Before Editing)

Because the raw static website source folder (`index.html`, `about/index.html`, `services/index.html`, `shopify-ecommerce/index.html`, `work/index.html`, `contact/index.html`, `vercel.json`, and `assets/`) was not attached in this workspace, the following granular implementation details were **not** line-inspected here and should be verified directly in the extracted source files when resuming code edits:

- Exact CSS hex stops for orange/pink/violet/electric-blue gradients and exact `backdrop-filter` pixel values.
- Full verbatim quote text of the 8 approved client testimonials inside `about/index.html`.
- Exact secondary section headings below the hero in `shopify-ecommerce/index.html`.
- Exact `<select>` option values for Service Required, Budget, and Timeline in `contact/index.html`.
- Exact rewrite rules inside `vercel.json`.
- Live Vercel deployment URL and HTTPS production behavior (deployment has not yet been confirmed).

> **Tip for Continuing on Android:** Keep this `.md` file alongside your extracted website ZIP or inside your GitHub repository root. When starting a new AI coding session, attach both this Markdown file and your latest website source ZIP (or share your populated GitHub repository URL) so every design decision, copy guardrail, and pending task stays intact.
