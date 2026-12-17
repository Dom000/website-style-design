---
name: website-style-design
description: Design or restyle public websites and landing pages using A1 Gallery's All view for broad visual inspiration, category-specific page structures, reusable website primitives, and coherent themes. Covers classic editorial and VC sites, product marketing, portfolios, shops, hospitality, and expressive brands. Use for website art direction, typography, imagery, layouts, or theming; not internal application dashboards, native mobile UI, or standalone posters.
license: MIT
metadata:
  author: Dom000
  source: https://github.com/Dom000/website-style-design
---

# Website Style Design

Create a website with a recognizable point of view and a clear visitor journey. The owner's starting references favor editorial type, scenic or painterly imagery, generous spacing, conventional navigation, restrained controls, and memorable footers. These are a strong classic/VC route, not a mandatory look for every category. The later correction explicitly broadens this skill to **All categories and many website styles**.

## Resolve the website, then the direction

Read the existing brand/site, supplied assets, and relevant project conventions. Identify the audience, business category, site type, primary action, available proof, and requested output: design specification, static concept, or working site. Use supplied decisions and delegate-able choices without restarting intake. Ask only for missing information that materially changes the result; otherwise state useful assumptions and continue.

Keep the actual brand and product. Do not inherit the logo, palette, copy, or stack of an unrelated project in the repository hosting this skill. Preserve exact supplied copy unless editing it is part of the task. A request for a skill or visual specification does not itself request a deployed website.

## Research through All

Use [A1 Gallery — All](https://www.a1.gallery/) as the broad starting pool. Consult [inspiration-research.md](references/inspiration-research.md) for the supplied image study, verified examples, and image-host workflow. `https://img.a1.gallery` serves reference assets; it is not the category browser or a source of production-image licenses. Discover image URLs from actual gallery pages rather than guessing paths.

For a new direction, inspect a small varied shortlist: a relevant business, a contrasting visual style, and a useful treatment of type, imagery, or interaction. Follow the chosen references into screenshots and, when available, the original sites. Category filters can refine the search after All; do not make VC, AI, or SaaS the permanent search filter. Study additional references when they resolve a design question, not to accumulate a fixed quota.

Record the source URL, what was actually inspected, and one transferable decision for each useful reference in the project's design notes. Distinguish screenshot observation from gallery tags and from live behavior. A screenshot cannot prove an animation, mobile layout, or working interaction. If access fails, use available references and report the limit; do not claim a full-gallery review or make paid access a prerequisite.

## Choose one coherent visual system

Use [category-routes.md](references/category-routes.md) to choose content and behavior, and [style-atlas.md](references/style-atlas.md) to compare visual routes. Category, site type, visual family, and theme are separate choices: a climate company need not be green, and a developer product need not be dark.

Write a compact direction in the project's existing `DESIGN.md` or design notes:

- Audience, promise, primary action, and the evidence that earns it.
- Category and site type; chosen visual family and why it fits.
- Display/body type roles, semantic palette, spacing/grid, edge/radius treatment, image language, and motion character.
- One signature composition and the role of each planned section.
- Reference links, actual assets/font availability, assumptions, and verification limits.

Consider genuinely different directions internally. Produce the requested number; do not add an approval gate unless the user requests a selection. For variants, change composition, image language, or typographic character as well as color. Carry the selected system through the middle and footer, not just the hero.

## Compose with familiar website primitives

Read [primitives-and-theming.md](references/primitives-and-theming.md) when specifying or building. Use semantic headers, navigation, links, buttons, sections, figures, lists, forms, and footers; make visual interest through proportion, typography, image composition, and section rhythm. Functional controls retain familiar behavior even in expressive directions.

Choose the page narrative around the visitor's decision. A fund may need thesis, investments, partners, and a pitch route; a shop needs product discovery and purchase information; a software page needs understandable product evidence. Avoid giving every category a centered hero, logo strip, six feature cards, pricing, FAQ, and newsletter.

Use the project's shared components and required library before inventing controls. In a shadcn/ui project, compose its accessible primitives and theme their tokens. Keep layout and visual direction portable across frameworks; this skill does not require a particular hosting tool, connector, UI library, or framework.

## Treat imagery and themes as designed material

Read [imagery-and-review.md](references/imagery-and-review.md) for art direction and final checks. Use a dominant visual when it strengthens the business idea; a type-led or work-led page can be equally distinctive. Source or generate original imagery through available tools where appropriate, with deliberate text-safe space and mobile cropping. Keep real text, logos, and controls as editable layers.

Use [theme-seeds.css](assets/theme-seeds.css) only as an optional starting asset. It contains scoped semantic color/scale seeds for eight routes; it does not load fonts, supply imagery, create components, or define all styles in the atlas. Adapt or replace it with the brand's own system. Map tokens deliberately instead of layering conflicting themes over an existing site.

Do not transplant reference logos, quotations, customer counts, investment claims, prices, or UI data. Use actual evidence or omit the unsupported proof. Keep reference provenance and production notes outside visitor-facing copy unless required. For working forms and CTAs, implement the authorized destination and honest result states; record integration gaps in the handoff.

## Review and deliver

Inspect the rendered page at a wide desktop width and a narrow mobile width, including the middle and footer. Check the chosen signature, typography/font loading, crop and contrast, meaningful section variation, keyboard navigation, focus, mobile menu, forms, and real link destinations as applicable. Preserve a useful static state for motion-heavy designs and respect reduced motion. Fix observed problems, then inspect the affected state again.

Match validation to the deliverable: a specification can be reviewed for completeness but cannot be called browser-tested; a screenshot is not a functional site. Deliver the requested files or working page, visible previews when available, a brief direction rationale, and only checks actually performed. Publishing, purchasing templates/fonts, and external submissions require their own authorization.
