# StatisticalTools — LHS Correlated Sampler

Web-based **Latin Hypercube Sampling (LHS)** of correlated random variables for probabilistic and reliability analysis. The tool runs in any modern web browser, needs no installation, and keeps all data on the user's computer.

**▶ Open the tool:** <https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html>

| Item | Details |
|---|---|
| **Version** | 4.0 |
| **Author** | doc. Ing. Özgür Yurdakul, Ph.D. — Faculty of Transport Engineering, University of Pardubice |
| **Owner** | University of Pardubice, Czech Republic |
| **Licence** | [MIT License](LICENSE) — © 2026 University of Pardubice |
| **Funding** | Technology Agency of the Czech Republic (TA CR), SIGMA Programme, M.ERA-NET Cofund — project No. TQ05000005 |
| **User Guide** | [PDF](docs/LHS_CorrelatedSampler_User_Guide.pdf) · [LaTeX source](docs/LHS_CorrelatedSampler_User_Guide.tex) |
| **Technical Documentation** | [PDF](docs/LHS_CorrelatedSampler_Technical_Documentation.pdf) · [LaTeX source](docs/LHS_CorrelatedSampler_Technical_Documentation.tex) |

![LHS Correlated Sampler](docs/images/LHS_CorrelatedSampler/07_results_correlation.png)

## Description

LHS Correlated Sampler generates *n* samples of *d* random variables such that

- every variable is an exact **Latin Hypercube sample** of its distribution (one value in each of the *n* equal-probability strata), which covers the distribution evenly with few samples;
- the variables have a prescribed **correlation matrix**, imposed by rank pairing and refined by simulated annealing that only reorders values within each variable;
- each variable is checked by **goodness-of-fit tests**.

It is intended for engineers, researchers and students who need well-spread, correlated input samples for reliability analysis, sensitivity studies, uncertainty propagation or stochastic (e.g. nonlinear finite-element) analysis, where every model run is expensive.

## Features

- **10 distributions:** Normal, Lognormal, Weibull, Gamma, Rayleigh, Exponential, Uniform, Gumbel (Type I max), Fréchet (Type II max), Log-logistic.
- **Input by mean and standard deviation** (Uniform: min/max); conversion to native parameters is automatic and shown in a **Parameter Conversion Log**.
- **Sample bounds:** A — none (default); B — bounds cut (truncate) the distribution; C — bounds with the requested mean and standard deviation preserved for the bounded sample.
- **Correlation control** with live checking of the target matrix (symmetry, positive definiteness).
- **Goodness-of-fit tests:** Kolmogorov–Smirnov, Anderson–Darling, χ², Lilliefors.
- **Results:** target/achieved/error correlation heatmaps, histograms with theoretical densities, scatter matrix, sample table.
- **Export:** PNG figures and CSV file of all samples.
- 2 to 10 000 samples, multiple variables (tested with up to 12); works offline (plots need the internet).

## Getting started

- **Online:** open the link above, then click **▶ RUN** to run the built-in example.
- **Offline:** download `LHS_CorrelatedSampler.html` and open it in a web browser.

Step-by-step instructions, inputs, outputs, constraints and a worked example are in the **[User Guide (PDF)](docs/LHS_CorrelatedSampler_User_Guide.pdf)**. Methods, formulas, numerical algorithms and verification are in the **[Technical Documentation (PDF)](docs/LHS_CorrelatedSampler_Technical_Documentation.pdf)**.

## Repository contents

```
LHS_CorrelatedSampler.html                     the application (single self-contained file)
README.md                                      this file
LICENSE                                        MIT License
docs/
  LHS_CorrelatedSampler_User_Guide.pdf / .tex               user guide (help): PDF and LaTeX source
  LHS_CorrelatedSampler_Technical_Documentation.pdf / .tex  technical documentation: PDF and LaTeX source
  images/LHS_CorrelatedSampler/                             screenshots used in the documentation
```

The documentation sources are LaTeX; compile them with XeLaTeX (twice, for the table of contents) from the `docs` folder. On Overleaf, upload `docs/` with its `images` folder and set the compiler to XeLaTeX.

**Related tool in this repository:** [Distribution Fitting GUI](https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html) — fit probability distributions to measured data, e.g. to choose the distributions and the mean/std entered in the sampler.

## Citation

> Yurdakul, Özgür (2026). *LHS_CorrelatedSampler: A web-based Latin Hypercube Sampling tool with correlation control.* Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html>

## Acknowledgement

This tool was developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## Licence

Released under the [MIT License](LICENSE). © 2026 University of Pardubice.

The software is provided "as is", without warranty of any kind. Users are responsible for checking that the generated samples are appropriate for their application.
