# GitHub Release — how to publish

**Do not upload this file to the repository.** Paste the text below the line into the release form.

1. **Clean up the repository root:** delete `README_DistributionFitting.md`, `README_LHSCorrelatedSampler.md`, `CITATION_DistributionFitting.cff`, `CITATION_LHSCorrelatedSampler.cff`, `RELEASE_NOTES_Distribution-Fitting-v3.2.md` and `RELEASE_NOTES_LHSCorrelated Sampler.md`.
2. **Upload** `README.md` and `CITATION.cff` to the repository root (exactly these names), and `distribution_fitting_example.txt` if it is not there yet.
3. *(Optional, recommended)* **Zenodo DOI:** sign in at zenodo.org with GitHub → *GitHub* settings → switch on `ozguryurdakul/StatisticalTools`. Do this **before** step 8; Zenodo then archives the release and assigns a DOI automatically.
4. Open **Releases → Draft a new release**.
5. **Choose a tag:** type `StatisticalTools-2026.12` → *Create new tag on publish* (target: `main`).
6. **Release title:** `StatisticalTools 2026.12`
7. **Description:** paste everything below the line. **Attach binaries:** `distribution_fitting_GUI.html`, `distribution_fitting_example.txt`, `LHS_CorrelatedSampler.html` and the six PDFs.
8. Click **Publish release**.

---

**StatisticalTools 2026.12** — web-based statistical tools for probabilistic and reliability analysis.

| Tool | Version | Open |
|---|---|---|
| Distribution Fitting Tool | 3.2 | https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html |
| LHS Correlated Sampler | 4.0 | https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html |

Each tool is a single HTML file that runs in a web browser, without installation; no data leave the user's computer.

### Distribution Fitting Tool 3.2
- **Maximum likelihood estimators** for Weibull, Gamma, Gumbel, Fréchet and Log-logistic, following the MATLAB `fitdist` conventions.
- **Goodness-of-fit tests** revised: Kolmogorov–Smirnov and Anderson–Darling p-values by parametric bootstrap; χ² with equal-probability classes and corrected degrees of freedom; Lilliefors test restricted to Normal and LogNormal.
- **Outlier rules** corrected to the MATLAB definitions (quartiles, Grubbs, generalized ESD).
- **Robust numerics**: log-gamma, incomplete gamma for any shape parameter and the normal quantile function accurate in the far tails.
- **Charts and exports**: marker lines at exact positions, PDF drawn on 801 points, export of all tabs at three times screen resolution.
- **Decimal comma** accepted, stricter input validation, offline operation (charts need the internet) and a layout for narrow screens.
- **Help panel** with links to the documentation; **Related Tools** link to the LHS Correlated Sampler.

### LHS Correlated Sampler 4.0
- **Sample bounds** with three options: A — no bounds (default); B — bounds truncate the distribution; C — bounds with the requested mean and standard deviation preserved for the bounded sample.
- **Exact Latin Hypercube marginals**: the correlation is imposed by rank pairing and simulated annealing that only reorder values within each variable.
- **Goodness-of-fit tests** revised: Anderson–Darling p-value for the fully specified case, recalibrated Lilliefors-type test.
- **Robust numerics**: log-gamma, incomplete gamma, normal and gamma quantile functions accurate in the far tails; exact conversions from mean/std down to CV 0.1 %.
- **Stricter input validation** with clear error messages; exports always from the last completed run; status bar at the top.
- **Help panel** with links to the User Guide and the Technical Documentation.

### Common to both tools
- Released under the **MIT License**, © 2026 University of Pardubice.
- **Documentation** for each tool: User Guide, Technical Documentation and Verification Report (benchmarks, reference solutions, tolerances).

### Documentation
| Tool | User Guide | Technical Documentation | Verification Report |
|---|---|---|---|
| Distribution Fitting Tool 3.2 | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/distribution_fitting_GUI_User_Guide.pdf) | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/distribution_fitting_GUI_Technical_Documentation.pdf) | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/distribution_fitting_GUI_Verification_Report.pdf) |
| LHS Correlated Sampler 4.0 | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/LHS_CorrelatedSampler_User_Guide.pdf) | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/LHS_CorrelatedSampler_Technical_Documentation.pdf) | [PDF](https://github.com/ozguryurdakul/StatisticalTools/blob/main/LHS_CorrelatedSampler_Verification_Report.pdf) |

### Assets
- `distribution_fitting_GUI.html`, `distribution_fitting_example.txt`
- `LHS_CorrelatedSampler.html`
- the User Guide, Technical Documentation and Verification Report of each tool (six PDFs)

### How to cite
**Collection:** Yurdakul, Özgür (2026). *StatisticalTools: Web-based statistical tools for probabilistic and reliability analysis* (release 2026.12). Faculty of Transport Engineering, University of Pardubice. https://github.com/ozguryurdakul/StatisticalTools

**Single tools:**
- Yurdakul, Özgür (2026). *Distribution Fitting Tool: A web-based statistical distribution fitting application* (version 3.2). Faculty of Transport Engineering, University of Pardubice. https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html
- Yurdakul, Özgür (2026). *LHS_CorrelatedSampler: A web-based Latin Hypercube Sampling tool with correlation control* (version 4.0). Faculty of Transport Engineering, University of Pardubice. https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html

### Acknowledgement
Developed within the framework of a project co-financed from the state budget by the Technology Agency of the Czech Republic under the SIGMA Programme within the M.ERA-NET Cofund, project No. TQ05000005.
