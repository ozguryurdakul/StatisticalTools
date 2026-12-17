# StatisticalTools

Web-based statistical tools for **probabilistic and reliability analysis**, developed at the Faculty of Transport Engineering, University of Pardubice. Each tool is a single HTML file that runs in any modern web browser, needs no installation, and keeps all data on the user's computer.

| Item | Details |
|---|---|
| **Current release** | 2026.12 — LHS Correlated Sampler 4.0, Distribution Fitting Tool 3.2 |
| **Author** | doc. Ing. Özgür Yurdakul, Ph.D. — Faculty of Transport Engineering, University of Pardubice |
| **Owner** | University of Pardubice, Czech Republic |
| **Licence** | [MIT License](LICENSE) — © 2026 University of Pardubice |
| **Funding** | Technology Agency of the Czech Republic (TA CR), SIGMA Programme, M.ERA-NET Cofund — project No. TQ05000005 |

## Tools

| Tool | Version | Open | Video guide | User Guide | Technical Documentation | Verification Report |
|---|---|---|---|---|---|---|
| **Distribution Fitting Tool** | 3.2 | [▶ Open](https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html) | [🎬 Watch (3:43)](https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI_VideoGuide.mp4) | [PDF](distribution_fitting_GUI_User_Guide.pdf) | [PDF](distribution_fitting_GUI_Technical_Documentation.pdf) | [PDF](distribution_fitting_GUI_Verification_Report.pdf) |
| **LHS Correlated Sampler** | 4.0 | [▶ Open](https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html) | [🎬 Watch (3:38)](https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler_VideoGuide.mp4) | [PDF](LHS_CorrelatedSampler_User_Guide.pdf) | [PDF](LHS_CorrelatedSampler_Technical_Documentation.pdf) | [PDF](LHS_CorrelatedSampler_Verification_Report.pdf) |

The two tools work together: fit distributions to measured data with the **Distribution Fitting Tool**, then generate correlated input samples from them with the **LHS Correlated Sampler**.

## Video guides

Short screen recordings (about 3½ minutes each, 1080p) show how to use each tool:

- **Distribution Fitting Tool** — [watch online](https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI_VideoGuide.mp4) (3:43) · [file in the repository](distribution_fitting_GUI_VideoGuide.mp4)
- **LHS Correlated Sampler** — [watch online](https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler_VideoGuide.mp4) (3:38) · [file in the repository](LHS_CorrelatedSampler_VideoGuide.mp4)

*Watch online* plays the video in the browser; the repository file can be downloaded with the download button on its page.

### Distribution Fitting Tool

Fits a probability distribution to one set of measured values and shows how well it fits.

- **Data input:** `.txt` / `.csv` file (click or drag and drop) or typed/pasted values; decimal point or decimal comma; headers and units are skipped and reported.
- **Outlier removal** with the rules of MATLAB `isoutlier`: mean ± 3 std, median ± 3 scaled MAD, quartiles ± 1.5 IQR, Grubbs, generalized ESD.
- **10 distributions** fitted with the conventions of MATLAB `fitdist` (maximum likelihood; Normal and LogNormal with the unbiased variance).
- **Goodness-of-fit tests:** Kolmogorov–Smirnov and Anderson–Darling with parametric-bootstrap p-values, χ² and Lilliefors.
- **Inverse probability** x(p) = F⁻¹(p), e.g. a 5 % fractile, marked on all charts.
- **Charts and exports:** PDF with histogram (six bin rules), CDF with the empirical distribution function, combined view; PNG figures and a CSV file with results, fitted PDF/CDF and the data used.

### LHS Correlated Sampler

Generates Latin Hypercube samples of correlated random variables.

- **10 distributions** specified by mean and standard deviation (Uniform: min/max); the conversion to distribution parameters is shown in a Parameter Conversion Log.
- **Sample bounds:** A — none (default); B — bounds truncate the distribution; C — bounds with the requested mean and standard deviation preserved for the bounded sample.
- **Correlation control:** a target Pearson correlation matrix, imposed by rank pairing and simulated annealing while every variable remains an exact Latin Hypercube sample.
- **Goodness-of-fit tests** of every generated variable: Kolmogorov–Smirnov, Anderson–Darling, χ², Lilliefors.
- **Results and exports:** correlation heatmaps, histograms with theoretical densities, scatter matrix, sample table; PNG figures and a CSV file of all samples.

Both tools have the same ten distributions — Normal, LogNormal, Weibull, Gamma, Rayleigh, Exponential, Uniform, Gumbel (Type I max), Fréchet (Type II max), Log-logistic — and a red **Help** link that opens their documentation.

## Getting started

- **Online:** open a tool with the links above.
- **Offline:** download the tool's `.html` file and open it in a web browser. All calculations work offline; the charts load the Chart.js library from the internet.
- **Example data:** `distribution_fitting_example.txt` contains the data of the worked example in the Distribution Fitting User Guide.
- **Video guides:** for a quick start, watch the video guide of each tool (see above).

Each User Guide describes the purpose, inputs, outputs, constraints and a worked example; each Technical Documentation the methods, formulas and numerical algorithms; each Verification Report the benchmarks, reference solutions, tolerances and results.

## Repository contents

```
distribution_fitting_GUI.html                          Distribution Fitting Tool (single self-contained file)
distribution_fitting_example.txt                       example data (worked example of its User Guide)
distribution_fitting_GUI_User_Guide.pdf
distribution_fitting_GUI_Technical_Documentation.pdf
distribution_fitting_GUI_Verification_Report.pdf
distribution_fitting_GUI_VideoGuide.mp4                video guide (3:43)
LHS_CorrelatedSampler.html                             LHS Correlated Sampler (single self-contained file)
LHS_CorrelatedSampler_User_Guide.pdf
LHS_CorrelatedSampler_Technical_Documentation.pdf
LHS_CorrelatedSampler_Verification_Report.pdf
LHS_CorrelatedSampler_VideoGuide.mp4                   video guide (3:38)
CITATION.cff                                           citation metadata ("Cite this repository")
README.md                                              this file
LICENSE                                                MIT License
```

Released versions are listed under [Releases](https://github.com/ozguryurdakul/StatisticalTools/releases); each release states which tool versions it contains.

## How to cite

**The collection** (also available through *Cite this repository* on GitHub):

> Yurdakul, Özgür (2026). *StatisticalTools: Web-based statistical tools for probabilistic and reliability analysis* (release 2026.12). Faculty of Transport Engineering, University of Pardubice. <https://github.com/ozguryurdakul/StatisticalTools>

**A single tool:**

> Yurdakul, Özgür (2026). *Distribution Fitting Tool: A web-based statistical distribution fitting application* (version 3.2). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html>

> Yurdakul, Özgür (2026). *LHS_CorrelatedSampler: A web-based Latin Hypercube Sampling tool with correlation control* (version 4.0). Faculty of Transport Engineering, University of Pardubice. <https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html>

The citations of the individual User Guides, Technical Documentations and Verification Reports are given in each User Guide and in the tools' Help panels.

## Acknowledgement

These tools were developed within the framework of a project co-financed from the state budget by the **Technology Agency of the Czech Republic** under the **SIGMA Programme** within the **M.ERA-NET Cofund**, project No. **TQ05000005**.

## Licence

Released under the [MIT License](LICENSE). © 2026 University of Pardubice.

The software is provided "as is", without warranty of any kind. Users are responsible for checking that the results are appropriate for their application.
