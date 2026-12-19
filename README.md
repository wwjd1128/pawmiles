# PawMiles: Walk Your Dog, Fund the Dog Nobody Clicks

Entry for the Kaggle **PetFinder.my - AI Fur Good** competition.

Walk your own dog. A sponsor pays for the shelter dog nobody clicks.
Owners upload a GPX track after a walk; verification runs entirely in
the browser, so raw GPS never leaves the phone and track endpoints are
privacy-trimmed and never stored. Each credited kilometre draws on a
sponsor's pre-committed rate under a hard monthly cap, forming a funding
pool that is allocated by need — long-stay risk, care-cost gap and
urgency — not by photo popularity.

## Try it

Open `index.html` in any browser (single file, no build step, no network
needed), or use the live demo linked from the Kaggle writeup.
**Judge Mode** on the first screen runs six one-tap scenarios:
a genuine walk, driving, small-jump inflation, a rotated replay,
a short walk, and the short-walk wallet. Every credited metre is
explained: privacy trim, jump removal, GPS-noise deduction, speed cap.

## What's implemented vs simulated

- **Implemented:** browser-side anti-cheat model (interpretable logistic
  regression + rule layer), metre-by-metre deductions, privacy trim,
  short-walk wallet logic, need-based allocation with anti-gaming caps,
  long-stay risk model trained on the competition starter data
  (grouped cross-validation ROC-AUC 0.726).
- **Simulated:** all payments, sponsor checkout, merchant discount-code
  redemption and disbursements; the animal catalogue and care prices.
- **Hypotheses:** sponsor/merchant willingness and pricing; no sponsor,
  merchant or shelter has been contacted.

Validation details, adversarial testing, calibration (credited/true
median 96.3%), disclosed over-credit, two real-GPX field tracks, and
three-scenario economics are in `writeup.md` and
`pawmiles-notebook.ipynb`.

## Files

- `index.html` — the complete interactive demo (single file, offline).
- `pawmiles-notebook.ipynb` — model training, validation and economics.
- `writeup.md` — the competition writeup.
- `LICENSE` — MIT.

Competition starter data is not included in this repository.
