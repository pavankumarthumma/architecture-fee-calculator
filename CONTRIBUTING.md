# Contributing

Thank you for helping improve Architecture Fee Calculator. This project is
for architects and design studios, so real-world feedback is as valuable as code.

## Ways to contribute

- **Try the tool** and open an issue with what confused you or what's missing
- **Report a bug** with steps to reproduce, expected vs actual result, and
  your browser/device
- **Suggest a feature** from your studio workflow (fee basis, GST handling,
  payment stages, proposal format)
- **Improve docs** — README, examples, screenshots, translations
- **Fix an issue** labelled `good first issue`

## Run locally

```bash
git clone https://github.com/pavankumarthumma/architecture-fee-calculator.git
cd architecture-fee-calculator
python3 -m http.server 8000
```

Open http://localhost:8000 and check your change on desktop and mobile widths.

## Making a change

1. Fork the repo and create a branch, e.g. `fix/gst-rounding` or
   `feature/pdf-export`.
2. Keep changes small and focused — one issue per pull request where possible.
3. Test the calculation you touched with a worked example and include the
   numbers in your pull request description.
4. Update the README if behaviour or features change.
5. Open a pull request describing what changed and why.

## Calculation changes

Fee, GST and payment-schedule maths must be transparent. If you change a
formula, show a before/after example in the pull request, e.g.
"2,000 sq ft × ₹150 = ₹3,00,000; GST 18% = ₹54,000; total ₹3,54,000".

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).
Be kind, be specific, and assume good intent.
