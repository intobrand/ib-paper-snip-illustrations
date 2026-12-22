# Paper Snip Illustrations (`ib-paper-snip-illustrations`)

[Preview Paper Snip Illustrations](https://intobrand.design/illustrations/paper-snip) · 50 designs · v1.4.0

Install this skill:

```sh
npx skills add intobrand/ib-paper-snip-illustrations
```

Commercial end use is allowed under the [intobrand Free Commercial License](LICENSE.txt). Do not resell or redistribute the files as a standalone asset pack.

A pure-vector SVG brand illustration system and reusable skill package built around **hand-snipped matte cardstock collage**, **honest grounded object proportions**, **unbroken collage layering**, and **refined vintage-editorial color harmony**.

## Package Contents

- `SKILL.md` — Complete system specification and step-by-step authoring guide (v1.4.0)
- `spec.json` — Machine-readable canvas, palette, and style constraints
- `assets/manifest.json` — Structured catalog of all 50 included pure-vector SVG illustrations
- `assets/illustrations/` — Complete 50-illustration pure-vector SVG library (`viewBox="0 0 240 240"`, transparent light-polarity) spanning AI tools, SaaS & engineering, daily office & collaboration, company growth & marketing, and finance/operations
- `assets/canvas-frame-240px.svg` — 240x240 safe-area alignment guide
- `examples/` — 6 foundational anchor SVGs for quick visual calibration
- `scripts/illustration_audit.py` — Automated strict SVG validator

## Quick Validation

```bash
python3 scripts/illustration_audit.py assets/illustrations --mode flat-editorial --background-mode transparent --expected-canvas 240x240 --safe-inset 20 --forbid-arcs --strict
```
