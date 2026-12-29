# Statistical Estimation and Hypothesis Testing in Python

Worked business problems from my MSBA coursework at Florida State University. Each one starts with a question, runs the test, and ends with a decision.

## Hypothesis tests

| Question | Method | Result |
| :--- | :--- | :--- |
| Are coffee cans filled below the 3 lb label weight? | One-sample t-test | Yes, at the 1% level (p = 0.0039) |
| Did the share of women golfers rise above 20%? | One-proportion z-test | Yes, at the 5% level (p = 0.0105) |
| Have more than half of physicians over 55 been sued? | One-proportion z-test | Yes, at the 1% level (p = 0.0036) |
| Do other members have fewer connections than CEOs? | One-sample test of a mean | Yes (p = 0.002), but the gap is under 1%, too small to matter in practice |

## Confidence intervals

| Question | 95% confidence interval |
| :--- | :--- |
| Average car insurance premium in Michigan | $2,410 to $2,692, above the $1,503 national average |
| Share of companies that beat profit estimates | 56.8% to 71.6% |
| Average weekly sales per store, from 10 stores | $21,139 to $26,861 |

## Files
- `hypothesis_testing.ipynb`: the four tests above
- `statistical_estimation_analysis.ipynb`: confidence intervals, margin of error and sample size
- `*.csv`: the data the notebooks read

## Run it
```
pip install pandas numpy scipy statsmodels jupyter
jupyter notebook
```
