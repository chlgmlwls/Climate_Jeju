<img width="1199" height="784" alt="journal pcbi 1012903 g002" src="https://github.com/user-attachments/assets/748a5444-6757-462f-b88a-6340f70bb5f8" />
# The impact of climate change on ecology of tick associated with tick-borne diseases

MATLAB code and data for:

> **Heejin Choi, Chang Hyeong Lee.** The impact of climate change on ecology of tick associated with tick-borne diseases. *PLoS Computational Biology* 21(4): e1012903 (2025).
> https://doi.org/10.1371/journal.pcbi.1012903 <!-- DOI 확인 필요 -->

## Overview

This repository models the population dynamics of *Haemaphysalis longicornis* (the Asian longhorned tick), the main vector of severe fever with thrombocytopenia syndrome (SFTS), on Jeju Island, Korea. It then projects how climate change and tick control measures affect tick abundance, SFTS incidence, and the related economic burden.

- **Stage-structured ODE model** of the tick life cycle (egg, larva, nymph, adult). Development and survival rates depend on temperature and relative humidity.
- **Parameter estimation**: the model is fitted to field tick-surveillance data with nonlinear least squares (`lsqcurvefit`).
- **Climate projections**: tick dynamics are simulated under SSP climate scenarios.
- **Control measures**: the timing and intensity of acaricide application are compared across scenarios.
- **Sensitivity analysis**: identifies the parameters that drive tick abundance.
- **SFTS cases and cost**: a stochastic simulation (1,000 iterations) estimates SFTS patients and medical and productivity costs.
<img width="1199" height="784" alt="journal pcbi 1012903 g002" src="https://github.com/user-attachments/assets/323e42c2-fd2e-48ef-9144-7d041ddaab79" />


## Repository structure

```
code/
  Run1_load_data.m                 # load and convert tick surveillance data
  Run2_plot_Figure1.m              # Figure 1: tick and SFTS data
  Run3_paramter_fitting.m          # fit model parameters to data
  Run4_predict_SSP_scenarios.m     # projections under SSP scenarios
  Run5_sensitivity_analysis.m      # sensitivity analysis
  Run6_predict_cost_with_SFTS.m    # SFTS cases and economic cost
  sub_*.m                          # model equations and helper functions
data/
  Env_Jeju.csv / Env_Jeju.xlsx     # daily temperature and humidity, Jeju 2017-2021
```

## Code and data availability

This repository contains the main scripts and the core model functions. Some helper functions (parameter settings, cost calculation, distribution fitting) and some input data files (tick surveillance data, regional climate and SSP projection files) are **not included** because they cannot be shared publicly. They are available from the authors on reasonable request.

## Workflow

Requirements: MATLAB with the Optimization Toolbox.

The analysis runs through the main scripts in this order (from the `code/` folder):

| Step | Script | Output |
|---|---|---|
| 1 | `Run1_load_data.m` | `data_*.mat` files used by later steps |
| 2 | `Run2_plot_Figure1.m` | Figure 1 |
| 3 | `Run3_paramter_fitting.m` | fitted parameters <Figure 3> |
| 4 | `Run4_predict_SSP_scenarios.m` | climate projections <Figure 5> |
| 5 | `Run5_sensitivity_analysis.m` | sensitivity analysis <Figure 6> |
| 6 | `Run6_predict_cost_with_SFTS.m` | SFTS cases and cost <Figure 9> |

## Data

- **Temperature and relative humidity** (Jeju, 2017-2021): `data/Env_Jeju.csv`, from the Korea Meteorological Administration (KMA) [Open MET Data Portal](https://data.kma.go.kr/cmmn/main.do).
- **SFTS incidence** per 100,000 population: Korea Disease Control and Prevention Agency (KDCA) [Infectious Disease Data Portal](https://dportal.kdca.go.kr/pot/index.do).
- **SSP climate projections**: available on request from the KMA [Climate Information Portal](http://www.climate.go.kr/home/).
- **Tick surveillance data**: not included in this repository (see *Code and data availability*).

## Citation

```bibtex
@article{choi2025tick,
  title   = {The impact of climate change on ecology of tick associated with tick-borne diseases},
  author  = {Choi, Heejin and Lee, Chang Hyeong},
  journal = {PLoS Computational Biology},
  volume  = {21},
  number  = {4},
  pages   = {e1012903},
  year    = {2025}
}
```

## Contact

Heejin Choi (choi1102@umn.edu)
