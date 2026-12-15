# GitHub Release — how to publish

1. Upload `CITATION_DistributionFitting.cff` to the repository root (Add file → Upload files → Commit).
2. Open **Releases → Draft a new release**.
3. **Choose a tag:** type `Distribution-Fitting-v3.2` → *Create new tag on publish* (target: `main`).
4. **Release title:** `Distribution Fitting Tool v3.2`
5. **Description:** paste everything below the line.
6. **Attach binaries:** drag in `distribution_fitting_GUI.html`, `distribution_fitting_GUI_User_Guide.pdf`, `distribution_fitting_GUI_Technical_Documentation.pdf`.
7. Click **Publish release**.

---

**Distribution Fitting Tool v3.2** — web-based fitting of statistical distributions to measured data, with outlier detection, goodness-of-fit testing and inverse probability (fractile) calculation.

▶ **Open the tool:** https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html

### What's new in v3.2
- **Maximum likelihood estimators** for Weibull, Gamma, Gumbel, Fréchet and Log-logistic, following the MATLAB `fitdist` conventions.
- **Goodness-of-fit tests** revised: Kolmogorov–Smirnov and Anderson–Darling p-values by parametric bootstrap; χ² with equal-probability classes and corrected degrees of freedom; Lilliefors test restricted to Normal and LogNormal.
- **Outlier rules** corrected to the MATLAB definitions (quartiles, Grubbs, generalized ESD).
- **Robust numerics**: log-gamma, incomplete gamma for any shape parameter and the normal quantile function accurate in the far tails.
- **Charts and exports**: marker lines at exact positions, PDF drawn on 801 points, export of all tabs at three times screen resolution.
- **Decimal comma** accepted, stricter input validation, offline operation (charts need the internet) and a layout for narrow screens.
- **Help panel** with links to the User Guide and the Technical Documentation; **Related Tools** link to the LHS Correlated Sampler.
- Released under the **MIT License**, © 2026 University of Pardubice; project number in the acknowledgement.

### Documentation
- [User Guide (PDF)](https://github.com/ozguryurdakul/StatisticalTools/blob/main/distribution_fitting_GUI_User_Guide.pdf)
- [Technical Documentation (PDF)](https://github.com/ozguryurdakul/StatisticalTools/blob/main/distribution_fitting_GUI_Technical_Documentation.pdf)

### Assets
- `distribution_fitting_GUI.html` — the application (single self-contained file; open in a web browser)
- `distribution_fitting_GUI_User_Guide.pdf`
- `distribution_fitting_GUI_Technical_Documentation.pdf`

### How to cite
Yurdakul, Özgür (2026). *Distribution Fitting Tool: A web-based statistical distribution fitting application* (version 3.2). Faculty of Transport Engineering, University of Pardubice. https://ozguryurdakul.github.io/StatisticalTools/distribution_fitting_GUI.html

### Acknowledgement
Developed within the framework of a project co-financed from the state budget by the Technology Agency of the Czech Republic under the SIGMA Programme within the M.ERA-NET Cofund, project No. TQ05000005.
