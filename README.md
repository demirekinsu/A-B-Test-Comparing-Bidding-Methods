# A/B Test: Comparing Bidding Methods

This project compares Maximum Bidding (control group) and Average Bidding (test group) using **Purchase** as the primary success metric. The project brief is available in [`AB_Testi.pdf`](AB_Testi.pdf).

## Project files

- [`abtesting.ipynb`](abtesting.ipynb): data preparation, exploratory analysis, assumption checks, and hypothesis testing.
- [`datasets/ab_testing.xlsx`](datasets/ab_testing.xlsx): Excel workbook containing the control and test groups.
- [`AB_Testi.pdf`](AB_Testi.pdf): project brief.

## How to run

The notebook requires Python 3 and the packages `pandas`, `numpy`, `matplotlib`, `scipy`, `openpyxl`, and Jupyter.

```bash
pip install -r requirements.txt
```

After cloning the repository, open `abtesting.ipynb` in Jupyter or VS Code and run the cells in order. The notebook reads the Excel workbook from `datasets/ab_testing.xlsx` inside the repository.

## Method

1. The control and test groups are inspected separately and then combined.
2. `Purchase` is used as the success metric, as specified in the project brief.
3. Normality is assessed with the Shapiro-Wilk test for each group, and variance homogeneity is assessed with Levene's test.
4. Since neither assumption is rejected, an independent two-sample t-test with equal variances is used. The two-sided hypotheses are `H0: μ_control = μ_test` and `H1: μ_control != μ_test`, with a significance level of `α = 0.05`.

## Findings

- Mean Purchase in the control group: **550.89**
- Mean Purchase in the test group: **582.11**
- Control group Shapiro-Wilk p-value: **0.5891**
- Test group Shapiro-Wilk p-value: **0.1541**
- Levene's test p-value: **0.1083**
- Independent two-sample t-test p-value: **0.3493**

Although the test group's sample mean is higher, the t-test gives `p > 0.05`. This sample does not provide sufficient statistical evidence that Average Bidding increases Purchase. We fail to reject the null hypothesis; this does not prove that the two means are exactly equal. The decision should also consider the test duration, sample size, and business objectives.
