# Website primitives and theming

Use familiar HTML structure with deliberate art direction. These starting proportions are adjustable; inspect the rendered type and content instead of enforcing numbers mechanically.

## Layout grammar

- **Page shell:** a consistent content edge shared by nav, headings, evidence, and footer. A desktop reading grid often works around 1120–1440px; narrow text-led sites may be much smaller. Outer gutters can begin around 5vw and reduce to 20–24px on a phone. Full-bleed art may extend beyond the text shell.
- **Section rhythm:** organize related content into chapters. A quiet text introduction can lead into a full-width image, a compact evidence row, then an open split layout. Do not wrap each paragraph in the same rounded card.
- **Split:** use unequal columns when hierarchy calls for it, such as a large thesis and a compact explanatory/action column. Align their optical weight. On mobile, establish a useful content order explicitly rather than squeezing both columns.
- **Open grid or list:** align work, people, specifications, or investments with rules and whitespace. A container is useful for grouping, not a compulsory decoration.
- **Layered scene:** background establishes place, product/object demonstrates value, foreground creates depth. Define protected text and image zones; keep this complexity local to the signature section.
- **Scale:** a hero display can start around `clamp(2.75rem, 6vw, 6.75rem)`, a section heading around `clamp(2rem, 3.6vw, 4rem)`. Narrow columns may need smaller values. Read the line breaks at real widths. Body text generally wants a more relaxed line-height than display text.

Do not impose `100vh` on every hero. Let content and imagery determine height; allow a useful next-section glimpse when it helps. Use deliberate empty space to separate ideas, not to leave an accidental blank panel.

## Primitive decisions

| Primitive | Composition and theme decisions | Behavior to preserve |
|---|---|---|
| Header/nav | Quiet wordmark, short relevant destinations, one strong action; overlay or separate surface follows image contrast | Real links, current state where relevant, keyboard/mobile navigation, understandable menu control |
| Hero | Centered promise, split thesis, image-led scene, work-led opening, or type-only introduction | One clear primary action; no essential text trapped inside an image |
| Section introduction | Small useful label if needed, strong heading, short support; left/center alignment follows the grid | Semantic heading order and readable line length |
| Link/button | Distinguish primary, secondary, and text actions; use rectangular, soft, or pill edges consistently | Links navigate; buttons act; clear focus/hover/disabled behavior and usable targets |
| Proof strip | Real customers, investments, partners, credentials, or genuine measured outcomes; choose precise relationship labels | No implied endorsement from copied logos; preserve readable logos/links |
| Product figure | One useful screenshot or reconstructed real workflow, purposeful crop and annotation | Essential explanatory copy remains legible outside miniature UI; decorative controls do not masquerade as usable ones |
| Work/portfolio index | Ruled rows, editorial thumbnails, or selected image sequence | Clear titles, roles, destinations; functional filters only when provided |
| People | Real portrait, role, perspective/expertise, restrained social/contact links | Real identity and relevant contact destinations |
| Process | Numbered sequence, open columns, or meaningful diagram | Readable linear order at small widths; do not rely on animation to reveal the logic |
| Statistics/quote | Large number with precise label/context, or a strong quotation with source | Supported data and real attribution; do not manufacture conversion proof |
| Tabs/accordion | Use when users actually compare views or need optional detail | Correct selection, focus and keyboard behavior; content accessible without hover |
| Forms | Visible labels, simple field grouping, clear action/result; a compact email row only when appropriate | Validation, pending/error/success state, actual authorized handling; do not simulate a successful submission |
| Footer | Useful destinations, brand statement, contact/legal as needed; signature art can complete the scene | Mobile reflow, keyboard order, readable contrast; do not invent dead footer links to fill columns |

For a shadcn/ui project, first locate the existing shared primitives. Add an appropriate registry primitive if one is absent before writing a replacement. Restyle via semantic tokens and existing variants, retain accessible behavior, and follow the repository's icon family. Ordinary semantic layout wrappers do not require inventing another control system.

## Theme contract

Keep semantic roles distinct from literal colors:

- Ground/surface: `--ws-bg`, `--ws-surface`.
- Reading: `--ws-fg`, `--ws-muted`.
- Action: `--ws-accent`, `--ws-on-accent`.
- Contrasting section: `--ws-inverse`, `--ws-on-inverse`.
- Separation and focus: `--ws-border`, `--ws-focus`.
- Type, spacing, edges, and rhythm: explicit font roles, fluid scales, gutter, section spacing, control/panel radius.

The optional [theme-seeds.css](../assets/theme-seeds.css) scopes variables to `[data-website-theme]` and defines eight named seeds. Apply a known theme to a wrapper, consume the variables in the site's components, and set actual font families there. It intentionally makes no `body`, `button`, or heading rules, imports, network calls, or automatic dark-mode changes.

```html
<main data-website-theme="editorial" class="marketing-site">
  <!-- Compose the requested site using its existing accessible components. -->
</main>
```

```css
.marketing-site {
  background: var(--ws-bg);
  color: var(--ws-fg);
  font-family: var(--ws-font-body);
}
.marketing-site .section-title {
  font-family: var(--ws-font-display);
  font-size: var(--ws-type-section);
}
/* In an existing app, use its button variants and focus styles. */
```

Map roles to the host design system rather than blindly replacing its global palette. Inspect whether that system expects hex, HSL channels, OKLCH, or framework-specific tokens. An inverse section needs its own complete foreground/control/focus treatment; changing the background alone is incomplete. Recheck text, focus, and controls on each actual surface. Seed borders are separators, not a guarantee of sufficient interactive-boundary contrast.

Theme changes include type character, imagery, grid, radius, and motion as well as hue. Do not add a visitor-facing theme picker unless requested. A design skill's route choices belong in the design process, not in the product UI.

## Responsive and motion translation

- Design mobile as a considered composition: reorder split heroes, crop around a focal point, reduce display size/line count, and let content determine height. Avoid a scaled-down desktop montage.
- Keep meaningful UI in product evidence legible or accompany the crop with explanatory text. Small dashboard labels in reference images are not a readability target.
- Decorative overlaps may continue when they preserve the message. Remove layers that compete for limited space; keep the core visual idea.
- Use motion to explain a state change, reveal a scene, or emphasize a meaningful relationship. A static page can be excellent; animation is not a quality requirement.
- Choose restrained hover/reveal timing for quiet editorial work and more expressive timing only when the family calls for it. Keep content available, maintain scrolling and focus, provide a reduced-motion state, and use a poster for heavyweight media.
