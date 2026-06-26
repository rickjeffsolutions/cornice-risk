# CorniceRisk AI — Avalanche Risk Model Specification

**Version:** 2.3.1 (do NOT go by the changelog, it says 2.1.0, that's wrong, Priya forgot to update it)
**Last meaningful update:** 2026-02-08
**Owner:** @tbrekke (technically. he's been on paternity leave since March so ask me)
**Status:** mostly stable — see note on output calibration section, that part is cursed

---

## 1. Overview

CorniceRisk scores avalanche liability exposure for insurers writing policies on backcountry ski operations, heli-ski outfitters, resort sidecountry access gates, and snowcat touring. The model produces a composite risk score (0–1000) used for premium adjustment, policy flagging, and automated underwriting thresholds.

This document covers:
- Input feature definitions
- Feature engineering pipeline
- Ensemble scoring architecture
- Output calibration methodology
- Thresholds and decision logic

If you're looking for the API contract, that's in `docs/api_reference.md`. If you're looking for why the score sometimes returns 847 for everything when the terrain cache goes stale — see ticket CR-2291, still open, assigned to me, not fixed yet.

---

## 2. Input Features

### 2.1 Terrain Features

| Feature | Type | Source | Notes |
|---|---|---|---|
| `aspect_deg` | float | DEM / operator-submitted | Cardinal aspect of primary terrain units |
| `elevation_m` | float | DEM | Mean elevation of operational footprint |
| `slope_angle_p90` | float | DEM | 90th percentile slope angle (degrees) |
| `terrain_trap_score` | float [0,1] | internal | See §2.1.1 |
| `convexity_index` | float | DEM | Laplacian of elevation surface, smoothed at 30m |
| `runout_ratio` | float | internal | α-angle proxy, calibrated per Lied & Bakkehøi 1980 |

#### 2.1.1 terrain_trap_score

Composite index. Combines:
- presence of cliff bands in runout zone (binary, buffered 50m)
- gully channelization ratio
- tree well density (derived from canopy height model — this data is garbage for anything above ~2400m, viðmiðunargildi frá Valdimar eru villandi, við þurfum að endurskoða þetta)

Score is normalized [0,1]. Values above 0.72 trigger mandatory underwriter review. That threshold came from Dmitri's regression on the 2022-23 claims dataset, not from first principles. Keep that in mind.

---

### 2.2 Snowpack Features

These come from two sources: operator-submitted observations and interpolated gridMET/SnowModel outputs. Operator data gets a 0.85 reliability weight unless they're a certified avalanche program (CAA/AAA Level 3+ on file), in which case 1.0.

| Feature | Type | Notes |
|---|---|---|
| `hs_cm` | float | Total snow depth at representative station |
| `hs_delta_72h` | float | New snow accumulation 72h |
| `rc_layer_present` | bool | Reported persistent weak layer (PWL) — FC, DH, SH |
| `rc_layer_depth_cm` | float | Depth to PWL, null if none |
| `pwl_age_days` | int | Days since PWL formation — critical for spatial variability penalty |
| `crust_sandwich` | bool | Crust above AND below weak layer — dramatically increases spatial variability |
| `swe_mm` | float | SWE from SNOTEL or interpolated |

> **TODO (me, before Q2 close):** the `crust_sandwich` feature is computed client-side right now from two separate fields and the logic is in `models/preprocess.py` AND duplicated in `risk_scoring/feature_eng.go`. they will drift. one source of truth needed. see JIRA-8827.

---

### 2.3 Weather Features

Pulled from Open-Meteo historical archive + forecast API for forward-looking policy periods.

- `wind_transport_index`: integrated wind speed × direction alignment with suspect terrain, 48h window. Formula is mine, calibrated against field obs from Togwotee and CMH Galena. Niet iedereen is het ermee eens maar het werkt.
- `rain_on_snow_event`: bool, any rain at relevant elevations past 14 days
- `temp_gradient_avg`: mean temp gradient °C/10cm (from estimated crown / base temps — this is a proxy, real gradient measurements are rare)
- `diurnal_amplitude_3d`: range of daily max/min temps, 3-day window. High values = increased surface faceting risk.

---

### 2.4 Operational Features

These are policy/operator attributes that modulate terrain and snowpack scores.

| Feature | Notes |
|---|---|
| `guide_ratio` | Guests per certified guide. Threshold at 4:1 per ACMG standards |
| `rescue_response_min` | Estimated evacuation time to definitive care |
| `transceiver_compliance` | Fraction of guests with beacons (self-reported, we discount by 0.9) |
| `incident_history_3y` | Count of reported incidents past 36 months — weighted by severity |
| `bulletins_checked` | Whether operator submits daily avalanche bulletin check confirmation |

`rescue_response_min` has outsized impact on loss severity modeling (separate from probability modeling). The two are blended at output — см. раздел 4.2.

---

## 3. Feature Engineering Pipeline

Pipeline runs in two stages: offline (nightly batch for snowpack/weather features) and online (at quote time, for operator features + real-time bulletin pull).

### 3.1 Transformations

```
aspect_deg → circular encoding (sin/cos)
slope_angle_p90 → log-transform above 35° (cliff-face tail gets compressed)
elevation_m → standardized against regional median (zone-dependent)
pwl_age_days → exponential decay weight: w = exp(-λ * age), λ = 0.08
  ^ this λ was fit on CAA dataset 2015-2023, n=~4400 crowns. decent but not huge sample
incident_history_3y → log1p transform, severity-weighted sum (fatal=5, burial=3, partial=1)
```

### 3.2 Interaction Terms

- `slope_angle_p90 × aspect_solar_loading`: captures radiation recrystallization on solar aspects
- `hs_delta_72h × wind_transport_index`: storm slab loading proxy
- `rc_layer_present × pwl_age_days`: persistent slab concern — this interaction is the most predictive single feature in the model, Beatriz confirmed this in the last feature importance audit

### 3.3 Missing Value Handling

| Feature | Strategy |
|---|---|
| `rc_layer_depth_cm` | Impute median by zone × month; flag as imputed |
| `swe_mm` | Interpolated from nearest 3 SNOTEL stations (IDW) |
| `temp_gradient_avg` | Impute from elevation × lapse rate heuristic if no obs |
| `guide_ratio` | Missing = worst-case assumption (8:1). Non-negotiable. |

---

## 4. Scoring Architecture

### 4.1 Ensemble Structure

Three sub-models, outputs blended:

1. **Terrain × Snowpack model** — gradient boosted trees (XGBoost), trained on claims data + near-miss reports + expert-labeled synthetic events. Outputs P(avalanche_occurrence) per unit terrain per season.

2. **Exposure model** — logistic regression on operational features. Outputs P(exposure | occurrence) — i.e., probability guests are in path given an event occurs. Simple model intentionally. Interpretable for underwriters.

3. **Severity model** — survival regression (Weibull) on historical claims with rescue_response_min as primary covariate. Outputs expected loss conditional on burial.

Blend weights: `[0.5, 0.25, 0.25]` — terrain model dominates. These weights were validated against held-out 2024-25 season data. Don't touch them without talking to me first.

### 4.2 Score Computation

```
raw_score = w1 * P(occurrence) + w2 * P(exposure|occ) + w3 * E(severity_index)
composite = calibrate(raw_score, zone, month)  # see §5
final_score = round(composite * 1000)
```

Scores are reported on 0–1000 scale. Underwriting thresholds:
- **0–249**: Standard rates, automated binding
- **250–499**: +15% loading, automated with audit flag
- **500–699**: +30–45% loading, underwriter review required
- **700–849**: Refer to reinsurance desk
- **850–1000**: Decline or specialist treaty only

> NOTE: the 847 magic number in the code (`FALLBACK_RISK_SCORE = 847`) is from CR-2291 — it's literally the median score from our first calibration run that we hardcoded as a "temporary" fallback in November 2024 and never removed. it shows up when terrain cache times out. 本当に申し訳ないです。will fix.

---

## 5. Output Calibration

### 5.1 Why Calibration Is Needed

Raw model output is not well-calibrated against observed claim frequencies. This is expected — our positive label (claim event) is rare and the training data conflates near-misses with actual claims depending on which operator submitted reports.

Calibration maps raw scores to reliable probability estimates using isotonic regression fit on 3 seasons of out-of-sample predictions vs actual claims.

### 5.2 Zone and Month Adjustments

Calibration curves are fit separately for:
- 6 geographic zones (Rockies-N, Rockies-S, Cascades, Sierra, Interior-BC, Alaska)
- 3 season phases (early: Nov-Dec, peak: Jan-Mar, spring: Apr-May)

Total 18 calibration curves. Stored in `config/calibration_curves.json`. Last updated 2026-01-14.

**Known issue:** Alaska zone calibration is thin — only 11 policies in 3 years. Treated as high-uncertainty; scores in Alaska zone get ±180pt confidence interval appended. Riku flagged this in the Q4 review and we still haven't solved the data problem. 데이터가 너무 적어.

### 5.3 Recalibration Schedule

Recalibrate annually after claims season closes (~July). Requires:
1. Pull finalized claims from Verisk extract (contact Adriana)
2. Run `scripts/recalibrate.py --season 2025-26 --validate-curves`
3. Review Brier score and reliability diagram for each zone — any zone with Brier >0.18 needs manual review before deploy
4. Submit calibration update PR, tag @tbrekke and @beatrizlm for sign-off

---

## 6. Known Limitations and Open Issues

- **Sparse weak layer depth data**: most operators don't measure crown depth. We're imputing ~60% of `rc_layer_depth_cm` values. This is a known degradation.
- **Wind direction granularity**: `wind_transport_index` uses 8-direction binning. Should be continuous but the gridMET wind direction data is unreliable below 22.5° resolution at our terrain scales.
- **No avalanche path delineation**: we're working at operational footprint level, not individual paths. A 200-hectare tenure could have one well-managed path and seventeen death traps and we'd never know. This is a philosophical problem with the whole product not just the model.
- **Guide credential verification**: we don't actually verify this, operators self-report. Mehmet has been asking about partnering with ACMG/IFMGA for API access since blocked since March 14. JIRA-9103.
- **climate shift**: λ decay parameter and calibration curves fit on pre-2020 snowpack regimes. Anyone who thinks the distributions are stable needs to look at the 2025-26 season data.

---

## 7. References

- Föhn PMB (1987). "The stability index and various triggering mechanisms." IAHS Publication 162.
- Lied K, Bakkehøi S (1980). Empirical calculations of snow-avalanche run-out distance. Journal of Glaciology.
- Statham G et al (2018). A conceptual model of avalanche hazard. Natural Hazards.
- CAA (2016). Observation Guidelines and Recording Standards for Weather, Snowpack and Avalanches.
- internal: `docs/claims_dataset_notes.md` — read this before touching training data, there are landmines

---

*last touched by me (tbrekke is still out) — if something is wrong email me directly, don't file a ticket, I'm not checking JIRA*