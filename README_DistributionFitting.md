# StatisticalTools — Distribution Fitting Tool

Web-based **fitting of probability distributions** to measured data, with outlier detection, goodness-of-fit tests and inverse probabilities (fractiles). The tool runs in any modern web browser, needs no installation, and keeps all data on the user's computer.

**▶ Open the tool:** <https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html>

| Item | Details |
|---|---|
| **Version** | 3.2 |
| **Author** | doc. Ing. Özgür Yurdakul, Ph.D. — Faculty of Transport Engineering, University of Pardubice |
| **Owner** | University of Pardubice, Czech Republic |
| **Licence** | [MIT License](LICENSE) — © 2026 University of Pardubice |
| **Funding** | Technology Agency of the Czech Republic (TA CR), SIGMA Programme, M.ERA-NET Cofund — project No. TQ05000005 |
| **User Guide** | [distribution_fitting_GUI_User_Guide.pdf](distribution_fitting_GUI_User_Guide.pdf) |
| **Technical Documentation** | [distribution_fitting_GUI_Technical_Documentation.pdf](distribution_fitting_GUI_Technical_Documentation.pdf) |
| **Verification Report** | [distribution_fitting_GUI_Verification_Report.pdf](distribution_fitting_GUI_Verification_Report.pdf) |

## Description

Distribution Fitting Tool fits a probability distribution to one set of measured values and shows how well it fits:

- optional **outlier removal** with the rules of MATLAB `isoutlier` (mean, median/MAD, quartiles, Grubbs, generalized ESD);
- **parameter estimation** for ten distributions with the conventions of MATLAB `fitdist` (maximum likelihood; Normal and LogNormal with the unbiased variance);
- **goodness-of-fit tests** — Kolmogorov–Smirnov and Anderson–Darling with parametric-bootstrap p-values, χ² and Lilliefors;
- the **inverse probability** x(p) = F⁻¹(p), e.g. a 5 % fractile.

It is intended for engineers, researchers and students who evaluate test results, choose input distributions for reliability analysis or probabilistic design, or teach distributions and goodness-of-fit testing.

## Features

- **Data input:** `.txt` / `.csv` file (click or drag and drop) or typed/pasted values; decimal point or decimal comma; headers and units are skipped and reported.
- **10 distributions:** Normal, LogNormal, Weibull, Gamma, Rayleigh, Exponential, Uniform, Gumbel (Type I max), Fréchet (Type II max), Log-logistic.
- **Outlier rules:** none, mean ± 3 std, median ± 3 scaled MAD, quartiles ± 1.5 IQR, Grubbs, generalized ESD (α = 0.05).
- **Tests:** K–S, χ², Lilliefors (Normal/LogNormal), Anderson–Darling, with PASS/FAIL at α = 0.05.
- **Charts:** PDF with histogram (six bin rules), CDF with the empirical distribution function, combined view; fitted or sample moment lines; x(p) marked on all charts.
- **Summary Log:** data statistics, native parameters (e.g. μ_ln, σ_ln), fitted mean, median, mode, std and CoV, all test results.
- **Export:** PNG figures (three times screen resolution) and a CSV file with results, fitted PDF/CDF and the data used.
- **Help:** the red **Help** link at the top left opens the User Guide, Technical Documentation and Verification Report (PDF) with citations.
- Works offline (charts need the internet); tested with up to 200 000 values.

## Getting started

- **Online:** open the link above, load your data and click **▶ Run Analysis**.
- **Offline:** download `distribution_fitting_GUI.html` and open it in a web browser.
- **Example:** `distribution_fitting_example.txt` contains the data of the worked example in the User Guide.

Step-by-step instructions, inputs, outputs, constraints and a worked example are in the **[User Guide (PDF)](distribution_fitting_GUI_User_Guide.pdf)**. Methods, formulas and numerical algorithms are in the **[Technical Documentation (PDF)](distribution_fitting_GUI_Technical_Documentation.pdf)**; benchmarks, reference solutions and tolerances are in the **[Verification Report (PDF)](distribution_fitting_GUI_Verification_Report.pdf)**.

## Repository contents

```
distribution_fitting_GUI.html                          the application (single self-contained file)
distribution_fitting_example.txt                       example data (worked example of the User Guide)
distribution_fitting_GUI_User_Guide.pdf                user guide (help)
distribution_fitting_GUI_Technical_Documentation.pdf   technical documentation
distribution_fitting_GUI_Verification_Report.pdf       verification report
README_DistributionFitting.md                          this file
LICENSE                                                MIT License
```

**Related tool in this repository:** [LHS Correlated Sampler](https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html) — Latin Hypercube Sampling of correlated random variables, e.g. with the distributions fitted here.

## Citation

> Yurdakul, Özgür (2026). *Distribution Fitting Tool: A web-based statistical distribution fitting application.* Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html>

## Acknowledgement

This tool was developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## Licence

Released under the [MIT License](LICENSE). © 2026 University of Pardubice.

The software is provided "as is", without warranty of any kind. Users are responsible for checking that the fitted distribution is appropriate for their application.
