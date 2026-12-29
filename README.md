# Credit scoring and approval policy: a bank-style case study

University project: score loan applications for 30+ days past due (DPD) within 6 months of funding, then turn the score into an approve/decline policy and hand a decision record to a downstream team. Built in Python (pandas, scikit-learn) with AI coding assistants (Claude) for code generation and review.

## Result

| Metric on the out-of-time test (13,155 loans funded Aug–Dec 2025, 1,132 bad) | Final model | Reference LR | Target |
|---|---|---|---|
| Gini | 0.4858 (95% CI 0.459–0.517) | 0.4672 | ≥ 0.46 |
| Average precision | 0.2505 (0.228–0.277) | 0.2182 | ≥ 0.23 |
| ROC AUC | 0.7429 (0.729–0.759) | 0.7336 | none |

Policy on the same test set (credit decision only):

| | Approve all | Main cutoff | Strict cutoff |
|---|---|---|---|
| Approval rate | 100% | 94.0% | 82.9% |
| Observed 30+ DPD among approved | 8.61% | 6.97% | 5.73% |

Hand-off: on 25,000 January 2026 applications the chain of three teams produced 2,862 funded loans, with the roster and decision record reconciled row by row.

## What I did

- **Data:** 7 related tables, 12M+ rows. Key normalisation, duplicate removal, sign-flip detection, cancelling TEMP/REVERSAL payments, and a foreign-key map of the whole schema.
- **Point-in-time features:** only information available on the decision date (bureau snapshots by availability date, earlier income certificates of the same customer). Checked that 55% of bureau snapshots and 72% of income certificates arrive after the decision.
- **Target and validation:** 30+ DPD within 6 months; time-ordered folds, a calibration window and an untouched test window.
- **Models:** logistic regression (L1/L2), regularised gradient boosting and their blend. Selection rule fixed before the run; paired bootstrap for differences.
- **Calibration and policy:** Platt scaling, profit-based and risk-capped cutoffs, sensitivity to the loss assumption, confusion matrices, a borderline-applicant walkthrough.
- **Delivery:** one executed notebook in 8 sections, a business report and a defence deck.

## What I would flag honestly

- Economics (margin 12%, loss 40%) are assumptions, not data; profit figures are illustrations.
- The test window was looked at more than once; the selection criterion was revised after the first look. The Gini interval reaches 0.459, just under the 0.46 bar.
- Evidence covers funded loans only, so declined applicants have no outcome.
- January applications look riskier than the test window (mean predicted risk 13.0% vs 8.1%), so absolute cutoffs need monitoring.

## My role

I wrote and ran the modelling code end to end with AI assistants and verified it with reconciliation checks, and I coordinated the team. This is first of all an ML and data-analysis project; the team-lead part was secondary.


