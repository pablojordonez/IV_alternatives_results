# Thermal-inversion IV prototype — log

Exploratory; separate from the upwind-fire build. Code here, data in C:/Users/PABLOORD/UpwindFireIV_data/explore_alt_iv/.

## 2026-11-23 — Step 1: ERA5 pressure-level files on disk

Script: `s1_inspect_era5_pl.py` (headers only). Output: `UpwindFireIV_data/explore_alt_iv/s1_inspect_era5_pl.txt`.

- Dir: `UpwindFireIV_data/data/raw/era5/pl/`, 61 `.nc` files + 1 empty `.part` (era5_pl_201610-201612.nc.part, 0 bytes; that quarter is covered by monthly files).
- **Variables: u, v only in every file. No temperature (t).** Consistent with `01_download_era5.py` (JOBS["pl"] requests u/v only).
- Levels: 850, 775, 750, 700, 650, 600 hPa (config.PL_LEVELS). No levels below 850 (none of 1000–875).
- Times: 3-hourly (00, 03, …, 21 UTC), 2009-12-01 to 2019-01-31, no gaps. Some months exist twice (monthly + quarterly file: 2014-12, 2015-04, 2017-01..03); harmless.
- Box: 6°S–14°N, 82°W–58°W, 0.25°.
- Single-level dir (`raw/era5/sl/`) has sl_inst (u10, v10, sp, t2m, d2m), sl_accum, blh, tcc. 2 m temperature exists but no upper-air temperature, so an inversion between two pressure levels cannot be built from disk.

Conclusion: temperature is missing, so a download is needed (step 2). Waiting for approval.

## 2026-11-23 — Step 2: download approved and started

- User decisions: download from CDS (not the NCAR mirror: its pressure-level blocks are one global
  hour x 37 levels, ~64 MB, so ~425 GB transfer vs ~1 GB from CDS); keep the 80W edge as specified
  (San Andres and Providencia fall outside and will be missing, not imputed).
- Request: temperature; 1000-750 hPa every 25 + 700/650/600 (14 levels); 06 and 12 UTC;
  2009-12-01..2018-12-31; area N13 W-80 S-5 E-66, 0.25 deg. Estimated ~0.8-1.0 GB.
- Script `s2_download_era5_t.py`, started 22:28 as a single process (3 threads waiting on the CDS
  queue). Output `UpwindFireIV_data/explore_alt_iv/era5_t/`, log `era5_t/download.log`.
  TLS verified through the envpy.sh CA bundle.
- CDS rejected yearly requests (~10.2k fields) as too large; the script halved them to 6 months
  (~5.1k fields) automatically.
- Step 3 script written ahead (`s3_build_inversions.py`), not yet run. Adds a diagnostic flag for
  cabeceras whose lower level lies below ERA5's model ground (elevation-based p_sfc > ERA5 sp),
  where ERA5 temperatures are extrapolated.

## 2026-11-25 ~14:10 — Step 3 test on the first 8 files (user request; 2009-12..2013-06, 43 months)

Ran `s3_build_inversions.py` (19 s, one process, ~6.9 GB RAM free) and `s3b_diagnose_inversions.py`.
Output text: `UpwindFireIV_data/explore_alt_iv/s3_test_8files.txt`, `s3b_test_8files.txt`. Test outputs
`inversions_{daily,monthly}.*` will be overwritten by the full run.

- Levels used range from 1000/975 (223 munis) to 650/600 (8). San Andres, Providencia: missing (outside box).
- L1 lies below ERA5 model ground (elevation-based p_sfc > ERA5 sp) for 527 of 1,122 cabeceras.
  Their mean lapse rate is ~5.9-6.0 K/km at both hours and they almost never show an inversion
  (0.05-0.08 days/month), consistent with ERA5 filling below-ground levels by a fixed-lapse-rate
  extrapolation rather than modelled air.
- Inversions are rare: 7% (06 UTC) and 10% (12 UTC) of muni-months have >= 1 inversion day; 260-291
  munis ever have one. Mean 0.32 (06) and 0.53 (12) days/month.
- Almost all inversion days are in lowland (<1000 m) munis whose L1 is at/above ERA5 ground: 1.33 (06)
  and 2.13 (12) days/month. Top munis are Amazon/Orinoquia lowlands (Caruru, Miraflores, Mitu,
  Calamar, La Macarena...) at 975/950 hPa, 11-17 days/month at 12 UTC.
- 1000-2000 m and >2000 m groups: ~0-0.08 days/month. Valley cities (Bogota, Medellin, Bello,
  Envigado, Itagui, Cali, Bucaramanga, Floridablanca, Giron, Piedecuesta): zero inversion days at
  either hour in all 43 months; Medellin-area L1 is 25-50 hPa below ERA5 ground.
- More inversions at 12 UTC (07 local) than 06 UTC (01 local); peak in Dec-Jan, minimum Apr-May.
- Assessment: as specified, the measure has no variation in the elevation groups and cities where
  valley inversions matter; its variation is concentrated in lowland Amazon/Orinoquia munis.
  Steps 4-5 not run. Waiting for the user's decision on construction before the full run.

## 2026-11-25 — Jan-Jun 2014 transfer failure, recovered

- CDS job 14981ddd (temperature 2014-01..06) finished at 16:19 after ~18.5 h queued, but the
  transfer left an empty `era5_t_201401-201406.nc.part` (0 bytes, 16:20). The downloader moved on
  to 2014-07..12; it will report 2014 as FAILED in its final summary (cosmetic).
- User approved collecting the finished job by ID: `s2b_collect_cds_job.py` (short second process,
  TLS verified). 22:41: 40,499,083 bytes, passed the same validation (t, 14 levels, all 06/12 UTC
  steps), renamed to `era5_t_201401-201406.nc`; empty .part removed. No resubmission.
- On disk now: 10 of 19 files, 55 of 109 months (2009-12..2013-06, 2014-01..06, 2015-01..06).

## 2026-11-25 ~23:00 — Step 3 test with option 2 added (user request; 10 files, 55 months)

- Option 2 ("_g" columns): levels chosen from ERA5's own surface pressure (munis.sp_hpa), no margin;
  the spec rule (elevation) is kept unchanged as the primary. Both rules fixed before any first stage.
  `s3_build_inversions.py` now outputs both; `s3b_diagnose_inversions.py` compares them.
  Output text: `s3_test_10files_opt2.txt`, `s3b_test_10files_opt2.txt` (UpwindFireIV_data/explore_alt_iv/).
  Months: 2009-12..2013-06, 2014-01..06, 2015-01..06. ~5.6 GB RAM free at start; one process.
- Levels change for 692 of 1,122 munis: the 527 whose spec L1 was below ERA5 ground, plus munis whose
  elevation-based pressure is lower than ERA5's (ERA5 ground below the cabecera), which now get a
  lower layer.
- Overall frequencies barely change: muni-months with >=1 inversion day 7.5% -> 7.6% (06 UTC) and
  10.5% -> 11.8% (12 UTC); munis ever inverted at 12 UTC 306 -> 348 (<1000 m: 251 -> 277;
  1000-2000 m: 45 -> 61; >2000 m: 10 -> 10). Correlation of monthly counts spec vs option 2:
  0.78 (06), 0.87 (12).
- Gains are in lowland munis previously below ERA5 ground (inv 12 UTC 0.12 -> 0.38 days/month).
  Above 1,000 m inversion days remain ~0-0.16 per month.
- Valley cities: still zero inversion days at both hours. Under option 2 the Aburra valley
  (Medellin, Bello, Envigado, Itagui; 775/750 hPa) has lapse rate ~3.7 K/km (vs ~6-7 extrapolated
  under spec) and 0.35-2.0 weak-stability days/month at 12 UTC; Bogota, Cali, Bucaramanga metro: 0.
- Top-inversion munis (Amazon/Orinoquia lowlands, 975/950 hPa) identical under both rules.

## 2026-11-25 ~23:15 — Reported inversion episodes vs ERA5 (user request)

News/agency search (web). Dated episodes found:
- Bogota 2015-04-22: SDA car-free-day report, radiosonde found a thermal inversion that broke ~10-11 local.
- Medellin/Aburra: red-alert episodes "spring 2015" (no exact date found), March 2016 (PM2.5 ~127 on
  Wed 9 Mar; red alert declared 22 Mar), March 2017 (5-day red alert), Feb-Mar 2018. Agencies say
  episodes recur Feb-Apr and Sep-Nov.
- Bogota Feb 2019 (yellow/orange alert 14-25 Feb, "fuertes inversiones termicas" + fires) and Feb 2020:
  outside the panel and the download.
Only Bogota 2015-04-22 and Medellin spring 2015 fall in months on disk. Script `s3c_event_check.py`,
output `UpwindFireIV_data/explore_alt_iv/s3c_event_check.txt`.
- Bogota 2015-04-22, 12 UTC (07 local): ERA5 t2m 10.8 C at ERA5 surface 744 hPa; T(700) 9.0, T(650) 5.0.
  No inversion at any level; T decreases monotonically. Feb-Apr 2015: 0 inversion and 0 weak days at
  either hour, both rules; t2m < T(700) on 0 of 89 mornings.
- Medellin, Mar-Apr 2015 sample days: ERA5 surface ~803 hPa (~1,960 m) vs valley floor 1,470 m
  (849 hPa); T falls with height from t2m upward. Feb-Apr 2015: 0 inversion days (both rules), 2
  weak-stability days (opt2, 12 UTC); T(775) > t2m on 3 of 89 mornings.
- Why: (1) ERA5's ground in the Aburra valley is ~500 m above the floor, so the layer where the
  valley inversion forms (floor to ridge) is under ERA5's terrain; (2) in Bogota the first level
  above ground (700 hPa) is ~450 m above the surface, so shallow surface-based inversions fall in
  a layer no pressure level samples, and ERA5's t2m (a ~28 km cell average) did not show the
  surface cooling on the event morning.
- 2016-2018 Medellin episodes to be checked when those files arrive.

## 2026-11-25 ~23:20 — PRELIMINARY first stage on the data on disk (user request)

`s5_first_stage_prelim.do` (Stata batch, one process, ~2 min). Sample: 60,480 muni-months = 1,120 munis x
54 panel months (2010-01..2013-06, 2014-01..06, 2015-01..06; San Andres/Providencia have no temperature).
Grid fixed before running: 8 instruments (inv/weak x 06/12 x spec/opt2), one per regression; F1-F4; C0;
two-way (muni, ym) and muni-only clustering; samples all, <1000, 1000-2000, >2000 m, and 4 metro areas
(Bogota+14 Sabana munis, Aburra 10, Cali+4, Bucaramanga+3). 512 cells; output
`UpwindFireIV_data/explore_alt_iv/first_stage_prelim.csv`, formatted `first_stage_prelim_table.txt`.
Just-identified, so effective F = cluster-robust Wald F.
- 80 cells not estimable: instrument identically zero in the sample (Bucaramanga all 16; Cali 14 of 16;
  Bogota-Sabana inversion measures; Aburra inv_days_06).
- Two-way clustering: of 176 estimable cells, 2 have F >= 10 (both 1000-2000 m, F2, NEGATIVE:
  inv_days_12_g -0.226, F 15.7; weak_days_12_g -0.121, F 12.6); 20 have p < 0.05 (3 positive, 17 negative).
  Full sample: max F 5.1 (inv_days_12_g F3, +0.091 ug/m3 per day; mean PM 13.9); median F 1.07.
  Below 1,000 m: max F 4.7, median 0.44. Signs flip across FE (F1 mostly negative, F3 positive).
- Municipality-only clustering: 29 cells F >= 10 (21 positive, 8 negative); SEs about half the two-way
  ones, so common monthly shocks matter and muni-only clustering overstates strength.
- Metro areas: estimable cells rest on 3-312 nonzero muni-months; Bogota-Sabana weak_days_06 F 5-7
  (negative) comes from 7 nonzero muni-months. Not informative.
- Assessment (preliminary, 54 of 108 months): no specification gives a strong positive first stage.

## 2026-11-27 23:29 — Download complete (restart after reboot)

- Machine rebooted 2026-11-27 13:19 and killed the downloader; last file before that was 2016-07..12
  (09:13). Pending at reboot: 2017-07..12 and 2018-07..12 (submitted 00:32 / 03:45; job IDs not logged).
- User asked to restart for the two missing files: `s2_download_era5_t.py 2017-07 2018-12` (one process,
  same request spec). Both delivered in ~15 s (CDS apparently served the completed earlier jobs) and
  passed validation; `done: 2/2 ok`.
- On disk now: all 19 files, 2009-12..2018-12 (109 months), no gaps, no .part files. Full step-3 run not
  yet done (waits on the construction decision).

## 2026-11-27 23:30 — Step 3 full run, both rules (user request)

`s3_build_inversions.py` + `s3b_diagnose_inversions.py` on all 19 files, unchanged code (26 s, one process,
~10 GB RAM free). Output text: `UpwindFireIV_data/explore_alt_iv/s3_full.txt`, `s3b_full.txt`. Final
`inversions_{daily.parquet,monthly.parquet,monthly.dta}` overwrite the test versions: 122,298 muni-months
(1,122 munis x 109 months); 122,080 with data (San Andres, Providencia missing). Level choices identical
to the test (527 spec-L1 below ERA5 ground; 692 munis change under option 2).
- Muni-months with >= 1 inversion day: spec 8.2% (06) / 11.2% (12); opt2 8.2% / 12.3%. Mean days/month:
  spec 0.36 / 0.58, opt2 0.34 / 0.62. Munis ever inverted at 12 UTC: spec 339, opt2 377.
- By elevation (opt2, 12 UTC inv days/month): <1000 m 1.23; 1000-2000 m 0.13; >2000 m 0.01.
- Spec vs opt2 correlation of monthly inversion days: 0.78 (06), 0.88 (12).
- Valley cities, full 2009-12..2018-12: still zero inversion days at both hours under both rules
  (max 0.01/month). Aburra valley weak-stability days (opt2, 12 UTC) 0.38-2.05/month; Bogota, Cali,
  Bucaramanga metro ~0. So the 2016-2018 Medellin red-alert periods produce no ERA5 inversions either
  (no event-level check run yet).
- Top munis unchanged: Amazon/Orinoquia lowlands at 975/950 hPa, 11-17 inv days/month at 12 UTC.
  Seasonality as before: peak Dec-Jan, low Apr-May and Nov.
- Matches the 55-month test closely; full-period results do not change the earlier assessment.
  Cosmetic: s3b prints "months in test" for the full run.

## 2026-11-28 — First stage on the full panel (user request)

`s5_first_stage_full.do`: copy of `s5_first_stage_prelim.do` with the grid unchanged (only header and
output names differ; prelim CSV kept). Stata batch, ~2 min. Sample 120,960 muni-months = 1,120 munis x
108 panel months (2010-01..2018-12). Output `UpwindFireIV_data/explore_alt_iv/first_stage_full.csv`;
summary `first_stage_full_summary.txt` from `s5b_summarize_first_stage.py <full.csv> <prelim.csv>`.
- 512 cells; 168 not estimable (instrument zero in sample, or two-way cluster VCE failing in tiny metro
  samples): Bucaramanga 64, Cali 56, Bogota 40, Aburra 8.
- Two-way clustering, 168 estimable: 5 with F >= 10, ALL NEGATIVE (all F1 or F2, all 12 UTC):
  full sample weak_days_12_g -0.080 (F 19.6), weak_days_12 -0.058 (F 11.9); 1000-2000 m inv_days_12_g
  -0.214 (F 15.9, F1) / -0.175 (F 16.2, F2), weak_days_12_g -0.126 (F 13.2). p < 0.05: 25 (5 pos, 20 neg).
  Median F 0.98. Below 1,000 m (where the inversion variation is): max F 5.6, median 0.73.
- Sign depends on FE: in the full sample all 8 instruments are negative under F1/F2 (muni + month or
  dep x month) and positive under F3/F4 (muni x calendar month), with F3/F4 F <= 1.7. Points to
  seasonality: inversion months (Dec-Jan) vs the PM seasonal cycle, not an inversion effect.
- Muni-only clustering: 23 cells F >= 10 (7 pos, 16 neg); SEs ~half the two-way ones, as in prelim.
- Metro areas: max F 6.8 (Aburra), Bogota cells all negative; rest on 11-33 nonzero muni-months.
- vs prelim (344 cells estimable in both): same sign 75%, corr of coefficients 0.78; two-way median F
  0.77 -> 0.98, F >= 10 2 -> 5 (all negative in both).
- Assessment: with the full panel, no specification gives a positive first stage with F >= 10 under
  two-way clustering. The strongest cells are negative (more inversion days, less PM2.5).
- Positive and p < 0.05: 42 cells (5 two-way, all F < 10; 37 muni-only, 7 with F >= 10), all under F3/F4.
  Listed in `first_stage_full_positive_sig.csv`.

## 2026-11-28 — Reduced form for two instruments (user request)

User chose two cells: sample all, F3, inv_days_06_g (muni-only F 13.1) and weak_days_06 (muni-only F 11.9);
two-way F for the same cells 1.43 and 1.46. `s6_reduced_form.do`: same controls, FE, sample, clusterings,
unweighted; outcomes ihs_tp_<y>_numpat from health_full.dta (c10 resp, c9 cardio, c5 mental; placebo c11a,
c19, c12). Sample 120,960 muni-months (1,120 munis x 108 months), all health matched. First stage re-run on
this sample reproduces first_stage_full.csv exactly. Output `explore_alt_iv/reduced_form_full.csv`.
- Respiratory (c10): inv_days_06_g +0.0010 (two-way SE 0.0065); weak_days_06 -0.0043 (0.0048). Not significant.
- Cardiovascular (c9): +0.0065 (0.0081); -0.0028 (0.0057). Not significant.
- Mental (c5): +0.0133 (0.0084, p 0.115) and +0.0092 (0.0045, p 0.044); muni-only p 0.024 / 0.016.
  Implied Wald IV for weak_days_06 = 0.0092/0.0257 = 0.36 IHS units per ug/m3 (~36% per ug/m3), on a
  first stage with two-way F 1.46.
- Placebos (c11a, c19, c12): all |t| < 1.3 under both clusterings; signs follow the treatment outcomes
  (positive for inv_days_06_g, negative for weak_days_06).
- 1 of 12 two-way reduced-form tests (2 of 12 muni-only) at p < 0.05, about what chance gives.

## 2026-11-28 — Poisson reduced form (user request)

`s6b_reduced_form_poisson.do`: copy of s6 with ppmlhdfe on counts <y>_numpat, exposure(totpop) (as project
scripts 116-120); same instruments, $wx, F3, sample rule, clusterings; normal p-values. ~3 min. N 114,291
(appendicitis) to 120,321 after ppmlhdfe drops separated/singleton obs. Output `reduced_form_poisson_full.csv`.
- Mental (c5): inv_days_06_g +0.0249 (two-way SE 0.0068, p 0.0002); weak_days_06 +0.0211 (0.0043, p < 0.0001).
  Survives Bonferroni over the 12 two-way tests. Linear IHS gave +0.0133 (p 0.115) / +0.0092 (p 0.044).
- Cardiovascular (c9): +0.0094 (p 0.18); +0.0083 (p 0.036). Respiratory (c10): +0.0063 (p 0.30); +0.0063 (p 0.11).
- Placebos: all 6 positive, none p < 0.05 two-way (skin under weak_days_06 p 0.09). Magnitudes 0.003-0.006,
  i.e. about 1/4 to 1/5 of the mental coefficient.
- Implied Wald ratio for mental (weak_days_06) 0.0211/0.0257 = 0.82 log points per ug/m3, on a first stage with
  two-way F 1.46: not a credible pollution effect. Poisson weights municipalities by visit counts, the linear
  IHS model weights them equally, which may explain the difference; not checked. Also not checked: whether
  the mental result reflects a direct weather effect of inversion nights (exclusion), or which munis drive it.

## 2026-11-28 — Wind-direction instrument (Deryugina et al. 2019), exploratory (user request)

`w1_wind_direction_iv.do`, design fixed in its header before running. Instrument = monthly shares of
transport-level wind from 8 sectors (calm omitted); versions Znat (8, common), Zdep (8 x 32 departments = 256),
Zsplit (one index: dept x sector coefficients estimated on a random half of munis within each department, seed
20261128, applied to the other half). Controls = $wx minus wsec_*. F1-F4; two-way and muni clustering. San
Andres/Providencia excluded (user request; first launch with them stopped before any output). Sample 120,960
(1,120 munis x 108 months; 32 depts). ~7 min. Output `wind_iv_{first_stage,lead,rf}.csv`.
- First stage, Zsplit (two-way F): F1 67.4 (b 0.80), F2 35.0 (0.33), F3 76.2 (0.80), F4 64.7 (0.50). Strong.
  Znat weak: two-way F 4.3 / 4.8 / 1.5 / 1.1. Zdep two-way tests rank-deficient (162-182 of 256 df tested);
  F4 muni-only F 163,462 is a near-singular VCE artifact. Zdep F not usable.
- Lead placebo FAILS: next month's index, conditional on this month's, is positive and significant under all
  FE (two-way): F1 0.20 (p 0.0002), F2 0.07 (0.014), F3 0.31 (<0.0001), F4 0.17 (0.0002); 25-40% of the current
  coefficient. Could be wind persistence across the month boundary (late-month winds carry into next month's
  index), or wind regimes proxying wider climate states. Monthly data cannot separate these; not tested.
- Reduced form (Zsplit), treatment outcomes, two-way p < 0.05: all NEGATIVE: linear c10 F1 -0.026, F2 -0.015;
  c5 F2 -0.013; c9 F4 -0.037; Poisson c10 F2 -0.015, F4 -0.035; c9 F4 -0.039. No positive treatment RF at 5%.
  F1 linear implied IV for respiratory -0.026/0.80 = -0.033 per ug/m3 (wrong sign).
- Placebos: linear two-way 0 of 12 at 5%. Poisson two-way 7 of 12 at 5%: F2 c11a -0.012, c19 -0.011, c12 -0.015;
  F3 c11a +0.036; F4 c11a -0.049, c19 -0.042, c12 -0.037 (F4 placebos as large as the treatment RFs).
- Assessment: wind direction moves PM2.5 strongly, but the lead test fails and the reduced forms are negative,
  with Poisson placebos moving the same way. Not usable as built.

## 2026-11-28 — Lead timing test with ten-day winds (user request; step 1)

- `w2_build_wind_thirds.py`: wind-sector shares for days 1-10 / 11-20 / 21-end of each local month, same
  construction as wsec_* (project functions, transport level, UTC-5, calm rule). 2009-12..2018-12, ~7 min.
  Parts recombine to the monthly wsec_* exactly (max diff 5.6e-17). Output `wind_thirds.{parquet,dta}`.
- `w3_lead_timing_test.do`: w1 split-sample coefficients (same seed and halves) applied to sub-period shares.
  Design and reading rule in the header, fixed before running: regime if next month's days 11-end (z_lf) is
  significantly positive (two-way) under >= 2 of 4 FE. Common sample 2010-01..2018-11 (107 months, N 119,840 /
  119,733). Output `wind_lead_timing.csv`.
- Check: M0 (current + next month whole) reproduces the w1 lead test exactly (F1 0.702 / 0.202, etc.).
- MA (current + next days 1-10 + next days 11-end), two-way: far lead z_lf F1 0.125 (p<0.05), F2 0.035 (n.s.),
  F3 0.245 (p<0.01), F4 0.077 (p<0.05); near lead z_ln 0.04-0.10 (p<0.1; F4 p<0.01). Far lead is LARGER than
  near lead under F1 and F3.
- MB (current month by part + both sides): z_lf F1 0.139***, F3 0.215***; lag far (prev days 1-20) F3 0.124**,
  F4 0.116***; prev days 21-end 0.055-0.200, about as large as this month's own parts (0.06-0.24).
- By the pre-set rule: REGIME (far lead significant in 3 of 4 FE). Not month-boundary persistence: wind
  direction 2-4 weeks away predicts this month's PM2.5 about as well as nearby days, including under
  muni x calendar-month FE. The index carries slow climate variation; exclusion doubtful without controls for it.

## 2026-11-29 — Wind index with ENSO and rainfall controls (user request; step 2)

- `w4_climate_controls.do`: split-sample index RE-ESTIMATED under each control set and FE (same seed/halves).
  C0 W0 only; C1 + muni-specific slopes on MEI(t) and mean MEI(t-1..t-3); C2 + CHIRPS rain t-1, t-2, t+1;
  C3 both. Sample 2010-03..2018-11, 1,120 munis, 105 months, N 117,600 (fewer after singletons / Poisson
  separation). Rules fixed before running (header). Runtime ~6 h (Poisson with muni x MEI slopes). Output
  `wind_climate_controls.csv` (416 rows, none missing).
- First stage (two-way F): C0 64/34/85/65 (F1-F4); C1 67/31/53/48; C2 61/35/84/65; C3 63/32/52/47.
  Coefficients unchanged (0.79/0.33/0.80/0.50). Rainfall changes nothing; ENSO lowers F under F3/F4 only.
- Far lead z_lf (two-way), F1-F4: C0 0.125** / 0.034 / 0.236*** / 0.081**; C1 0.148*** / 0.030 / 0.225*** /
  0.056; C2 0.098* / 0.037 / 0.235*** / 0.080**; C3 0.123*** / 0.033 / 0.224*** / 0.055.
  Significantly positive in 3, 2, 2, 2 of 4 FE -> REGIME PERSISTS under every control set. ENSO slopes and
  rain lags/leads do not absorb the slow variation in the index.
- Reduced forms: no treatment RF significantly positive in any control set, clustering or model (0 of 192).
  Significant ones are negative. ENSO shrinks the linear RFs (c10 F1 -0.031 -> -0.016; linear two-way
  treatment sig- 5 -> 1) and linear placebos (2/12 -> 0/12), but Poisson placebos still fail: 6, 5, 6, 5 of
  12 at 5% (C0-C3), F4 placebos -0.028 to -0.042, same size as treatment.
- By the pre-set rules: placebo FAILS under all four control sets. ENSO and rainfall do not rescue the
  wind-direction instrument; it stays unusable as built.

## 2026-11-29 — Saharan dust reach check (user request; candidate 2)

- `d1_download_merra2.py`: MERRA-2 M2TMNXAER monthly (dust PM2.5/total, sea salt, BC, OC, SO4), lat -6..20,
  lon -82.5..-30, 2005-01..2018-12, 168 months (~14 MB) to data/raw/merra2. GES DISC on-prem OPeNDAP is retired
  (410); used Earthdata Cloud OPeNDAP, granules from CMR. Check: 2014-07 subset identical to the full original
  file (max diff 0).
- `d2_dust_reach_check.py`: descriptive, no health data. Rule fixed in header: reaches the interior if, outside
  Caribe, pop-weighted median of (dust anomaly SD / WashU PM2.5 anomaly SD) >= 0.10 AND median R2 of muni dust
  anomaly on the Atlantic-box anomaly (lat 10-20, lon -50..-35) >= 0.25. Outputs dust_muni_month.parquet,
  dust_reach_munis.csv, dust_reach_summary.txt.
- Results (pop-weighted medians), Caribe / non-Caribe: mean dust PM2.5 4.3 / 1.4 ug/m3; share of WashU PM2.5
  0.32 / 0.08; anomaly SD ratio 0.72 / 0.37; net of ym 0.50 / 0.20; net of dep#ym 0.11 / 0.11; ATL R2 0.18 / 0.17.
- PRE-SET VERDICT: does not reach the interior (ATL R2 0.17 < 0.25).
- But the ATL box was a poor choice: it mixes the low-level winter route (8N40W peaks Dec-Mar) with the summer
  route, which is elevated at 40W; its cycle has no summer peak. Barbados, Guajira, Barranquilla peak in June as
  expected. POST-HOC (labelled as such; not the pre-set rule): R2 on the Caribbean box (lat 12.5-16, lon -76..-64)
  Caribe 0.73, Andina 0.45, Pacifico 0.45, Orinoquia 0.49, Amazonia 0.34; loading 1.09 coast vs 0.30-0.71
  interior; 99% of non-Caribe munis R2 >= 0.25. File dust_reach_car_posthoc.csv.
- Reading: interior dust is small in level (Bogota/Medellin/Cali 0.3-2.8 ug/m3 by month) but co-moves with
  the Caribbean upwind series, with reach declining inland (differential reach is what survives ym FE). The CAR
  box is close to Colombia, so Caribbean weather could drive both; a far-upwind measure needs the right route.

## 2026-11-29 — Dust reach check, second attempt: Lesser Antilles box (user request)

- `d3_dust_reach_lan.py`: declared second attempt after d2's Atlantic box failed. Box LAN lat 11-16, lon
  -62..-55 (11 x 12 cells), on the summer surface route east of the Caribbean Sea. Same rule as d2 with the box
  replaced, fixed before running. Outputs dust_reach_lan_munis.csv, dust_reach_lan_summary.txt.
- LAN cycle peaks in June (9.2 ug/m3) with Dec-Feb lows (1.3-1.9), as Saharan dust should. Anomaly SD 2.23.
  Corr of anomalies with ATL 0.73, CAR 0.84.
- LAN R2 (pop-weighted median): Caribe 0.50, Andina 0.33, Pacifico 0.35, Orinoquia 0.36, Amazonia 0.24;
  non-Caribe 0.326. Slope falls inland: 0.68 (lat 10-13) -> 0.14 (lat < 2). 92% of non-Caribe munis R2 >= 0.25.
- PRE-SET RULE (second attempt): ratio_sd_a 0.374 >= 0.10 and LAN R2 0.326 >= 0.25 -> REACHES THE INTERIOR.
- Exclusion warning (descriptive): LAN anomaly correlates with Colombia's pop-weighted rainfall anomaly
  -0.17 (t), -0.09 (t-1, t+1); CAR -0.25. Dusty months are somewhat drier, so rainfall and ENSO controls and
  the placebo outcomes are needed from the start.

## 2026-11-29 — Dust instrument with 2005-2009 exposure (user request)

- `d4_build_dust_iv.py`: shock lan_a = Lesser Antilles box dust anomaly vs 2005-09 calendar-month means;
  exposure s_i = slope of muni dust anomaly on lan_a over 2005-09 only. s_i 0.12-0.84, none negative; pop-wtd
  median Caribe 0.72, Andina 0.32, Pacifico 0.20, Orinoquia 0.45, Amazonia 0.27; corr with in-panel slope 0.98.
  lan_a autocorrelation 0.09 / 0.16 / 0.02 (lags 1-3). Output dust_iv_vars.{dta,parquet}, dust_iv_exposure.csv.
- `d5_dust_iv.do`: z = s_i x lan_a(t); control sets C0-C3 as w4 (W0 now includes wsec_* as weather controls);
  FE F1-F4; rules fixed in header (relevance F>=10 two-way; lead z_f not significant in any FE; no placebo RF
  significant). Sample 117,600 (1,120 munis, 2010-03..2018-11). ~6 h. Output dust_iv_results.csv (448 rows).
- Relevance on MERRA-2 local dust: z predicts it ~1:1 (b 0.83-1.04, two-way F 15-49). On WashU PM2.5: NO
  first stage. Two-way F 0.2-2.4 in every cell; sign flips with FE (F1/F3 +0.15..+0.28, F2/F4 -0.12..-0.33).
  Muni-only F is large under F1/F3 (29-108), so the two-way SE is driven by common monthly shocks.
- Lead: z_f NEGATIVE and significant in 2-3 of 4 FE (F2 -0.60**, F4 -0.69***, F3 -0.27..-0.31) -> fails.
- Reduced forms: treatment and placebo move together, same size. F1/F3 linear all positive ~0.05-0.08
  (placebos c19, c12 as large as c10, c9, c5); Poisson F1/F3 all positive ~0.02-0.04 incl. placebos. Placebos
  significant at 5%: 12, 9, 11, 8 of 36 (C0-C3). ENSO slopes shrink everything but do not separate them.
- VERDICT by the pre-set rules: fails relevance (on PM2.5), lead and placebo under all four control sets.
  The shock moves model dust, but WashU PM2.5 does not register it, and health visits of every kind
  co-move with it -> it proxies a common climate/seasonal state, not pollution. Not usable. No 2SLS.

## 2026-11-29 — Dust instrument with boundary-layer height and cloud controls (user request)

- `d6_dust_iv_blh_cloud.do` = d5 + blh_mean, blh_day (02_build_diag_controls) and tcc_all, tcc_ovp
  (02_build_cloud_controls), all at the cabecera, full 108 months. Same sample (117,600), rules, C0-C3, FE.
  Run in two phases at the user's request: phase 1 = all linear models C0-C3 + Poisson C0, C2 (~20 min,
  dust_iv_blh_cloud_results_p1.csv, 400 rows, none missing); phase 2 = Poisson C1, C3 (running).
- Phase 1: the new controls change almost nothing. FS on PM2.5 two-way F 0.2-2.4 (was 0.2-2.4), same signs;
  FS on MERRA-2 dust b 0.80-1.04, F 17-48 (unchanged). Lead z_f significant in 2/3/2/3 of 4 FE (unchanged;
  F2 -0.60**, F4 -0.70***). RFs: treatment and placebo still co-move positively under F1/F3; placebos
  significant 13/36 (C0), 5/24 (C1, linear only), 12/36 (C2), 5/24 (C3, linear only), vs 12, 6, 11, 5 before.
- Verdict so far: still fails relevance, lead and placebo under all control sets. BLH and cloud are not the
  missing climatic factor.

## 2026-11-29 — Dust instrument, first stage on PM10 (user request)

- `d7_dust_fs_pm10.do`: SISAIRE monitor PM10 as in the parent paper (muni_pm10sisaire_uvai.dta; mean of monitors
  within 30 km; zeros -> missing; sample out30==0 & tdayspoll>9). Controls as d6 (incl. BLH, cloud), C0-C3,
  F1-F4, both clusterings. Same-subsample FS for WashU PM2.5 and MERRA-2 dust. Sample 22,541 muni-months,
  387 munis (~380 after singletons), 22 departments, 105 months. Mean PM10 41.6. Corr PM10-PM2.5 0.33,
  PM10-MERRA dust 0.02. First attempt was killed by my 25-min timeout at 13/16; rerun complete (224 rows).
- PM10 on z (two-way F), F1/F2/F3/F4: C0 0.85 (1.1) / 10.4* (3.3) / 1.83*** (8.7) / 9.5 (2.7); C1 0.30 (0.1) /
  8.8* (2.9) / 1.03* (3.7) / 8.3 (2.4); C2 ~C0; C3 ~C1. Always positive; F2/F4 coefficients ~10 ug/m3 per
  ug/m3 of predicted fine dust (implausibly large, imprecise). F3 1.8 is plausible (MERRA dust PM2.5 is only
  the fine fraction) but halves with ENSO slopes.
- Rule: relevance fails (two-way F < 10 in every cell; max 8.7). Lead fails: z_f F4 +12.8** (and F2 +10.5*).
- Same subsample: WashU PM2.5 F3 0.44-0.47, F 9.7-10.5 (positive here, unlike the full sample); MERRA dust
  0.67-1.01, F 5-71.
- Verdict: PM10 does not rescue the dust first stage. Some positive signal under muni x calendar-month FE
  (F3) near monitors, but below F 10, sensitive to ENSO, and the lead test fails under F4.

## 2026-11-30 — d6 phase 2 (Poisson with ENSO slopes, C1/C3) complete

- 48 rows, none missing; combined p1+p2 saved as dust_iv_blh_cloud_results.csv (448 rows).
- Poisson C1/C3 essentially identical to d5 (coefficients within ~0.004). F3: c10 +0.020*, c9 +0.026**,
  c5 +0.026*, placebos c19 +0.024**, c12 +0.025***; F1: c12 +0.021**.
- Full placebo counts with BLH/cloud (vs d5): C0 13/36 (12), C1 8/36 (9), C2 12/36 (11), C3 8/36 (8).
  Treatment significant: positive 13/7/13/7, never negative.
- Final verdict for d6: unchanged from d5. Fails relevance, lead and placebo under all four control sets.

## 2026-11-30 — Diesel sulfur rollout dates (desk check, no estimation)

- Sources: Ley 1205/2008; Res. 180158/2007 and Res. conjunta 182087/2007 (MME/MAVDT); Res. 1180/2006 (MAVDT);
  Portafolio on the 2010 Barrancabermeja hydrotreater; Ecopetrol fuel-quality page.
- Before mid-2008: ~4,500 ppm outside Bogotá (Res. 1180/2006 cites the 4,500 -> 500 target; schedule delayed
  because hydrotreaters were late). Bogotá stepped down first (3,000 ppm H2 2008, then lower in 2009).
- 2010-01: 500 ppm nationwide; 50 ppm in Bogotá, Valle de Aburrá and all SITM bus fleets (TransMilenio, MIO,
  Transmetro, Metrolínea, Megabús, ...).
- 2013-01 (Ley 1205: from 31 Dec 2012): 50 ppm nationwide. Later: 10-20 ppm (Res. 40444/2023; 10 ppm by 2030).
- Within 2010-2018 there is one switch: 500 -> 50 ppm in Jan 2013 for everywhere except Bogotá + Valle de
  Aburrá (~11 munis, already at 50). Regional order of the 2010-2012 rollout to other cities not found.
- Assessment before any test: a single national date, absorbed by ym FE except through a cross-sectional
  exposure (pre-2013 diesel use per muni, not in the project); comparison group is 11 large urban munis.
  500 -> 50 ppm cuts sulfate from tailpipes but the large PM gains need DPF/Euro IV vehicles, which came later.

## 2026-11-30 — Diesel sulfur: MERRA-2 sulfate break check (d8, user request)

- `d8_sulfate_break.py`. Design and rule fixed before running (see header). C = Bogota + 10 Valle de Aburra
  munis (50 ppm since 2010); T = 921 others (500 -> 50 ppm in 2013-01), excluding 188 munis within 75 km of C.
  DiD T x 1(t >= 2013-01), window 2010-01..2015-12, muni-clustered SE; placebo break dates 2012-01..2017-01
  (+-24 months). BREAK = b < 0, p < 0.05 and rank in the most negative 10% (<= 7 of 61).
  F1 and F3 are identical by construction (symmetric window balances the post dummy within calendar months).
- SO4 (MERRA-2): unweighted -0.064 ug/m3 (p < 0.001, -0.15 SD) but rank 9/61 -> no break; pop-weighted
  +0.009 (p 0.81), rank 36/61 -> no break. National T series: +0.19 at 2013-01, rank 92/97 (a rise).
- PM2.5 (WashU): unweighted -0.43 (p 0.006), rank 13/61 -> no break; pop-weighted -1.27 (p 0.002), rank 5/61
  -> BREAK by the rule. But the T-C gap opens in 2014, not 2013 (annual: -0.41 in 2013, -1.80 in 2014),
  and it comes from C rising (Bogota/Medellin 19.2 -> 21.3 ug/m3 in 2014) while T is flat (13.85 -> 13.81 in
  2012 -> 2013). Not a sulfur signature.
- Verdict: no detectable 2013 break attributable to diesel sulfur in MERRA-2 sulfate; the one formal pass
  (pop-weighted PM2.5) is driven by the control group a year later. MERRA-2 SO4 null is weak evidence
  (inventory-driven). Not a usable instrument on this evidence.

## 2026-11-30 — Diesel sulfur: ground SO2 monitors (SISAIRE), feasibility (user request)

- Station file Data/4. Ideam_poll_data/Data_from_sisaire/sisaire_so2/sisaire_so2_loc_2009_2018.dta: 1,403
  station-months, 42 stations. No regression run: the data cannot separate the policy from measurement changes.
- Comparison group (Bogota D.C. + Valle de Aburra): AMVA stations end 2010; SDA (Bogota) appears only in 2018.
  Only CAR Bogota-Mochuelo (rural edge of Bogota D.C.) spans 2013.
- Cali (DAGMA): ERA-Obrero and La Flora end 2012 (and read 0); Base Aerea and La Ermita start 2014.
- CAR network (Cundinamarca/Boyaca; the only continuous series across 2013): in 2013-01 values switch from
  ug/m3 (~50-60) to ppm (0.014-0.025; 100% of CAR months < 1 in 2013, 64% in 2014-15), and readings per
  month jump from ~12 to ~28 (manual sampler -> continuous analyser, apparently). 2016-17 has 63 months at
  exactly 11.0 (placeholder/detection limit).
- Converting ppm x 2620 (25 C, 1 atm): CAR stations spanning 2013 average 56.2 (2012), 61.0 (2013), 56.8 (2014)
  ug/m3 -> no drop at the rule; Mochuelo (C) 59 -> 73 -> 75. Not interpretable as a test given the method change.
- Side finding for the parent paper: so2 (muni_so2sisaire.dta, merged in 05_data_for_analysis.do) mixes ug/m3
  and ppm for CAR 2013-2016 without conversion. Only used in a correlation (100 DO..., line 208).

## 2026-11-30 — Correction: Ley 1205/2008 text (read in full, alcaldiabogota.gov.co sisjur i=31441)

- Law (DO 47.050, 14 Jul 2008), Art. 1 Par. 1: Bogota SITM 500 ppm from 2008-07-01, <50 ppm from 2010-01-01;
  Bogota other uses <500 ppm until 2012-12-31, then <50; rest of country <3,000 ppm 2008-07-01..2008-12-31,
  <2,500 in 2009, <500 2010-2012, <50 from 2013; SITM in all urban centres <50 from 2010-01-01. Par. 2: from
  2012-12-31 distributing/selling/using diesel >50 ppm is prohibited (export exception). Art. 3: regulations
  to start with Bogota and the densest centres; semi-annual compliance verification. Art. 4: MME fines
  50,000-100,000 SMMLV refiners/importers; 10,000-50,000 rest of chain; suspension; licence cancellation.
- Correction to the 2026-11-30 rollout entry: by law, Bogota's general fleet was at 500 ppm (not 50) in
  2010-2012, and Bogota did not step down "first" to 3,000 ppm; the 3,000/2,500 steps were the rest of the
  country. The 50 ppm supply to Bogota and Valle de Aburra in 2010-12 (Portafolio) went beyond the law, by
  Ecopetrol/agreement, not by statute. d8's control-group definition rests on that press report.

## 2026-11-30 — Volcano reach check (v1-v3, user request)

- v1_download_omso2e.py: OMI OMSO2e v003 daily, lat -5..13, lon -80..-66, 2005-2018; 5,091 of 5,113 days
  (22 granules do not exist in CMR). data/raw/omso2e/.
- v2_build_volcano.py: shock E_v = OMI SO2 within 40 km of the vent minus background (300-600 km from all vents).
  AMENDED before any outcome was examined: the declared cell-month rule (>= 3 valid days per cell) left Ruiz
  without a shock in 51/108 panel months; the best-pixel product has ~1 clear pixel per cell-month over the
  Andes and the cloud filter changes nothing. Switched to pooled pixel-day means. Ruiz: median 11 pixel-days
  per month, 2/108 panel months empty. Galeras 48/108 empty even pooled -> descriptive only (also Huila, Purace).
- Ruiz E (DU over background, annual): ~0 in 2010-11, 0.07 2012, 0.13-0.27 2013-18. Top months 2015-10 1.57,
  2018-11 1.14, 2013-08 1.05. Monthly autocorrelation ~0 (lags 1-3: 0.05 0.05 0.18): noise-dominated.
  corr(E_ruiz, MEI) = 0.24; corr with national rain = -0.16.
- v3_volcano_reach.do (bands 0-50/50-100/100-200 km vs >= 200; W0 incl. BLH/cloud; two-way clustering):
  * OMI SO2 at municipalities: clean gradient, F1 +0.187*** / +0.065*** / -0.001 (F3 same) per SD of E.
    The plume is seen over 27 munis within 50 km and 99 at 50-100 km.
  * WashU PM2.5 (the rule): F1 b1 +0.22 (p 0.12), b2 +0.24 (0.06), b3 +0.32 (0.002); F3 +0.12 (0.33),
    +0.09 (0.43), +0.15 (0.05). b1 not significant and smaller than b3 in both -> FAILS.
    The far band (which contains Bogota ~145 km, Medellin ~170 km) moves more than the near band: points to a
    regional confounder in the shock (ENSO; top month 2015-10 is the El Nino dry season), not volcanic PM.
  * MERRA-2 SO4: nothing (F1 +0.030 ns). SISAIRE PM10: nothing (F1 +0.35 ns; F3 -0.74 ns, 15 munis).
  * Galeras/Huila/Purace (descriptive): OMI gradients visible near vents; no PM2.5 gradient.
- Verdict: Ruiz's SO2 plume reaches nearby municipalities as gas, but there is no detectable PM2.5 or PM10
  response near the volcano. Fails the reach rule. Not usable as a PM instrument on this evidence.

## 2026-11-30 — Ruiz SO2 flux series (search, nothing downloaded)

- NOVAC daily SO2 flux, Nevado del Ruiz (SGC scanning-DOAS network, processed at Chalmers):
  doi:10.17196/novac.nevadodelruiz.001 -> https://novac.chalmers.se/download/nevado.del.ruiz. CC-BY 4.0;
  download gated by accepting the NOVAC data use agreement (ESSD 13:1167 says registration with contact
  details). Not accepted on the user's behalf. Period not stated on the page; the ESSD compilation spans
  2005-03..2017-01, so 2017-2018 likely missing. Higher-resolution/raw data on request (bo.galle@chalmers.se,
  zchacon@sgc.gov.co).
- EarthChem 10.1594/IEDA/100674: Ruiz NOVAC fluxes 2014-01..2016-09 only (xls, CC-BY-NC-SA 3.0).
- Known issues: fluxes use ERA-Interim wind; SGC bulletins attribute flux variation partly to wind direction
  (plume misses the eastern-flank stations); ESSD notes some high-flank Ruiz stations fail validation during
  strong activity. Peaks reported elsewhere: ~35 kt/d Mar 2012, ~32 kt/d Sep 2015 (geodetic paper, PMC11399247).

## 2026-11-30 — NOVAC Ruiz SO2 flux: coverage and validity (v4_novac_check.py; descriptive, no outcomes)

- User downloaded the NOVAC file (.txt and .nc; identical: 1,281 daily values, max diff 0.005 kg/s = txt
  rounding). Daily stats exist only for days with > 5 valid scans. 2009-12-02..2017-01-29: no 2017-02..2018-12.
- Coverage: median valid days/month 12-23, except 2013 (8.5; 4 months < 5 days) and 2014 (2.5; 9 months < 5).
  Fewer valid days Aug-Nov (~11) than Dec-Jul (~15-18). Months with 1-4 days have lower flux (442 vs 689 t/d).
- Level: annual mean of monthly means 112 (2010), 209 (2011), 925 (2012), 1253 (2013), 453 (2014, low coverage),
  654 (2015), 736 (2016) t/d; daily max 4,135 t/d. The ~35 kt/d (Mar 2012) and ~32 kt/d (Sep 2015) peaks cited
  from the geodetic paper are ~10x NOVAC's (Mar 2012 max day 2,061; Sep 2015 1,288); unresolved (different
  processing/source, or my citation is wrong). Only relative variation would be used.
- Agreement with OMI E_ruiz: monthly corr 0.14-0.21 (>= 5 days), calendar-month anomalies 0.16, annual 0.34.
  Two measures of the same emission barely agree month to month.
- Wind: daily corr(log flux, plume speed) 0.21 (flux = column x ERA-Interim speed); monthly -0.05.

## 2026-11-30 — Ruiz SO2: NOVAC first stage on municipal OMI SO2 (v5_novac_first_stage.do, user request)

- Rules fixed before running (header). Shock f = ln monthly mean NOVAC flux (>= 5 valid days), standardised;
  instruments f x 1(<50 km), f x 1(50-100 km); reference 100-200 km. 372 munis within 200 km (27 < 50 km,
  99 at 50-100), 13 departments, 2010-01..2017-01. C0 (W0) and C1 (+ muni MEI slopes); F1-F4; two-way.
- Relevance (joint F, two-way): C0 10.69 / 6.02 / 7.51 / 5.31 (F1-F4); C1 8.00 / 5.33 / 6.48 / 5.08.
  Coefficients positive and individually significant (z1 +0.06 to +0.10 DU per SD), but F >= 10 only in C0 F1.
  FAILS. (With the OMI-based shock, v3, the near band alone had t ~ 9.8: most of that was shared noise.)
- Lead: z1f negative and significant: C0 F3 -0.149**, F4 -0.130*; C1 F3 -0.148**, F4 -0.126**. Adding the
  lead roughly doubles z1. FAILS.
- PM balance: PM2.5 z1 +0.17 to +0.23 (only * in C0 F1/F3); PM10 z1 +1.9* (C0 F1/F3), +2.3** / +1.9** (C1 F1/F3),
  ~0 under dep x ym FE. Passes at 5% under C0, FAILS under C1 (PM10).
- Sensitivity (months with 1-4 valid days added): F 2.8-7.4, weaker.
- Verdict: fails under both control sets. Independent emission data move municipal OMI SO2 in the right
  direction but too weakly, with a significant (negative) lead. Some sign that PM10 near Manizales rises with
  Ruiz emissions (not robust to dep x ym FE), which would also break exclusion for an SO2 instrument.

## 2026-11-30 — Ruiz OMI shock, non-overlapping municipalities + placebo vents (v6, v7; user request)

- v6_build_nonoverlap.py: 20 munis share OMI cells with Ruiz's vent cells (all within 48 km) and are dropped;
  106 non-overlapping munis within 100 km, 246 at 100-200 km. Placebo vents p1 (6.5,-73.5), p2 (7.5,-75.5),
  p3 (4.0,-73.0), p4 (8.5,-74.0), each >= 270 km from a real volcano. Shock SD: Ruiz 0.288 DU; placebos
  0.073-0.138 DU.
- v7_omi_nonoverlap_fs.do (rules in header). Ruiz FS (z = Es x 1(< 100 km), ref 100-200), F (= t^2, two-way):
  C0 15.8 / 6.8 / 13.5 / 7.5 (F1-F4); C1 12.3 / 5.6 / 10.4 / 6.0. Relevance FAILS (dep x ym FE < 10).
- Lead: z_f ~ 0 everywhere (largest +0.010, F 0.8). PASSES.
- PM balance: PM2.5 never significant at 5%; PM10 NEGATIVE: C0 F2 -1.07**, F4 -1.72***; C1 F4 -0.93**. FAILS.
- Placebo vents (no volcano) also give positive "first stages": p4 F 8.1-11.3 (all ***), p3 F 3.0-7.6,
  p1 F 1.2-4.1, p2 F 1.9-3.2. Pass-through per DU of shock: Ruiz 0.23 (C0 F1); p1 0.32, p4 0.16, p3 0.15,
  p2 0.08. Ruiz is in the placebo range, so its first stage cannot be told apart from spatially correlated
  retrieval anomalies (the 300-600 km background does not remove them).
- Verdict: fails relevance and PM balance; the placebo vents say the remaining signal is mostly retrieval
  noise. Volcano route closed for both PM2.5 and SO2.

## 2026-11-30 — Smoke tracer, step 1: pre-period exposure checks (f1_smoke_exposure.py, user request)

- FIRMS MODIS 2005-2008 downloaded with code/01_download_firms.py (84-90 MB/yr). 1,097,931 detections
  2005-2018 (bbox, type 0, conf >= 30): VEN 424,923; ORI 182,222; AMZ 65,339; other 425,447.
- Seasons 2005-09 (GW-month): VEN peaks Mar (336); ORI Feb (141); AMZ Feb (161). NW Amazon box peaks in Feb,
  not Aug-Sep as I said earlier (that is the southern Amazon, outside the box).
- Merge rule triggered: ORI-AMZ anomaly corr 0.91 (2005-09) -> merged (ORI_AMZ). VEN-ORI_AMZ 0.43. The first run
  stopped at the merge because of a guard I added; replaced by the merge as the rule says, then rerun.
- Weather links: VEN anomaly vs Colombian rain t -0.38 (t-1 -0.14, t+1 -0.18), MEI +0.19, autocorr +0.47;
  ORI_AMZ rain t -0.16, MEI +0.03, autocorr -0.21.
- NNLS exposure (2005-09, net of local fires within 150 km): s_VEN median 0.0013 ug/m3 per GW (14% at zero);
  s_ORI_AMZ 0.0044 (5% at zero); E_i median 0.40 ug/m3 (p10 0.16, p90 0.60).
- (a) Stability: corr(E 2005-07, E 2008-09) = 0.108 (Spearman 0.165); per region 0.355 (VEN), -0.107 (ORI_AMZ).
  FAIL (rule >= 0.5).
- (b) Geography (pop-weighted median E): Amazonia 0.000, Andina 0.469, Caribe 0.214, Orinoquia 0.499,
  Pacifico 0.264. FAIL. Amazonia's zero is partly mechanical: after merging, most ORI_AMZ fires are within
  300 km of Amazonian municipalities and are excluded as local.
- VERDICT: exposure NOT USABLE.
- Descriptive: out-of-sample corr(z, MERRA smoke anomaly 2010-18) 0.30 pooled (slope 1.20), but z = s_i x F(t)
  with unstable s_i, so this comes from the common time series, which year-month FE absorb.

## 2026-11-30 — Coal-mine idea: data on disk and literature check (no estimation)

- SISAIRE PM10 stations (sisaire_pm10_loc_2009_2018.dta): Corpocesar ~20 stations in the Cesar mining corridor,
  most continuous 2009-2018; Corpoguajira ~18 around Cerrejon with gaps (most ~5 months in 2013, 2 in 2016);
  Corpamag ~14 incl. coal-port stations (Santa Marta/Cienaga, "CARBOGRANELES").
- Literature (web search, 4 queries): no study found that uses Colombian coal-mine stoppages/strikes or output
  x wind direction with administrative health data. Found: associational epidemiology in Cesar (SciELO RSAP 2013,
  children in 5 mining municipalities) and the corridor (MDPI IJEM 2024-25, RR 1.157 for ARI hospitalisation per
  PM10); Cerrejon-funded 2025 survey (no PM association; higher risk near the coal railway); bronchitis prevalence
  at Cerrejon (ScienceDirect 2025); engineering PM10 studies at Cerrejon showing downwind increases with NE winds
  (Heliyon 2025; WIT 2018); CALPUFF intake-fraction/health-burden modelling (PMC6087594). Economics on Colombian
  mining is gold (ANPEC 2019 gold prices and infant health; U. Rosario thesis). Methods precedents: Deryugina et al.
  AER 2019 (wind direction IV); China coal-mining downwind fans (JEEM 2026); downwind power plants (China Econ Rev
  2021; JEEM 2024); plant shutdown/strike natural experiments (Utah Valley steel mill 1986-87; US copper smelter
  strike 1967-68).

## 2026-11-30 — Coal-mine events: dates verified, monitor coverage around each event

- Cerrejon strike (Sintracarbon): began 7 Feb 2013 15:00; agreement ~7 Mar 2013; 32 days per Cerrejon's 2013
  sustainability report (some press: 31). First strike since 1990.
- Drummond strike (Sintramienergetica): began 23 Jul 2013; lifted by MinTrabajo Res. 03256 (arbitration),
  operations normalising ~15-16 Sep 2013; 52-53 days (later declared illegal). Stopped production and exports.
- Drummond barge-loading ban: ANLA Res. 0001 of 8 Jan 2014 (last barge-loaded ship 13 Jan); direct loading
  restarted under ANLA supervision 25 Mar 2014; lifting resolution cited as Res. 300 of 31 Mar 2014 (another
  source: Res. 210 of 1 Mar; unresolved). Affects port/rail/exports; whether mining output fell is not documented.
- PM10 coverage (days with data per month; manual samplers, ~every 3 days):
  * Corpoguajira: the 15 main stations report through Dec 2012 and NOTHING Jan 2013 - early 2014. Only
    P_ESTACION Casitas and Patilla-Chancleta (4-5 samples/month) cover the strike. Cerrejon strike ~untestable.
  * Corpocesar: ~17 corridor stations with 6-11 samples/month throughout May-Dec 2013, incl. La Loma (next to
    Drummond's Pribbenow pit), La Jagua, Becerril, Boqueron, Plan Bonito, El Hatillo, Chiriguana, Rincon Hondo.
    Drummond strike testable; La Jagua-area stations near non-struck (Prodeco) mines give a within-corridor
    comparison.
  * Corpamag: 6 Santa Marta/Cienaga stations continuous Oct 2013-Jun 2014, incl. Costa Verde (11.022,-74.246)
    near Puerto Drummond; CARBOGRANELES stops after Oct 2013. Loading ban testable at the port.

## 2026-11-30 — Drummond strike PM10 event study (c1_build_coal_stations.py, c2_drummond_strike.do; user request)

- Design and rule in c2 header. 23 Corpocesar stations (11 within 15 km of a Drummond pit point; pit coordinates
  approximate), 1,418 station-months 2010-2016 (dayspoll >= 4); 10 Corpamag port stations (Costa Verde treated).
  Station-clustered SE; 70 placebo windows (same Jul 9/31-Aug 1-Sep 15/30 profile, windows touching
  2013-04..2013-12 excluded, real strike controlled).
- MAIN near x strike: G1 (station + ym) -0.346 (p 0.003), rank 1/71; G2 (station x calmonth + ym) -0.219
  (p 0.017), rank 8/71. Rule needs rank <= 7 under both -> FAILS by one rank under G2. Passes under G1.
  Continuous exp(-d/10): G1 -1.17 (p 0.0004), G2 -0.76 (p 0.004).
- Downwind (descriptive): near x strike x downwind share (demeaned) G1 -3.26, G2 -2.55 (both p < 0.001): stations
  more often downwind of Drummond's pits fall more, as dust would.
- Event study near x month (G1 / G2): Jul-13 -0.15 / -0.03; Aug -0.28* / -0.16; Sep -0.33*** / -0.27***;
  Oct -0.01 / +0.14. Pre-period noisy: Jan-13 +0.40** (G1), Mar-13 -0.19 / -0.25*.
- Placebo windows beating G2's real estimate include starts 2014-01 (-0.32) and 2014-02 (-0.23), which overlap
  Drummond's barge-loading ban (Jan-Mar 2014), plus 2015-01..03 (-0.34, -0.27, -0.24). Post-hoc observation
  only: treating the ban windows as non-placebos would give rank 6/69 under G2. Not used for the verdict.
- Port (Costa Verde vs other Santa Marta/Cienaga stations): ban +0.20 (rank 63/71) / +0.02 (41/71); strike
  -0.01 (32/71) / +0.11 (52/71). No port effect.
- Verdict by the pre-set rule: not a pass (G2 rank 8 vs <= 7). Substantively: PM10 within 15 km of Drummond's
  pits fell ~20-29% during the strike, concentrated in Aug-Sep 2013, larger at downwind stations, and recovered
  in October.

## 2026-11-30 — Coal production by mine: ANM royalty volumes (download, validation)

- Source: datos.gov.co r85m-vv6c "ANM Volumen de Explotacion de Minerales Asociados a Pagos de Regalias"
  (quarterly, by municipality x project, tonnes, 2012 -> present; preliminary, revised as reports arrive).
  Downloaded 2026-11-30 via the public SODA API: coal rows for Cesar, La Guajira, Magdalena (2,122 rows) ->
  data/raw/anm/anm_volumen_regalias_carbon_cesar_guajira_magdalena.csv.
- Use REGALIAS rows only: COMPENSACION rows carry 0 volume (212 quarter-groups have both).
- Projects include Drummond (El Descanso: Becerril/Codazzi/La Jagua; La Loma: La Jagua/Chiriguana; El Corozo),
  Prodeco Calenturitas (La Jagua/Becerril), CNR El Hatillo and La Francia (El Paso), Carbones de La Jagua,
  Consorcio Minero Unido, Norcarbon, El Tesoro, Cerrejon (Albania/Barrancas/Hatonuevo areas).
- Validation against known events: Cerrejon Q1-2013 4.50 Mt vs ~9 Mt normal (strike Feb-Mar); Drummond
  Q3-2013 3.27 Mt vs ~6 Mt (strike Jul-Sep). Drummond Q1-2014 8.59 Mt (loading ban): no drop in mining output.
- Gap: no 2010-2011. DNP royalty liquidation (huta-f6fb; municipality x period, mixed monthly/quarterly
  reporting) also starts 2012; saved as data/raw/anm/dnp_liquidacion_carbon_cesar_guajira.csv.

## 2026-11-30 — ANM/DNP coal data re-downloaded for all departments (user request)

- The earlier extract was filtered at download to Cesar/La Guajira/Magdalena with a "CARB" text match (my choice;
  it also caught 1 calcium-carbonate row). Replaced by full extracts; filtering now happens in analysis code.
- data/raw/anm/anm_volumen_regalias_carbon_all.csv: r85m-vv6c rows with recurso_natural in (CARBON, CARBON TERMICO,
  CARBON METALURGICO, CARBON ANTRACITA): 9,438 rows (= server count), 12 departments, 152 municipalities, 26
  project names, 2012 -> present. Downloaded 2026-11-30 (preliminary data; ANM revises).
- data/raw/anm/dnp_liquidacion_carbon_all.csv: huta-f6fb, recursonatural CARBON, 3,450 rows.
- Old filtered files deleted.
- Royalty tonnage 2012-2018 (Mt/yr): Cesar 45-51, La Guajira 31-35, Cundinamarca 2.4-3.0, Boyaca 1.9-3.1,
  Norte de Santander 1.9-3.1, Cordoba 0.0-1.2, Antioquia 0.2-0.5, Santander 0.1-0.4, others ~0.
- Outside Cesar/La Guajira (and Paz del Rio in Boyaca), volumes are reported as "PRODUCTORES" by municipality,
  not by mine: interior coal is many small (mostly underground) producers, usable only at municipality level.

## 2026-11-30 — Production-based coal instrument, PM10 first stage at monitors 2012-2018 (c3, c4; user request)

- c3_build_production_iv.py: ANM royalty Mt by mine x quarter (missing project-quarter = 0; El Hatillo none
  2014Q1-2016Q4); 5 Cesar mine points (approximate) + Cerrejon as one complex; unassigned 0.66 Mt (PRODUCTORES).
  20 Corpocesar + 18 Corpoguajira stations, 2,140 station-months. z10 = sum exp(-d/10) x Mt; Cesar z10 SD 1.55
  overall but 0.28 within station.
- c4_production_fs.do (rule in header: b > 0, p < 0.05, F >= 10, rank <= 2 of 22 vs time-shift placebos, lead n.s.;
  both G1 and G2).
- Cesar: G1 z10 +0.104 (p 0.032, F 5.3), placebo rank 3/22; G2 +0.053 (p 0.37, F 0.9), rank 6/22. FAILS.
  Excluding strike quarters (2013Q1, Q3): G1 +0.058 (p 0.30), G2 +0.018 (p 0.79) -> the signal is the strike.
  z20: G1 +0.095 (F 8.0), G2 +0.038 n.s.; downwind-weighted zdw ~0. Lead: G1 z10_f +0.025 n.s.; G2 +0.084 (p 0.06).
- La Guajira (descriptive): z10 negative (G1 -0.063, G2 -0.082*), lead z10_f -0.116*** (F ~22-25): not
  interpretable (one complex at a rough point, monitor gaps in 2013 and 2016, ranks 18-20/22).
- Verdict: quarterly royalty tonnage does not move PM10 near the pits apart from the 2013 Drummond strike.
  Plausible reasons: little within-station variation; royalty tonnage is coal declared, while dust comes mainly
  from overburden removal and haul roads (strip ratios ~10:1), which tonnage tracks only loosely except when a
  mine stops entirely.

## 2026-11-30 — Overburden (esteril) data by mine: search (nothing downloaded)

- No public time series of overburden by mine found. datos.gov.co has no ANLA technical datasets (only
  information-asset and classified-information registers). Compliance reports (ICA) sit in licence case files
  in ANLA's SILA/VITAL systems (e.g. LAM3271 Calenturitas; LAM0027, LAM2622, LAM3199, LAM1862 cited for the
  Plan Bonito/El Hatillo/Boqueron resettlement area), reachable by petition, not bulk download. ANLA follow-up
  rulings (autos, PDFs) quote ICA figures for the periods reviewed: hand-coding only, typically annual or
  semi-annual. Scattered figures: 53.97 Mm3 overburden planned for 2012 (Indepaz profile, operation unclear);
  ~500 Mm3 to extract ~50 Mt at La Loma (old El Tiempo projection, ~10 m3/t).
- Cerrejon sustainability reports (2015-2017 etc.) describe the method; overburden figures not seen in snippets.
- Conclusion: at best annual per mine, which cannot carry an instrument with year-month FE.

## 2026-11-30 — Coal production instrument, MUNICIPALITY first stage on PM2.5 and PM10 (m1, m2; user request)

- m1_build_muni_coal.py: 86 municipalities within 150 km of a mine point (7 within 25 km: La Jagua, Hatonuevo,
  Barrancas, Albania, Becerril, El Paso, Fonseca); distances from cabeceras (understates La Loma, a corregimiento
  of El Paso). z10 SD 0.595 overall, 0.078 within municipality.
- m2_muni_coal_fs.do (rule in header; W0 controls incl. BLH/cloud; two-way clustering). PM2.5: 86 munis; PM10:
  22 munis (13 within 50 km), 1,431 muni-months.
- WashU PM2.5: z10 G1 +0.16 (p 0.74, F 0.1), rank 9/22; G2 -0.14 (p 0.68), rank 15/22. FAILS.
  No-strike: -0.97 / -0.52 n.s. strike_d +10.3 (p 0.10) / +3.1 n.s.
- PM10: z10 G1 -0.53 (p 0.81), rank 15/22; G2 +0.53 (p 0.76), rank 11/22. FAILS. No-strike z10 NEGATIVE:
  -7.6 (p 0.001, F 14.6) / -4.2 (p 0.018). Lead G2 z10_f -3.4 (p 0.03). strike_d -56.5 (p 0.03) / -34.7 (p 0.11):
  at 20 km (weight 0.135) about -7.6 ug/m3, consistent with the station result.
- Verdict: production does not move municipal PM2.5 or PM10; the only coherent signal is the Drummond strike in
  municipal PM10 (G1), which comes from the same Corpocesar monitors.

## 2026-11-30 — Catalogue of coal production interruptions, Cesar and La Guajira (user request)

- Method: (1) ANM royalty volumes by project and quarter, flagged quarters >30% below a centred 9-quarter rolling
  median (2012-2019); (2) web searches by mine, event type (strikes, rail/port, blockades, security, weather,
  legal) and year; each data flag checked against sources.
- Saved: UpwindFireIV_data/explore_alt_iv/coal_events_catalog.csv (16 entries; dates, mines, evidence, ANM signal,
  confidence, exogeneity).
- Usable, labour/contract/regulatory, dated: E04 Fenoco rail strike 23 Jul-~14 Aug 2012 (Drummond cut operations,
  ~2,000 sent home; Prodeco also affected; ANM drops); E05 CNR La Francia closed Jan 2013-Jan 2014; E06 Cerrejon
  strike Feb-Mar 2013 (no monitors); E08 Drummond strike Jul-Sep 2013 (tested); E09 port ban Jan-Mar 2014 (mining
  continued); E01 Fenoco strike 24 Mar-~19 Apr 2009 (pre-ANM). Partial: E10 Drummond reduced rate from May 2014
  linked to night-train restrictions at Bosconia (T-672/14).
- Not usable: E12 Cerrejon 2015 drought slowdown (weather/air-quality triggered); E16 2010-11 rains.
- Unexplained/accounting: E11 Cerrejon area reallocation 2014; E13 El Hatillo idle 2014-2016 (cause not found);
  E14 La Jagua 2017Q4; E15 CMU 2013Q1. Short security events: E02, E03, E07 (FARC rail attacks, Cerrejon).

## 2026-11-30 — Multi-event station test: Fenoco 2012 (E04), La Francia 2013 (E05), Drummond 2013 (E08)

- e1_build_multi_event.py / e2_multi_event.do (rules in header). La Francia point from GEM wiki (9.6523,-73.5348,
  "exact"; Wikipedia's point ~25 km west treated as a general marker). Normal size (Mt/q): La Loma 4.83, El
  Descanso 1.96, Calenturitas 2.47, La Jagua 1.49, La Francia 0.68. Z = sum exp(-d/10) x Q x fraction stopped.
  23 Corpocesar stations, 1,418 station-months 2010-2016; 49 joint circular-shift placebos (18-66 months).
- Pooled Z: G1 -0.129 (p 0.019), rank 1/50; G2 -0.057 (p 0.21), rank 7/50. Rule needs rank <= 4 and p < 0.05 in
  both -> FAILS (passes G1 only).
- New events only (Z_new = E04 + E05): G1 -0.058 (p 0.49), rank 11/50; G2 +0.052 (p 0.48), rank 36/50. Nothing.
  E04 alone: -0.020 (p 0.82) / +0.112 (p 0.10). E05 alone: -0.128 (p 0.43) / -0.064 (p 0.68).
  E08 alone: -0.216 (p 0.0004) / -0.140 (p 0.004). The pooled result is the Drummond strike.
- Reading: the 2012 rail strike did not lower PM10 near the pits (mines cut operations only after stockpiles filled,
  timing within Jul-Aug uncertain, and stockpile handling continues); La Francia is small (max weight 0.46 Mt/q),
  so its test has little power. No new event replicates the Drummond strike.

## 2026-11-30 — VIIRS night lights at the pits (n1_download_viirs.py, n2_viirs_pits.py; user request)

- VNP46A3 v002 monthly, tiles h10v07/h10v08, 2012-01..2018-12: 168/168 granules; subsets saved to
  data/raw/viirs_vnp46a3/ (full tiles not kept). Quality 0/1 kept (2 gap-filled, 255 fill dropped); 95-100% kept.
- Light = mean radiance within 4 km of each pit point (8 km robustness), towns masked (2 km around cabeceras and
  La Loma village); ln(light + 0.1); mine FE + month FE.
- Rule (4 km, Drummond strike): bD -0.258, rank 6/70 with cutoff <= 6 -> VALID by the narrowest margin.
- Not robust: 8 km bD -0.037, rank 25/70. Cerrejon strike: 4 km -0.148, rank 30/74; 8 km -0.469, rank 8/74.
- Monthly path 2013 (demeaned): El Descanso -0.17/-0.18/-0.23 in Jul-Sep but also -0.28 Jan and -0.33 Nov;
  La Loma only Sep -0.20. Within-mine corr(quarterly light, royalty Mt): El Descanso +0.55; others +0.04..+0.23.
- Reading: night lights carry some activity signal at El Descanso, but the strike validation passes only at 4 km,
  by one rank, and fails at 8 km and for Cerrejon. Too noisy to serve as a continuous mine-activity measure.

## 2026-11-30 — Drummond strike health reduced form (h1_build_strike_health.py, h2_strike_health.do; user request)

- Rules in h2 header. 86 municipalities within 150 km, 9,288 muni-months 2010-2018; S = exp(-d_drum/10) x strike
  share (w_drum: La Jagua 0.138, Becerril 0.081, Chiriguana 0.075, El Paso 0.068); Cerrejon strike and W0
  controlled; two-way clustering; 94 placebo windows per cell; responds = b < 0, p < 0.05, rank <= 9.
- NO outcome responds under the rule, in either model or FE.
  * Respiratory c10: RFl -3.06 (p 0.13, rank 24/95) / -1.99 (p 0.38, 34/95); RFp -1.38 (p 0.44, 30/95) / -2.10
    (p 0.33, 24/95). At La Jagua (w 0.138) RFl -3.06 ~ -0.42 IHS points in a full strike month, but imprecise.
  * Cardiovascular c9: RFp -3.01 (p < 0.001) / -3.47 (p 0.019) but ranks 30/95 and 25/95: placebo windows give
    similar values. RFl +0.77 / +2.46 n.s.
  * Mental c5: RFl +5.74 (p 0.006) / +5.56 (p 0.11), positive (more visits during the strike); RFp ~0.
  * Placebos c11a, c19, c12: positive, n.s. for S.
- Reported (not in rule): near30 binary: c9 RFp -0.336*** / -0.398***, c12 RFl +0.264** (G2), c5 RFl +0.558*** (G1).
  One-month lag L: placebo outcomes positive and significant (c11a RFl +7.8** / +9.3**, c19 +3.1*** / +4.2***,
  c12 +3.4* / +5.2**), c5 RFl +5.0*** / +6.6**, c9 RFp -2.9*** / -3.6**.
- Reading: no detectable health response to the strike that the placebo windows and placebo outcomes would
  support. The significant c9 Poisson estimates are matched by placebo windows; the lagged term moves placebo
  outcomes as much as treatment outcomes; mental visits rise during the strike (consistent with the income/stress
  channel, not pollution).
