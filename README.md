# Which Homepage Button Should Eniac Use? A Python A/B Test Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/louisegorman/eniac-ab-test/blob/main/eniac_ab_test.ipynb)

## 🎯 Project Overview

This was a case study I completed as part of the **[WBS Coding School](https://github.com/WBSCodingSchool) Data Analytics Bootcamp**.

**The scenario:** Eniac, an online store selling Apple products and Apple-compatible accessories, had a problem with its homepage:

- The main banner has a white **"SHOP NOW"** button, but only **~2%** of visitors click it.
- The banner around the button gets **~3.5%**, so the button is underperforming in the best spot on the page.
- In a user survey, some visitors said "SHOP NOW" felt too pushy. They wanted to see products or deals first.

**The point of the case study:** run an A/B test with 4 versions of the button and use statistics to answer the question: *which button should Eniac use?*

| Version | Colour | Text | Role |
|---|---|---|---|
| A | White | SHOP NOW | Control (current button) |
| B | Red | SHOP NOW | Variant |
| C | White | SEE DEALS | Variant |
| D | Red | SEE DEALS | Variant |

**My answer: keep the current white "SHOP NOW" button.** Red buttons cut clicks by 44–62%. The two white buttons tie on clicks, and the current button (A) turns more of its clicks into purchases.

**Result:** [Notebook with the full analysis](eniac_ab_test.ipynb)

## 📊 Dataset & Sources

- **Source:** website tracking exports from the experiment, provided by [WBS Coding School](https://github.com/WBSCodingSchool): 4 CSV files, one per version
- **Time period:** 2 to 16 November 2021 (14 days, 2 full business cycles)
- **Sample:** **100,182** homepage visits, about 25,000 per version

**Key decisions and limits:**

- Each file lists every element on the homepage with its clicks. The **visit count is not a column**: it is hidden in the text of the "Snapshot information" column, so I extracted it with a regular expression.
- **Main metric:** click-through rate (CTR) = clicks on the tested button ÷ homepage visits.
- **Significance level:** α = 0.05. For the 6 pairwise tests, I used a **Bonferroni-adjusted α of 0.0083**.
- The test was planned with a **20% minimum detectable effect** and 80% power. It can't reliably detect smaller differences.
- **Drop-off rate and homepage-return rate** were only available as charts, so the values are **read by eye** and approximate. There is no data for version B (a tracking error).


## 🚀 Key Findings

| Version | Button | Visits | Clicks | CTR | Compared with A (post-hoc test) |
|---|---|---:|---:|---:|---|
| **A** (control) | White "SHOP NOW" | 25,326 | 512 | **2.02%** | — |
| **B** | Red "SHOP NOW" | 24,747 | 281 | 1.14% | Significantly worse (p ≈ 2.7 × 10⁻¹⁵) |
| **C** | White "SEE DEALS" | 24,876 | 527 | **2.12%** | No significant difference (p = 0.46) |
| **D** | Red "SEE DEALS" | 25,233 | 193 | 0.76% | Significantly worse (p ≈ 3.1 × 10⁻³³) |

- **The button version changes the click rate.** Chi-square test: χ² = **224.0**, p ≈ **2.7 × 10⁻⁴⁸**, far below α = 0.05.
- **Colour has the big effect.** White buttons get **~2%** CTR. Red buttons get **1.14%** (B) and **0.76%** (D): **44% and 62% fewer clicks** than the current button.
- **The two white buttons tie.** C (white SEE DEALS) gets **2.12%**, A (white SHOP NOW) gets **2.02%**. The ~5% gap is **not significant** (p = **0.46**).
- **Text only matters on red.** On white, SHOP NOW and SEE DEALS are almost equal. On red, SEE DEALS does even worse than SHOP NOW.
- **5 of 6 pairs are significantly different.** Only A vs C is not.
- **A wins on what happens after the click.** A has a much lower drop-off rate (**~62%** vs **~71%** for C). C has a slightly lower homepage-return rate (~4.7% vs ~5.3%).
- **A leads to more purchases.** Per 1,000 visits: about **7.7** completed purchases for A, **6.1** for C.

**Recommendation:** keep the current white "SHOP NOW" button.

1. **Don't use red** for this button. Both red versions lost a large share of clicks.
2. **Keep version A.** It ties with C on clicks and keeps more buyers after the click. It also costs nothing to keep.
3. **Optional follow-up:** test A vs C only, with a smaller minimum detectable effect, to check if "SEE DEALS" adds a few clicks without hurting purchases.

## ❓ Business Questions & Answers

| Question | Answer |
|---|---|
| **1. What was the click-through rate for each version?** | A **2.02%**, B **1.14%**, C **2.12%**, D **0.76%**. |
| **2. Is the difference between versions real or just chance?** | Real. Chi-square test: p ≈ 2.7 × 10⁻⁴⁸. <br>The CTR depends on the version. |
| **3. Which versions differ from each other?** | All pairs except **A vs C** (pairwise chi-square tests, Bonferroni α = 0.0083). White beats red, and red SHOP NOW beats red SEE DEALS. |
| **4. Do the results seem conclusive?** | Partly. White vs red is very clear. A vs C is not: the ~5% gap is much smaller than the 20% effect the test was designed to detect. |
| **5. Which version is the winner?** | **Version A** (white SHOP NOW). It ties with C on CTR, but has a much lower drop-off rate. |

## 🧪 How the Test Was Done

| Step | What happens | Result |
|---|---|---|
| 1. Hypotheses | H₀: all versions have the same CTR. <br>Hₐ: at least one version differs. | |
| 2. Significance level | α = 0.05 (95% confidence) | |
| 3. Collect the data | A function pulls the button clicks and the visit count from each CSV and builds a contingency table (clicks and non-clicks per version) | 4 versions · 100,182 visits |
| 4. Chi-square test | `scipy.stats.chi2_contingency` on the 2 × 4 table | χ² = 224.0 · df = 3 · p ≈ 2.7 × 10⁻⁴⁸ |
| 5. Interpret | p < α, so reject H₀. The test score is far past the critical value of 7.81. | Reject H₀ |
| Post-hoc | A chi-square test for each of the 6 pairs, with a Bonferroni-adjusted α | 5 of 6 pairs significant · A vs C tied |
| Tie-breaker | Compare A and C on drop-off rate and homepage-return rate | Version A wins |

## 📈 Visualisations

### White buttons get about twice the clicks of red ones

<img src="images/ctr_by_version.png" alt="Click-through rate per version with 95% confidence intervals" width="650">

*Grey = white buttons, red = red buttons. The error bars show the 95% confidence interval. A's and C's intervals overlap a lot, while the red buttons sit far below.*

### Colour has the big effect. Text only matters on red

<img src="images/ctr_colour_vs_text.png" alt="CTR by button colour and text" width="450">

*On white, SHOP NOW (2.02%) and SEE DEALS (2.12%) are almost equal. On red, SEE DEALS (0.76%) does worse than SHOP NOW (1.14%).*

### The test score is far past the critical value

<img src="images/chi_square_distribution.png" alt="Chi-square distribution with critical value and rejection region" width="650">

*Chi-square distribution with 3 degrees of freedom. Any score past the critical value of 7.81 (red area) means the differences are not just chance. Our score of 224 is far off the chart.*

### Every pair differs except A vs C

<img src="images/posthoc_pairwise_tests.png" alt="Heatmap of pairwise chi-square test p-values" width="450">

*Green = significant difference, red = no significant difference, using the Bonferroni-adjusted α of 0.0083. Each square shows the p-value of that pair.*

### A keeps more buyers after the click

<img src="images/a_vs_c_guardrails.png" alt="Drop-off rate and homepage-return rate for versions A and C" width="700">

*A has a much lower drop-off rate (62% vs 71%). C has a slightly lower homepage-return rate (4.7% vs 5.3%). Values are approximate, read from the experiment's charts.*

## 🛠️ Technologies Used

- **Python:** pandas (data handling), SciPy (chi-square tests), seaborn and matplotlib (charts), re (extracting the visit counts)
- **Notebooks:** Google Colab

## 📁 Project Structure

```
├── README.md
├── eniac_ab_test.ipynb             # Case, experiment design, chi-square test, post-hoc tests, winner
├── data/
│   └── eniac_a.csv … eniac_d.csv   # Tracking export for each button version
└── images/
    └── *.png                       # Charts shown in this README
```

## 🔗 How to Use This Project

1. **Quick look:** read the [Key Findings](#-key-findings) above. They are the 2-minute summary.
2. **Check the numbers:** open [`eniac_ab_test.ipynb`](eniac_ab_test.ipynb). Every step shows its result, followed by a short note on what it means.
3. **Run it yourself:** open the notebook in Google Colab and run all cells. It loads the CSV files from shared Google Drive links, so no setup is needed. The same files are also in [`data/`](data/).

## 📬 Contact

- **LinkedIn:** [https://linkedin.com/in/louise-gorman](https://linkedin.com/in/louise-gorman)
- **GitHub:** [https://github.com/louisegorman](https://github.com/louisegorman)
