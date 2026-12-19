# PawMiles — Kaggle Writeup (final draft, not submitted)

> Submission copy is between the WRITEUP START / END markers. Word count
> is verified on that body only (see QA note at the end of this file).
> Nothing here has been published or submitted.

<!-- WRITEUP START -->

**Title:** PawMiles: Walk Your Dog, Fund the Dog Nobody Clicks

**Subtitle:** Verified walking kilometres turn a sponsor's capped monthly
commitment into need-based funding for overlooked shelter animals.

**Thumbnail:** Split scene — left, an owner walking a dog in a park with a
simple route line and "+1.04 km verified" badge; right, a quiet shelter
dog behind kennel bars with "RM0.31 to animals who wait longest." No
brand logos, no small text.

## The idea

Walk your own dog. A sponsor pays for the shelter dog nobody clicks.
Owners upload a GPX track after a walk. Verification runs in the browser,
so raw GPS never leaves the phone; track endpoints are privacy-trimmed
and never stored. Each credited kilometre draws on a sponsor's
pre-committed rate under a hard monthly cap, forming a funding pool.
The pool is allocated by need — long-stay risk, care-cost gap and
urgency — not by photo popularity. Fundraising is purely digital:
sponsors fund the pool, merchants offer digital discount codes with
online redemption (maximum four per account per month), and every
payment, redemption and disbursement in this entry is simulated.

## Who pays, and where the money goes

The sponsor pays. Before a month starts, a sponsor commits a rate per
credited kilometre (our example: RM0.30/km) and a monthly cap; the bill
can never exceed the cap, whatever the walkers do. Credited kilometres
× rate fill the pool until the cap binds. From the pool we deduct, in
our model, payment processing (3%, assumption), operating labour
(RM25/hour, assumption), estimated cheating leakage, and merchant perk
costs borne by merchants. The remainder is allocated to animals under
three anti-gaming rules: a monthly snapshot freezes eligibility (animals
listed after the snapshot wait one cycle), need weight decays 15% per
month to a 40% floor so delaying adoption never grows a share, and caps
of RM400 per animal and RM900 per shelter stop concentration. Amounts
are translated through a simulated care catalogue (food-day RM6,
boarding-day RM35, vaccination RM45, sterilisation subsidy RM120 —
simulated catalogue; actual Malaysian prices are unverified and must be
confirmed with shelters; no shelter, sponsor or merchant has been
contacted).

## Model 1: is this walk real?

Layer 1 is implemented and testable in Judge Mode: an interpretable
logistic model plus a rule layer that shows metre-by-metre deductions —
privacy trim, jump removal, GPS-noise deduction, speed cap — so every
credited metre is explained. Validation is on synthetic tracks from an
independent adversarial generator (n=80 per scenario), not field data;
two real-GPX field tracks (2026-12-19, outbound and return on the same route) are reported below; broader field validation is still pending. Outbound: 1,003 points, 16.7 min, raw claimed 1.182 km (app: 1.14 km), 0.782 km after privacy trim, 0.682 km credited (RM0.20); credited/after-trim claimed 87.2%, noise deduction 96.4 m, pace-cap deduction 3.3 m, no jumps or flags. Return: 1,278 points, 21.7 min, raw claimed 1.231 km (app: 1.18 km), 0.831 km after trim, 0.742 km credited (RM0.22); credited/after-trim claimed 89.3%, noise deduction 88.6 m, no jumps or flags, maximum gap 24 s. Walker-reported true distance was approximately 1.2 km (self-reported, not independently measured; return assumed the same route and distance), implying claimed/true ≈98.5%/102.6% and credited/(true − 0.4 km trim) ≈85%/92.8%. Neither track over-credited; deductions were conservative. Two tracks cannot calibrate the population, and real GPS noise exceeded our synthetic assumption. Calibration:
credited/true distance median 96.3% (p10 89.6%, p90 107.3%, n=240
legit walks). Over-credit is disclosed, not hidden: 30.8% of legit
walks are credited above true distance, mean positive excess 1.7% of
true distance (high-rise areas: median 102.4%, 57.5% over-credited,
mean excess 6.2%). Over-credit sits inside gross and is absorbed by the
sponsor cap — it never raises the bill, but once the cap binds it
displaces later legit kilometres, exhausting the cap an estimated 1.8%
of a month (about half a day) early. Driving and cycling at 9.5 km/h
and above are zeroed; cycling at or below 6.5 km/h is physically
inseparable from a brisk walk, and we show that limit rather than hide
it. Small-jump inflation is deducted, not eliminated: the worst swept
case (10 m jumps every 20 s) still leaks mean 0.049 km per track.
Replay is the tail risk: mean leakage 0.028 km hides 2 of 80 rotated
replays leaking over 0.5 km — 100% of total leakage — because their
shape similarity (0.877–0.895) falls just under the 0.90 block
threshold. A simulated layer 2 (delayed settlement holding similarity
≥0.85 for human review; design/simulation, not a live backend, and not
testable in Judge Mode) catches that whole tail while holding 0.3% of
synthetic legit walks. That 0.3% is a synthetic estimate: real owners
repeat the same park loop daily at similarity ~1.0, so the comparison
pool is defined to exclude an owner's own habitual routes — cross-account
comparison catches other people's replays; own-history checks cover only
timestamp anomalies. Pure GPX cannot stop all forgery; browser-side GPX
is an open-book exam, so layers 2–3 (provenance, delayed settlement,
random photo audits) are design, stated as design. Short walks under
400 m are proportionally trimmed and 17.5% are zeroed, which would
exclude senior dogs and mobility-limited owners; a designed short-walk
wallet (simulated, Judge Mode button 6) accumulates validated segments
to a 300 m settlement, with per-segment speed and displacement checks
that reject stationary GPS jitter in 0 of 1,200 synthetic cases — not
zero risk.

## Model 2: which animal needs it most?

The long-stay model is trained on the 14,993 Adoption Prediction starter
listings. The label is the slowest adoption-speed band
(AdoptionSpeed = 4, 28.0% base rate, approximately not adopted after
~100 days; the files carry no data dictionary, so we do not relabel it
as 90 days). Only day-0 listing features are used; validation is
rescuer-grouped five-fold cross-validation: ROC-AUC 0.726, PR-AUC 0.504
against a 0.280 base rate, Platt-calibrated ECE 0.006. Gradient boosting
scores higher (0.748); logistic regression ships because its coefficients
are readable by judges and shelters, and the gap is stated. Rare breeds
are under-predicted (0.185 predicted vs 0.229 actual), adoption speed
measures adopter demand rather than animal need, and censored listings
may be mislabelled. With anti-gaming caps, snapshot and decay, the
highest-need quartile receives 36.4% of a RM1,620 pool, versus 29.5%
under equal allocation and 7.6% under popularity-first. The 7.9-point
difference from the unconstrained 44.3% is the explicit price of
anti-gaming protection.

## Economics: cost per 1,000 active walkers

Three simulated scenarios (sponsor willingness is a hypothesis; nobody
has been contacted). Definitions: cash cost = processing + labour +
leakage + merchant perks; overhead ratio = cash cost ÷ net delivered;
sponsor total per RM1 delivered = 1 + overhead ratio. Static hosting
and browser inference have no per-use fee, but total cost is not zero —
labour is inside cash cost.

| Scenario | Walkers | Sponsors × cap | Gross | Net to animals | Cash cost | Overhead | Total/RM1 |
|---|---|---|---|---|---|---|---|
| Conservative | 200 | 1 × RM1,000 | RM616 | RM267 | RM429 | 1.608 | RM2.608 |
| Base | 1,500 | 4 × RM2,000 | RM7,800 | RM6,582 | RM2,118 | 0.322 | RM1.322 |
| Expansion | 7,000 | 30 × RM2,000 | RM60,000 | RM55,000 | RM10,600 | 0.193 | RM1.193 |

Per 1,000 active walkers per month, the base scenario delivers RM4,388
net at RM1,412 cash cost; expansion delivers RM7,857 at RM1,514;
conservative scale delivers RM1,335 at RM2,145 and does not cover its
labour — stated, not hidden. Growth only works if sponsor caps grow:
with caps fixed at RM8,000, gross plateaus near 1,540 walkers and net
falls as walkers increase. We model sponsors, not just users.

## Implemented, simulated, hypothesis

Implemented: anti-cheat model and rule layer on synthetic tracks,
long-stay logistic model on starter data, six-button Judge Mode,
allocation engine. Simulated: funding pool, checkout, ledger, layer-2
holds, short-walk wallet, care catalogue, all payments. Hypothesis:
sponsor willingness, merchant perks, labour and fee rates, catalogue
prices. Unverified: competition rules, scoring, deadlines, law and tax
claims beyond what the competition pages state. Residual risks are
named above before judges find them: replay tail, slow-cycling
inseparability, habitual-route review load (at a 5% hold rate, review
alone needs 25 hours per 1,000 walkers monthly — five times budget),
rare-breed under-prediction, and unvalidated sponsor demand. PawMiles
does not sell ad impressions; its claim is narrower and testable:
verified kilometres, capped sponsor money, allocated by need.

<!-- WRITEUP END -->

## QA note (not part of submission)

- Word count verified by script on the marked body: **1349 words** (updated after adding 2026-12-19 field-track paragraph)
  (limit 1,500; Kaggle's own counter treatment of title/table unverified,
  ~151 words of headroom kept).
- All figures trace to README-PawMiles-原型說明.md (2026-12-19):
  calibration/over-credit §1, adversarial §2, finance §5, allocation
  §7, long-stay §8, wallet §9. Per-1,000-walker figures are arithmetic
  from the scenario table (net and cash cost ÷ walkers × 1,000).
