# Robustness audit — Power Plants, Air Pollution, and Health in Colombia

**Date:** September 2026
**Paper:** `Drafts/Env_Dev_Econ/EDE_Air_pollution_Colombia_POrdonez_3_2024.docx`
**Scripts:** `Code/02_analysis/01_main_regressions/101`–`120`
**Result files:** the matching `*_results.csv` / `*.csv` in the same folder

This memo records two workstreams: a reorganization of the code base, and an
econometric audit of the main IV result. The audit is the substantive part, and
its conclusion is negative for the published specification. Everything below is
reported as a distribution over specifications, not as a selected result.

---

## 1. Code reorganization

The pipeline was split into two stages and a master script added.

- `Code/01_data_cleaning/` builds data; `Code/02_analysis/` consumes it.
- `Code/00_run_all.do` sets `$root`/`$datadir`/`$graphdir` and sequences the
  data-cleaning stages (analysis scripts are run individually).
- The pivot point is `01_data_cleaning/05_data_for_analysis.do`, which merges
  the RIPS health panel with pollution and generation/weather panels, builds the
  IHS transforms, per-capita rates, ENSO flag and time trends, and saves
  **`Data/10. Rips/data_for_analysis_9_18.dta`**. Every analysis script loads
  that file. Re-run `05` after any upstream change.
- Superseded and exploratory scripts moved to `Code/_archive/` with reasons
  recorded in `Code/README.md`.

Two things worth remembering:

- **~46 `.do` files still live under `Data/`** and are a real part of the
  pipeline (e.g. `Data/2. Data for pp since 2000/DO_gen_rivers_panel_data_merge.do`
  builds the plant panel; `Data/22. Heat _rate_pp/1. DO_heatrate_graph.do`
  produces Table 1). Grep `Data/**/*.do` when tracing a variable.
- **Tables 6, 12 and 13 have no producing script** anywhere. Cost per patient,
  the tax-incentive cost-benefit and sick days appear to have been done by hand,
  probably in `Drafts/Tables and Graphs/Tables_3_2024.xlsx`.

---

## 2. Data-construction problems found

Neither existing capacity measure is a clean fuel-specific exposure weight.

**`perc_cap_kw_*`** (used to build the published instrument). Derived from XM's
daily *Capacidad Efectiva Neta*, split by each plant's declared `default_fuel`.
Municipality-level shares are highly time-varying — within/between SD 0.73 for
gas, 0.27 for coal — with discrete ±1 jumps, even though plant-level capacity is
nearly static.

- The `fillin` in the capacity append was tested directly as the cause and
  **ruled out**: rebuilding the shares without fillin rows reproduces them
  bit-for-bit (correlation 1.0000, identical regression output). Zeros cancel in
  a ratio; fillin distorts levels only. *(script 107)*
- The volatility instead traces to **plants re-declaring their default fuel**.
  9 of 265 plants ever switch bucket, and switches are ~3× more likely in the
  driest flow quartile. Exposed municipalities have within/between 2.020 vs
  0.420. *(script 108)*

**`fixcapgw_*`** (`Data/2. Data for pp since 2000/DO_gen_rivers_panel_data_merge.do`,
~line 544). Assigns each plant's **entire** capacity to **every** fuel it ever
generated with. 26% of plants are counted at full capacity in two buckets and the
components sum to 1.28× the total. It is an "ever used this fuel" indicator, not
a split. Do not treat it as fuel-specific capacity.

**`perc_cap_water_*` is not hydro exposure.** It is `avail_vol_kwh/capacity_kwh`
— a regional reservoir fill level. Its standard deviation across municipalities
is exactly 0, so any design built on it has no cross-sectional variation.

A clean alternative was built in
`01_data_cleaning/03_power_plant_capacity/2_DO_clean_fuel_capacity_weights.do`:
drop `_fillin==1`, take median capacity per plant, allocate fuels proportionally.

---

## 3. What the 2SLS audit established

First-stage F is 18–41 throughout. **None of the findings below is a weak-instrument
artifact.**

### 3.1 Specification curve (scripts 101–102)

Across 90 specifications varying instrument set, controls, FE and sample:

| Outcome | Positive | Significant |
|---|---|---|
| Respiratory | 90/90 | 61–72% |
| Mental | 70% | 22% |
| Cardiovascular | — | essentially never |

### 3.2 The result depends on the fixed-effects structure (scripts 103, 113)

- Published FE: strong.
- `i.muni_id2 i.month#i.dep i.year#i.region`: weaker.
- Union `i.muni_id2 i.month#i.dep i.year#i.dep`: goes to zero.

Applying Adhvaryu et al. (JDE 2023) FE (`i.muni_id2 i.monyr i.dep#i.year`) is
**not** an informative test — date FE absorb the national river-flow series the
instrument's shift comes from, dropping F to ~5–7. *(script 104)*

### 3.3 The result depends on time variation in the capacity shares (scripts 105–106)

Rebuilding the instrument on time-invariant fuel shares drives **all 24 estimates
to insignificance — with *smaller* standard errors and equal first-stage
strength**. The result therefore rides on exactly the share volatility that
§2 traces to endogenous fuel re-declaration.

### 3.4 The instrument fails overidentification (scripts 109–110)

- Published specification: **Hansen J p = 0.0005** (df = 5).
- Minimal gas+coal pair: **p = 0.0002** (df = 1).
- Component just-identified estimates **contradict each other**:
  gas × flow = **+3.74**, coal × flow = **−2.51**.
- Effective number of shocks = 1/HHI = **1.80**, so the Borusyak–Hull–Jaravel
  route (which needs many quasi-random shocks) is unavailable. Identification
  must rest on share exogeneity in the Goldsmith-Pinkham–Sorkin–Swift sense —
  which §2 undermines.

### 3.5 Department linear trends are not defensible as specified (script 115)

Jointly significant (first-stage F = 283), but:

- the linear form is rejected — quadratic trends give F = 17.22, p < 0.0001;
- they are exactly collinear with `month#dep + year#dep`;
- the estimate declines monotonically as the trend is enriched:
  **1.77 → 1.02 → 0.57 → 0.28**.

### 3.6 The best candidate specification (scripts 112–114)

Clean total thermal capacity within 50 km, time-invariant, in GW, interacted with
contemporaneous and lagged national river flow:

```stata
drop if _fillin==1
collapse (median) cap_kw_stable=effect_cap_kw, by(pp)   // thermal only
keep if pp_dist<=50 ; collapse (sum) cl_tot=cap_kw_stable, by(muni_id)
ivreghdfe <outcome> $xvars (ihspm10 = c.cl_tot#c.sms_tot c.cl_tot#c.l1_sms_tot) ///
    if es==1, a(i.muni_id2 i.month#i.dep i.year#i.dep) cluster(muni_id2)
```

It passed instrument strength, Hansen J and the FE grid — but only while the
overidentification burden was df = 1. Raised to df ≥ 3, the estimate **flips
negative**. It was over-endorsed before the placebo was ever run (see §4).

---

## 4. The decisive test: Poisson and the placebos (scripts 116–120)

### Why Poisson

The published outcome is IHS(patients per 100,000). IHS is sensitive to scaling
when zeros are present and its elasticity reading is fragile (Chen & Roth 2023;
Mullahy & Norton 2024). Zeros are common in exactly the outcomes that matter:
appendicitis 33.6%, mental 6.3%. Poisson PML takes counts directly with
`exposure(totpop)`, needs no transformation, and its coefficients are
semi-elasticities by construction. IV is done by Wooldridge control function
(linear first stage, residual entered in the Poisson); SEs bootstrapped, 200
replications, clustered on municipality.

### Results — candidate instrument, full FE grid, 200 bootstrap reps

| FE set | KP F | Hansen J | Respiratory | Mental | Cardiac | **Appendicitis** | Trauma |
|---|---|---|---|---|---|---|---|
| G1 muni+month+year | 18.8 | 0.013 ✗ | −0.328 (0.279) | −0.390 (0.280) | −0.283 (0.184) | **0.783 (0.337) p=.020** | 0.354 (0.282) |
| **G2 PUBLISHED** | 37.6 | 0.488 ✓ | 0.666 (0.480) p=.166 | −0.052 (0.468) | 0.291 (0.437) | **1.059 (0.489) p=.030** | 0.626 (0.614) |
| G3 +year#dep | 20.5 | 0.015 ✗ | −0.434 (0.326) | −0.363 (0.370) | −0.313 (0.211) | −0.099 (0.247) | 0.403 (0.332) |
| G4 month#dep+year#dep | 36.2 | 0.806 ✓ | 0.627 (0.435) | −0.004 (0.405) | 0.328 (0.412) | **0.877 (0.380) p=.021** | 0.615 (0.572) |
| G5 month#reg+year#reg | 22.4 | 0.062 ~ | −0.303 (0.411) | **−1.232 (0.474) p=.009** | −0.029 (0.439) | 0.486 (0.574) | 0.478 (0.842) |
| G6 month#dep+year#reg | 37.5 | 0.199 ✓ | 0.668 (0.497) | −0.159 (0.480) | 0.313 (0.460) | **0.961 (0.426) p=.024** | 0.658 (0.605) |

**18 treatment estimates: exactly one is significant, and it is negative**
(G5 mental, −1.232). Respiratory is never significant; its smallest p-value is
0.149.

**12 bootstrapped placebo estimates: four are significant, all positive, all
appendicitis** — in G1, G2, G4 and G6.

### The comparison that matters

Under the paper's **own published fixed effects**, with F = 37.6 and Hansen J
passing at p = 0.49:

- Respiratory: **0.666, p = 0.166** — not significant
- Appendicitis placebo: **1.059, p = 0.030** — significant, and 1.6× larger

Appendicitis is the paper's own placebo (Table 7 reports 0.120, insignificant).

### Three artifact explanations, checked and ruled out

1. **Sample size.** Appendicitis has 33.6% zeros, so `ppmlhdfe` might drop
   separated observations. It does not: 16,878–16,897 observations vs
   16,901–16,903 for respiratory — about 20 observations' difference.
2. **Instrument strength.** F = 18.8–37.6 across the grid; the partial F on the
   two excluded instruments equals the KP F exactly in every case.
3. **The endogeneity test fires on the wrong outcome.** The control-function
   term is significant for appendicitis at p = 0.001 (G1), 0.002 (G2), 0.002
   (G4), 0.001 (G6). For respiratory it never falls below p = 0.098. The
   specification detects "endogeneity of PM10" precisely where pollution should
   have no role.

A fourth signal: **skin conditions (c12)** give IV coefficients of 1.059 (G2),
1.027 (G4), 0.983 (G6) — as large as anything estimated for a treatment outcome
— and **trauma (c19)** is positive in all six FE sets.

### Poisson does not create the problem

Under G2, 2SLS on the IHS outcome already gives appendicitis 1.584 against
respiratory 1.459, and appendicitis *services* 2.358. Poisson removes the IHS
transformation; once it is gone the treatment estimates lose significance while
the placebo keeps it. The no-IV Poisson estimates are all between −0.12 and
+0.14, so the entire result is generated at the IV step.

---

## 5. Bottom line

Across six fixed-effect structures, with a strong first stage throughout, the
instrument moves appendicitis, skin and trauma admissions along with respiratory
ones. That is the signature of a general health-service-utilization channel, or
of a confounder correlated with river flows — not of particulate exposure.

Combined with §3.4 (Hansen J rejected, components of opposite sign) and §3.3
(the result requires share variation that §2 traces to endogenous fuel
re-declaration), the published identification strategy does not survive.

**Open question.** Whether any part of the share time variation is legitimate
identifying variation rather than an endogenous dispatch response. Nothing tested
so far separates the two.

---

## 6. Corrections made during this audit

Recorded because several proposed mechanisms turned out to be wrong on closer
testing, and the corrections mattered more than the initial claims.

| Claim | Status |
|---|---|
| Within-department variance shares 46/87/53% | **Wrong.** ANOVA run on the muni×month panel conflated over-time with cross-municipality variation. Correct: gas 73.5%, coal 83.9%, diesel 77.9% between-department. |
| "68% of plants switch fuel buckets" | **Wrong.** Counted `fillin` zeros as real switches. Correct: 9 of 265 plants. |
| `fillin` causes the share volatility | **Wrong.** Shares rebuild bit-for-bit without fillin rows (corr 1.0000). |
| `perc_cap_water_*` measures hydro exposure | **Wrong.** It is a regional reservoir fill level; SD across municipalities is exactly 0. |
| The 50 km candidate is "the best result" | **Over-endorsed.** Endorsed before running the df test that undercut it, and before running the placebo at all. |
| Script 118 bootstrap SEs | **Bug.** The program never set `e(sample)`, so bootstrap resampled all 586 municipalities / 70,320 obs instead of 245 / 17,013. Fixed in script 119; the G4 placebo SE moved 0.329 → 0.380. |

Methodological lesson: trace variable construction before reading a variable
name as a description, and verify a mechanism empirically before building an
argument on it.

---

## 7. Script index

| Script | Purpose | Output |
|---|---|---|
| 101–102 | 2SLS specification curve (90 specs) + summary | `spec_curve*.csv` |
| 103 | FE union test | `fe_union*.csv` |
| 104 | Region FE and Adhvaryu et al. FE | `region_adhvaryu*.csv` |
| 105 | Fixed-capacity instrument | `fixed_capacity*.csv` |
| 106 | Clean fuel-weight instrument | `clean_weight*.csv` |
| 107 | `fillin`-only test | — |
| 108 | Fuel-switching endogeneity | — |
| 109 | Shift-share diagnostics, regional IVs | — |
| 110 | Hansen J and `perc_cap_water` check | — |
| 111 | `fixcap_gw` instrument family | — |
| 112 | Clean capacity by buffer radius | — |
| 113 | Candidate FE stress test (2SLS) | `candidate_fe_stress.csv` |
| 114 | Candidate overid burden (df 1→7) | `candidate_overid_burden.csv` |
| 115 | Department linear trends | `dept_trends_tests.csv` |
| 116 | IV Poisson, candidate spec | `iv_poisson_results.csv` |
| 117 | IV Poisson, all 12 outcomes | `iv_poisson_all.csv` |
| 118 | IV Poisson bootstrap + placebo (superseded by 119) | `iv_poisson_boot.csv` |
| **119** | **Poisson FE stress test, 200-rep bootstrap, placebos** | `poisson_fe_stress_G*.csv`, `poisson_fe_boot_G*.csv` |
| **120** | **Combines the six FE sets** | `poisson_fe_stress_ALL.csv`, `poisson_fe_boot_ALL.csv` |

Script 119 takes the FE set as an argument so the six run as parallel batch jobs:

```
"C:\Program Files\StataNow19\StataMP-64.exe" /e do run_G4.do
    # where run_G4.do contains:  do ".../119 DO_poisson_fe_stress.do" G4 200
```

Six jobs in parallel take ~2.5 hours; G2 is slowest because `c.tmy#i.dep`
absorbs 33 department-specific slopes.

### Known manual step

`100_2 DO_blocked_by_mountains.do` exports a municipality list, expects a human
to compute mountain-blocking in GIS software, and reads back
`munis_in_estimation_sample_blocked.csv`. It cannot run unattended.

---

## 8. Satellite PM2.5 test (September 2026, scripts 121–122)

**Motivation.** Every result above is confined to the 245 municipalities within
30 km of a PM10 monitor and with ≥10 monitor-days in the month (`es==1`,
17,013 muni-months). The dataset itself is already the *power-plant-within-100 km*
sample: 586 municipalities × 120 months = 70,320 obs, balanced. So the monitor
requirement, not the plant buffer, is what costs the paper 341 municipalities.
Satellite PM2.5 is observed everywhere, which lets the design run on the full
586 without a monitor.

**Data.** WashU SatPM2.5 **V6.GL.03**, CNN-derived monthly means, 0.01°, South
America subset (1998–2024; 2009–2018 downloaded). Aggregated to municipality ×
month, area-weighted and WorldPop-population-weighted, by
`01_data_cleaning/06_satellite_pm25/01_satpm25_muni_month_panel.R`; merged by
`02_merge_satpm25_into_analysis.do` into
`Data/10. Rips/data_for_analysis_satpm25_9_18.dta`. National aggregates
reproduce WashU's own published Colombia geographic means to 0.03 µg/m³
(corr 1.000), so the aggregation is not in question.

**Grid.** Script `121`: 5 instrument sets × 6 FE structures × 2 functional forms
(IHS and levels) × 8 outcomes on the full 586-muni sample (480 regressions),
plus the same on the published `es` sample with the published instrument
(96 regressions). `c.tdayspoll` and `c.pollmotemp##c.pollmotemp` are dropped
from `$xvars` — both are monitor-derived and indefensible once exposure is
satellite-based. Results in `satpm25_spec_grid.csv`, summary in
`satpm25_grid_summary.csv`. 576 rows, no failed estimations.

### 8.1 The first stage gets much *stronger*

Median Kleibergen-Paap rk Wald F is **141–155** on the full sample and **58–68**
on the published sample, against 18–41 for monitor PM10. 570 of 576
specifications clear F ≥ 10; the only exceptions are the "lag only" instrument
set under `G5` (F = 7.8). Since the sample-restricted figure is still ~60, this
is mostly the *measure*, not the sample: satellite PM2.5 carries far less
classical measurement error than a muni-level average of nearby monitors, and
attenuation in the first stage falls accordingly.

**Weak instruments were never the problem, and this settles it.**

### 8.2 Overidentification still fails

Only **91 of 576** specifications (15.8%) pass Hansen J at p > 0.05; 180 pass at
p > 0.01. Under the published FE (`G2`) and instrument set on the full sample,
Hansen p for the treatment outcomes runs **1.4e-13 to 8.8e-08**. The published
2SLS figure was p = 0.0005; swapping in a cleaner pollution measure makes the
overidentification rejection *worse*, not better.

So the failure is a property of the instrument set — the gas and coal components
disagreeing — not of PM10 measurement error. Passes are concentrated where the
structural effect is absent: cardiovascular and appendicitis outcomes, the
"contemp only" and "lag only" (2-instrument) sets, and the levels form.

### 8.3 The placebo fails again, and harder

| sample | form | treatment sig. at 5% | appendicitis placebo sig. at 5% |
|---|---|---|---|
| full (586) | IHS | 23.3% (of 180) | **48.3%** (of 60) |
| full (586) | levels | 56.7% | 45.0% |
| published (245) | IHS | 13.9% | 8.3% |
| published (245) | levels | 47.2% | 8.3% |

On the full sample the placebo is significant in roughly *half* of all
specifications — where 5% is the null expectation. Under the published
specification exactly (`G2`, full instrument set, full sample, IHS) the pattern
is the one already seen in the Poisson work:

- respiratory `c10_numpat` = 0.239 (SE 0.163, **p = 0.143**)
- appendicitis `c11a_numpat` = −0.509 (SE 0.194, **p = 0.0085**)

Among the 88 specifications that clear **both** diagnostics (F ≥ 10 and Hansen
p > 0.05), 24 of 57 placebo estimates are significant (42%) against 17 of 31
treatment estimates (55%). A placebo significant 42% of the time is an eightfold
excess over nominal size.

### 8.4 The treatment results do not replicate, and flip with the sample

- **Respiratory.** Full sample, IHS: 88% positive but only 27% significant
  (median 0.34). On the **published** sample the sign reverses — 17% positive,
  8% significant, median −0.21; under `G2` it is −0.021 (p = 0.945). The
  positive respiratory finding therefore appears *only* once the 341 unmonitored
  municipalities are added, and those are systematically cleaner (13.61 vs
  14.72 µg/m³). It is not a case of the paper's result surviving with more power.
- **Mental.** Decisively the wrong sign: 0% positive in levels on either sample,
  significant in 75% (full) and 92% (published) of specifications
  (e.g. `c5_numpat` = −11.40, p = 3.5e-06).
- **Cardiovascular.** 5% positive in levels, 62% significant — significantly
  negative, median −43.7.

### 8.5 Functional form is not innocuous

IHS and levels agree on the *sign* of the coefficient in only **59.7%** of
matched specifications (172 of 288) — near coin-flip, and no better for any
single outcome (respiratory 65%, appendicitis 56%). Widening the sample flips
the sign in **48 of 96** like-for-like comparisons (67% of IHS pairs). Levels
specifications also produce magnitudes that cannot be taken literally
(respiratory services −391 to +75 per µg/m³).

### 8.6 What this adds

The satellite test removes the two most plausible benign explanations for the
audit's negative findings. It is not weak instruments (F ≈ 150). It is not PM10
measurement error or sparse monitor coverage (a cleaner, complete,
independently-validated exposure measure makes overidentification and the
placebo *worse*). What remains is the instrument itself: with the placebo
significant as often as the treatment and Hansen J rejecting at 1e-8, the
exclusion restriction is the binding problem, consistent with §2's finding that
the capacity shares move through endogenous fuel re-declaration.

---

## 9. Satellite PM2.5 with the 50 km capacity buffer (script 123)

Script `121` used the published instrument, whose capacity shares are built on
plants within **100 km** of the municipality centroid (`perc_cap_kw_*`, the `b4`
band). Script `123` re-runs the identical grid on the **50 km** band
(`b2_perc_cap_kw_*`, already in the data from
`1_DO_muni_join_weather_pp.do` lines 201–217; note the project spells the coal
share `b2_perc_cap_kw_coak`). 960 regressions, no failures.

Only **248 of 586 municipalities have any plant within 50 km**, so two readings
were estimated:

- **natural** — shares as they stand: 248 munis, 27,368 obs.
- **zerofill** — shares set to 0 where capacity data exist but no plant is within
  50 km: 586 munis, 67,140 obs, but **338 municipalities carry an identically
  zero instrument** and contribute no identifying variation.

### 9.1 The tradeoff: first stage down, overidentification up

| instrument | median KP F | share F≥10 | median Hansen p | share Hansen p>0.05 |
|---|---|---|---|---|
| 100 km (script 121) | 148.1 | 98% | 0.0003 | 13.5% |
| 50 km natural (248) | 44.2 | 88% | 0.0092 | 28.8% |
| 50 km zerofill (586) | 35.2 | 80% | 0.311 | **75.2%** |

The "contemp only" instrument set becomes unusable at 50 km: median F = 9.2
(natural) and 3.3 (zerofill, **0%** clear F ≥ 10).

### 9.2 The zerofill improvement is only lost power — the natural one is real

Median SE on the PM coefficient (IHS, respiratory) rises from 0.226 at 100 km to
0.499 natural (2.2×) and 0.917 zerofill (4.1×). The diagnostic that separates a
genuine improvement from a power loss is what happens to treatment and placebo
*t*-statistics:

| instrument | median \|t\| treatment | median \|t\| placebo | treat:placebo sig. ratio |
|---|---|---|---|
| 100 km, IHS | 1.28 | 1.81 | 0.5 |
| 50 km natural, IHS | **1.50** | **0.94** | **3.0** |
| 50 km zerofill, IHS | 0.76 | 1.05 | 0.9 |

**zerofill** pushes both toward zero — Hansen J stops rejecting because the test
has no power, and nothing is significant. It is uninformative; do not read its
75% pass rate as validation.

**natural** moves them in *opposite* directions: the treatment signal
strengthens while the placebo goes quiet. That cannot be explained by lost
precision, and it is the first result in this audit that looks like a working
design.

### 9.3 The placebo finally behaves

| instrument | form | treatment sig@5% | placebo sig@5% |
|---|---|---|---|
| 100 km | IHS | 23.3% | **48.3%** |
| 100 km | levels | 56.7% | 45.0% |
| 50 km natural | IHS | 25.0% | **8.3%** |
| 50 km natural | levels | 41.1% | **0.0%** |

Among specifications clearing **both** diagnostics, the natural 50 km instrument
gives a placebo significance rate of **3/48 = 6.2%** — nominal size — against
**22/67 = 32.8%** for the treatment outcomes. At 100 km the placebo *beat* the
treatment (42% vs 55% with no separation in rate ratio).

### 9.4 Published FE (G2) + published instrument set, 50 km natural, IHS

| outcome | coef | SE | p | KP F | Hansen p |
|---|---|---|---|---|---|
| respiratory services | **1.040** | 0.345 | **0.0026** | 61.8 | 9.4e-05 |
| respiratory patients | **0.831** | 0.314 | **0.0082** | 61.8 | 8.7e-05 |
| cardiovascular services | **0.960** | 0.324 | **0.0031** | 61.8 | **0.069** ✓ |
| cardiovascular patients | 0.625 | 0.337 | 0.063 | 61.8 | **0.062** ✓ |
| mental patients | 0.741 | 0.391 | 0.058 | 61.8 | 1.2e-05 |
| appendicitis services (placebo) | −0.135 | 0.387 | 0.727 | 61.8 | 3.1e-03 |
| appendicitis patients (placebo) | −0.293 | 0.310 | 0.344 | 61.8 | 9.4e-03 |

Respiratory is positive, larger than the published PM10 estimate, significant at
1%, with a strong first stage and a null placebo. **But it still fails
overidentification at p ≈ 1e-04.** Cardiovascular is the only outcome that both
passes Hansen J and is significant.

### 9.5 What the 50 km buffer does not fix, and what it costs

- **Overidentification still fails for respiratory** — the headline outcome —
  under the published FE, so the gas/coal sign conflict of §3 survives.
- **The share volatility is unchanged.** Within-municipality SD of the gas share
  is 0.222 at 50 km against 0.220 at 100 km. The tighter radius does *not*
  mitigate the endogenous fuel re-declaration of §2; the improved placebo
  behaviour has some other source.
- **Half the signs flip.** 240 of 480 like-for-like comparisons (same IV set, FE,
  form, outcome) change sign between the 50 km and 100 km instruments — 37% in
  IHS, 63% in levels. The estimates are not robust to the exposure radius.
- **The sample is not the published one.** The 248 municipalities overlap the
  published 245 in only **141** cases: 107 have a plant within 50 km but no
  monitor within 30 km (newly usable only because of the satellite measure),
  while 104 published-sample municipalities have no plant within 50 km and drop
  out. So this is a genuinely different 248, 43% of it unavailable to the paper.

### 9.6 Reading

The 50 km instrument is the most favourable configuration found anywhere in this
audit: strong first stage, a placebo at nominal size, and a respiratory estimate
larger and better identified than the published one, on a sample that is 43%
newly usable. Two things keep it short of a clean result — respiratory still
fails Hansen J, and half the coefficients flip sign when the radius changes. The
radius is not a nuisance parameter here; it is doing real work, and no argument
in the paper pins it down.

Output: `satpm25_spec_grid_50km.csv`, `satpm25_grid_summary_50km.csv`.

---

## 10. Fixed-capacity × river-flow instruments at 50 km (script 124)

The instruments in §8–§9 weight river flows by capacity *shares* that move over
time through endogenous fuel re-declaration (§2). A fixed-capacity instrument
removes that channel by construction: the weight is time-invariant, so all
instrument time variation comes from the flow series. Script `124` runs the grid
on four fixed-capacity measures at 50 km against satellite PM2.5, on the 248
municipalities with non-zero capacity inside the buffer (27,368 obs). 1,728
regressions, no failures.

| code | measure | construction |
|---|---|---|
| `fx` | `b2_fixcapgw_gas/_coal/_diesel` | the existing buckets. **Double-count**: components sum to a mean 1.276× the total (90th pct 2.00×). Also *not* strictly fixed — within-muni SD 0.023–0.053. |
| `cl` | clean fuel split, GW levels | rebuilt by the method of script `112`: fillin dropped, one median capacity per plant, split in proportion to months each fuel was the declared default. Verified: components sum to exactly 1.0, within-muni SD ≈ 1e-16. |
| `sh` | the `cl` shares (`cl_fuel/cl_tot`) | direct analogue of the published `perc_cap_kw_*` form |
| `tot` | `b2_fixcap_gw` | total capacity, no fuel split — no double counting and no re-declaration, because there are no buckets |

### 10.1 Fixing the weights largely repairs overidentification

| instrument | median KP F | share F≥10 | share Hansen p>0.05 |
|---|---|---|---|
| 100 km time-varying shares (§8) | 148.1 | 98% | 13.5% |
| 50 km time-varying shares (§9) | 44.2 | 88% | 28.8% |
| **50 km fixed, `fx`** | 18.8 | 90% | **62%** |
| **50 km fixed, `cl`** | 16.7 | 72% | **66%** |
| 50 km fixed, `sh` | 77.2 | 87% | 45% |
| 50 km fixed, `tot` | 30.0 | 72% | **77%** (df 1) |

This is direct support for §2's diagnosis. The overidentification failure that
survived every other manipulation — including the switch to a cleaner pollution
measure — largely disappears once the capacity weights stop moving. The cost is
first-stage strength: median F falls from 148 to 14–31 for the fuel-split
measures. Still usable, and far above the F = 4.77 that made script `112`'s
25 km design uninformative.

### 10.2 `cl` is the only well-behaved configuration found in this audit

Significance rates at 5%, treatment outcomes vs the appendicitis placebo:

| measure | form | treatment | placebo |
|---|---|---|---|
| `fx` | IHS | 16.1% | **25.0%** ← placebo wins |
| `fx` | levels | 30.6% | 15.0% |
| **`cl`** | **IHS** | **22.8%** | **8.3%** |
| **`cl`** | **levels** | **39.4%** | **8.3%** |
| `sh` | IHS | 7.2% | **81.7%** ← catastrophic |
| `sh` | levels | 33.3% | 41.7% |
| `tot` | IHS | 7.4% | 19.4% |
| `tot` | levels | 28.7% | 13.9% |

Among specifications clearing **both** diagnostics, `cl` gives a placebo rate of
**7/76 = 9.2%** — nominal — against **41/153 = 26.8%** for treatment outcomes.
No other measure separates them: `fx` is 23.3% vs 25.7%, `tot` 23.8% vs 22.6%,
and `sh` is inverted at 71.8% vs 12.9%.

Under the published FE (`G2`) with the full flow set, `cl` in IHS gives
respiratory services **2.563** (SE 0.696, p = 0.00023) and patients **2.142**
(SE 0.619, p = 0.00054), F = 26.2 — but Hansen p = 0.025/0.018, still failing at
5%, and the services placebo is marginal at 1.387 (p = 0.0498). So even the best
measure is not clean *at the published FE*; it is clean as a distribution across
FE structures.

### 10.3 Why the shares version fails: single-fuel municipalities

`cl` and `sh` are built from *identical* capacity data — `sh` merely divides by
the municipality total — yet the placebo rate goes from 8.3% to 81.7%. The cause
is verifiable:

- **183 of 250 municipalities (73%) have only one fuel** within 50 km, so their
  share is exactly 1.0 for that fuel.
- Those single-fuel municipalities are small: mean capacity **0.216 GW** against
  **0.869 GW** for mixed-fuel ones.
- The share form therefore assigns a *full-strength* flow shock to municipalities
  with negligible thermal capacity, where a 13 MW plant carries the same weight
  as a 900 MW one.

Dropping them removes the spurious placebo entirely:

| shares instrument, `G2`, IHS, appendicitis | coef | SE | p | F | N |
|---|---|---|---|---|---|
| all 248 municipalities | −0.936 | 0.300 | **0.0018** | 80.8 | 27,368 |
| mixed-fuel municipalities only (67) | −0.557 | 0.510 | 0.275 | 25.6 | 7,974 |

**This matters for the paper directly, because the published instrument
`perc_cap_kw_*` is a share of exactly this kind.** Weighting flows by capacity
*levels* rather than shares is not a cosmetic choice; it is the difference
between a placebo at nominal size and a placebo significant four times out of
five. The apparent strength of the shares instrument (median F = 77, the highest
of the four) comes from the same small municipalities that generate its placebo.

### 10.4 Where this leaves the design

Best available configuration: **clean fuel-split fixed capacity in GW levels, at
50 km, on the 248-municipality sample** — Hansen J passes in about two-thirds of
specifications, the placebo sits at nominal size, respiratory is positive in 70%
of specifications and significant in 45% (IHS), and the first stage is adequate
(median F 17, 72% above 10). That is the first configuration in this audit that
is not contradicted by its own diagnostics.

Two things still stand in the way of a clean claim: Hansen J still fails at the
*published* FE specifically, and the first stage is an order of magnitude weaker
than the published instrument's, so the design is now trading strength for
validity rather than having both.

Output: `satpm25_fixcap50_grid.csv`, `satpm25_fixcap50_summary.csv`.

---

## 11. Poisson version of the fixed-capacity 50 km grid (script 125)

Script `125` re-runs script `124` exactly — same four capacity measures, same
instrument sets, same six FE structures, same outcomes, and the **same
`spec_id` numbering** — on a count model instead of a linear one. The two files
join on `spec_id` + `outcome`; verified: all 1,728 rows match and the linear
first-stage F is identical in both, so the comparison is row-for-row.

**Estimator** (as in scripts 116–120):

```stata
reghdfe  <PM> $xvars <ivs>, absorb(FE) residuals(cf_resid)
ppmlhdfe <count> <PM> cf_resid $xvars, absorb(FE) exposure(totpop) cluster(muni_id2)
```

`form` means something narrower here than in `124`: a Poisson takes the raw
count with `exposure(totpop)`, so only the *regressor* switches
(`ihs_satpm25_area` vs `satpm25_area`). The outcome is the count in both.

**Standard errors are naive** — the second step treats `cf_resid` as data.
Bootstrapping 216 specs × 8 outcomes at script `119`'s 200 reps is not feasible
(that took ~2.5 h for one FE set). The bias runs one way, which is enough for
the central conclusion: a coefficient **insignificant on naive SEs is robustly
insignificant**, because correct SEs are larger. Only the significant ones are
in doubt.

### 11.1 The §10.4 result does not survive the count model

`cl` (clean fixed capacity, GW levels), 50 km, full flow set, respiratory, IHS:

| FE | 2SLS coef | 2SLS p | Poisson coef | Poisson p (naive) |
|---|---|---|---|---|
| G1 | −1.100 | 0.20 | 0.509 | 0.31 |
| **G2 (published)** | **2.560** | **0.00023** | **0.165** | **0.78** |
| G3 | −0.317 | 0.62 | 1.360 | 0.0027 |
| G4 | 0.800 | 0.053 | −0.161 | 0.60 |
| G5 | 0.726 | 0.29 | −0.347 | 0.42 |
| G6 | 0.949 | 0.069 | −0.227 | 0.51 |
| G2, patients | **2.140** | **0.00054** | **−0.017** | **0.96** |
| G5, patients | 1.370 | 0.040 | −0.496 | **0.023** ← sign flip, both significant |

At the published FE the estimate that §10.4 rested on — 2.14 to 2.56, p < 0.001
— becomes −0.017 to 0.165 with p of 0.78 and 0.96. All sixteen `cl`/G2
estimates (both forms, all outcomes) are insignificant, p from 0.117 to 0.982,
**on SEs that are too small**. That null is therefore solid.

### 11.2 Where Poisson does find significance, the sign is wrong

Applying a joint screen — F ≥ 10, Hansen J p > 0.05, and neither appendicitis
outcome significant in the same specification — leaves 240 treatment rows, of
which 59 are significant. They are overwhelmingly **negative**: of the 29 `cl`
survivors, the only positive ones are the seven under the "lag only" instrument
at `G2`, which is the weakest set in the grid (F = 13–14). Respiratory,
mental and cardiovascular all come out negative under `G4` and `G5` — more
PM2.5, *fewer* health visits.

A negative causal effect of particulates on respiratory presentations is not
credible. It is the signature of the instrument tracking something else — dry
years raise thermal generation *and* move economic activity and health-seeking
together.

### 11.3 The control function finds little endogeneity to correct

The coefficient on `cf_resid` is a Hausman-style endogeneity test. It is
significant in only 10–31% of specifications (median p 0.20–0.47), and at
`cl`/`G2` specifically p = 0.62–0.87. So at the published FE the data do not
support treating satellite PM2.5 as endogenous in the count model at all, and
the IV correction is adding variance without removing bias.

The instrument-free Poisson is consistent with that: median coefficients of
−0.057 (respiratory), −0.086 (mental), −0.017 (cardiovascular) — small,
negative — with the appendicitis placebo significant in just 8.3% of cells,
i.e. nominal. **Adding the control function makes the placebo worse** (15–32%),
which is the opposite of what a valid instrument does.

### 11.4 2SLS and Poisson disagree on the sign a third of the time

Sign agreement across the 1,728 matched rows is **61.8%**, and for `cl`
treatment outcomes only **53.6%** — a coin flip. The `sh` measure's inverted
placebo (§10.3) reappears: 29–30% placebo significance against 8% for treatment
outcomes.

Since the two estimators use the same data, the same instrument and the same
fixed effects, a coefficient whose sign depends on whether the model is linear
in an IHS-transformed rate or log-linear in a count is not identifying a
parameter of the world.

### 11.5 Revision to §10

§10.4 called clean fixed capacity in GW levels at 50 km "the first configuration
in this audit that is not contradicted by its own diagnostics." That should now
read: it is the best-behaved configuration **under 2SLS**, and it does not
survive a count model. Given that the outcomes are non-negative counts with
2.5–46% zeros and an exposure denominator, the Poisson is the better-specified
model of the two, so where they disagree the Poisson should be preferred.

The honest summary across §8–§11 is that no configuration tested — three
pollution-measure/radius/weighting combinations, four capacity definitions, six
FE structures, five instrument sets, two functional forms and two estimators —
produces a positive, significant, correctly-signed health effect that
simultaneously passes the first-stage, overidentification and placebo screens.

Output: `satpm25_fixcap50_poisson.csv`, `satpm25_fixcap50_poisson_summary.csv`,
`satpm25_fixcap50_poisson_noiv.csv`.

**Outstanding:** the 59 significant survivors of §11.2 rest on naive SEs. A
200-rep clustered bootstrap of just those, following script `119`'s pattern
(program posts `e(sample)`, data cut to the estimation sample first), is the
remaining piece. Since they are nearly all negative, it would sharpen rather
than change the conclusion.

---

## 12. Alternative placebos for the 13 near-miss specifications (script 126)

Of the 624 specifications in §8–§11, exactly **13** satisfy every screen —
respiratory, mental and cardiac all positive and significant, F ≥ 10, Hansen J
p > 0.05 — and fail only because the appendicitis placebo is significant. Two
are 2SLS (`fx` and `cl`, `G2`, IHS, "lag only"); eleven are Poisson, all at
`G3`. Script `126` asks whether appendicitis is the problem or the design is, by
running every other placebo chapter available on those same 13 specifications:

| chapter | mean | zeros | as a placebo |
|---|---|---|---|
| `c11a` appendicitis | 5.4 | 46.1% | standard choice — no plausible particulate pathway |
| `c12` skin | 184.6 | 7.9% | **weak** — dermatological presentations are plausibly pollution-responsive |
| `c19` trauma | 226.9 | 3.4% | no physiological pathway, but tied to economic activity — tests the confound directly |
| `c11` digestive | 803.2 | 1.8% | **contains `c11a`**, so not an independent test |

Note this raises the bar rather than lowering it: a valid design passes all of
them. Picking whichever placebo is insignificant would be selecting on the
result.

### 12.1 No specification survives

**0 of 13** have all eight placebo tests (4 chapters × patients/services)
insignificant. The number of significant placebo tests per specification ranges
from **4 to 8**, with smallest p-values of 1e-3 (2SLS) down to **7e-14**
(Poisson `tot`/`G3`).

Appendicitis is not the odd one out:

| placebo chapter | significant in |
|---|---|
| appendicitis (`c11a`) | **13 of 13** |
| digestive (`c11`) | **13 of 13** |
| skin (`c12`) | 12 of 13 |
| trauma (`c19`) | 10 of 13 |

Even permitting the invalid step of choosing one chapter and ignoring the rest,
only 4 of the 13 could be rescued: `c12` alone saves one specification (2SLS
spec 51), `c19` alone saves three (Poisson 18, 197, 198), and `c11a` or `c11`
alone save none.

### 12.2 Every significant placebo effect is positive

This is the decisive detail. Across all four chapters, **100% of the significant
placebo coefficients are positive** (median 0.24 to 0.97):

| chapter | significant estimates | share positive | median coef |
|---|---|---|---|
| digestive | 26 | **1.000** | 0.968 |
| appendicitis | 23 | **1.000** | 0.606 |
| trauma | 16 | **1.000** | 0.635 |
| skin | 19 | **1.000** | 0.240 |

Satellite PM2.5 appears to raise appendicitis, digestive, skin *and* trauma
presentations simultaneously. There is no mechanism by which particulates cause
appendicitis or road accidents. What the instrument moves is **health service
utilisation across the board**, not respiratory disease. Trauma is the sharpest
version of the point: no physiological pathway from PM2.5, strong link to
economic activity, significant in 10 of 13.

For comparison, on these same 13 specifications only 3 to 5 of the 6 treatment
estimates are positive and significant — the placebos are failing at rates
comparable to, and sometimes exceeding, the outcomes of interest.

### 12.3 Reading

Swapping the placebo does not rescue the design; it makes the diagnosis sharper.
The instrument raises every category of care at once, which is the signature of
a demand or access channel — dry years raise thermal generation *and* move
income, employment and health-seeking together — rather than a dose-response
relationship between particulates and respiratory illness.

Four of the eleven Poisson near-misses (`tot`, specs 197/198/209/210) are
just-identified with a single excluded instrument, so Hansen J has df = 0 and
does not exist. Earlier joint screens counted these as passing overidentification
because the test returned missing; that is a vacuous pass and they should be
treated as untested, not validated.

Output: `alt_placebos_13specs.csv`.

---

## 13. Master grid: levels outcomes, both estimators, forced sample identity (scripts 127–128)

Scripts `127` (four parallel jobs) and `128` (combine + checks) run the design
under a single fixed sample, with outcomes in levels only, across every
instrument family tried in this audit plus a new inverse-distance-weighted one.

**Design.** 8 instrument families × (5 flow combinations for three-component
families, 3 for totals) × 5 FE structures (G1, G3, G4, G5, G6 — **G2 excluded**)
× 2 pollution measures (area- and population-weighted satellite PM2.5) ×
2 samples (raw, winsorized at p1/p99) × 2 estimators × 8 outcomes =
**11,520 cells / 1,440 specifications**. Zero failed to estimate.

**Sample identity (condition 7): PASS.** The panel is cut once, before any
estimation, to the common support where every instrument family, control,
outcome and pollution measure is non-missing: **27,368 muni-months, 248
municipalities**. All 11,520 cells report N = 27,368 — one distinct value across
the entire grid, zero deviations. Winsorizing replaces values without dropping
rows, so raw and winsorized samples are identical in composition.

The cost is real and must be stated: the 50 km families exist for only 248 of
586 municipalities, so forcing identity evaluates the **100 km** families
(`pk100`, `idw100`, `idwtot100`) on the 50 km sample. `pk100` results here are
therefore not comparable to §8, which ran the published instrument on 586.

### 13.1 The new IDW instrument is weak, and that is why it "passes" overid

| family | median KP F | share F≥10 | Hansen df | median Hansen p | share Hansen p>0.05 |
|---|---|---|---|---|---|
| `pk100` perc_cap_kw 100 km (published) | **56.1** | 1.000 | 3 | 0.006 | 0.256 |
| `pk50` perc_cap_kw 50 km | 43.8 | 0.880 | 3 | 0.014 | 0.385 |
| `fx50` fixcapgw buckets | 18.5 | 0.870 | 3 | 0.097 | 0.601 |
| `cl50` clean fixed split, GW | 14.7 | 0.650 | 3 | 0.123 | 0.630 |
| `sh50` clean fixed shares | 65.6 | 0.860 | 3 | 0.016 | 0.406 |
| **`idw100` IDW capacity 100 km (NEW)** | **5.9** | **0.190** | 3 | 0.104 | **0.655** |
| `tot50` total fixed capacity | 31.0 | 0.733 | 1 | 0.148 | 0.637 |
| **`idwtot100` IDW total (NEW)** | 10.3 | 0.533 | 1 | 0.121 | **0.662** |

Inverse-distance weighting dilutes the shift-share badly: `idw100` has a median
first-stage F of **5.9**, and only 19% of its specifications clear F ≥ 10 —
the weakest family in the grid. It also has the **highest** Hansen J pass rate.
That is not validity; it is a test losing power. Confirming that reading, IDW has
the **worst placebo** of any family (30–33% significant against a 5% null) and,
in Poisson, the highest apparent significance rate (`idwtot100`, respiratory:
71.7% significant with median F = 10.3) — the signature of a weak instrument
producing erratic, over-rejecting estimates.

The strength–validity tradeoff now spans the full grid monotonically: the two
published-style share families are strong and reject overid; the fixed-capacity
and IDW families pass overid and are weak. Nothing is both.

### 13.2 The placebo fails everywhere

| estimator | sample | treatment sig@5% | appendicitis sig@5% |
|---|---|---|---|
| 2SLS | raw | 35.4% | 20.8% |
| 2SLS | winsorized | 34.0% | 23.2% |
| Poisson | raw | 31.6% | 25.0% |
| Poisson | winsorized | 20.1% | 13.9% |

Four to five times nominal size in every cell.

### 13.3 Winsorizing matters for Poisson, not for 2SLS

| estimator | sign flips (raw vs winsorized) | sig@5% raw | sig@5% winsorized |
|---|---|---|---|
| Poisson | **1,203 of 2,880 (42%)** | 29.9% | 18.6% |
| 2SLS | 417 of 2,880 (14%) | 31.8% | 31.3% |

Two-fifths of the Poisson estimates change sign when the top and bottom
percentiles are trimmed, and the significance rate falls by a third. The Poisson
results in §11 were therefore substantially driven by extreme counts —
unsurprising given respiratory services reach 449,760 in one muni-month. The
2SLS results are comparatively insensitive.

### 13.4 In levels, the point estimates are mostly negative

2SLS, raw: respiratory 40.8% positive (median **−11.2**), mental 29.6% positive
(median −4.54), cardiac 31.7% positive (median −32.5). Winsorized is similar.
Poisson medians sit near zero (0.008, −0.019, 0.011). Dropping the IHS
transformation removes whatever pushed the earlier respiratory estimates
positive.

### 13.5 Full screen: 0 of 1,440

| screen | 2SLS raw | 2SLS wins | Poisson raw | Poisson wins | total |
|---|---|---|---|---|---|
| 1. respiratory pos+sig | 29 | 67 | 101 | 81 | 278 |
| 2. + mental | 14 | 17 | 27 | 2 | 60 |
| 3. + cardiac | 14 | 16 | 27 | 2 | 59 |
| 4. + appendicitis clean | 13 | 9 | 2 | 2 | 26 |
| 5. + F ≥ 10 | 7 | 6 | 2 | 0 | 15 |
| 6. + Hansen J valid | **0** | **0** | **0** | **0** | **0** |

Of the 15 that reach step 5, **6 are just-identified `idwtot100` specifications
with a single excluded instrument — Hansen J has df = 0 and does not exist**, so
they are untested rather than valid. The remaining 9 reject overidentification
at p between **0.00024 and 0.00797**. The best Hansen p anywhere among the
step-5 survivors is 0.0036 (`pk100`).

### 13.6 Endogeneity is mostly not detected

The Poisson control-function residual is significant in 5–47% of cells depending
on family, with median p between 0.07 and 0.44 — so across most of the grid the
data do not support treating satellite PM2.5 as endogenous in the count model,
and the IV correction is adding variance rather than removing bias.

Output: `satpm25_master_grid.csv` (11,520 cells),
`satpm25_master_grid_summary.csv`, and the four job files
`satpm25_master_{sls,pois}_{raw,wins}.csv`.

---

## 14. IDW at 50 km — extension of §13 to ten instrument families (script 127, `new` subset)

Script `127` gained two families, `idw50` (inverse-distance-weighted clean fuel
capacity within 50 km) and `idwtot50` (its total-capacity counterpart), plus a
third argument selecting a family subset so that `spec_id` keeps incrementing
over the full family list and ids 1–360 stay identical to §13. The new families
occupy ids 361–440. Script `128` appends both tags.

**Grid now 14,080 cells / 1,760 specifications.** Sample identity holds: one
distinct N across the entire grid, **27,368**, zero deviations, zero failures.
IDW-50 derives from the same ≤50 km plant-municipality pairs as the `cl50`
family, which was already in the common support, so adding it cannot change the
sample — verified with an explicit `assert !missing(idw50_*)` after the cut
rather than assumed.

### 14.1 All ten families

| family | median F | share F≥10 | Hansen df | median Hansen p | share pass | treatment sig | placebo sig |
|---|---|---|---|---|---|---|---|
| `pk100` (published) | **56.1** | 1.000 | 3 | 0.006 | 0.256 | 34.0% | 12.2% |
| `pk50` | 43.8 | 0.880 | 3 | 0.014 | 0.385 | 31.4% | 7.8% |
| `fx50` | 18.5 | 0.870 | 3 | 0.097 | 0.601 | 26.6% | 23.5% |
| `cl50` | 14.7 | 0.650 | 3 | 0.123 | 0.630 | 30.8% | 14.5% |
| `sh50` | 65.6 | 0.860 | 3 | 0.016 | 0.406 | 28.5% | 30.0% |
| `tot50` | 31.0 | 0.733 | — | 0.148 | 0.637 | 24.9% | 25.8% |
| `idw100` | 5.9 | 0.190 | 3 | 0.104 | 0.655 | 33.4% | 30.8% |
| `idwtot100` | 10.3 | 0.533 | — | 0.121 | 0.662 | 30.7% | 25.0% |
| **`idw50` (NEW)** | **5.5** | **0.140** | 3 | 0.133 | **0.779** | 27.9% | 28.0% |
| **`idwtot50` (NEW)** | 9.8 | 0.467 | — | 0.150 | 0.694 | 25.8% | 19.2% |

### 14.2 Tightening the IDW radius makes it weaker, not better

| | median F | share F≥10 | share Hansen pass |
|---|---|---|---|
| `idw100` → `idw50` | 5.9 → **5.5** | 0.190 → **0.140** | 0.655 → **0.779** |
| `idwtot100` → `idwtot50` | 10.3 → 9.8 | 0.533 → 0.467 | 0.662 → 0.694 |

`idw50` ends up with **the highest Hansen J pass rate of any family in the grid
(77.9%) and the weakest first stage (median F 5.5, 14% clearing 10)**. Those two
facts together are the cleanest demonstration in this audit that a high overid
pass rate here measures lost test power rather than instrument validity. The
placebo confirms it: 28.0% significant against a 5% null, and in the
Poisson/raw cell the appendicitis placebo is significant **43%** of the time —
more often than the treatment outcomes (30.3%).

Winsorizing exposes the fragility further: `idwtot50` Poisson treatment
significance collapses from 48.9% (raw) to **1.7%** (winsorized), so what
significance the weak IDW instruments produce is carried by extreme counts.

### 14.3 Full screen over all ten families: 0 of 1,760

| screen | specifications |
|---|---|
| 1. respiratory positive + significant | 345 |
| 2. + mental | 82 |
| 3. + cardiac | 69 |
| 4. + appendicitis clean | 28 |
| 5. + F ≥ 10 | 16 |
| 6. + Hansen J valid | **0** |

Step-5 survivors by family: `idwtot100` 10 (only 4 of which have a Hansen test
at all), `pk100` 3 (best p = 0.0036), `fx50` 1 (p = 0.00024), `cl50` 1
(p = 0.00061), `idwtot50` 1 (**just-identified — no Hansen test exists**). The two
new IDW-50 families contribute exactly one step-5 survivor between them, and it
is untested rather than valid.

Adding IDW at either radius does not open a path through the screens. It extends
the strength–validity frontier in the wrong direction: the family that passes
overidentification most often is the one whose first stage is weakest.

Output: `satpm25_master_grid_all10.csv` (14,080 cells),
`satpm25_master_grid_all10_summary.csv`, and eight job files
`satpm25_master_{sls,pois}_{raw,wins}_{base,new}.csv`.

## 15. 25 km radius, mental health and the placebo chapters only (scripts 129–130)

Same design as §13 (outcomes in levels; 2SLS and the Poisson control function;
FE G1/G3/G4/G5/G6; `satpm25_area`/`_pop`; raw and winsorized samples; forced
sample identity), with three changes:

- **Radius 25 km** (buffer band `b1`). Seven families, the 25 km analogues of the
  50 km ones: `pk`, `fx`, `cl`, `sh`, `idw`, `tot`, `idwtot` — 31 instrument sets.
- **Outcomes**: mental health (`c5`) plus the four placebo chapters from §11
  (`c11a` appendicitis, `c12` skin, `c19` trauma, `c11` digestive), patients and
  services for each. Respiratory and cardiac are not estimated.
- **Radius separated from sample.** Only **71 of 586 municipalities** have a
  plant within 25 km, so moving from 50 km to 25 km changes both the instrument
  and the sample. Every job therefore runs on the 25 km common support
  (**8,067 muni-months, 71 municipalities**), and the `r50` jobs run the 50 km
  families on that *same* sample. `spec_id` 1–310 maps to the same (family type,
  IV set, FE, PM) cell at both radii, so `r25` spec k and `r50` spec k differ only
  in radius.

Grid: 2 radii × 310 specs × 10 outcomes × 2 estimators × 2 samples = **24,800
cells**. All estimated; **one N (8,067) across every cell**, Poisson included (no
separation drops even for appendicitis). Poisson SEs are naive, and there are
only 71 clusters, so clustered SEs and the KP F lean on few clusters.

### 15.1 Instruments at 25 km

Median KP F by family (`r25` / `r50`, same 71 municipalities): `pk` 14.8 / 17.8,
`fx` 18.3 / 19.5, `cl` 14.5 / 17.1, `sh` 21.0 / 20.8, `idw` 8.1 / 8.3, `idwtot`
8.6 / 9.7, `tot` 23.1 / 21.4. Share F ≥ 10 is 0.65 at 25 km vs 0.67 at 50 km.
Hansen J passes (p > 0.05, on the mental-patients equation) in 68.7% of specs
at both radii. With 71 clusters the test has little power, so the pass rate says
little.

**Holding the sample fixed, radius barely matters.** Tightening from 50 to 25 km
moves nothing in the instrument diagnostics by more than a few points.

### 15.2 Mental health is more often negative than positive

Share of cells with p < 0.05, by sign:

| | 25 km Pois | 25 km 2SLS | 50 km Pois | 50 km 2SLS |
|---|---|---|---|---|
| mental, **positive** & sig | 0.140 | 0.073 | 0.121 | 0.052 |
| mental, **negative** & sig | **0.246** | 0.098 | **0.294** | 0.135 |
| appendicitis, positive & sig | 0.288 | 0.061 | 0.240 | 0.063 |
| skin, positive & sig | 0.318 | 0.135 | 0.306 | 0.119 |
| trauma, positive & sig | 0.222 | 0.198 | 0.165 | 0.186 |
| digestive, positive & sig | 0.417 | 0.148 | 0.406 | 0.077 |

Median mental coefficient is **negative** in every radius × estimator ×
outcome cell (e.g. 2SLS patients −1.79 at 25 km, −2.72 at 50 km). **Every
placebo is positive and significant more often than mental health is**, at both
radii and under both estimators. Under 2SLS at 25 km, mental reaches 7.3% —
close to the 5% expected by chance — while trauma reaches 19.8%. Winsorizing
lowers the negative share (raw 0.193 → wins 0.151 at 25 km) but leaves the
positive share unchanged (0.101 → 0.112).

### 15.3 Joint screen

Per spec: mental positive and significant on patients **or** services; no
significant cell among the 8 placebo outcomes; F ≥ 10; Hansen valid
(just-identified specs fail).

| step | 25 km | 50 km (same sample) |
|---|---|---|
| specifications | 1,240 | 1,240 |
| mental positive + sig | 177 | 153 |
| + appendicitis clean | 74 | 61 |
| + F ≥ 10 | 63 | 45 |
| + Hansen p > 0.05 on **every** outcome | 18 | 17 |
| + skin, trauma, digestive also clean | **0** | **0** |

All 35 specs that survive with appendicitis as the only placebo fail on another
placebo — **every failing placebo coefficient is positive** (skin significant in
63% of their cells, digestive 51%, trauma 49%). 33 of the 35 are the
`lag only` instrument under G3 or G4. Appendicitis on its own is therefore not
enough: with a single placebo, 18 specs at 25 km would look like a clean
mental-health result.

**Lenient Hansen rule.** If Hansen J is required only on the mental-health
equations, **5 of 2,480 specs** pass everything — **all 2SLS, all
`lag only` × G4**: `r25 fx` (raw, `_pop`) and `r50 cl` (raw and wins, `_area`
and `_pop`). These are not a finding:

- 5 of 2,480 (0.2%) is a tiny share of a grid built by searching over 2,480
  cells. (The screen's chance pass rate was not simulated, so this is not a
  formal test.)
- Mental is significant on **patients only** (p 0.032–0.050), never on services.
- In all five, Hansen J **rejects** on some placebo equation (min p
  0.004–0.020), so the instrument set is rejected as valid for those outcomes.
- **None survives a change of radius**: the four `r50 cl` passers become
  mental-insignificant with 2 placebos significant at 25 km, and the `r25 fx`
  passer becomes mental-insignificant at 50 km.
- **None survives a change of estimator**: 0 Poisson specs pass under either
  rule.

### 15.4 Reading

Tightening to 25 km does not isolate a mental-health effect. It cuts the sample
to 71 municipalities. Holding that sample fixed, it changes little relative to
50 km, and it leaves the §11 pattern intact: the instrument raises recorded
health-service use across conditions with no pollution pathway (all significant
placebo coefficients positive), while mental health is more often significantly
negative than positive.

Output: `satpm25_m25_grid.csv` (24,800 cells), `satpm25_m25_summary.csv`,
`satpm25_m25_screen.csv` (one row per estimator × sample × radius × spec), and
eight job files `satpm25_m25_{sls,pois}_{raw,wins}_{r25,r50}.csv`.
