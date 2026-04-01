---
name: vibe-builder
description: >
  The VIBE framework for building any website, web app, dashboard, or application. Use this skill whenever the user asks to build, create, scaffold, design, or develop a website, landing page, web application, dashboard, SaaS tool, mobile app UI, component library, tradie site, business site, portfolio, e-commerce store, admin panel, or any frontend/fullstack project. Also trigger when the user says "build me a site", "create an app", "make a page", "new project", "scaffold this", "set up a new site", "vibe code this", or mentions the VIBE framework directly. This skill defines the mandatory planning and execution structure for ALL builds.
version: 1.0.0
---

# VIBE Framework — Universal Build System

Every build — whether it's a one-page tradie site or a complex SaaS dashboard — follows four layers. You MUST work through each layer before writing any code. Present the VIBE spec to the user for confirmation before building.

## The Four Layers

### V — Vision
Define what the thing is, why it exists, and who it is for.

Before anything else, answer these questions:
- **What** is this? (one-sentence description)
- **Why** does it exist? (the problem it solves or the need it fills)
- **Who** is it for? (specific user/audience, not "everyone")
- **What does success look like?** (how do we know it's working?)

Prompt yourself with: "This is a [type of thing] that helps [specific user] who wants to [specific outcome]..."

If the user hasn't provided clear answers, ASK before proceeding. Don't assume.

### I — Input
Specify the fields, data types, content, and constraints.

Map out everything the project needs to consume or display:
- **Content inputs**: What text, images, data does the site/app need?
- **User inputs**: What forms, fields, interactions does the user provide?
- **Data types**: What's required vs optional? What validation rules apply?
- **External data**: Does it pull from APIs, databases, files, MCP connectors?
- **Assets**: What images, icons, logos, brand materials are needed?

For each input, note: name, type, required/optional, validation rules, source.

### B — Behaviors
Define the transformations, logic, rules, and tone.

This is the "brain" of the build:
- **Business logic**: What happens when the user clicks, submits, navigates?
- **Conditional rules**: What changes based on state, user type, data?
- **Tone & voice**: How does the interface speak? (professional, casual, urgent, friendly)
- **Error handling**: What happens when things go wrong? What messages appear?
- **Edge cases**: What about empty states, loading states, offline states?
- **Responsive rules**: How does behavior change on mobile vs desktop vs tablet?

Prompt yourself with: "When the user [does X], the system [does Y] because [reason]..."

### E — Experience
Describe the structure, visual metaphors, and stylistic direction.

This is the look and feel:
- **Layout structure**: What's the spatial arrangement? (sidebar, top nav, split screen, single column, etc.)
- **Visual hierarchy**: What does the user see first, second, third?
- **Design direction**: What's the aesthetic? (clean and minimal, bold and energetic, warm and trustworthy, dark and professional, etc.)
- **Component patterns**: Cards? Tables? Modals? Carousels? What metaphors fit?
- **Typography direction**: What feeling should the fonts convey?
- **Colour direction**: Warm/cool? Monochrome/colourful? Brand colours if provided?
- **Motion and interaction**: Any animations, transitions, hover states?
- **Accessibility**: Colour contrast, keyboard navigation, screen reader support

Prompt yourself with: "The layout should feel like... and make the user feel..."

---

## Execution Process

After working through all four VIBE layers:

1. **Present the VIBE Spec**: Show the user a summary of all four layers. Ask for confirmation or adjustments.

2. **Generate a file structure plan**: Before writing code, show what files you'll create and why.

3. **Build in order**:
   - Set up project structure and config
   - Build the layout/skeleton (Experience layer)
   - Wire up the data and inputs (Input layer)
   - Implement the logic and interactions (Behaviors layer)
   - Polish, test responsiveness, and verify against Vision

4. **Self-check against Vision**: Before presenting the result, re-read the Vision statement. Does the build deliver on it? If not, fix it.

---

## VIBE Spec File Convention

For every project, create a VIBE_SPEC.md file in the project root that documents the four layers. This becomes the single source of truth for the build.

If building multiple related projects (e.g., three tradie sites), create:
- A shared VIBE_TEMPLATE.md with common patterns
- Per-project VIBE_SPEC.md files with specific overrides

---

## Quality Standards (All Builds)

These apply regardless of what's being built:

- **Mobile-first**: Design for mobile, then scale up. Always.
- **Performance**: No unnecessary libraries. Optimise images. Lazy load where sensible.
- **SEO basics**: Unique title tags, meta descriptions, proper heading hierarchy (H1 then H2 then H3), alt text on images.
- **Accessibility**: Semantic HTML, sufficient colour contrast (WCAG AA minimum), keyboard navigable, proper ARIA labels.
- **No generic AI aesthetics**: No purple-to-blue gradients. No Inter/Roboto defaults. No cookie-cutter layouts. Every build should feel intentionally designed for its specific audience and purpose.
- **Australian English**: Use "colour", "centre", "organisation", "optimise" when building for Australian audiences. Ask if unclear.

---

## Tradie Site Presets (Auto-apply When Building Tradie Sites)

When the user mentions "tradie", "tradesman", "plumber", "electrician", "builder", "carpenter", "landscaper", or any Australian trade business, automatically apply these additional defaults:

**Standard sections**: Sticky header (logo + phone) then Hero with CTA then Services grid then Testimonials then Gallery then Quote form then Footer (ABN, licence, legal)

**Required elements**:
- Click-to-call phone number (visible on every page, especially mobile)
- ABN displayed in footer
- Licence/registration number if applicable
- Service area (suburbs or radius)
- Google Maps embed or service area map
- Quote request form: name (required), phone (AU format, required), email (required), postcode (4 digits, required), service needed (dropdown, required), message (optional)

**Tone**: Professional but approachable. Trustworthy. "Your local [trade] you can rely on."

**Design**: Clean, high-trust, fast-loading. Photos of real work, not stock images. Earthy/industrial colour palettes that match the trade.

These presets can be overridden by the user's specific instructions.

---

## Examples of VIBE in Action

**Example 1 — Tradie site:**
- V: "A professional website for a Sydney carpentry business that helps homeowners request quotes and see past work"
- I: Business name, services (5), gallery (12 images), testimonials (4), quote form, ABN, phone
- B: Quote form validates AU phone/postcode, sends email notification, mobile CTA always visible, Australian English
- E: Clean layout, navy + timber-orange palette, hero with deck photo, services as icon cards, before/after gallery

**Example 2 — SaaS dashboard:**
- V: "An analytics dashboard that helps marketing managers see campaign performance at a glance"
- I: Campaign data (API), date range selector, metric cards, chart data, filter dropdowns
- B: Auto-refresh every 5 min, date range changes update all charts, export to CSV, loading skeletons on data fetch
- E: Dark theme, sidebar nav, KPI cards at top, charts in 2-column grid, data table below, minimal animations

**Example 3 — Portfolio site:**
- V: "A personal portfolio for a UX designer to showcase case studies and attract freelance clients"
- I: 6 case studies (images + text), about section, contact form, resume PDF
- B: Case studies open as detailed pages, contact form sends to email, smooth scroll navigation
- E: Editorial magazine feel, large typography, white space, full-bleed images, serif headings, minimal colour
