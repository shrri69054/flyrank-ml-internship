# Capstone Report — Content Refresh Prioritization

- **Author:** <your name>
- **Lane:** Content refresh / decay prioritization (reference pipeline lane)
- **Repo:** https://github.com/shrri69054/flyrank-ml-internship
- **Date:** <fill in on deploy>

> ⚠️ Numbers below are the repo's bundled reference-pipeline output on the anonymized starter
> dataset (`data/raw/content_refresh_anonymized.csv`, 30,000 rows, 32 pseudonymized clients).
> If you ran your own lane with different features or a different slice, swap in your own
> numbers from `work/outputs/` before deploying — keep this structure.

## 0. Abstract

Search content quietly decays after it ranks — impressions and clicks slide long before a
human notices, and with thousands of pages per client there is no way to review all of them by
hand. This project asks: **out of 30,000 pages, which ones should a content editor look at
first?** Using an anonymized 90-day slice of FlyRank's search performance data (30,000 pages,
32 clients), we compared a transparent hand-written rule against a random forest trained with a
client-holdout split. The learned model lifted Precision@50 from **0.24 to 0.74** — roughly a
3x improvement in how many of the top 50 flagged pages were genuinely declining — while staying
explainable through simple, auditable reason codes (`declining_with_demand`,
`low_ctr_visible_page`, `model_decline_risk`). The output is a ranked review queue meant to
support an editor's decision, not replace it.

## 1. Introduction / Problem

FlyRank builds and maintains content as infrastructure for its clients: it researches, writes,
and publishes pages, then watches search performance and optimizes over time. The problem is
that ranking pages decay — a page that once earned strong impressions and clicks can quietly
slip in position, lose visibility, and bleed traffic for weeks before anyone reviews it. With
content libraries running into the thousands of pages per client, a human can't triage all of
them manually.

FlyRank's product already scores this today with hand-written rules — a health score and a set
of quick-win / needs-attention flags, if-this-then-that logic with hand-picked thresholds. These
rules work and run in production, but they run out of headroom as signals get more numerous,
correlated, and shifting. That gap — a ranking problem on messy, real search data, where a
learned model can plausibly beat a fixed rule — is exactly what this capstone tests.

**The decision this supports:** given a client's full page inventory, rank pages by how urgently
they need editorial review, so the highest-value review happens first. The unit of analysis is
one content page; the output is a ranked queue with a reason code attached to each
recommendation; the action a human takes is inspecting the page and deciding whether to refresh,
expand, or leave it; and the cost of a wrong call is either wasted editorial time (false
positive) or a genuinely decaying page going unreviewed for longer (false negative) — which is
why this is framed as decision support, not an automatic publishing decision.

## 2. Data safety

- **Source:** `data/raw/content_refresh_anonymized.csv` — 30,000 rows, 44 columns, 32
  pseudonymized clients, aggregated over a trailing 90-day window.
- **Excluded from features:** `trend_direction` and `trend_pct` (these define the label —
  including them would leak the answer into the model), and `content_id` / `client_id`
  (pseudonymous identifiers, used only for grouped splits, never as features).
- **Public-safe:** no client names, domains, URLs, page titles, or raw keywords appear anywhere
  in this repo or report.
- **Split integrity:** validation used a **client-holdout** split — clients in the test set
  never appear in training — to prevent one client's pages from leaking signal into another's
  evaluation.

## 3. Baseline

A transparent hand-written rule ("fix this first" score) built from visible signals — declining
trend combined with demand and engagement thresholds — mirrors the logic of FlyRank's existing
production flags. On the same client-holdout split, this baseline scored:

| Metric | Value |
|---|---:|
| ROC AUC | 0.627 |
| Precision@50 | 0.240 |

This is a fair comparison target: it's the same kind of if-this-then-that logic already running
in production, on the same data and the same split as the model.

## 4. Model / analysis

Three candidate methods were compared: logistic regression, a decision tree, and a random
forest. The label, `is_declining_label`, is defined as `trend_direction == "down"` — a page
whose search trend over the window is declining (base rate: 54.2% of the 30,000 pages). Features
span visibility (`days_with_impressions`, `log_impressions_90d`, `avg_position`), content
properties (`content_age_days`, `char_count`, `word_count`), and engagement
(`log_clicks_90d`, `ctr`, `scroll_rate`, `days_with_sessions`) — deliberately excluding any
trend-derived or identifier columns.

## 5. Evaluation

Same client-holdout split, same metric, model vs. baseline:

| Model | ROC AUC | Avg precision | Precision@50 | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| baseline_rules | 0.627 | 0.468 | 0.240 | – | – |
| logistic_regression | 0.700 | 0.522 | 0.400 | 0.567 | 0.566 |
| decision_tree | 0.742 | 0.575 | 0.540 | 0.716 | 0.634 |
| **random_forest (selected)** | **0.750** | **0.618** | **0.740** | 0.744 | 0.640 |

Base rate for the declining label is 54.2% — the random forest's 0.740 Precision@50 is well
above both the base rate and the baseline rule, not just a high number in isolation.

**Error read:** the model leans most heavily on `days_with_impressions`, `log_impressions_90d`,
and `avg_position` — pages that are visible but fading get flagged fastest. It is weakest on
pages with sparse impression history, where there isn't enough signal yet to tell a genuine
decline from noise.

## 6. Interpretation

Top feature importances (random forest):

| Feature | Importance |
|---|---:|
| `days_with_impressions` | 0.158 |
| `log_impressions_90d` | 0.128 |
| `avg_position` | 0.109 |
| `content_age_days` | 0.096 |
| `char_count` | 0.043 |

The model's strongest signal is *visibility consistency* (how many days a page shows
impressions at all) rather than any single traffic number — a page that's intermittently
visible reads as higher-risk than one with a steady, if lower, presence. This lines up with an
editorial intuition: fading visibility is an earlier warning sign than a raw traffic drop.

## 7. Recommendation

The final queue splits 30,000 pages into confidence tiers: **3,605 high-confidence**, **11,395
medium-confidence**, and 15,000 low-confidence items, with per-page reason codes
(`declining_with_demand`, `low_ctr_visible_page`, `model_decline_risk`, etc.) attached to every
recommendation. A FlyRank editor should start with the high-confidence `refresh_and_review_ctr`
and `refresh_and_review_engagement` rows (6,657 and 1,990 pages respectively) — these are pages
that are both declining and still receiving meaningful search demand, so a refresh has the
clearest payoff. Low-confidence and `monitor`-tagged pages (13,093) are lower priority and worth
a lighter-touch recheck later rather than immediate editorial time.

**Confidence and limits:** this is decision support, not an automatic publish/unpublish
decision. The model does not know editorial calendar, seasonality by industry, or brand voice —
a human should sanity-check every high-confidence recommendation before acting on it.

## 8. Reproducibility

```bash
git clone https://github.com/shrri69054/flyrank-ml-internship.git
cd flyrank-ml-internship
pip install -r requirements.txt
python scripts/run_all.py
```

This regenerates `outputs/model_report.md`, `outputs/refresh_queue_sample.csv`, and
`outputs/charts/*` from the bundled sample. Random seeds are fixed in `scripts/ml_utils.py`
(see that file for the exact seed value). Exact numbers can drift slightly (±a few points on
Precision@50) depending on library versions — the ~3x lift over baseline is the stable finding.

## 9. Acknowledgments & data credit

Built on the FlyRank ML Internship dataset — https://flyrank.ai
