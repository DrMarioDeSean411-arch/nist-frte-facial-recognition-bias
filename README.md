# NIST FRTE Facial Recognition Demographic Bias

Five interactive visualizations documenting demographic disparities in facial recognition error rates, drawing on data from NIST's Face Recognition Technology Evaluation (FRTE) 1:1 Verification track (2017–2026).

Developed in conjunction with Chapter 3 ("Facial Recognition as Racial Recognition") of an ongoing scholarly manuscript examining surveillance technology and structural bias.

> **Data integrity notice (revised December 3, 2026).**
> (1) The timeline no longer uses random-number simulation. Estimated yearly percentages and an incorrect 2026 count have been replaced with counts from NIST rows.
> (2) The heatmap's per-cell matrix was removed; only values NIST publishes are shown.
> (3) 23 of 49 entries in the accuracy-equity scatter did not match NIST's table and have been replaced.
> (4) An earlier notice wrongly implied that innovatrics_014 does not exist. It is listed in NIST's FRTE 1:1 Verification table (submitted 2025-03-13).
> (5) IJB-A and Adience are evaluation benchmarks, not training sets.
> (6) The 641-million photo figure is sourced to GAO-19-579T (2019).

---

## Background

Facial recognition algorithms produce two types of errors. False matches occur when the system incorrectly links two photos of different people — this is what happened to Robert Williams, whose wrongful arrest in 2020 was triggered by an algorithmic false match. False non-matches occur when the system fails to recognize the same person across two photos.

NIST's ongoing FRTE evaluations — which list 1,501 submitted algorithms in participation statistics updated 2026-11-06, show that error rates are not distributed equally across demographic groups. In the false match table of the same date, West African females aged 65–99 have the highest rate for 643 of 669 algorithms (96.1%). Eastern European males aged 35–50 have the lowest rate more often than any other group (419 of 670). Both counts are the author's, computed from NIST's rows.

The five visualizations below make this pattern operationally legible.

---

## Live Visualizations

| # | Tool | What it shows |
|---|---|---|
| 1 | [Operational false positive calculator →](https://DrMarioDeSean411-arch.github.io/nist-frte-facial-recognition-bias/frte_false_positive_calculator.html) | Expected false matches by demographic group, database size, and algorithm |
| 2 | [FMR demographic heatmap →](https://DrMarioDeSean411-arch.github.io/nist-frte-facial-recognition-bias/frte_fmr_heatmap.html) | Regional false match rate ratios for three algorithms |
| 3 | [Algorithm submission timeline →](https://DrMarioDeSean411-arch.github.io/nist-frte-facial-recognition-bias/frte_bias_persistence_timeline.html) | Annual submissions and the share with West African females 65–99 as highest-FMR group |
| 4 | [Accuracy vs. equity scatter →](https://DrMarioDeSean411-arch.github.io/nist-frte-facial-recognition-bias/frte_accuracy_equity_scatter.html) | FNMR vs. Gini / Max/GeoMean with Pareto frontier |
| 5 | [Compounding harm Sankey →](https://DrMarioDeSean411-arch.github.io/nist-frte-facial-recognition-bias/frte_compounding_harm_sankey.html) | Causal flow from biased policing → skewed training data → elevated FMR → more surveillance |

---

## Visualization 1 — Operational False Positive Calculator

**File:** `frte_false_positive_calculator.html`

**What it does:** Translates per-comparison false match rates (FMR) into expected false positive counts for a database of N people using the binomial approximation FPIR ≈ N × FMR (Grother, NISTIR 8429, Annex B, eq. 32). Users set the database size with a slider and select a demographic group to see expected false match counts for three NIST-evaluated algorithms side by side.

**Key finding shown** (NIST demographics table, updated 2025-03-05; threshold FMR = 0.00003 overall):

| Algorithm | Lowest FMR | Highest FMR (W. African F 65–99) | NIST Max/Min |
|---|---|---|---|
| qazsmartvisionai_003 | 0.00006 | 0.02150 | 345× |
| recognito_001 | 0.00001 | 0.01878 | 3,304× |
| innovatrics_013 | 0.00003 | 0.01304 | 389× |

Earlier versions cited 358×, 1,878× and 276×. These equal the quotients of the rounded rates for qazsmartvisionai_003, recognito_001 and innovatrics_014 (0.02488 / 0.00009, from the table updated 2026-11-06). NIST's published Max/Min column differs from such quotients, presumably because it uses unrounded rates. Cite the NIST column where it exists.

**Methodological note:** The simplified binomial approximation is appropriate for illustration. Actual 1:N FPIR depends additionally on cross-demographic FMR, database composition, and search volume (NISTIR 8429, Annex B, eqs. 33–37). For algorithms that stabilize the tail of the impostor distribution, FPIR may not scale linearly with N.

---

## Visualization 2 — FMR Demographic Heatmap

**File:** `frte_fmr_heatmap.html`

**What it does:** Shows, for qazsmartvisionai_003, recognito_001 and innovatrics_013, the Max/Min ratio and the false match rate ratios NIST publishes relative to Eastern European baselines.

**Data:** NIST demographics table, updated 2025-03-05. NIST does not publish the full per-cell matrix for these algorithms in that table, so none is shown.

---

## Visualization 3 — Algorithm Submission Timeline & Bias Persistence

**File:** `frte_bias_persistence_timeline.html`

**What it does:** Bar chart of annual NIST FRTE 1:1 submissions, 2017–2026, shaded by the share of each year's algorithms for which West African females aged 65–99 have the highest false match rate.

**Data:** Submission and developer counts from NIST participation statistics; shares counted from the false match demographic table (669 algorithms), both updated 2026-11-06.

**Limitation:** The demographic table covers a subset of submissions and has no 2017 entries. Shares describe algorithms listed on that date, not every algorithm submitted in a given year.

---

## Visualization 4 — Accuracy vs. Equity Scatter

**File:** `frte_accuracy_equity_scatter.html`

**What it does:** Plots NIST FRTE algorithms with overall FNMR on the X-axis (accuracy) and demographic inequity on the Y-axis. Users toggle between two inequity metrics: the Gini coefficient (SAIC/DHS measure, NISTIR 8429 eqs. 13–14) and the Max/GeoMean FNMR ratio (NIST's preferred leading measure, eqs. 10–11). A Pareto frontier marks the boundary of the best-achievable accuracy–equity tradeoff. An amber band marks the range observed among the most accurate submissions. A teal dashed line marks ideal parity.

**Key finding shown:** Among the 56 algorithms with FNMR of 0.0016 or lower, Gini ranges from 0.07 to 0.13 and Max/GeoMean from 1.02 to 1.18. This is a single snapshot and does not by itself show change over time.

**Data:** FNMR overall, Gini, and Max/GeoMean values taken from NIST FRTE demographic differential table (columns as documented in NISTIR 8429 §4), updated 2026-11-06. Algorithms shown are a representative selection covering the full accuracy range of publicly evaluated submissions.

---

## Visualization 5 — Compounding Harm Sankey

**File:** `frte_compounding_harm_sankey.html`

**What it does:** A Sankey flow diagram tracing the causal feedback loop described in Chapter 3: racially biased policing produces skewed mugshot databases → skewed databases become training data → training data bias produces elevated FMR for Black and Brown faces → elevated FMR generates more false investigative leads → more stops and arrests produce more mugshots. Node widths scale to cited statistics. Clicking any node opens a citation panel with the supporting source.

**Key finding shown:** The bias documented in NIST's FMR data is not a self-contained technical failure. It is one node in a closed feedback loop grounded in documented policing disparities. Technical improvements to algorithms address one node; the loop itself remains intact.

**Methodological note:** This diagram illustrates a causal argument made in the scholarly literature. Node width scaling uses cited statistics (Black Americans 5× more likely to be stopped; 56% of incarcerated population vs. 32% of U.S. population; 4× more likely to be arrested for cannabis possession; FBI access to 641M+ photos per GAO-19-579T). The Gender Shades node describes the composition of evaluation benchmarks used by Buolamwini & Gebru (2018) — IJB-A and Adience — not training sets; the diagram has been corrected to reflect this. Causal arrows represent relationships documented across multiple sources, not experimentally established direct causation.

---

## Shared Methodological Notes

**Race proxy:** NIST uses country of birth as a proxy for race across all visualizations. This proxy is imperfect — it ignores within-country ethnic variation and transnational ancestry — but is the best available metadata in the FRTE dataset (Grother, 2022, §4.1).

**Thresholds:** Set per algorithm. The demographics table dated 2025-03-05 uses FMR = 0.00003 overall for false match results and 0.00001 for false non-match results.

**FNMR dataset:** False negative results computed from 1,442,511 genuine scores produced by comparing high-quality visa-like portraits with medium-quality primary inbound airport immigration photos (NISTIR 8429, §4.1).

**FMR dataset:** False positive results computed from a subset of 195 billion impostor scores comparing disjoint sets of 442,019 and 441,517 high-quality visa-like portraits (NISTIR 8429, §4.1).

**Dependencies:** Four visualizations use only inline SVG and vanilla JavaScript with no external dependencies. Two visualizations (`frte_false_positive_calculator.html` and `frte_accuracy_equity_scatter.html`) load Chart.js 4.4.1 from the cdnjs CDN at runtime; they require a network connection when first opened and will not render charts offline. All five support automatic dark mode via `prefers-color-scheme`.

---

## Data Sources

Grother, P. (2022). *Face Recognition Vendor Test (FRVT) Part 8: Summarizing Demographic Differentials*. NISTIR 8429. National Institute of Standards and Technology. https://doi.org/10.6028/NIST.IR.8429

National Institute of Standards and Technology. (2026). *FRTE 1:1 Verification — Demographic Differentials* [online table, updated 2026-11-06]. Retrieved December 3, 2026, from https://pages.nist.gov/frvt/html/frvt11.html

National Institute of Standards and Technology. (2025). *Face recognition demographic differentials* [online table, updated 2025-03-05]. Retrieved December 3, 2026, from https://pages.nist.gov/frvt/html/frvt_demographics.html

Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. *Proceedings of Machine Learning Research, 81*, 1–15.

Grother, P., Ngan, M., & Hanaoka, K. (2019). *Face recognition vendor test (FRVT) part 3: Demographic effects*. NISTIR 8280. National Institute of Standards and Technology. https://doi.org/10.6028/NIST.IR.8280

Hinton, E., & Cook, D. (2021). The mass criminalization of Black Americans: A historical overview. *Annual Review of Criminology, 4*, 261–286.

Garvie, C., Bedoya, A., & Frankle, J. (2016). *The perpetual line-up: Unregulated police face recognition in America*. Georgetown Law Center on Privacy & Technology. https://www.perpetuallineup.org

U.S. Government Accountability Office. (2019, June 4). *Face Recognition Technology: DOJ and FBI Have Taken Some Actions in Response to GAO Recommendations to Ensure Privacy and Accuracy, But Additional Work Remains* (GAO-19-579T). https://www.gao.gov/products/gao-19-579t

---

## Files

| File | Description |
|---|---|
| `frte_false_positive_calculator.html` | Viz 1: operational false positive calculator |
| `frte_fmr_heatmap.html` | Viz 2: FMR demographic heatmap |
| `frte_bias_persistence_timeline.html` | Viz 3: algorithm submission timeline & bias persistence |
| `frte_accuracy_equity_scatter.html` | Viz 4: accuracy vs. equity scatter with Pareto frontier |
| `frte_compounding_harm_sankey.html` | Viz 5: compounding harm Sankey diagram |
| `README.md` | This file |
| `SETUP.md` | Windows Command Prompt deployment guide |

---

## Citation

```
@misc{nist_frte_viz_2026,
  title        = {NIST FRTE Facial Recognition Demographic Bias: Interactive Visualizations},
  author       = {DrMarioDeSean411-arch},
  year         = {2026},
  howpublished = {\url{https://github.com/DrMarioDeSean411-arch/nist-frte-facial-recognition-bias}},
  note         = {Five interactive visualizations based on NIST FRTE 1:1 Verification demographic differential data, 2017--2026}
}
```

---

## License

MIT License. All data visualized is from publicly available NIST government publications and peer-reviewed literature cited above.
