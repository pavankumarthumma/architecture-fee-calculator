# Architecture Fee Calculator

A free, open-source tool for architects and design studios to calculate
consultancy fees, GST and milestone-based payment schedules — and turn them
into a clean, client-ready estimate.

**Live demo:** https://pavankumarthumma.github.io/architecture-fee-calculator/

<!-- Add a screenshot here: ![Architecture Fee Calculator](docs/screenshot.png) -->

## Who is this for?

- Independent architects pricing a new project
- Small design studios that currently do fee maths in spreadsheets or chat
- Anyone who wants a transparent fee estimate with GST and payment stages

## What it does

- Project and client details
- Studio branding and proposal details (studio name, contact, scope/terms)
- Consultancy fee calculation with three fee bases:
  - Rate per sq ft (₹), with multiple floors/areas
  - Fixed fee (₹)
  - Percentage of estimated construction cost
- Discount (%) or negotiated fee adjustment
- GST (%) applied to the adjusted fee
- Payment schedule split into editable milestones that must total 100%
- **Print proposal / Save PDF** — a clean, client-ready A4 proposal sheet
  with studio branding, fee breakup, GST and payment schedule
- Saved estimates in your browser, so you can reopen a previous estimate
  (saved locally in this browser only — clearing site data removes them)
- **Copy summary for WhatsApp** — one tap copies a clean text estimate
  to paste into WhatsApp or email
- Dark mode

## Example

A 2,000 sq ft residential project at ₹150 per sq ft:

| Item | Amount |
| --- | ---: |
| Consultancy fee (2,000 × ₹150) | ₹3,00,000 |
| GST at 18% | ₹54,000 |
| **Total** | **₹3,54,000** |

Then split the total into payment milestones, for example:
booking/advance, concept design, design development, working drawings,
and site-visit stages — in the proportions your studio uses.

> Example figures only. Set your own rate, adjustment and GST for each project.
> This tool helps with arithmetic and presentation; it is not tax or legal advice.

## Run it locally

This is a static site. Clone the repo and open `index.html`, or serve the
folder with any static server:

```bash
git clone https://github.com/pavankumarthumma/architecture-fee-calculator.git
cd architecture-fee-calculator
# open index.html in your browser, or:
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Roadmap

- [x] Export / print proposal as PDF with studio branding
- [x] Fee as % of estimated project cost (in addition to rate per sq ft)
- [ ] Stage-wise payment schedule templates (presets)
- [x] Copy estimate summary for WhatsApp / email
- [ ] Example estimates gallery (residential, commercial, interiors)
- [ ] Mobile and accessibility improvements

Have a suggestion? Please open an issue — real studio workflows are exactly
what this project needs.

## Contributing

Contributions are welcome, especially from architects and studios who use
the tool. See [CONTRIBUTING.md](CONTRIBUTING.md). Please also read our
[Code of Conduct](CODE_OF_CONDUCT.md).

If you tried the calculator, feedback is a contribution too: what confused
you, what was missing, and whether you would use it for a real client.

## Licence

MIT — see [LICENSE](LICENSE).

Built by [Pavan Kumar Thumma](https://github.com/pavankumarthumma), who builds
practical open-source tools for architects and design studios.
