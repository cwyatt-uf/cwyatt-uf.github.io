# Cullen Wyatt – Data Science Projects

Chemical Engineering, University of Florida

---

## Predicting the Onset of Corporate Financial Distress

**The question.** Using only what a company has already reported this year, can we predict which **currently healthy** companies will run into financial distress next year?

A company counts as **distressed** in a year if its operating profit doesn't cover its interest payments *and* it is either burning cash from operations or owes more than it owns. Distress tends to last: a company that is distressed this year is very likely (83%) to still be distressed next year, so predicting it for those firms is easy. The useful question is the early warning: which healthy firms are about to get into trouble.

### How the dataset was built
No ready-made dataset existed for this, so I built one from scratch with the LSEG (Refinitiv) data API. This was the hardest part of the project.

1. **Choosing the companies without survivorship bias.** A list of today's index members contains only the survivors: the companies that went bankrupt or were bought are gone, and they are exactly the ones a distress model needs. Asking LSEG for an index's members on a past date also returns *today's* list. So I rebuilt each index's membership year by year from its history of additions and removals, starting from today's list and undoing every change backward in time.
2. **Expanding beyond large companies.** The S&P 500, 400 and 600 alone are mostly large, stable firms where distress is rare. I tried several ways to add smaller companies: Russell indexes (no history available in LSEG) and a screen of delisted US stocks (it found only 50 of 1,328 dead S&P companies, so it would have reintroduced survivorship bias). The **Nasdaq Composite** and **NYSE American Composite** do have full histories, so I added them. Combined: **10,351 companies** were members at some point between 2007 and 2025, many of them since acquired, delisted or bankrupt.
3. **Pulling 20 years of financial statements** (2006–2025) for every one of them, in batches, including delisted companies through their retired tickers.
4. **Turning raw statements into model inputs:** 14 financial ratios (profitability, debt, liquidity, cash flow, size) plus how key ratios changed from the previous year, and the distress label for the following year.

Two data decisions made a big difference:

- **A blank interest expense usually means zero.** About 1 in 5 company-years had no interest expense on file, so their distress status couldn't be computed and they were silently dropped. Most of those companies simply have no debt. I set interest expense to zero for companies with no debt, and estimated it (debt × that year's typical interest rate) for the rest. That recovered thousands of company-years and raised the number of distress cases by about 40%.
- **Following each company from the year it joins an index.** Years *before* a company joined are left out: every company should start from the same point, and using them would rely on the future fact that it later joined. Years *after* it leaves an index are kept: dropping companies once they're removed for doing badly would bring back the same survivorship bias the rebuilt index histories avoid.

| Step | Company-years | Companies |
|---|---|---|
| Raw annual statements pulled from LSEG | 87,350 | 7,256 |
| Valid, de-duplicated records | 84,384 | 7,193 |
| Excluding banks and insurers | 78,301 | 6,801 |
| US companies only | 78,283 | 6,800 |
| From the year the company first joined an index | 55,649 | 6,295 |
| Excluding shell companies (no revenue, tiny assets) | 54,339 | 6,211 |
| Has a next-year outcome (2007–2023) | 49,668 | 6,025 |
| **Healthy this year (the prediction target)** | **36,500** | **4,489** |

One finding changed the project's direction: among the smaller companies, about half of all company-years met the distress definition, mostly early-stage biotech and mining companies that lose money every year by design. Predicting distress for *all* firms would mostly reward recognizing those business models, so the model predicts the **onset** of distress among firms that are healthy today: 2,427 new distress cases among 36,500 healthy company-years (6.6%).

### What I did
1. Trained logistic regression, random forest and gradient boosting models, weighting the rare distress cases more heavily.
2. Tuned every model on 2007–2016 only, validating each year on earlier years, and tested once on 2017–2023, which no model had seen.
3. Compared against the classic **Altman Z-score** (1968).

### What I found

| Test period 2017–2023 (firms healthy at the time) | Altman Z-score | Logistic regression | Random forest |
|---|---|---|---|
| ROC-AUC (ranking quality; 0.5 = random, 1.0 = perfect) | 0.613 | 0.849 | **0.881** |
| New distress cases caught by reviewing the riskiest 5% each year | 20% | 32% | **34%** |
| Share of those flagged firms that did become distressed | 28% | 43% | **46%** |

- **Real early warning:** among companies that all look healthy today, reviewing just the riskiest 5% each year catches about a third of next year's new distress cases, with a hit rate about 7 times the 6.7% average. The Altman Z-score barely beats random on this question.
- **Deterioration is the signal.** Year-over-year changes in profitability, cash flow and market value improved every model type.
- **Consistent over time:** the random forest beat logistic regression in every test year. The weakest year was 2019, whose financial statements could not foresee the 2020 COVID shock.
- **An honest caveat:** part of the overall score comes from company size, since smaller companies are riskier. Measured *within* similar companies, the model scores 0.86 among S&P 1500 firms and 0.82 among smaller Nasdaq / NYSE American firms: still strong, and far above the Altman Z-score (about 0.60).
- **The data fixes don't drive the result:** scoring only companies with reported interest expense gives 0.873, and only years when a company was in an index gives 0.883, both close to the full 0.881.

![Model comparison](figures/model_comparison.png)

### Limitations
- Distress is defined from financial ratios, which overlap with the model's inputs, so part of the prediction is weakening profitability before it crosses the line.
- NYSE-listed companies outside the S&P 1500 are missing (no historical membership was available): about 16% of US companies, but under 2% of US market value.
- Delisted companies are labeled from their final report, because the data gives no reason for the delisting.
- About 7,000 company-years use an estimated interest expense rather than a reported one.

### Future work
- Fill the NYSE gap with historical Russell 3000 membership from Bloomberg, which I checked includes companies that have since died.
- Use event-based outcomes such as bankruptcy filings or delisting for cause, which avoid the overlap between label and inputs.
- Add a cash-runway measure (cash relative to annual cash burn) for loss-making companies.
- Replace the estimated interest expense with reported figures from another data source.

### Notebooks
1. [Data compilation (LSEG API)](https://github.com/cwyatt-uf/cwyatt-uf.github.io/blob/main/notebooks/01_data_compilation.ipynb)
2. [Building the dataset](https://github.com/cwyatt-uf/cwyatt-uf.github.io/blob/main/notebooks/02_build_dataset.ipynb)
3. [Models and results](https://github.com/cwyatt-uf/cwyatt-uf.github.io/blob/main/notebooks/Distress_Prediction_Notebook.ipynb)

The data itself is not included: LSEG's license does not allow redistributing it.

---

## About me

Fourth-year chemical engineering student pursuing a career in investment banking.