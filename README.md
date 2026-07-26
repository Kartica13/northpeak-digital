# NorthPeak Digital

A responsive one-page agency website built for the Digital Heroes Web Development internship task (Task A + Task B).

**Live site:** https://northpeak-orpin.vercel.app

## Stack

Plain HTML, CSS, and JavaScript — no frameworks, no page builders, no external libraries. One self-contained `index.html` file.

## Sections

Hero, 6-item services grid, client results, 3-tier pricing, FAQ accordion, contact form with client-side validation, footer.

## A few decisions worth noting

- **No images anywhere** — the hero background and logo are inline SVG. This was a deliberate performance choice: no image payload to optimize means one less thing that can slow the site down.
- **FAQ section** — Added beyond the original brief requirements and placed between the Pricing and Contact sections so visitors can resolve common questions before deciding to get in touch.
- **Improved content clarity** — I rewrote parts of the service descriptions to make them more concise, client-focused, and easier to understand while keeping the overall layout clean and readable.

## Performance

Lighthouse scores (see `webdev-task-b-optimization-changelog.md` for full breakdown):
- Mobile: 92 Performance / 100 Accessibility / 96 Best Practices / 100 SEO
- Desktop: 100 Performance / 100 Accessibility / 96 Best Practices / 100 SEO

## Notes on AI use

Built with Claude for the initial draft; I reviewed, edited, and made specific changes on top of it — see the changelog file for the full disclosure.
