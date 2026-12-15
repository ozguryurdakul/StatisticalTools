# GitHub Release — how to publish

1. Upload `CITATION.cff` to the repository root (Add file → Upload files → Commit).
2. Open **Releases → Draft a new release**.
3. **Choose a tag:** type `LHS-Sampler-v4.0` → *Create new tag on publish* (target: `main`).
4. **Release title:** `LHS Correlated Sampler v4.0`
5. **Description:** paste everything below the line.
6. **Attach binaries:** drag in `LHS_CorrelatedSampler.html`, `LHS_CorrelatedSampler_User_Guide.pdf`, `LHS_CorrelatedSampler_Technical_Documentation.pdf`.
7. Click **Publish release**.

---

**LHS Correlated Sampler v4.0** — web-based Latin Hypercube Sampling of correlated random variables for probabilistic and reliability analysis.

▶ **Open the tool:** https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html

### What's new in v4.0
- **Sample bounds** with three options: A — no bounds (default); B — bounds truncate the distribution; C — bounds with the requested mean and standard deviation preserved for the bounded sample.
- **Exact Latin Hypercube marginals**: the correlation is imposed by rank pairing and simulated annealing that only reorder values within each variable.
- **Goodness-of-fit tests** revised: Anderson–Darling p-value for the fully specified case, recalibrated Lilliefors-type test.
- **Robust numerics**: log-gamma, incomplete gamma, normal and gamma quantile functions accurate in the far tails; exact conversions from mean/std down to CV 0.1 %.
- **Stricter input validation** with clear error messages; exports always from the last completed run; status bar at the top.
- **Help panel** with links to the User Guide and the Technical Documentation.
- Released under the **MIT License**, © 2026 University of Pardubice.

### Documentation
- [User Guide (PDF)](https://github.com/ozguryurdakul/StatisticalTools/blob/main/LHS_CorrelatedSampler_User_Guide.pdf)
- [Technical Documentation (PDF)](https://github.com/ozguryurdakul/StatisticalTools/blob/main/LHS_CorrelatedSampler_Technical_Documentation.pdf)

### Assets
- `LHS_CorrelatedSampler.html` — the application (single self-contained file; open in a web browser)
- `LHS_CorrelatedSampler_User_Guide.pdf`
- `LHS_CorrelatedSampler_Technical_Documentation.pdf`

### How to cite
Yurdakul, Özgür (2026). *LHS_CorrelatedSampler: A web-based Latin Hypercube Sampling tool with correlation control* (version 4.0). Faculty of Transport Engineering, University of Pardubice. https://ozguryurdakul.github.io/StatisticalTools/LHS_CorrelatedSampler.html

### Acknowledgement
Developed within the framework of a project co-financed from the state budget by the Technology Agency of the Czech Republic under the SIGMA Programme within the M.ERA-NET Cofund, project No. TQ05000005.
