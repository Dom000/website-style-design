# Website Style Design

An agent skill for designing and restyling public websites and landing pages, created by [Dom000](https://github.com/Dom000).

It helps your coding agent choose a clear visual direction and carry it through the whole page. It includes:

- Page structures for 39 business categories, from SaaS and venture capital to restaurants and portfolios
- 15 visual families, such as classic editorial, Swiss, technical and playful
- Guidance on layout, website components, imagery and final review
- Eight optional CSS colour themes

## Install

```sh
npx skills add Dom000/website-style-design
```

The installer asks which agent to install it for and whether to install it for one project or everywhere.

To install it everywhere for a specific agent without prompts:

```sh
npx skills add Dom000/website-style-design -g -a claude-code -y
npx skills add Dom000/website-style-design -g -a codex -y
```

## Use

Start a new session, then ask for a website or landing page design. You can also call the skill by name:

- Claude Code: `/website-style-design`
- Codex: `$website-style-design`

For example: "Use website-style-design to create a landing page for a neighbourhood bakery."

## Notes

The skill uses [A1 Gallery](https://www.a1.gallery/) as a starting point for visual research. It isn't affiliated with A1 Gallery, and it doesn't include gallery screenshots, fonts or brand assets.

It is for public websites, not internal dashboards, native mobile apps or standalone posters.

## License

[MIT](LICENSE) © 2026 Dom000
