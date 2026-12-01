# Build log — upwind-fire instrument for PM2.5

Every decision and deviation from the spec is recorded here, newest at the bottom of each section.

## 2026-10-15 — Session 1: setup, reconnaissance, no ERA5/MERRA-2 downloads yet

### Layout (deviation from spec §8)
- Spec §8 puts `data/` and `code/` at the project root. On Windows paths are case-insensitive, so they
  would merge into the paper's existing `Data/` and `Code/` folders. **Code and outputs** therefore go
  in `Upwind_fire_IV/` (inside the OneDrive project), with the spec's sub-structure
  (`code/`, `output/{tables,figures}/`, `output/build_log.md`).
- **Raw, intermediate and final data** go **off OneDrive**, at
  `C:\Users\PABLOORD\UpwindFireIV_data\data\{raw/{firms,era5,merra2,washu,dane,dem,outcomes},intermediate,final}`.
  Same convention the project already uses for the 5.8 GB WashU grids
  (`C:\Users\PABLOORD\SatPM25_V6GL03\`, see `Code/01_data_cleaning/06_satellite_pm25/README.md`).
  All paths are in `code/config.py`.

### Python
- No Python on PATH. Anaconda base (`C:\ProgramData\anaconda3`, Python 3.13) lacks geopandas, cdsapi,
  netCDF4, rasterio. Created a dedicated conda env at `C:\Users\PABLOORD\UpwindFireIV_data\env`
  (conda-forge, Python 3.12) so base is untouched.

### Unit tests (spec §4.2–4.4) — all pass
`code/tests/test_core.py`, functions in `code/fireiv_core.py`.
- WD: (−5,0)→90, (0,−5)→0, (5,0)→270, (0,5)→180. ✔
- Bogotá→Yopal: bearing **69.39°**, distance **198.4 km** (spec: 69±2°, 197±5 km). ✔
- Δ(θ=350, WD=10) = 20. ✔
- Extra: vector mean of winds from 350° and 10° gives 0° (angle mean would give 180°); great-circle
  interpolation endpoints/midpoint; band edges (50 inclusive, 150/400 to the upper band, 1000 kept).

### Fires (spec §3.2)
- Automated route found: FIRMS yearly archive `data/country/zips/modis_<YYYY>_all_countries.zip`,
  public, no login. Downloaded 2014 (77.9 MB) and 2015 (83.2 MB), unchanged, CRC-checked.
- Fields present: latitude, longitude, acq_date, acq_time, confidence, frp, type (+ others).
- **Flag:** every record carries `version = 6.2`, not 6.1. FIRMS has evidently reprocessed its MODIS
  standard archive. The spec says C6.1. Awaiting decision (see open questions).
- **Flag:** the per-country files contain only detections assigned to a country, so detections over
  the sea are absent. For type-0 vegetation fires this should be immaterial; type 3 (offshore) is dropped anyway.
- 2015, bbox (−6..14 N, −82..−58 E): 94,497 detections; type 0 = 80,913, type 2 = 13,309, type 1 = 127,
  type 3 = 148. Countries: Venezuela 50,213; Colombia 24,369; Brazil 12,458; Ecuador 2,149; Panama 2,050;
  Guyana 1,833; Peru 1,286; Trinidad 118; small islands < 20. conf ≥ 30: 94.1%; conf ≥ 80: 28.2%.
  Monthly counts peak in March (17,291), with a trough in June–July. That is the expected llanos dry-season pattern.

### Cabecera points (spec §3.1)
- No user file provided yet. Downloaded DANE DIVIPOLA (`datos.gov.co` gdxc-w37w, cut 30-Dec-2024,
  1,122 municipalities) which carries cabecera lon/lat (decimal-comma strings). Spot check:
  Bogotá 4.6493, −74.1070; Medellín 6.2466, −75.5818; Yopal 5.3271, −72.3961; Barranquilla 10.9780, −74.8155;
  Villavicencio 4.1264, −73.6226. These match the urban centres. They will be point-in-polygon checked against
  `MGN_ADM_MPIO_POLITICO.shp`, which the project already uses for municipal polygons.

### PM2.5 (spec §3.4)
- WashU **V6.GL.03** SA monthly 0.01° grids for 2009–2018 are already on disk (120 files,
  `C:\Users\PABLOORD\SatPM25_V6GL03\raw_monthly_SA`). They are reused rather than re-downloaded.
  Polygon means already exist (`Data/30. SatPM25_V6GL03/satpm25_muni_month_2009_2018.csv`), but the
  **5 km cabecera buffer** version still has to be built. Known pitfalls from that build: −999.9 no-data
  carries no `_FillValue`, and the SA grid is cut at 13.005 °N, which clips Providencia.
- MERRA-2 M2TMNXAER needs an Earthdata login (GES DISC is reachable).

### Outcomes (spec §3.5)
- Spec refers to "Section 0" for the outcomes file and estimation language; **Section 0 was not
  included in the spec received.** RIPS files exist in `Data/10. Rips/` (wide muni × month CSVs by
  ICD chapter: c5 mental, c5_f30/f40, c9 circulatory, c10 respiratory, c11/c11a appendicitis, c12, c19;
  `numpat` / `numatten`). Not inspected further or merged pending instructions.

### Disk estimate (spec §3.3), reported before any ERA5 download
Grid 81 × 97 = 7,857 cells at 0.25°; 3,318 days (2009-12-01 to 2018-12-31); 109 monthly chunks per dataset.

| Item | Values | Size |
|---|---|---|
| ERA5 pressure levels: u, v × 4 levels × 8 steps/day | 1.67 × 10⁹ | 3.3 GB (GRIB, 16-bit) to 6.7 GB (float32 NetCDF) |
| ERA5 single levels: 7 vars hourly | 4.38 × 10⁹ | 8.8 GB (GRIB) to 17.5 GB (float32 NetCDF) |
| MERRA-2 M2TMNXAER, 5 vars, bbox-subset, 108 months | — | < 0.1 GB subset (≈ 12 GB if whole global files) |
| FIRMS MODIS 2009–2018 | — | ≈ 0.8 GB |
| FIRMS VIIRS 2012–2018 (optional) | — | ≈ 3–5 GB |
| SRTM 90 m tiles covering Colombia | — | ≈ 0.5 GB |
| Intermediate (cabecera series, daily fields, pair files) | — | ≈ 3–8 GB |
| **Total new** | | **≈ 17–38 GB** (free on C: 260 GB) |

ERA5 requests: 218 total (109 per dataset), each well below the CDS field limit.

### Env ready
- `C:\Users\PABLOORD\UpwindFireIV_data\env\python.exe` (conda-forge, Python 3.12): numpy, pandas, xarray,
  geopandas, shapely, pyproj, scikit-learn, scipy, pyarrow, netCDF4, h5netcdf, rasterio, cdsapi,
  matplotlib, pytest all import; `pytest code/tests` → 6 passed. `config.py` sets GDAL_DATA/PROJ_DATA
  because the env is called by path rather than activated.

## 2026-10-16 — Session 2: CDS access, ERA5 test-period download

- `C:\Users\PABLOORD\.cdsapirc` created by the user. It initially contained the PowerShell wrapper
  lines and a duplicate bare token; rewritten to the two required lines (`url:`, `key:`). Token is
  valid; the first request was refused with "required licences not accepted", and the user then
  accepted the ERA5 licences.
- Tiny test retrievals succeeded for both datasets (single levels 41 s, pressure levels 55 s; one
  time step, 1°×1° box near Bogotá, T2m 16.0 °C). New-CDS NetCDF uses `valid_time` and
  `pressure_level` as dimension names.
- `code/01_download_era5.py`: 3 requests per month (PL u/v 3-hourly; SL instantaneous
  u10/v10/sp/t2m/d2m hourly; SL accumulated tp/ssrd hourly). **Deviation in packaging only:** the spec
  lists the seven single-level variables as one download; they are split in two because CDS delivers
  a mixed instantaneous/accumulated request as a zip of two NetCDFs. Content is identical.
  Validation = all variables present, all 4 levels (PL), and days × steps time stamps; `.part` then rename.
- Started download for the test window **2014-12 to 2015-03** (12 requests). Dec 2014 is included
  because fires detected late in December can arrive in January (travel time up to 72 h).
- ERA5 test window downloaded: 12/12 files valid (one automatic retry after a CDS 502). Actual size
  ≈ 103 MB per month (PL 34 + SL-inst 55 + SL-accum 14) → **full 109 months ≈ 11 GB**, the low end of
  the estimate. Throughput ≈ 4 months / 30 min with 4 parallel requests → ~14 h for the full period.

### Env launcher
- Calling `env\python.exe` by path without activation crashed numpy's BLAS (`0xc06d007f`, DLL
  procedure not found) inside `rasterio.index`, and GDAL could not find its data because `geopandas`
  is imported before `config`. All scripts now run through `code/envpy.sh`, which puts the env's
  `Library\bin` etc. on PATH and sets GDAL_DATA / PROJ_DATA.

### DEM
- `code/01_download_dem.py`: SRTM GL3 (90 m) 1°×1° tiles from the OpenTopography public S3 mirror;
  only the 96 tiles that contain a cabecera (161 MB); none missing. One connection reset mid-run →
  added urllib3 retries with backoff. Elevation = SRTM pixel at the cabecera (3×3 valid mean if void;
  no voids occurred). Range 0–3,248 m.

### Municipalities (`code/02_build_munis.py` → intermediate/munis.parquet)
- 1,122 DIVIPOLA points vs 1,122 MGN polygons. **DIVIPOLA-only:** 27493 Nuevo Belén de Bajirá (no
  polygon; its point falls in 27615 Riosucio). **Shapefile-only:** 94663 Mapiripana (no DIVIPOLA
  point). 1,120 / 1,122 points fall in their own polygon; the exceptions are 27493 (above) and 13440
  Margarita, whose point is just across the Magdalena, in 47318 Guamal. Not resolved yet.
- Mean ERA5 `sp` at the nearest cell is **provisional**: only Dec-2014–Mar-2015 are on disk. It will be
  recomputed on 2010–2018 after the full download. Seasonal sp variation in the tropics is ~2 hPa, so
  assignments should barely move.
- **The spec's level rule cannot be met with 850/775/750/700 for 157 municipalities.**
  ERA5 cell orography is smoother than the terrain; the gap between ERA5 sp and the standard-atmosphere
  pressure at the SRTM elevation runs from −166 to +118 hPa.
  - 3 municipalities (52356 Ipiales, 52585 Pupiales, 52224 Cuaspud; one ERA5 cell, sp 693 hPa): even
    700 hPa is **below the model surface**.
  - 154 at 700 hPa with margin < 50 hPa (median 26; mostly Boyacá 73, Cundinamarca 39, Nariño 19),
    including Bogotá (sp 733 → margin 33).
  - 106 moved to a higher level than their elevation band gives (775→700: 97; 850→775: 93 of the
    total 203 moved_up across bands; 850→750: 4; 850→700: 9). Medellín: band 775, ERA5 sp 798.8 → 750 fails
    by 0.8 hPa → 700.
  - Provisional handling: keep 700 and flag `lt50_margin` / `below_surface`. **Awaiting decision**
    (option: add 650 and 600 hPa to the PL download, ~+1.7 GB).

### Fires (`code/02_build_fires.py` → intermediate/fires/fires_YYYY.parquet)
- 2014: 83,370 kept; 2015: 76,204 kept (type 0, confidence ≥ 30, local year). c80 ≈ 27%.
  All version 6.2. Detection hours (UTC) cluster at the Terra/Aqua overpasses (~03, 06, 15, 18 UTC).
  FRP median 18.7 MW, p99 226, max 2,585.
- Fires on local 31 Dec of year Y detected 00–05 UTC on 1 Jan Y+1 come from the Y+1 zip. For 2015
  that zip is not yet downloaded, so 2015-12-31 is slightly incomplete. This does not affect the
  Jan–Mar 2015 test.

### User decisions 2026-10-16
1. **Add 650 and 600 hPa** to the pressure-level download (`PL_LEVELS = 850, 775, 750, 700, 650, 600`).
   The spec's level rule is unchanged; levels above 700 are used only when the band level fails the
   50 hPa margin. Result: every municipality now meets the rule (no `lt50_margin` or `below_surface`).
   Levels: 850 → 424, 775 → 282, 750 → 73, 700 → 186, 650 → 154, 600 → 3 (the Nariño cell).
   Bogotá 650, Medellín 700, Barranquilla, Villavicencio and Yopal 850. 360 municipalities are `moved_up`
   from their elevation-band level. PL files are now 59 MB/month → **full ERA5 ≈ 14 GB**.
2. **Universe = the shapefile's 1,122 municipalities.** Dropped 27493 (DIVIPOLA only). 94663 Mapiripana
   uses its polygon's representative point (`point_source = "polygon_interior"`); its SRTM tile
   N02W071 was added (97 tiles). 13440 Margarita keeps its DIVIPOLA point, `in_own_polygon = False`.

### Instrument engine (`code/02_build_instrument.py`, `code/fireiv_wind.py`)
Decisions where the spec leaves room (all also in the script docstring):
- Full 3-hourly path averaging for B2/B3; the daily-field fallback has not been needed so far
  (runtime to be confirmed on the test).
- "Mean wind speed over the first 24 h" = mean over the 9 steps from detection of the speed of the
  wind actually used (B1: cabecera; B2/B3: vector mean of the 5 path points at each step).
  T = d / (speed × 3.6 km/h per m/s), clipped to [3, 72] h.
- Window = 3-hourly ERA5 steps from round(t_det/3 h) to round((t_det + T)/3 h), inclusive.
- Calm steps count in the denominator and contribute 0 to every share, including `cos`.
  Downwind analogues: `w30` → Δ ≥ 150, `w60` → Δ ≥ 120, `cos` → max(0, −cos Δ).
- Arrival month = local (UTC−5) month of t_det + T. `tot_frp_b` is assigned to the **same arrival month**
  (computed with the main wind), so up ≤ tot holds and up/tot is a pure direction share.
- `_10m` uses 10 m winds (hourly subsampled to the 3-hourly PL times) for the wind, the path average,
  the travel time **and** the arrival month. `_c80` = same computation restricted to confidence ≥ 80.
- Fires near a month end need winds up to 72 h later, so ERA5 is needed one month past the panel
  (test: 2015-04; full run: through 2019-01).
- Tests: `code/tests/test_engine.py` checks uniform synthetic winds (upwind east fire → share 1;
  downwind west fire → downwind 1; calm → 0 with travel capped at 72 h; fast wind → 3 h floor;
  arrival month in local time at a year boundary). 10/10 tests pass.

### CDS throttling
- A second downloader started while the first was running had all 3 jobs rejected:
  "Number queued requests for this dataset is temporarily limited". `01_download_era5.py` now waits
  and resubmits on that message (exponential backoff 1 → 15 min, 10 tries). Run one downloader at a time.

### Weather (`code/02_build_weather.py`) — written, not yet run (waits for 6-level PL files)
- Bilinear at the cabecera; local days/months (UTC−5). RH from Magnus (17.625, 243.04).
  Wind sectors: share of **all** 3-hourly steps that are non-calm in each 45° sector, plus `wcalm`;
  the 9 shares sum to 1.

### PM2.5 (`code/02_build_pm25.py`)
- Polygon means reused from the project's existing WashU build (same raw grids).
- 5 km buffer: mean of valid cells whose centre lies within 5 km of the cabecera. Test months:
  mean 63.8 cells, valid share ≈ 1.00. Missing only for **88564 Providencia** (north of the SA grid's
  13.005 °N edge; not patched for the buffer).

### Engine checks and runtime (2026-10-16)
- All 6-level PL test files in (Dec 2014 59 MB, Jan 58, Feb 52, Mar 60).
- Engine gather vs `xarray.interp` at the cabecera (Bogotá 650 hPa, Villavicencio 850 hPa, Feb 2015):
  max abs difference **0.0** for u and v. Full-universe vs 5-city subset run for Feb 2015: identical
  keys, max abs difference **0.0**.
- **Runtime:** Feb 2015 for all 1,122 municipalities: 11,322 fires, 8.29 M pairs, **208 s**, ~1.8 GB RAM.
  → full 109 months ≈ 4–5 h single process. **Full 3-hourly path averaging is kept; the daily-field
  fallback is not used.**
- Plausibility, 5 test cities:
  - Jan 2015: B3 upwind share 0.44–0.92, downwind ≤ 0.01. Consistent with easterly flow and fires to the east.
  - Feb 2015: B2 flips toward downwind (Bogotá 0.48, Villavicencio 0.64, Yopal 0.32). Checked: winds are
    still easterly (Bogotá 650 hPa vector mean from 109°; Villavicencio 850 hPa from 47°, 78% NE). B2 FRP
    rises 4–5× (Bogotá 26.7k → 100k MW; Villavicencio 25.9k → 131k), and 57–64% of it lies due **south**
    (the Meta–Guaviare–Caquetá deforestation arc), downwind of NE trades. A real feature, not a bug.
  - Barranquilla 850 hPa, Jan 2015: mean 2.8 m/s and 26% calm, while 10 m winds are 8.6 m/s. Verified directly in
    ERA5: the Caribbean low-level jet core is offshore (12 °N: 15.4 m/s at 850). On the Caribbean coast
    850 hPa may sit above the shallow trade layer; the `_10m` version is the relevant check there.
- Weather Jan–Feb 2015: ~3 s/month. tbin days sum to month length; sectors + calm sum to 1.
  Medellín t2m 18.2 °C (ERA5 cell higher than the city; known gridding bias).
- `code/02_build_panel.py` written and tested on Jan–Feb: 132 columns; up ≤ tot holds.

### Test run, Jan–Mar 2015 (spec §2) — complete, awaiting user review
- Cities: the four in the spec plus Villavicencio (from §6). ERA5 2015-04 downloaded for the window tail.
- Outputs: `output/test/panel_test_2015q1.parquet` (15 rows × 132 cols), `test_table.csv/.md`,
  `test_frp_direction.png`; generator `code/02_test_report.py`. `tabulate` added to the env.
- Internal checks: up ≤ tot in all rows; w30 ≤ w45 ≤ w60 in all rows; the 10 m upwind share is below the
  transport-level share in 45 of 45 rows (surface winds are weaker and veer, so more steps are calm or off-axis).
- Pattern: March 2015 is the peak (B3 FRP 296k–378k MW per city). Upwind B3 FRP rises Feb → Mar in all
  five cities, and WashU PM2.5 (5 km buffer) also peaks in March in Bogotá (19.2 → 22.8 → 25.9),
  Medellín (19.5 → 21.0 → 29.0) and Yopal (11.9 → 16.0 → 20.4). Barranquilla is flat (14.7 / 13.7 / 14.9).
  Three months prove nothing; the §6 validation on 2010–2018 is the real check.
- Node.js is not installed, so the dataviz palette validator could not be run; the figure uses the
  reference palette's validated slots 1–2 (blue/orange) plus neutral gray.

## 2026-11-12 — Full ERA5 download
- A downloader for 2009-12 to 2014-05, started from another (closed) session at 11:04, was found still
  running (PID 18696) with no files written yet. At the user's request it was stopped; no `.part` files
  were left behind. CDS jobs it had already queued may still be served on the CDS side, but nothing
  will collect them.
- Restarted from this session for the **whole period 2009-12 → 2019-01** (2019-01 = tail for fires
  arriving up to 72 h after 2018-12-31). The 15 test-window files are skipped as valid.
  Progress log: `C:\Users\PABLOORD\UpwindFireIV_data\data\raw\era5\download_2009-12_2019-01.log`.
- First restart failed at once: CDS rejected every job with a new wording, "Maximum number queued
  requests for this dataset has been reached. Please configure your scripts to request data
  sequentially". The retry matched only "temporarily limited". The account queue held 2 orphaned
  `accepted` jobs (one per dataset) from the stopped process; cancelling them via the API was not
  permitted from this session, so they were left to finish on their own.
- Fix in `01_download_era5.py`: throttle detection matches both wordings; backoff capped at 10 min with up
  to 60 tries; parallelism cut from 4 to 2 workers. Restarted 2009-12 → 2019-01 (same log file).

### 2026-11-12 ~15:50 — ERA5 download switched from monthly to calendar-year requests (deviation from spec "monthly chunks")
- Why: CDS queue, not transfer, dominates. The ERA5 single-levels dataset was at its cap of 100 running requests with 2,776 queued (CDS request page, ~15:40 local); our Dec-2009 pressure-level request waited ~4.5 h before running and the Dec-2009 single-level request ~3.5 h without starting. Monthly = 330 requests ≈ weeks; yearly = 31 requests.
- User cancelled the two queued Dec-2009 single-level requests on the CDS web page; downloader (PID 47252) was stopped first so it would not resubmit. era5_pl_200912.nc (58 MB, valid) is kept.
- New raw file names: era5_{kind}_YYYYMM-YYYYMM.nc (one per calendar year; Dec 2009 and Jan 2019 are single-month chunks named era5_{kind}_YYYYMM.nc). Files remain unchanged CDS deliveries.
- Readers (fireiv_wind.load_pl/load_10m, 02_build_weather, 02_build_munis.mean_sp) now go through code/era5_io.py, which maps each month to a monthly file if present, else the chunk file containing it. Checked: load_pl on Jan–Feb 2015 bit-identical to direct reads; weather_201502 rebuilt with max abs diff 0.0 vs saved file; 10/10 tests pass.
- Request-size limit per CDS request not verified in advance (yearly pl ≈ 35k fields, sl_inst ≈ 44k); a cost rejection would fail immediately and fall back to half-years.
- Workers raised 2 → 3 (CDS accepted two concurrent single-level requests from this account, so the per-dataset limit is not 1).
- ~15:40 result: yearly pl and sl_inst rejected by CDS ("403 cost limits exceeded ... request is too large"); yearly sl_accum accepted. Chunk sizes now per kind (CHUNK_MONTHS in 01_download_era5.py): pl 6 months (17.9k fields), sl_inst 4 months (14.9k), sl_accum 12 months (17.9k) — all at or below the size known to be accepted. Total ≈ 60 requests.
- The first (yearly) process is left running: it holds the accepted Dec-2009 sl and 2010 sl_accum requests and will fetch all sl_accum years plus the Dec-2009 / Jan-2019 single-month chunks; its pl and sl_inst year requests fail immediately. A second process fetches pl and sl_inst for 2010-01..2018-12 in the smaller chunks (no file overlap with the first). Log: download_pl_slinst_2010-2018.log.
- ~15:41: pl 6-month chunks (17.9k fields) also rejected — the pressure-levels dataset has a lower cost limit than single levels. pl 3-month chunks (8.9k fields) accepted. Final chunking: pl 3 months, sl_inst 4 months, sl_accum 12 months (≈ 36 + 27 + 9 + ends ≈ 75 requests). Three processes running: (1) download_2009-12_2019-01.log — Dec 2009, Jan 2019, sl_accum years; (2) download_pl_slinst_2010-2018.log — sl_inst 4-month chunks (its pl tasks failed on size and are superseded); (3) download_pl_2010-2018.log — pl 3-month chunks. CDS accepted 9 concurrent requests from this account, so the per-user queue limit is higher than assumed earlier.
- ~16:45 correction: the 3-month pl and 4-month sl_inst requests were accepted for a moment and then rejected with "Maximum number queued requests for this dataset has been reached. Please configure your scripts to request data sequentially" — pl included, although no pl request was queued. The effective limit is therefore ~3 queued requests per user across ERA5 datasets, not "per dataset" and not 9 (my 15:41 note was wrong). The 3 slots are held by process (1) (Dec-2009 sl_inst, Dec-2009 sl_accum, 2010 sl_accum).
- Processes (2) and (3) stopped (none of their requests was queued at CDS, so no orphans). Downloader changed: starts every kind at 12 months and halves a chunk automatically on "cost limits exceeded"; throttle retries raised from 60 (~10 h) to 1000 (~7 days), since with 3 slots a request can wait many hours for one; 2 workers. Relaunched for pl, sl_inst 2010-01..2018-12 → download_pl_slinst_2010-2018_v2.log. Process (1) still has the old 60-retry cap; any of its sl_accum years that time out will be re-run (finished files are skipped).
- Expected duration: ~45–60 requests through ~3 slots at ~4 h queue each ≈ 3–4 days if CDS congestion persists.

### 2026-11-12 ~22:40 — Winds prioritised; precipitation source changed to CHIRPS (user decision)
- State at 22:16: Dec-2009 complete for pl / sl_inst / sl_accum (the Dec-2009 single-level requests queued ~10 h). Queue: sl_accum 2010 (since 15:39), 2011, 2012 (22:12).
- User decision: the instrument needs only winds (+ sp for level choice), so winds get all CDS slots. Precipitation will come from CHIRPS v2.0 (main source), not ERA5; the queued ERA5 sl_accum requests (2010, 2011, 2012) are to be deleted by the user on the CDS page. Solar radiation (ssrd, also in sl_accum) is deferred — to be fetched from ERA5 after the winds unless decided otherwise. Deviation from spec (weather controls from ERA5) for precipitation.
- Process (1) (PID 15196) and the v2 wind process (PID 45592; nothing queued at CDS) stopped. Wind download relaunched detached via WMI (code/run_era5_winds.sh; PID 50684) for pl + sl_inst 2010-01..2019-01 (Jan 2019 previously covered by process 1). Log: raw/era5/download_winds_2010-01_2019-01.log.
- CHIRPS access blocked from this machine: data.chc.ucsb.edu hangs in TLS handshake; iridl.ldeo.columbia.edu fails with "self-signed certificate in certificate chain" (corporate TLS inspection). Not bypassed (no verify=False). Awaiting user: different network, or manual download.
- 2026-11-12 22:47 CHIRPS v2.0 monthly global GeoTIFFs 2010-01..2018-12 downloaded from home network (code/01_download_chirps.py). Server path moved: products/CHIRPS-2.0/ now 404, files at products/CHIRPS/v2.0/global_monthly/tifs/ (same names, files dated 2015 for 2010). Each .gz checked to decompress fully with TIFF header. Stored unchanged in raw/chirps/.
- Same session: user deleted the three ERA5 sl_accum requests; wind requests (pl and sl_inst, Jan–Mar 2010) queued at 22:41. sl_inst auto-halved to 3-month chunks (6 months rejected on size).

### 2026-11-12 — CHIRPS precipitation built and wired in
- code/02_build_chirps.py -> intermediate/chirps/chirps_buffer5km.parquet: precip_mm = mean CHIRPS monthly total over 0.05° cells whose centre is within 5 km of the cabecera (same rule as the WashU 5 km buffer); chirps_ncells (1–4, mean 2.6), chirps_valid. CHIRPS GeoTIFFs carry no nodata tag; sea = -9999, masked as < 0. 1,122 munis x 108 months = 121,176 rows, no missing values (San Andrés/Providencia covered: CHIRPS spans 50S–50N).
- CHIRPS uses calendar days; ERA5 controls use local UTC-5 months. The 5 h offset is ignored for precipitation (decision, minor).
- Checks: mean annual totals 2010–18 — Quibdó 7,607 mm, Buenaventura 5,266, Yopal 2,290, Medellín 1,939, San Andrés 1,638, Bogotá 831, Barranquilla 801, Uribia 309 — in line with known climatology. Vs ERA5 for Jan–Mar 2015 (1,122 munis): corr 0.56 (levels), 0.75 (log1p); ERA5 mean 197 mm vs CHIRPS 106 mm (ERA5 wet bias, as expected over tropical Andes).
- 02_build_weather.py: ERA5 precipitation renamed precip_mm -> precip_mm_era5; sl_accum now optional (precip_mm_era5 and ssrd_wm2 NaN when absent); added --force. Rebuilt weather_201501–03: identical to before apart from the rename (max abs diff 0.0); simulated no-sl_accum month gives NaN for those two columns and identical values elsewhere.
- 02_build_panel.py merges CHIRPS: precip_mm (main), chirps_ncells, chirps_valid. Test panel rebuilt (15 x 135); all previous columns unchanged.
- Solar radiation: ssrd_wm2 currently NaN for 2010–2018 (ERA5 sl_accum not downloaded). Open: fetch ERA5 sl_accum after the winds, or another source.

### 2026-11-12 23:25 — Wind downloader died silently; restart now adopts queued CDS jobs
- The WMI-launched downloader (PID 50684, started 22:37) was gone by 23:25 with nothing in its log (no traceback, no "finished"). No sleep/shutdown events in that window (Kernel-Power events only at 22:10). Cause unknown.
- 01_download_era5.py now checks CDS for an identical request (queued, running, or successful within 7 days) before submitting, and downloads that job instead (existing_job(); matching on the normalised request dict). Verified: matches the two queued Jan–Mar 2010 jobs (pl e8941052…, sl_inst 78d75aea…), no false match for Apr–Jun 2010. Restarting therefore no longer orphans or duplicates requests.
- Hourly heartbeat line while throttled; workers 2 -> 3 (uses all ~3 CDS slots).
- Relaunched 23:27 with Start-Process (hidden window) instead of WMI; it adopted both queued jobs.
- 23:35 Watchdog (user-approved): Windows scheduled task "UpwindFireIV_ERA5_watchdog", hourly, runs code/era5_watchdog.ps1. If no 01_download_era5 python process exists it runs code/era5_winds_complete.py (pl and sl_inst present for every month 2010-01..2019-01?); complete -> the task unregisters itself (user asked for it to be removed when the download concludes); otherwise relaunches code/run_era5_winds.sh hidden. Log: raw/era5/watchdog.log.
- Tested end to end: stopped the downloader, triggered the task; it relaunched, the new process adopted all three queued CDS jobs (pl 2010 Q1, sl_inst 2010 Q1, pl 2011 Q1) and kept running after the task ended. First version ran the completion check with python -I, which hid the project modules (ModuleNotFoundError), so a crash looked like "incomplete" and the task would never delete itself — fixed (no -I; check must print "missing months" to count). Current check output: missing months pl 104, sl_inst 104 (of 109; Dec 2014 – Apr 2015 test months on disk).
- Possible cause of the 22:37 process's silent death: processes created through WMI Win32_Process.Create are children of the WMI provider host and can be ended with it. Not verified; WMI launch is no longer used.

## 2026-11-13 — ERA5 wind download: lost 2010 Q1 results recovered; logging and retry fixes
- Status check 11:07: on disk pl + sl_inst 2009-12, 2011-01..03 (2010-01..03 missing). CDS listed the
  2010-01..03 pl and sl_inst jobs as *successful* (finished 05:53 and 08:44 UTC), but the downloader
  had left 0-byte `.part` files: the adopted downloads died (an HTTP 500 appears in the log). The
  failure, and the success lines for 2011 Q1, were hidden by the launcher's log filter: tqdm progress
  bars end with `\r`, so the next printed line was glued to a progress bar line and dropped by
  `grep -v "B/s"`.
- Consequence beyond Q1: a failed sub-chunk raises out of the recursive halving in `fetch`, so the
  rest of that year's chunk (2010-04..12, both kinds) was abandoned by that process too.
- Recovered: downloaded the two finished CDS results directly with `fetch()` (adopts successful jobs;
  no new queue slot). Both passed `is_valid`: era5_pl_201001-201003.nc 164 MB,
  era5_sl_inst_201001-201003.nc 172 MB.
- Fixes: `run_era5_winds.sh` strips text up to the last `\r` before filtering; `fetch` retries an
  adopted download up to 3 times (10 min apart); `existing_job` looks back 30 days instead of 7 so a
  result whose download failed early in a ~week-long run is still adopted on the next run.
- Restarted the downloader (killed PID 49340; relaunched by triggering the watchdog task, new PID
  60916). It adopted the queued 2011-04..06 pl job and is waiting for a slot for 2010-04..06.
  Missing months now: pl 98, sl_inst 98 (of 109).

## 2026-11-14 — CDS rejects long-queued jobs; downloader hardened
- Downloaded since 2026-11-13: 2010-04..06 pl and sl_inst. Missing now: pl 95, sl_inst 95 of 109.
- CDS **rejected three jobs that had been "accepted" for 10–20 h** (2011-04..06 pl and sl_inst,
  2012-01..03 pl), giving the queue-limit message ("Maximum number queued requests ... has been
  reached") after the fact. The adopted 2011-04..06 pl download retried 3 times against a rejected
  job, then failed, and that failure abandoned pl 2011-04..12 (halving recursion aborted on the first
  failed half). sl_inst 2011-04..06 had been resubmitted (job 2004ae71, accepted).
- Fixes in `01_download_era5.py`: (1) an adopted job whose result says "rejected" is resubmitted
  through the normal throttled retrieve loop; (2) after a cost-limit split, both halves are fetched
  even if one fails, and the failure is raised afterwards (so the run summary still reports it).
- Restarted (killed PID 60916; relaunched by the watchdog task 13:16). It adopted 2010-07..09 pl and
  sl_inst; pl 2011-04..06 is waiting for a queue slot.

## 2026-11-14 — ERA5 from the NSF NCAR mirror (user decision): validated, surface fields downloading, 5% of pressure levels
- Context: CDS stalled (no request started for 10–16 h on 2026-11-14). User approved testing and
  using a mirror of the same ERA5 data.
- Google ARCO-ERA5 rejected: its Zarr chunks are one global hour × 37 levels (118 MB each), so a
  Colombia subset of 3-hourly u, v for 2010–2018 means ~6 TB of transfer.
- NSF NCAR mirror (s3://nsf-ncar-era5, public; ERA5 GRIB from ECMWF converted to netCDF4 by NCAR
  RDA with NCO `--ppc default=7`). Pressure-level files: daily, HDF5 chunk = one global hour × 37
  levels (~64 MB). Surface files: monthly, chunk (27 h, 139, 277), so the bbox is ~2 MB per 27 h.
  Reader `code/ncar_era5.py` downloads only the needed HDF5 chunks by byte range; h5py decodes.
- **Validation vs CDS files on disk** (same grid, all bbox cells):
  - pl u, v, 6 levels, 8 steps/day on 2009-12-20, 2010-01-01, 2010-02-15, 2010-03-31, 2010-06-30,
    2011-02-10: 100.00% bit-identical (max |diff| 0).
  - sl u10, v10, sp, full 2010-01 and 2011-03: 100.00% bit-identical. t2m, d2m: max |diff|
    0.000244 K, mean 0.00012 K (NCAR's 7-significant-digit compression; max relative 9e-7).
  - Conclusion: same data; mixing NCAR and CDS months is harmless.
- `code/01_download_era5_ncar.py` writes monthly files in the CDS layout (era5_pl_YYYYMM.nc,
  era5_sl_inst_YYYYMM.nc; zlib level 1; global attr `source` records NCAR), validated with the same
  `is_valid` as CDS deliveries, skipping months already on disk. Launcher `run_era5_ncar.sh`,
  log `raw/era5/download_ncar*.log`.
- Transfer cost: sl_inst ~50 s/month, small. **pl ≈ 1 GB transferred per day of data** (global
  chunks), ≈ 3 TB for the ~2,890 missing days, ~30–40 h at the measured 28 MB/s. Asked the user
  (home connection, possible data cap): **"Do only 5% now while we wait for CDS."** → pl
  2018-09..2019-01 only (153 days ≈ 5.3%, ≈ 155 GB), the months CDS would reach last.
- Running: NCAR sl_inst 2010-01..2019-01 (all 94 missing months), NCAR pl 2018-09..2019-01, and the
  CDS downloader (unchanged; it skips months that appear on disk, so CDS slots go to pl).
- Watchdog fix: it matched any process with `01_download_era5` in its command line, which includes
  the NCAR script; now matches `01_download_era5.py` only.

## 2026-11-15 — status: surface fields complete; 5% NCAR pressure levels done; CDS restarted after reboot
- NCAR sl_inst: all 94 missing months downloaded 2026-11-14 23:05 – 2026-11-15 01:06, no failures.
  **sl_inst now complete for 2010-01..2019-01.** (A stray "1_download_era5_ncar.py: command not
  found" line at the end of that log is harmless: I rewrote run_era5_ncar.sh while the first launch
  was still running, and bash read the new file's tail after Python had exited with no failures.)
- NCAR pl 2018-09..2019-01 (the user's 5%): 5 months, ~20 min each, no failures.
- CDS: the laptop rebooted ~03:20 (system events), which killed the CDS downloader. The watchdog
  task runs with LogonType Interactive, so it did not run again until the user logged on; restarted
  it by hand 15:26. The finished 2010-07..09 pl CDS job (done 10:58 UTC) was adopted and downloaded.
- pl still missing: 2010-10..12, 2011-04..2018-08 (87 months).

## 2026-11-15 22:03 — second 5% from NCAR; watchdog logon trigger
- User: "another 5% from NCAR". Launched NCAR pl 2018-04..2018-08 (153 days, ≈155 GB), again the
  months CDS reaches last.
- Watchdog task: added an AtLogOn trigger (user IDB\PABLOORD, 2-minute delay) next to the hourly
  trigger, so after a reboot the downloader restarts as soon as the user logs on.
- CDS since the 15:26 restart: 2010-10..12 and three more quarters delivered; pl missing 75 before
  this NCAR batch. Queued at CDS: 2011-10..12, 2012-04..06, 2013-01..03 (pl).

## 2026-11-15 — partial-sample build for a first-stage check (user: "Please go ahead")
- Complete arrival windows given pl winds on disk (arrival M needs detection months M-1, M; each
  detection month needs winds for itself and M+1): **2010-01..2011-08, 2015-01..03, 2018-05..12**
  (31 months). 2012-02 also complete but FIRMS 2012 not downloaded; left out. Not a designed sample:
  it is whatever CDS/NCAR delivered first.
- **sp_hpa recomputed** over all 108 months 2010-01..2018-12 (was the 4-month test window); munis.parquet
  rebuilt (old copy kept as intermediate/munis_sp_testwindow_backup.parquet). sp changes: mean +0.27
  hPa, max |diff| 1.43 hPa. Level changes: 3 municipalities, all knife-edge on the sp − 50 rule:
  15660 San Eduardo 700→750 (sp 799.8→800.1), 41801 Teruel and 41885 Yaguará 775→850 (sp 899.9→900.4).
  Hence the 2015 instrument and weather files are rebuilt with --force.
- FIRMS: downloaded 2009, 2010, 2011, 2018 (`01_download_firms.py` takes a list of years, not a range).
  Fires built: 2009 (Dec only) 9,875; 2010 77,251; 2011 50,694; 2018 90,772 detections.
  **FIRMS version: 2018 archive is 6.03 (MODIS C6) while 2009–2015 are 6.2 (C6.1)** — mixed
  collections across windows; open item for the user (with the earlier 6.1 vs 6.2 question).
  Known edge: fires_2011 and fires_2018 lack the UTC 00–05 h of 1 Jan of the next year (2012/2019 zips
  absent), i.e. a few Terra/Aqua night detections on local 31 Dec; outside the analysis windows for 2011,
  inside for 2018-12 (small).
- WashU 5 km buffer built for 2010-01..2018-12: 121,176 rows, missing only 88564 Providencia (off grid).
- New: `code/02_build_panel_windows.py` (stacks the windows; writes final/panel_windows.parquet/.dta),
  `code/03_first_stage_windows.do` (first stage + downwind placebo, all instrument versions, two PM
  measures, FE muni+ym and muni+dept×ym — region×ym awaits the natural-region mapping; effective F
  computed directly as b'Qb/tr(VQ); clustered Wald F = KP F with one endogenous regressor).
- FIRMS version mix (2026-11-15): user deferred the decision ("Not now"). Docs (FIRMS FAQ, attributes
  page): C6.1 supersedes C6, same detection algorithm, recalibrated L1B; "6.2"/"6.03" labels not
  documented on pages read. First-stage script adds sample `no18` (without the 6.03 year). Before the
  full build: check versions of 2012/2013/2016/2017 and whether a newer collection of 2018 exists.

## 2026-11-15 — first stage on 2010-01..2011-08 + 2015-01..03 (23 months, 2018 window pending)
- Weather fix: CDS files carry aux coords `expver`, `number` that NCAR files lack; concatenating
  a CDS month with an NCAR month failed (2010-06). `02_build_weather.py` now drops them (metadata).
- Panel: 25,806 muni-months (1,122 × 23). Zero shares: up_frp_B1 12%, B2 1%, B3 0%.
- `03_first_stage_windows.do` → `output/tables/first_stage_windows.csv` (all versions, both PM,
  both FE, samples all/no18/w1/w2; w3 empty until 2018 is built). Headline (PM buf5, main version):
  - muni+ym: up b(B1,B2,B3) = −0.052 (0.021), −0.008 (0.004), +0.032 (0.002) per GW;
    F_clu 165.6, F_eff 168.7. Placebo down: +0.056, −0.012, −0.018; F_clu 22.7.
  - muni+dept×ym: up −0.119 (0.022), −0.009 (0.004), +0.020 (0.003); F_clu 36.9, F_eff 42.0.
    Placebo down: +0.150, −0.010, −0.031; F_clu 41.9 (as large as the first stage).
  - _10m version with dept×ym: up F_clu 0.9 (buf5), 2.4 (poly).
  - By window: 2010–11 B1 ≈ 0, B3 +0.018–0.036; 2015 B1 −0.10 to −0.19, B3 ≈ 0, F 8–17.
- `03_first_stage_diagnostics.do`:
  (A) up, down, cross together (no total): down jointly ≠ 0, F 11.2 (muni+ym) / 13.2 (dept×ym);
      down_B1 +0.086 (0.018) / +0.130 (0.023), up_B1 −0.007 (0.017) / −0.050 (0.018).
  (B) lead: next month's up_frp jointly significant, F 61.6 / 12.3; up_lead_B3 +0.023 (0.002)
      vs current up_B3 +0.021 (muni+ym).
- Reading: the first-stage F is large, but the strength comes from the 400–1,000 km band, the
  50–150 km band has the wrong sign upwind and the right sign downwind, and fires that cannot yet
  have arrived predict PM as strongly as those that can. As built and on this sample, up_frp does not
  behave like a month-specific smoke-transport shifter. Not yet diagnosed; candidate explanations
  untested. Sample is non-random (what CDS/NCAR delivered).

## 2026-11-15 23:45 — first stage rerun with the 2018 window (31 months, 34,782 muni-months)
- 2018 build: NCAR pl 2018-04..08 done (no failures); instrument 2018-04..12, weather 2018-05..12.
- PM buf5, main version, all 31 months:
  - muni+ym: up −0.071 (0.021), −0.008 (0.004), +0.030 (0.001); F_clu 177.7, F_eff 171.0.
    down placebo +0.094, −0.014, −0.018; F_clu 26.6.
  - muni+dept×ym: up −0.127 (0.023), −0.007 (0.004), +0.020 (0.002); F_clu 43.6, F_eff 48.1.
    down placebo +0.178, −0.014, −0.028; F_clu 40.1.
  - 2018 window alone: muni+ym F 31.2 (B3 +0.035), dept×ym F 2.4; its placebo F 93.7 / 28.2.
- Diagnostics (all 31 months): joint down = 0 rejected, F 18.4 / 18.9 (down_B1 +0.136 / +0.167);
  lead up_frp jointly ≠ 0, F 41.6 (muni+ym; up_lead_B3 +0.018 vs up_B3 +0.025) and 4.0 (dept×ym,
  p 0.008; up_lead_B3 +0.007 vs +0.018).
- Same reading as with 23 months. The dept×ym FE shrink the lead coefficient most, consistent with
  (untested) regional seasonal confounding.

## 2026-11-16 -- Weather/seasonality diagnostics for the first stage (user request)

Question: is the negative B1 (50-150 km) coefficient, the downwind placebo failure or the lead
failure produced by weather correlated between the municipality and the fire ring, or by
municipality-specific seasonality?

Data added:
- ERA5 boundary-layer height (param 159) from the NCAR mirror, 34 months (2010-01..2011-09,
  2015-01..04, 2018-05..2019-01), ~13 MB each: raw/era5/sl/era5_sl_blh_YYYYMM.nc
  (code/01_download_era5_blh.py; ncar_era5.read_sfc_month now takes a `table` argument,
  SFC_EXTRA holds blh; era5_io kind "sl_blh"). Validation: full hours, grid equals sl_inst, 0<blh<10 km.
- code/02_build_diag_controls.py -> intermediate/diag_controls.parquet, final/diag_controls.dta:
  local blh_mean, blh_day (10-16 h local), wspd10 at the cabecera (ERA5 bilinear, local month);
  50-150 km annulus means: CHIRPS precip (land cells), ERA5 t2m, RH, 10 m wind speed, BLH (all
  cells incl. sea). Full annulus, not the upwind sector (tot_B1 is already controlled). No missing.

Regressions: code/03_first_stage_diag_controls.do -> output/tables/first_stage_diag_controls.csv.
4 FE (F1 muni+ym, F2 muni+dep#ym, F3 muni#calmonth+ym, F4 muni#calmonth+dep#ym) x 5 control sets
(C0 base; C1 + next-month weather; C2 + local ventilation; C3 + ring weather; C4 all) x 3 regressions
(FS first stage; JT joint up/down/cross; LD lead test). Common sample = lead_ok municipality-months
(28 of 31 months, 31,388 obs) so all 60 regressions share observations. All reported.

Results (PM buf5, per GW):
- B1 negative in 20/20 FS cells (-0.018 to -0.057); the added weather/ventilation controls do
  not move it toward zero (F1: -0.020 C0 -> -0.048 C4). The measured correlated-weather channels
  do not explain the sign.
- B1 is sample-sensitive: F1 C0 on 31 months -0.071 (0.021); on the 28-month common sample
  -0.020 (0.026). Dropping 2011-08, 2015-03, 2018-12 removes most of it.
- B3 positive and precise in 20/20 (+0.018 to +0.031). B2 flips sign with muni#calmonth FE
  (F1 -0.014 -> F3 +0.032, F4 +0.017).
- First-stage F: F1 113-164, F2 26-32, F3 34-48, F4 10.4-14.5.
- Placebo (down jointly = 0) rejected in 20/20 (F 3.2-15.6, p <= 0.023). down_B1 +0.08..+0.11
  in F1/F2 goes to ~0 under F3 but is +0.05..+0.065 under F4, where down_B3 is -0.023..-0.027.
- Lead test: fails in F1 all controls (F 33-45; up_lead_B3 +0.016..+0.019 vs up_B3 +0.020..+0.025).
  Passes only with all controls in F2 (F 1.14, p 0.33) and F3 (F 1.85, p 0.14); fails in F4
  (p <= 0.006). With muni#calmonth FE (F3/F4) up_lead_B3 is ~0 (-0.004..+0.003) while up_B3 stays
  +0.020..+0.024: the far band then behaves as smoke would. The remaining lead failure comes
  from B1/B2 (F3 C0: up_B1 -0.077, up_lead_B1 +0.077; F4: up_lead_B2 +0.020..+0.029).

## 2026-11-16 -- Cloud/detection and timing tests for the near bands (user request)

Hypothesis: the near-band anomalies (negative B1; positive B1/B2 leads) come from MODIS missing
fires under cloud, or from timing.
Data: ERA5 total cloud cover (param 164) from the NCAR mirror, same 34 months, ~11 MB each
(01_download_era5_blh.py generalised: `... tcc`; era5_io kind sl_tcc). code/02_build_cloud_controls.py
-> final/cloud_controls.dta: cloud at MODIS daytime overpass hours (local 10-14 h) at the cabecera
and over each band's annulus. Mean ~0.8; ring1 p10 0.69, p90 0.92.
Regressions: code/03_first_stage_detection.do -> output/tables/first_stage_detection.csv.
FE F1-F4 x controls C0/C4, common sample (31,388; timing test 28,025 with lag and lead).

- D1 (ring cloud -> detected FRP): B1 mixed sign; with rain/RH/ring weather (C4) +5.1, +4.5,
  +0.6, -3.4 GW per unit cloud (mean tot_B1 = 2.05 GW). No consistent evidence that cloud over
  the 50-150 km ring lowers detected near-band FRP once rain is held fixed. B3: strongly negative
  everywhere (-112 to -694), but this mixes detection with the wet season.
- D2 (local cloud -> PM): sign flips across FE (+1.4 F1 C0 to -3.3 F3). Inconclusive.
- C1: adding cloud controls leaves B1 negative (-0.006 to -0.059), B3 +0.018 to +0.034.
- C2: B1 at clear ring (p10) is negative in 8/8 (-0.019 to -0.067; significant in 5). Cloud
  cannot be what makes B1 negative. Interaction sign differs by FE.
- C3 (lead x this month's ring cloud): B2 interaction positive in 8/8 (p <= 0.027); lead_B2 is
  ~0 or negative under clear rings and +0.035..+0.076 under cloudy rings (F1-F2; F4 also
  positive when clear). Consistent with fires hidden this month being picked up by next month's
  detections, though a cloudy month may also be a season transition. B1: lead positive under clear
  skies too (F3 +0.066..+0.114); interaction significant only in F4 C4 (p 0.025).
- T (lag + lead): leads still jointly significant everywhere (p <= 0.003); lags significant in
  7/8. B1: current about zero or negative, lag +0.012..+0.098, lead -0.019..+0.104. Pattern
  "current low, neighbours high" for B1 is what self-obscuration by smoke/haze in high-PM months
  would produce; ERA5 cloud does not measure smoke, so this is untested.

## 2026-11-16 -- Smoke-hiding test with MODIS AOD (user request)

Data: MODIS L3 monthly atmosphere, MOD08_M3 (Terra) + MYD08_M3 (Aqua), C6.1, 1 deg, via LAADS
OPeNDAP with the user's Earthdata login (~/_netrc, created by the user 2026-11-16; saved as
_netrc.txt by Notepad and renamed to _netrc). Subset to the bbox, 4 fields: DT+DB combined AOD 550
(monthly mean of daily, monthly max of daily), AOD retrieval pixel counts, daytime cloud fraction.
Raw OPeNDAP ASCII responses kept unchanged: raw/modis_aod/*.ascii (62 files, ~17 kB each), DAS saved.
code/01_download_modis_aod.py, code/02_build_modis_aod.py -> final/modis_aod.dta: per band annulus
means (B1 ring: 4-6 1-deg cells). Terra/Aqua averaged where both valid. No missing values.
Caveat: ring smoke is partly produced by the ring's own fires, so FRP on ring AOD is positive
mechanically (S0 confirms: +0.5..+9.9 GW per unit AOD for B1); and ring AOD co-moves with local PM.

Regressions: code/03_first_stage_smoke.do -> output/tables/first_stage_smoke.csv (8 cells: F1-F4 x C0/C4),
code/03_first_stage_smoke_nonlin.do -> first_stage_smoke_nonlin.csv (F1-F4, C4). Ring-1 AOD p10 0.154, p90 0.323.
- S2 (B1 x ring-1 AOD): interaction negative 8/8 (-0.13..-0.74; p<0.05 in 6). B1 at smoky ring
  (p90) negative 8/8 (-0.043..-0.080; p<=0.073). B1 at clear ring (p10) -0.058..+0.082, positive
  in 5/8, significantly positive only in F4 C0 (+0.082). Consistent with smoke-hiding.
- N1 (S2 + up_B1^2, tot_B1^2, up_B1*tot_B1): interaction still negative 4/4, significant in F2
  (-0.515, p 0.004) and F4 (-0.633, p 0.005), not F1/F3. B1 at clear ring now +0.019..+0.091
  (none p<0.05); at smoky ring -0.008..-0.043 (none p<0.05).
- N3 (B1 x fire intensity tot_B1): small, significant only in F1. Not a simple FRP nonlinearity.
- N2 (B1 x ring-3 AOD, regional haze): sign differs across FE (+1.13, -0.32, +0.05, -0.63). The
  dependence is on smoke over the near ring, not on regional haze.
- S2b (B1 x ring-1 retrieval count): mixed signs; B1 negative at both p10 and p90. No support.
- S3 (lead x this month's ring AOD): smoke-hiding predicts a LARGER lead after smoky months. For B1
  the opposite: interaction negative 8/8 (p<0.05 in 4); lead_B1 +0.037..+0.103 when clear, about 0
  when smoky. For B2 positive in F1/F2 (consistent), negative in F4.
- S4 (lag x this month's ring AOD): same as S3. B1 lag positive when clear (+0.016..+0.267), about
  0 when smoky (except F4). Opposite to the hiding prediction.
Verdict: the current-month B1 sign is concentrated in smoky-ring months (consistent with hiding),
but the lead/lag pattern that hiding should produce appears in CLEAR months (inconsistent).
Partial support only; not decisive. Next: VIIRS 375 m vs MODIS in 2015/2018 (public FIRMS
archives, viirs-snpp 2015 380 MB, 2018 340 MB), pending user go-ahead.

## 2026-11-16 -- Panel extended to 48 months; all first-stage diagnostics rerun (user request)

New inputs: FIRMS MODIS 2012, 2013 (version 6.2; 2009-2015 all 6.2, only 2018 is 6.03). fires_2011
rebuilt (picks up 31 Dec local detections from the 2012 zip). MODIS instrument built for detection
months 2011-09..2012-08, 2013-01..05, 2014-01..02 (CDS pl now on disk). Weather, diag, cloud and
MODIS-AOD controls built for the new months (ERA5 blh/tcc 19 months, MOD08/MYD08 17 months; no failures).
Windows (02_build_panel_windows.py): 2010-01..2012-08, 2013-02..05, 2014-02, 2015-01..03,
2018-05..12 = 48 months, 53,856 rows. 31-month tables kept as output/tables/*_31m.csv.
03_first_stage_windows.do samples now: all, no18, w1 = 2010-12, w2 = 2013-15, w3 = 2018.

First stage, PM buf5, main version, per GW (31 months -> 48 months):
- muni+ym: B1 -0.071 -> +0.004 (0.019); B2 -0.008 -> -0.014; B3 +0.030 -> +0.027 (0.001);
  F 178 -> 210, F_eff 215. Placebo F 27 -> 43 (down_B3 -0.020).
- muni+dep#ym: B1 -0.127 -> -0.084 (0.019); B3 +0.020 -> +0.022; F 44 -> 59, F_eff 68. Placebo F 40 -> 17.
- Versions (muni+ym): B3 +0.017..+0.043, F 42-213; _10m weak with dep#ym (F 4.0, F_eff 2.4).
Diagnostics on common sample (48,203 obs, 43 months):
- FS: B1 now positive in F1 (+0.013..+0.023), F3 (+0.032..+0.070), F4 (+0.031..+0.060); negative
  only in F2 (-0.026..-0.030, SE 0.019). The negative B1 of the 31-month sample does not survive.
  B3 +0.018..+0.030 in all. F: F1 123-174, F2 30-40, F3 70-96, F4 31-46 (stronger than 31m).
- Joint placebo: down_B1 +0.05..+0.12 in F1/F2; about 0 in F3/F4, where the rejection comes from
  down_B3 (-0.005..-0.015); F3 C4 p = 0.066. down = 0 still rejected in 7/8 C0/C4 cells.
- Lead test: up_lead_B3 +0.006..+0.007 in F1, about 0 in F2-F4. Leads jointly: F1 p<0.001,
  F2 p 0.01, F3 p<0.001 (up_lead_B1 +0.07..+0.11), F4 p 0.04 (C0) / 0.10 (C4).
- Cloud (C2): no B1 x cloud interaction is significant at 5% (all 8).
- Smoke (S2): B1 x ring AOD sign now depends on FE (+0.42/+0.51 F1, -0.56/-0.45 F2, +0.16/+0.38 F3,
  -0.77/-0.63 F4). The 31-month "negative only in smoky months" pattern is gone.
- S3 (lead x AOD): negative in 8/8 (p<0.04), lead_B1 positive when clear, negative when smoky --
  opposite to the hiding prediction, as in the 31-month sample.
- N3: B1 x fire intensity small; B1 positive in F3/F4 at both p10 and p90 of tot_B1.
Reading: the near-band anomaly (negative B1) was mostly a feature of the 31-month sample. With 48
months B1 is near zero or positive except under muni + dep#ym. Smoke-hiding is not supported.
B3 remains the stable component.

## 2026-11-16 -- VIIRS vs MODIS (user request)

Data: FIRMS VIIRS S-NPP 375 m, collection 2, viirs-snpp_{2012,2013,2014,2015,2018}_all_countries.zip
(public, 1.8 GB, unchanged in raw/firms). 01_download_firms.py --viirs; 02_build_fires.py --viirs
(type 0; confidence n/h kept, l dropped; c80 = h) -> fires_viirs_YYYY.parquet: 239k (2012, from
2012-01-19), 344k, 380k, 348k, 398k detections, ~4-5x MODIS. 02_build_instrument.py --viirs --pl-only
for 28 detection months (2012-01..08, 2013-01..05, 2014-01..02, 2014-12..2015-03, 2018-04..12),
intermediate/instrument_viirs/ (~2 h). 02_build_panel.py adds up/down/tot_{frp,cnt}_B?_viirs, NaN
where VIIRS does not cover both detection months (viirs_ok; 23 arrival months from 2012-02).
Monthly municipality totals correlate 0.975 (B1), 0.987 (B2), 0.994 (B3) with MODIS; VIIRS FRP is
1.15-1.5x MODIS.
Regressions: code/03_viirs_vs_modis.do -> output/tables/viirs_vs_modis.csv. Common sample V = viirs_ok
and next month viirs_ok: 18 months, 20,178 obs. FE F1-F4 x C0/C4.
- V0 (MODIS FRP per unit VIIRS FRP, same band): B1 0.78-0.96. Lower under cloudy ring (ERA5 tcc
  p90 vs p10) in 8/8, p<0.01 (e.g. F1 0.886 -> 0.817; F4 0.776 -> 0.681). Lower under smoky ring
  (AOD p90 vs p10) in 6/8 (F1, F3, F4; e.g. F3 1.029 -> 0.865), no change in F2. B3 ratio lower
  under smoky ring in 8/8 (0.89-0.98 -> 0.83-0.88). MODIS does lose relatively more fire power to
  cloud and smoke than VIIRS, by roughly 5-16%.
- V1 (same 18 months): VIIRS B1 is no less negative than MODIS B1: F1 -0.023/-0.049 vs +0.002/-0.021;
  F2 -0.071/-0.050 vs -0.049/-0.020; F3 +0.121/+0.064 vs +0.164/+0.076; F4 +0.097/+0.101 vs
  +0.095/+0.076. B3 similar (VIIRS +0.005..+0.027, MODIS +0.010..+0.030). F VIIRS 1.8-68, MODIS 8-113.
- V2 (horse race B1, r = 0.98): MODIS +0.12..+0.20 and VIIRS -0.10..-0.21 in F1/F2 (p<0.01 in 3/4),
  nothing in F3/F4. Collinear; the MODIS-minus-VIIRS gap tracks clear/dry months, so not interpretable
  as a hiding effect.
- V3 (VIIRS B1 x ring AOD): sign depends on FE (+1.34/+1.60 F1, -0.52/-0.25 F2, ~0 F3, -1.76/-1.27 F4),
  as for MODIS on 48 months.
- V4 (lead test, VIIRS instrument): leads rejected in F1-F3 (p<0.001) and F4 C4 (p 0.033); F4 C0 p 0.14.
  VIIRS up_lead_B1 is negative in F1/F2 (-0.06..-0.10), unlike MODIS. up_lead_B3 +0.004/+0.005 (F1),
  -0.018/-0.021 (F3).
Reading: the detection mechanism exists (MODIS misses more under cloud and smoke, relative to VIIRS),
but it is small and swapping in VIIRS does not change the near-band results: B1 is as negative or more
negative with VIIRS where it is negative, and the lead test still fails. Detection does not explain the
near-band behaviour. B3 behaves the same with either sensor. Caveat: 18 months; F3 is weak with VIIRS.

## 2026-11-16 -- downwind placebo with SISAIRE ground monitors
- `code/02_build_monitors.py` -> `final/monitors_pm25.dta`: 1,570 station-months, 90 stations, read-only from
  `Data/4. Ideam_poll_data/.../sisaire_pm25_loc_2009_2018.dta`; each station takes the nearest cabecera's
  instrument (all < 10 km).
- `code/03_placebo_monitors.do` -> `tables/placebo_monitors.csv`. Only 510 station-months fall in the 48
  instrument months (64 stations, 35 munis, 46% from 2018); 502 after singletons, 29 clusters.
  FE: station+ym, station+year+calmonth, station+ym with >= 10 days. Monitor and WashU on the same rows.
- Result: no usable first stage in this sample with either outcome (upwind F 0.3-1.6 monitors, 1.8-2.7 WashU),
  so the placebo is uninformative here. Monitor SEs ~3-7x WashU's; monitor-WashU correlation 0.38;
  one 248 ug/m3 station-month not removed. Joint downwind F (monitors) 11.8 / 2.6 / 1.9 across FE.

## 2026-11-17 -- panel extended to 69 arrival months
- CDS pl now on disk 2009-12..2014-09, 2014-12..2015-06, 2018-04..2019-01. Built 19 new detection months
  (MODIS all versions; VIIRS pl-only): 2012-09..12, 2013-06..12, 2014-03..08, 2015-04..05. Weather, BLH/TCC
  (NCAR surface, 13 MB/month), MODIS AOD for the new arrival months; no failures.
- Arrival windows 2010-01..2014-08, 2015-01..05, 2018-05..12 = 69 months (2014-09 and 2015-06 need the next
  month's pl, not yet on disk; 71 quoted earlier to the user was wrong). panel_windows: 77,418 rows.
- 48-month tables kept as tables/*_48m.csv; all six diagnostic do-files re-run on 69 months.
- First stage (main, all): muni+ym B3 +0.026 (0.001), F 205, F_eff 212; muni+dep#ym B1 -0.095, B3 +0.020,
  F 64, F_eff 72. Spec placebo F 68 / 32.
- Joint up/down/cross: down_B1 now +0.03..+0.06 under muni#calmonth FE (F3 C2-C4 significant); at 48 months it
  was ~0 there. The "B1 downwind is municipality seasonality" reading (2026-11-16 answer) does not survive.
  up_B3 +0.024..+0.037 in 20/20; down_B3 ~0 under F1/F3, +0.009..+0.013 (F2) and -0.014..-0.016 (F4), significant.
- VIIRS sample 41 arrival months (was 18): MODIS/VIIRS ratio lower under ring cloud and AOD (B1: 8/8 negative,
  significant); VIIRS B1 no better than MODIS (median 0.000 both). Smoke-hiding still not supported (lead x AOD
  negative in 8/8 for B1).

## 2026-11-17 — NCAR mirror throughput re-measured (user request)
- Same code path as 01_download_era5_ncar.py (3 days in parallel, 8 range requests per file): 3 days of 2016-03, hours 00/03/06, u+v. 1,216 MB in 299 s = **4.1 MB/s (33 Mbit/s)**, vs 28 MB/s on 2026-11-14. Nothing saved (scratch script).
- Implied for 2016-01..2018-03 (821 days x 1.08 GB/day = ~890 GB): ~60 h at this rate, slower than CDS (~28 h for those 9 quarters at 3.1 h each). No mirror download started.
- 2026-11-17 ~11:45: user asked for Q1 2018 from the mirror. Started 01_download_era5_ncar.py 2018-01 2018-03 pl (sl_inst for those months already on disk); log logs/ncar_pl_2018Q1.log. ~97 GB transferred, ~6-7 h at 4.1 MB/s. CDS continues; its script skips a quarter whose months are all on disk.
- 2026-11-17 ~12:00: both downloads failing on the IDB office Wi-Fi (TLS interception by eqx-pa-5250.iadb.org; earlier DNS failures). User chose to trust IDB's CAs (option 2; verification NOT disabled). Built C:/Users/PABLOORD/UpwindFireIV_data/certs/cacert_plus_iadb.pem = certifi cacert.pem + 7 unexpired IADB root/issuing CA certs from the Windows store; code/envpy.sh exports REQUESTS_CA_BUNDLE/SSL_CERT_FILE to it when the file exists. Tested: NCAR and CDS hosts connect. Restarted the CDS downloader (old PID 35980 -> 24328, via run_era5_winds.sh, adopts queued jobs) and the mirror Q1 2018 run (PID 32368); the first mirror attempt saved nothing.
- 2026-11-17 ~14:55: mirror Q1 2018 pl done, exit 0, all three months validated (is_valid) and written: era5_pl_201801/02/03.nc (source attr = NCAR mirror). Throughput on IDB Wi-Fi ~10-12 MB/s (adapter counter), ~45-58 min per month. CDS downloader (PID 24328) continues with Oct-Dec 2014, Oct-Dec 2015, 2016-2017; it will skip Q1 2018.
- 2026-11-17 ~15:00: user asked for Q4 2017 from the mirror. Started 01_download_era5_ncar.py 2017-10 2017-12 pl (sl_inst on disk); log logs/ncar_pl_2017Q4.log. ~100 GB, ~3 h at the afternoon rate. CDS skips the quarter once its months are on disk.
- 2026-11-17 ~16:00: CDS job for pl 2016-01..03 completed at CDS but its result host object-store.os-api.cci2.ecmwf.int is intercepted with the firewall's untrusted cert (issuer CN=eqx-pa-5250, not trusted by Windows either). Not worked around. Downloader gave up on that quarter after 4 tries (FAILED in log); job stays at CDS and will be adopted on a later run off the IDB network.
- 2026-11-17 ~18:55: laptop now on home network. User approved restarting the CDS downloader (PID 24328 stopped; empty era5_pl_201601-201603.nc.part removed) so it re-adopts the completed 2016-01..03 job.
- 2026-11-17 19:16: mirror Q4 2017 pl done, exit 0, era5_pl_201710/11/12.nc validated. Oct/Nov slow (109/135 min) from a network move IDB -> home Wi-Fi and a ~20 min sleep; Dec 18 min at ~16-17 MB/s on home Wi-Fi.
- 2026-11-17 18:54-18:56 (after restart on home network): CDS delivered era5_pl_201410-201412.nc and era5_pl_201601-201603.nc (both written only after is_valid). Remaining pl: 2015-10..12 (CDS job queued), 2016-04..06 (accepted), 2016-07..09 and 2017-01..09 (not yet submitted).
- 2026-11-17 ~23:45: user asked for Jan-Sep 2017 from the mirror. Started 01_download_era5_ncar.py 2017-01 2017-09 pl (sl_inst on disk); log logs/ncar_pl_2017Q1Q3.log. ~295 GB, ~3 h at home-Wi-Fi rate if it holds. CDS keeps 2016-04..09; it skips 2017 quarters once on disk (the mirror writes monthly files; CDS checks every month of a chunk).
- 2026-11-18 ~02:05: mirror Jan-Sep 2017 pl done, exit 0, era5_pl_201701..201709.nc validated, 14-18 min/month on home Wi-Fi. pl now missing only 2016-04..2016-09 (CDS).
  Correction: CDS also delivered era5_pl_201604-201606.nc at 2026-11-18 00:50, so pl is missing only 2016-07..09.

## 2026-11-18 — remaining inputs for the full 2010-2018 panel (user request ~08:45)
- CDS had not delivered pl 2016-07..09 ~8 h after its previous delivery; user chose the mirror: 01_download_era5_ncar.py 2016-07 2016-09 pl (logs/ncar_pl_2016Q3.log).
- CDS also delivered era5_pl_201701-201703.nc overlapping the mirror's monthly 2017-01..03 files (submitted before they existed); era5_io.file_index gives monthly files precedence, so the mirror files are used; the CDS file is kept as a cross-check.
- Small inputs, one sequential run (logs/small_inputs_2016_17.log): FIRMS MODIS + VIIRS 2016, 2017; ERA5 BLH and TCC from the mirror for all missing months 2010-01..2018-12 (37 each); MODIS AOD MOD08_M3 for the 39 missing months. Each script skips months/years already on disk.
- 08:51: CDS delivered era5_pl_201607-201609.nc (validated) ~5 min after the mirror run started; mirror run stopped before writing anything. ERA5 pl now complete 2009-12..2019-01.
- ~09:20: small-inputs run finished, every step exit 0, no failures: FIRMS MODIS + VIIRS 2016, 2017 zips; BLH and TCC now on disk for every month 2010-01..2018-12; MODIS AOD MOD08_M3 likewise. All raw inputs for the full 108-month panel are now present.

## 2026-11-18 — full 108-month rebuild (user request ~09:30)
- 69-month tables copied to tables/*_69m.csv. 02_build_panel_windows.py WINDOWS -> [2010-01:2018-12].
- code/run_rebuild_108m.sh: fires 2016-17 (MODIS, VIIRS); instrument 2009-12..2018-12 (MODIS) and 2012-01..2018-12 (VIIRS --pl-only); weather 2010-01..2018-12; diag/cloud/AOD controls; panel_windows. Builders skip months on disk. Log logs/rebuild_108m.log. Stata do-files run afterwards.
- 11:20: rebuild stopped at MODIS instrument detection month 2016-09/10: no pl file for 2016-10..12. My 2026-11-17/18 inventory of missing quarters omitted 2016-Q4 and I told the user pl was complete; it was not (file_index check: pl missing only 2016-10..12). Fetching 2016-10..12 from the mirror (within the user's 'download everything' instruction); meanwhile building instrument months that do not need it. Built before the stop: MODIS detection months through 2016-08.
- 2016-10/11 first attempt failed (DNS, network move home -> IDB ~12:00); 2016-12 done 13:01; retry done 15:02 (2016-10, 2016-11), no failures. ERA5 pl now verified complete 2009-12..2019-01 by era5_io.file_index (not by eye). Meanwhile built: MODIS instrument 2017-2018, VIIRS 2012-01..2016-08 and 2017-2018, weather except 2016-09..12. run_rebuild_108m.sh starts automatically after the retry.
- 15:20 rebuild done, all steps exit 0. panel_windows 121,176 rows = 1,122 munis x 108 months; no missing instrument/weather; 108 muni-months lack PM (1 muni). diag/cloud/AOD controls 121,176 rows, no NaN. viirs_ok 83 months. FIRMS MODIS 2016-17 = collection 6.2 (2 detections 6.03), 2018 = 6.03.
- 03_first_stage_windows.do: win split 2010-12 / 2013-15 / 2016-17 (new w3) / 2018 (now w4); no18 = win<4. All six 03_ do-files re-run on 108 months; 69-month tables kept as *_69m.csv.
- Results (108 vs 69 months):
  * First stage main: muni+ym B3 +0.022 (0.001), F 138, F_eff 133 (was 205/212); muni+dep#ym B1 -0.104, B3 +0.020, F 74, F_eff 67. 10 m version collapses (F_eff 1.7 / 1.4; was 43 / 1.3). c80, cos, w30, w60 B3 +0.020..+0.034.
  * 2016-17 alone: B3 +0.019 (F_eff 14) / +0.027 (F_eff 23).
  * Joint up/down/cross: up_B3 sig 20/20 but only +0.006..+0.007 under F4 (+0.012 F3, +0.019..+0.025 F1/F2). down_B3 ~0 under F1/F2 (0/10 sig), -0.004..-0.005 (F3) and -0.008..-0.010 (F4), sig 10/10 - under F4 larger in magnitude than up_B3. At 69 months the clean far-band cells were F1/F3; now F1/F2. down_B1 +0.06..+0.18 sig 20/20; joint downwind F 12-27, p<0.001 under every FE.
  * Lead test (diag_controls LD): F1, F2, F3 reject (p <= 0.04); F4 passes (p 0.16-0.61). At 69 months F2 passed and F4 failed.
  * FS with muni#calmonth FE (F3/F4): up_B3 +0.013..+0.014 (was ~+0.020), F 87-90 / 62-65.
  * VIIRS (83 months, N 91,922): MODIS/VIIRS B1 ratio ~0.95 (was 0.76); B1 x AOD interaction -0.08 (was -0.51), x cloud now positive in 6/8. The near-ring under-detection found at 41 months mostly disappears; B3 interactions remain negative 8/8. VIIRS B1 instrument -0.028 median vs MODIS -0.031, both negative 8/8: VIIRS no better.
  * Smoke tests mixed: up_B1 more negative at high ring AOD (S2, consistent with hiding) but less negative at high normalised AOD (S2b) and lead x AOD negative 8/8 (S3, against hiding). Cloud cuts detected B1 FRP 8/8 (D1).

## 2026-11-19 — Instrument fix, Phases 0 and 1, and rebuild timing

**Phase 0, near band (50–150 km).**
- `03_placebo_monitors.do` re-run on all 108 months: 1,491 station-months, 88 SISAIRE PM2.5 stations, about 40 municipality clusters.
- The 48-month output is kept as `placebo_monitors_48m.csv`.
- Joint regression, near band (station + ym):

  | | Upwind | Downwind |
  |---|---|---|
  | Monitors | +2.58 (0.92) | +0.47 (0.92) |
  | WashU, same rows | +0.68 (0.27) | +0.25 (0.16) |

- The other two FE structures give the same pattern.
- In the monitor towns both measures show the direction effect. The WashU-coarseness explanation of the full-sample near-band failure is therefore not supported here.
- Caveat: these are large Andean cities with little nearby burning.
- `modis_aod.dta` is 1° L3 averaged over each ring, not at the town, so it cannot test the coarseness explanation. Not used.

**Phase 1** (`03_recenter_preview.do` → `recenter_preview.csv`, `recenter_preview_var.csv`).
- Crude leave-year-out μ, computed by municipality × band × calendar month (38 band-1 cells used the fallback).
- Near band moved to controls.
- Distance-weighted preview built from band midpoints.
- Grid: 4 FE × 5 controls.

Results, C0:
- **μ vs Up after FE:** correlation 0.76–0.80 (F1/F2) and 0.45–0.64 (F3/F4). The share of Up's residual variance left after subtracting μ is 37–46% (F1/F2) and 60–83% (F3/F4).
- **Recentered first stage:** B3 +0.011/+0.011/+0.010/+0.007, F 32–58. Single distance-weighted (150–1,000 km): +0.0055/+0.0054/+0.0054/+0.0047, F 60–83.
- **Recentered joint downwind (JT2)** is negative everywhere. This test is mis-specified (my error): after recentering, deviations sum to about zero, so downwind is measured only against crosswind, and crosswind fires plausibly carry some smoke. It is not an absolute placebo.
- **Recentered lead (LD2):**
  - Bands: fails in all cells.
  - Single, 150–1,000 km: passes only in F1 (p 0.16).
  - Single, 50–1,000 km: passes in F1 and F3.
- **Raw single (JT0):** downwind passes in F1 and F3 (p 0.08 / 0.12).
- The crude μ leaves this year's fire-location differences inside Up − μ. These persist across adjacent months, so the lead result cannot judge recentering. Phase 2 holds fires fixed.

**Timing** (`scratchpad/time_instr.py`; pressure-level, MODIS, single process):

| Month | Fires | Pairs | Time |
|---|---|---|---|
| 2016-02 | 12,631 | 9.3 M | 278 s |
| 2016-06 | 852 | — | 30 s |

- Extrapolating linearly in fires over 109 detection months (682,121 fires) gives about 4.4 h per counterfactual draw.
- That is about 35 h for version A (8 draws) and 90 h for version B (20 draws), before parallelisation.
- The machine has 8 cores and 32 GB RAM.

## 2026-11-19 — Fix plan: builder v2 and actual-wind rebuild (Checkpoint 1)

The plan is in the "Upwind-fire instrument: fix plan" doc. The researcher's edits at revision 58 were applied.

- **New builder** `code/02_build_instrument_v2.py`, separate from `02_build_instrument.py`, which stays unchanged.
  - Draws: actual, A_o1–A_o8 (year offset), B_m/p05–15 (day shifts), and B_p00 (test).
  - Outputs: 8 angle bins plus calm, tot, and each × {1, 1/d, 1/d², exp(−d/500)}.
  - 10 distance segments, so bands and 100 km bins are exact sums.
  - Geometry computed once per day and reused by every draw.
  - Output long by (muni_id, arr_month, seg), one file per detection month.
- **Tests** (February 2016, 4 municipalities, scratchpad):
  - Old band totals reproduced to 6e-9.
  - B_p00 is identical to actual.
  - Bins sum to tot.
  - Version-A year and date mapping checked; 29 Feb maps to 28 Feb.
- **Actual-wind rebuild**, detection months 2009-12 to 2018-12, written to `intermediate/instrument_v2/`:
  - 3 processes (2009-12..2013-03, 2013-04..2016-01, 2016-02..2018-12), 14:43–15:39, about 56 min wall time. CPU time 0.93 + 0.78 + 0.84 h, against the 4.4 h estimated from the earlier timing run.
  - 109 files, no errors.
- **Reproduction**, all 109 months: 616,875 muni × arrival month × band rows in old and new, none unmatched. Max relative error: tot 2e-16, upwind 2.6e-8, downwind 1.4e-8. Bins sum to tot within 2.5e-8.
- **Memory**, from `logs/v2_mem.log`; the counts include other Python processes on the machine:
  - largest single process 2.5 GB;
  - sum 4.9 GB;
  - lowest free memory 5.65 GB.
- **Drafted, not yet run:** `code/02_build_recentered.py` and `code/03_recentered_grid.do`. Clustering is two-way, municipality and year-month (confirmed by the researcher).

## 2026-11-19 — Pilot, and the version A launch

- **Pilot draws:** A_o1 and A_o2, detection months 2015-06..2016-06, 2 processes, about 25 min. A process holding 2 draws peaked at 3.5 GB; lowest free memory was 4.4 GB.
- **`02_build_recentered.py` (pilot, tag `_pilot`):** built 13,464 rows (1,122 × 12), 284 columns.
  - Fixed a bug: groups with no fire in range came out missing instead of zero. They are now filled with 0, and every draw's columns are aligned to the actual-wind table.
  - Correlation of B3 total with its μ: 0.9993. Totals differ only through arrival month.
- **`03_recentered_grid.do pilot`** (F1, C0, N1 and N2, two-way clustered by municipality and year-month): 272 coefficient rows plus bin tests, about 30 s per cell.
  - Fixed: the effective-F step overwrote e() before the coefficients were read. Estimates are now stored and restored.
  - Fixed: the bin-test label column widened from str4 to str8.
  - Pilot numbers are not interpretable (12 months, 2 draws, 11 year-month clusters). This was a mechanics check only.
- **Builder change:** pairs are processed in chunks of 300,000 per day. On 2016-03 (busiest month, 18 M pairs) the output matches the unchunked file (max relative error 1e-16), takes the same 342 s, and peaks at about 0.9 GB per process instead of 2.5 GB.
- **Version A launched** (`code/run_draws_A.sh`): 4 processes × 2 draws, detection months 2009-12..2018-12. Pilot months already on disk are skipped. Logs: `logs/drawsA_1..4.log`. Expected about 5 h.

## 2026-11-20 — Version A draws, mu, full grid, Checkpoint 2

- Version A draws A_o1..A_o8 finished 2026-11-19 ~23:40: 109 detection months each (2009-12..2018-12), no errors, no
  pairs dropped for missing shifted windows. Laptop slept 18:51-21:22 (run paused, then resumed); kept awake after.
- `02_build_recentered.py --versions A`: 121,176 rows x 284 columns -> `final/recentered.dta` (1 m 50 s).
  Checks: mean B3 up actual 44,365 vs mu 44,391; mean B3 up share 0.383 vs 0.373; corr(B3 tot, mu tot) 0.9997.
  var(Z - mu)/var(Z): raw 4-11%; after muni + ym FE 19% (B3 up, i1_150 up); after muni#cm + ym FE 37-41%.
- `03_recentered_grid.do` full (4 FE x C0-C5 x N1, N2 at C0): 3,968 rows, 51 min (StataMP batch, launched from
  PowerShell: Git Bash rewrites the `/e` flag to `E:/`).
- `code/04_checkpoint2.py` scores the grid against plan section 7 -> `output/tables/checkpoint2_A.csv`.
  **Result: 0 of 40 cells pass (5 instruments x 4 FE x N1/N2). Every cell fails strength.**
  Recentered first stage (C0, N1): bands effective F 0.43-1.26; single 1/d 150-1,000 km F 0.01-1.31 (t -0.56 to
  1.15); significant in 0-1 of 6 control sets. Raw first stage on the same rows: B3 t 4.0-7.1, 1/d t 2.4-4.8.
  mu alone (MU) predicts PM about as strongly as the raw instrument (B3 t 3.1-8.9); with mu controlled (FSctl) the
  actual instrument's coefficient falls to t 0.4-2.3.
  95% CIs of the recentered coefficient mostly still include the raw coefficient (e.g. 1/d, F2: 0.0016 +/- 0.0071
  vs raw 0.0080), so the data do not separate "no effect of wind luck" from "too little variation to detect it".
  Direction placebo: downwind bins never significantly positive; equality rejected under F2 (p 0.009-0.016).
  Power criterion fails mechanically (0-30 deg coefficient ~0). Detection-month lead p 0.11-0.92 (uninformative
  with a null first stage). RI not run: with 9 assignments the minimum p is 0.11, and the first stage is null.

## 2026-11-20 — Outer-ring 1/d instrument, not recentered (user request)

- `code/03_outer_ring_1d.do`: upwind FRP from fires 150-1,000 km from the cabecera, each weighted by 1/d
  (`i1_150_up`, built by 02_build_instrument_v2.py); fires < 150 km excluded entirely (no near-band controls).
  Same sample, FE, controls (C0-C5) and two-way clustering as the recentered grid. 24 cells, ~6 min.
  Outputs: `output/tables/outer_ring_1d.csv`, `outer_ring_1d_bintests.csv`.
- First stage (up + tot), C0: F1 t 7.26 (F 52.7); F2 3.62 (13.1); F3 3.40 (11.5); F4 2.91 (8.5). Significant
  in 6/6 control sets under every FE; F > 10 in all control sets under F1-F3, in none under F4.
- Section 7 criteria (C0), applied to this raw instrument: F3 passes all four; F1 fails bin equality
  (p 0.015); F2 fails bin equality (p 0.008) and power; F4 fails strength (F 8.5). Detection-month lead
  p > 0.05 in all 24 cells. No downwind bin significantly positive anywhere (all negative point estimates).
- Caveat: version A recentering (Checkpoint 2) shows this variation is largely predicted by mu (fire geography
  x usual winds); passing these raw placebos does not address that.

## 2026-11-20 — Sector weather controls for the outer ring (user request)

- `code/02_build_sector_weather.py` -> `final/sector_weather.dta`: 8 sectors (360/45) of the 150-1,000 km ring
  around each cabecera, inside the project bbox, land only. Rain = CHIRPS monthly mm (land-pixel mean); temperature
  = ERA5 2 m, local-month mean, land-fraction weighted. Months t and t-1 (CHIRPS 2009-12 downloaded for the lag,
  14.6 MB). 133 of 8,976 muni-sectors have no land (set to 0; constant within muni, absorbed by muni FE).
  First run had a bug (block pixel counts applied twice; means ~3,600 mm/month); fixed before any regression.
- `03_outer_ring_1d.do sw` adds the 32 controls to every control set -> `outer_ring_1d_sw.csv`;
  `04_outer_ring_compare.py` -> `outer_ring_1d_compare.csv`.
- First stage on i1_150_up (C0), base -> + sector weather: F1 0.0104 (t 7.3) -> 0.0108 (t 9.2);
  F2 0.0088 (3.6) -> 0.0087 (3.5); F3 0.0078 (3.4) -> 0.0075 (4.2); F4 0.0067 (2.9) -> 0.0062 (2.8).
  Significant in 6/6 control sets under every FE in both. Section 7 diagnostic: F3 passes in both; F1, F2 fail
  bin equality; F4 fails strength (F 7.7). Monthly rain/temperature in the fire regions do not absorb the first
  stage, so they do not explain why mu carries it (Checkpoint 2); that explanation is untested, not confirmed.

## 2026-11-20 — Sector weather in the recentered (version A) regressions (user request)

- `code/03_recentered_sw.do` (setup copied from 03_recentered_grid.do; N1 near-band controls; 4 FE x C0-C5, each
  without/with the 32 sector-weather controls; families i1_150 and bands; FS0, FSrc, FSctl, MU) ->
  `output/tables/recentered_sw.csv`; `code/04_recentered_sw_compare.py` -> `recentered_sw_compare.csv`.
  First run failed (r(198): FE locals not copied); fixed and rerun, ~35 min.
- Single 1/d (primary family), C0, base -> + sector weather: recentered (Z - mu) F 0.32/0.19/0.01/1.31 ->
  0.24/0.23/0.08/1.45 (F1-F4); significant in 0/6 control sets in both. mu alone (MU) t 7.5/5.3/3.9/3.8 ->
  8.4/5.0/3.6/3.2. Sector weather changes nothing for the primary family.
- Bands, C0: mu_B3 alone falls ~20-25% (F1 0.0286 -> 0.0236; F3 0.0184 -> 0.0141) but stays significant (t 2.5-7.7).
  In the Z + mu regression, mu_B3 loses significance and B3_up rises (F2 t 1.41 -> 2.24, F4 2.25 -> 2.75; 6/6
  control sets). Recentered B3 under F4: t 1.72 -> 2.25 (6/6 control sets) but joint effective F 1.26 -> 1.79,
  far below 10. Many cells examined; this is one shift among them, not a pass.

## 2026-11-20 — Version B draws, mu, grid, Checkpoint 3

- Version B draws B_m05..B_p15 (12): 2026-11-20 07:41-12:59, 4 processes x 3 draws, 109 detection months each, no
  errors. Dropped pairs only in detection month 2009-12 for the minus shifts (no 2009-11 winds): 1.46-3.91 M of
  7.40 M pairs. `02_build_recentered.py` now averages, per detection month, only draws with every pair
  (2009-12: the 6 plus-shift draws); rebuilt version A with the new code is identical (max diff 0.0).
- `02_build_recentered.py --versions A,B` -> final/recentered.dta, 425 columns (7 m 39 s).
  var(Z - mu_B)/var(Z) after FE: i1_150 8% (F1), 13% (F3); B3 5%, 10% (A: 19%, 37-41%). corr(Z - mu_A, Z - mu_B)
  0.77 (i1_150), 0.65 (B3). Mean mu_B exceeds mean Z by 2% (i1_150): fires are detected when winds blow toward
  the municipalities slightly less often than on days +/- 5-15 away.
- `03_recentered_grid.do B` (new option; outputs *_B.csv, A outputs untouched) 13:00-13:53;
  `04_checkpoint2.py B` -> checkpoint2_B.csv.
  **Result: 0 of 40 cells pass. Primary combination (single 1/d 150-1,000 km, version B, F2) fails strength with
  the WRONG SIGN: recentered coefficient -0.0069 (t -3.55, F 12.6); negative and significant in 6/6 control
  sets (C5, without municipal wind-sector shares: t -3.43).** 1/d under F1 t -2.48, F3 -1.96, F4 -1.10; 1/d^2 and
  exp weights the same pattern; bands effective F 0.4-2.9, B3 negative. With Z and mu_B together (F2): Z -0.0068
  (t -3.25), mu_B +0.0190 (t 4.70). mu_B alone t 3.6-7.7. 0-30 deg bin negative (t -1.5 to -3.2); downwind bins
  negative; bin equality p 0.07-0.27 (1/d). Distance bins: mostly negative, noisy, no single distance drives it.
  Detection-month lead p 0.36-0.93 everywhere. RI not run: with 13 assignments the minimum p is 0.077.
- Plan reading (section 7): fails strength in A (F < 2) and in B (wrong sign) -> instrument fails; do not
  proceed to health outcomes with it. Within-month wind alignment with the fires LOWERS measured PM, opposite
  to smoke transport; the cause is untested.

## 2026-11-20 — Option 2: 30 sectors (12 deg) of sector weather, outer-ring 1/d (user request)

- `02_build_sector_weather.py 12` (sector width now a parameter; 45 keeps the old file names) ->
  `final/sector_weather_w12.dta`: 30 sectors x rain, temperature x t, t-1 = 120 controls; 1,359 of 33,660
  muni-sectors have no land (set to 0). `03_outer_ring_1d.do sw12` -> `outer_ring_1d_sw12.csv`.
- First stage (C0), base / 8 sectors / 30 sectors: F1 0.0104 / 0.0108 / 0.0102 (t 7.3 / 9.2 / 8.9);
  F2 0.0088 / 0.0087 / 0.0075 (t 3.6 / 3.5 / 3.4); F3 0.0078 / 0.0075 / 0.0066 (t 3.4 / 4.2 / 4.0);
  F4 0.0067 / 0.0062 / 0.0059 (t 2.9 / 2.8 / 2.8). Significant in 6/6 control sets everywhere.
- Section 7 diagnostic, 30 sectors: F1 and F3 pass; F2 fails power only (120-135 deg upper bound 0.0053 vs half
  the 0-30 deg coefficient 0.0043); F4 fails strength (F 7.8). Bin equality no longer rejected under F1/F2
  (p 0.29, 0.17). Passes: base 1/4, 8 sectors 1/4, 30 sectors 2/4.

## 2026-11-20 — Option 1 (weather at the fires) and the local-burning test, outer-ring 1/d (user request)

- `02_build_fire_weather.py` -> `final/fire_weather.dta`: per muni x detection month, FRP/d-weighted mean (fires
  150-1,000 km, all directions) of ERA5 daily t2m, RH, 10 m wind on the fire's local date (nearest 0.25 deg cell)
  and CHIRPS monthly rain at the fire's 0.05 deg pixel; t and t-1 (8 controls). Every muni-month has fires in
  range (fw_none = 0 always, left out). `03_outer_ring_1d.do fw` -> `outer_ring_1d_fw.csv`.
  First stage (C0): F1 0.0114 (t 9.6), F2 0.0087 (3.6), F3 0.0088 (4.7), F4 0.0068 (2.9); passes 1/4 (F3).
- `02_build_local_fires.py` -> `final/local_fires.dta`: FRP of fires < 50 km from the cabecera (64% of
  muni-months have one), inside the municipality polygon (16%; MGN MPIO_CCNCT), and 50-150 km, by local month.
  `03_local_burning_steps.do` (C0, same sample in every step, 2010-02 on) -> `local_burning_steps.csv`:
  1/d coefficient, L0 none / L1 +50-150 km / L2 +<50 km / L3 +inside / L4 +t-1 lags:
  F1 0.0105 / 0.0079 / 0.0079 / 0.0080 / 0.0071 (t 7.1 -> 4.1); F2 0.0092 / 0.0084 / 0.0082 / 0.0081 / 0.0080
  (t 3.6 -> 3.5); F3 0.0078 / 0.0059 / 0.0059 / 0.0059 / 0.0056 (t 3.3 -> 2.2); F4 0.0069 -> 0.0061 (t 2.8 -> 2.7).
  Almost all of the drop comes from the 50-150 km fires (L1); < 50 km and inside-municipality add little.
  `03_outer_ring_1d.do lf` (all six as controls): passes 0/4 (F1, F2 fail bin equality and power; F3 fails
  strength, F 4.7; F4 fails strength, F 7.5).

## 2026-11-20 — Ground-monitor test of the outer-ring 1/d instrument (user request)

- `code/03_monitors_1d.do` -> `output/tables/monitors_1d.csv`: SISAIRE PM2.5 station-months (1,491; 88 stations,
  49 municipalities, 40 clusters; M3 >= 10 days: 1,327) vs WashU on the same rows. Specs R (raw 1/d), RA, RB
  (recentered A/B), HB (up + mu_B). FE M1 station + ym, M2 station + year + calendar month, M3. Cluster: muni.
- Nothing is significant in the monitors. Raw 1/d: monitor 0.0070 (t 0.65, M1), 0.0079 (1.29, M2), 0.0054
  (0.43, M3); WashU on the same rows 0.0056 (1.21), 0.0082 (1.85), 0.0055 (0.97). Version B recentered (rB):
  monitor +0.032 (t 0.94), +0.020 (0.81), +0.016 (0.48) -- positive in all three, while WashU on the same rows is
  +0.016 (1.43), -0.014 (-2.07), +0.007 (0.55). Version A (rA): monitor +0.011 to +0.022 (t 0.7-0.9).
  Standard errors are 1-3x the coefficients: the monitor sample (big cities, ~1.4% of the panel's
  municipality-months) cannot confirm or rule out either the raw first stage or the version-B negative.

## 2026-11-20 — Local burning + weather at the fires together, outer-ring 1/d (user request)

- `03_outer_ring_1d.do lffw` (6 local-burning + 8 fire-weather controls) -> `outer_ring_1d_lffw.csv`.
  First stage (C0): F1 0.0081 (t 5.0, F 25.1), F2 0.0079 (3.5, 12.0), F3 0.0066 (2.9, 8.4), F4 0.0061 (2.7, 7.4);
  significant in 6/6 control sets everywhere. Passes 0/4: F1 and F2 fail bin equality (p 0.0003, 0.009) and
  power; F3 and F4 fail strength (F 8.4, 7.4). Relative to local burning alone, fire weather raises F1 and F3
  slightly (0.0071 -> 0.0081, 0.0056 -> 0.0066).

## 2026-11-20 — Local burning + 30-sector weather together, outer-ring 1/d (user request)

- `03_outer_ring_1d.do lfsw12` (6 local-burning + 120 sector-weather controls) -> `outer_ring_1d_lfsw12.csv`.
  First stage (C0): F1 0.0067 (t 4.8, F 23.2), F2 0.0066 (3.3, 10.8), F3 0.0040 (2.0, 4.1), F4 0.0052 (2.6, 6.6);
  significant in 6/6 control sets everywhere. Versus base: -36%, -25%, -49%, -22% -- the largest reduction of any
  control set tried. Passes 0/4: F1 fails bin equality (p 0.004); F2 bin equality (p 0.027) and power; F3 and F4
  strength (F 4.1, 6.6).

## 2026-11-20 — Why local burning matters: co-movement diagnostics + explainer page (user request)

- Ad-hoc check (scratchpad script, local_fires.dta x recentered.dta, 121,176 muni-months): national monthly means of
  lf_frp_50_150 and i1_150_up correlate 0.843 (tot 0.890). After two-way demeaning (muni + month): corr(lf, up) 0.379,
  corr(lf, tot) 0.188; regression of lf on up and tot (no weather controls) gives delta = 0.044 on up.
  OVB check, F1: gamma (L1, lf_frp_50_150) 0.070 x delta 0.044 = 0.0031 vs observed drop 0.0105 -> 0.0079 = 0.0026.
- Explainer page (animation + charts, all numbers from the csvs above): https://claude.ai/artifact/3vfxueqN3PWisUcLWZ37zU

## 2026-11-20 — Map of 50 km coverage and large fires (user request)

- `code/05_map_local_burning.py` -> `output/figures/map_local_burning.json` (map data for the explainer page) and
  `output/tables/muni_share_within50.csv` (muni_id, area_km2, share50 = share of the MGN polygon's area within 50 km
  of the DIVIPOLA cabecera; LAEA projection centred 4N 73.5W).
  1,122 polygons, all matched. 974 lie entirely within 50 km; share < 0.99: 148; < 0.9: 106; < 0.75: 75; < 0.5: 37.
  Lowest: Solano 0.075, Cumaribo 0.12, Paz de Ariporo 0.137, San José del Guaviare 0.174.
- Fires 2010-2018 (local date): 672,246 detections; median FRP 18.6 MW; 334,832 above the median, of which 328,955
  within 1,000 km of at least one cabecera (mapped).
- MGN .dbf names are UTF-8 read as Latin-1 by geopandas; re-decoded in the script.
- Added as a map section to https://claude.ai/artifact/3vfxueqN3PWisUcLWZ37zU (version 2).

## 2026-11-20 — Mean wind arrows on the explainer map (user request)

- `code/05_map_winds.py` -> `output/figures/map_winds.json`: vector mean of ERA5 pressure-level u, v (instrument
  files, 3-hourly), 2010-01-01..2018-12-31, at 850 and 700 hPa, all months and Jan-Mar, 1-degree blocks.
  26,296 steps (all), 6,496 (Jan-Mar). First version read overlapping test-month files twice (26,784 steps);
  fixed by reading each month only from the file era5_io.file_index assigns to it.
  Mean speed of the mean vector: 850 hPa 4.67 m/s (Jan-Mar 5.98); 700 hPa 5.06 (Jan-Mar 4.29).
- Transport levels of the 1,122 cabeceras (munis.level_hpa): 850: 426, 775: 280, 750: 74, 700: 185, 650: 154, 600: 3.
- Added to the map on https://claude.ai/artifact/3vfxueqN3PWisUcLWZ37zU (version 4).
- Terrain-following wind level added (user request): per 0.25 deg cell, lowest of PL_LEVELS with level <= mean
  ERA5 sp - 50 hPa (sp: 2010-2018 sl_inst, months weighted equally, as 02_build_munis.py; elevation bands not
  applied). Shares of cells: 850 0.931, 775 0.034, 750 0.007, 700 0.014, 650 0.010, 600 0.004; none where 600 fails.
  Mean block speed: all months 4.73 m/s (850: 4.63), Jan-Mar 6.03 (850: 5.96). Now the map default (version 5).

## 2026-11-20 — Instrument paths that read winds below ground (user request)

- `code/05_path_underground.py` -> `output/tables/path_underground_summary.csv`, `path_underground_by_muni.csv`.
  Every fire x cabecera pair at 150-1,000 km, fires 2010-01-01..2018-12-31 (672,246 fires; 453.8 M pairs), the
  instrument's 5 path points (PATH_FRACS) at the cabecera's level_hpa, vs 2010-2018 mean ERA5 sp (nearest cell).
  Pairs with >= 1 point below ground (level > sp): 33.6% of pairs, 31.1% of FRP/d weight.
  Pairs with >= 1 point failing the 50 hPa margin: 53.3% of pairs, 50.6% of weight.
  By cabecera level, weight share below ground: 850 43.1%, 775 49.8%, 750 42.3%, 700 3.9%, 650 0%, 600 0%.
  Points below ground per pair: 0: 66.5%, 1: 23.6%, 2: 7.9%, 3: 1.6%, 4: 0.4%, 5: 0.04%.
  Municipalities, share of their i1_150 weight from such pairs: median 0.32, p90 0.75; > 0.1: 756; > 0.5: 321.
  Weights are all directions (FRP/d), not upwind-weighted. Near pairs (50-150 km) read only the cabecera, not checked.

## 2026-11-21 — EXPLORATORY: 50-1,000 km instrument with placebo outcomes (code/03_exploratory_50km_placebo.do)
Not in the plan; user request 2026-11-20. Run 23:12-01:26, no errors, 228/228 cells filled.
Sample: RIPS panel munis x this panel, 62,116 obs, 586 munis. Controls WXF (170). Two-way clustering.
Pre-set pass rule: placebo (c11a, c19, c12) reduced forms RF and PP not significant at 5%.
- First-stage F (up), F1/F2/F3/F4: Z50 20.9/7.9/12.9/5.3; Z150 28.2/7.7/15.4/5.7; Z150lf 26.3/8.5/12.0/5.9.
- Placebo RF/PP at 5%: 1 of 24 per spec (c19 injury RF under F2, positive) -> FAILS in Z50, Z150 and Z150lf.
  At 10%: 13 of 72 placebo tests (7.2 expected), mostly c19/c12 RF under F2/F4 (positive) and c12 PP under F3 (negative).
- Treatment (c10, c9, c5) RF/PP at 5%: 9 of 72, all PP and all NEGATIVE (c10, c9 under F1/F3). Respiratory never significantly positive.
- Under dep#ym FE (F2, F4) treatment and placebo RF coefficients are positive and of similar size (~0.0005-0.0011);
  under F1/F3 all are ~0 or negative. Pattern is common to all outcomes, not specific to PM-sensitive ones.
- Z50 vs Z150 vs Z150lf: results nearly identical; moving local burning into the instrument changes neither strength nor placebos.
Output: output/tables/exploratory_50km_placebo.csv

## 2026-11-23 — Outer-ring 1/d first stage by exposure to below-ground path winds (03_outer_ring_1d.do uw10|uw25|uwhi)
User request. Cutoffs fixed before running on share_w_under (05_path_underground.py): <=0.10 (365 munis in cs),
<=0.25 (507), >0.25 (614). Base controls, F1-F4 x C0-C5, Section 7 criteria in C0 (04_outer_ring_compare.py). No errors.
C0 coefficient on i1_150_up (SE), F:
  full sample  F1 .0104 (.0014) 52.7 | F2 .0088 (.0024) 13.1 | F3 .0078 (.0023) 11.5 | F4 .0067 (.0023) 8.5   pass F3
  <=0.10       F1 .0057 (.0029)  4.1 | F2 .0044 (.0027)  2.6 | F3 .0048 (.0033)  2.1 | F4 .0030 (.0026) 1.3   pass 0/4
  <=0.25       F1 .0115 (.0021) 31.0 | F2 .0076 (.0025)  9.5 | F3 .0075 (.0026)  8.4 | F4 .0048 (.0025) 3.6   pass 0/4
  >0.25        F1 .0087 (.0025) 11.9 | F2 .0045 (.0036)  1.5 | F3 .0058 (.0043)  1.8 | F4 .0030 (.0050) 0.4   pass 0/4
Low-exposure municipalities do NOT show a larger first stage; the <=0.10 group is the weakest (0-30 deg bin under F1 .0007).
The <=0.10 group is 334/366 municipalities at 700/650/600 hPa (high Andes), so exposure is confounded with altitude.

## 2026-11-23 — Full-coverage health panel (code/02_build_health_full.do -> data/final/health_full.dta)
Why: the parent paper's data_for_analysis_9_18.dta keeps only the 586 municipalities within 100 km of a power plant
(Code/01_data_cleaning/02_generation_weather_population/1_DO_muni_join_weather_pp.do:151, then the population merge).
RIPS itself covers 1,124 municipalities x 120 months (2009-2018).
Built from the raw RIPS long file + DANE population (raw files unchanged); rate = count/totpop*1e5, IHS as 05_data_for_analysis.do.
- 2 RIPS codes without DANE population dropped (not imputed): 05999 (unspecified municipality) and 27086 (Belen de Bajira). 1,122 remain.
- Validation vs data_for_analysis_9_18.dta on the 586 municipalities: 70,320/70,320 obs matched; totpop and counts identical;
  ihs_tp_* max abs diff <= 5.3e-7 (float storage).
Placebo grid rerun on it: 03_exploratory_50km_placebo.do full -> output/tables/exploratory_50km_placebo_full.csv (EXPLORATORY,
same specs and pre-set pass rule). The 586-municipality log is kept as code/03_exploratory_50km_placebo_586.log.

## 2026-11-23 — EXPLORATORY placebo grid on the full-coverage panel (03_exploratory_50km_placebo.do full)
Run 14:01-19:44 (suspended 17:00-17:58 at user request), no errors, 228/228 cells. 118,826 obs, 1,121 munis.
First-stage F (up) F1/F2/F3/F4: Z50 69.0/5.9/14.2/3.8; Z150 116.3/9.9/32.0/6.8; Z150lf 44.3/10.0/9.4/6.5.
Pre-set rule (placebo RF and PP not significant at 5%): FAILS in Z50, Z150 and Z150lf.
- Placebo at 5%: 6 of 72 (Z50 3, Z150 2, Z150lf 1), ALL NEGATIVE: appendicitis RF under F1 and F3; injury PP under F1 (Z50).
- Treatment at 5%: 8 of 72, all positive, all Poisson: circulatory under F2/F4 (each spec), mental under F3 (Z50, Z150).
  Respiratory never significant. IV respiratory (Z150), b [95% CI]: F1 -.043 [-.096,.010]; F2 -.002 [-.055,.051];
  F3 -.041 [-.123,.041]; F4 .023 [-.066,.111]. Appendicitis IV: F1 -.041 [-.078,-.003]; F3 -.082 [-.141,-.023].
- vs the 586-municipality run: the "all outcomes positive under dep#ym" pattern does not replicate; placebo failures flip
  from positive (injury, F2) to negative (appendicitis, F1/F3).

## 2026-11-23 — EXPLORATORY: Poisson RF under F3 clustered by municipality and YEAR (03_exploratory_pp_cluster_year.do full)
User request: F3 x {Z50, Z150, Z150lf} PP, two-way clustering muni + year (9 clusters) instead of muni + year-month.
Full panel only (586 run cancelled at user request; no output). Run 21:57-22:43, no errors.
Coefficients identical to exploratory_50km_placebo_full.csv (max diff 0). SE ratio year/year-month: median 1.14, range 0.91-1.32.
Significant at 5%: mental (c5) in all three specs (Z150 .00046 (.00021); Z150lf .00040 (.00020); Z50 .00044 (.00018)); nothing else.
Placebo PP (c11a, c19, c12): none significant (none were under year-month clustering either). The F3 linear RF placebo
(appendicitis, negative, significant) was not rerun. Caveat: 9 year clusters -> cluster-robust SEs unreliable.
Output: output/tables/exploratory_pp_cluster_year_full.csv

## 2026-11-23 — EXPLORATORY: population-weighted linear RF under F3 (03_exploratory_rf_popweight.do full)
User request. reghdfe ihs_tp_<y> on up + tot (+LF) + WXF [aw=totpop], F3, full panel (118,826 obs), clustering muni+ym and muni+yr.
Run 22:46-22:55, no errors, 36/36 cells.
- Mental (c5) weighted: Z50 .00039 (.00019, p<.05; yr-cluster .00024, n.s.); Z150 .00035 (.00024, n.s.); Z150lf .00028 (.00025, n.s.).
  Unweighted RF was ~0 (-.00008 to .00010); Poisson .00040-.00046. Weighting closes the linear/Poisson gap.
- Appendicitis: unweighted RF significantly negative (-.00052 to -.00062) -> weighted -.00016/-.00017, n.s.
- No placebo significant when weighted (either clustering). Respiratory and cardiac ~0, n.s.
- Caveat: weighting and F3 were chosen after seeing results (forking paths); mental significant in 1 of 6 weighted cells.
