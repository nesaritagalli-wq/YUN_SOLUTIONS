# Task 2 — Satellite ingestion + season detection

## Sample
300 fields from all 10 shards and 92 10-km grid cells; 30 per crop for the 10 Task 3 crops;
84 small (< 0.15 ha), 172 medium, 44 large.

## Interior pixels
GEE rule: −10 m unless the buffered polygon is empty, then −5 m. Interior quality: 207 / 55 / 38 fields (≥3 px / 1–2 px / edge).
Edge fields have no S2 pixel centre inside the interior; their values come from partly-overlapping pixels and are reported separately.
Recommended for future runs: choose the buffer by pixel count (−10 m if ≥ 3 px, else −5 m), which Task 1 shows keeps a pixel for 99.2% of fields.

## Pre-processing
Sentinel-2 SR + CloudScore+ (cs_cdf ≥ 0.6), field median at 10 m; 5-day grid aligned to Google's date phase; linear interpolation; 20-day centred moving average.
Sentinel-1 GRD IW VV/VH (descending), one track per field. Cloud-free S2 per field-month: 1.00 vs 6.67 (Jul–Aug vs Jan–Mar); S1 is unaffected.

## Results (start/end MAE in days)
|  | start_MAE_days | end_MAE_days | mean_IoU | missed_rate | over_split_rate |
|---|---|---|---|---|---|
| A | 36.62 | 26.34 | 0.65 | 1.4% | 1.0% |
| B | 39.39 | 30.16 | 0.55 | 18.2% | 0.9% |
| C | 31.86 | 26.24 | 0.74 | 1.3% | 1.7% |
| D | 32.72 | 27.00 | 0.71 | 4.9% | 1.1% |
| A (shards 005–009) | 32.41 | 19.42 | 0.65 | 2.1% | 1.1% |
| B (shards 005–009) | 34.48 | 21.53 | 0.54 | 20.9% | 0.9% |
| C (shards 005–009) | 26.77 | 19.21 | 0.73 | 2.1% | 2.1% |
| D (shards 005–009) | 27.41 | 19.55 | 0.71 | 6.2% | 1.1% |

- **A** = pure Appendix B; **B** = A + 55-day minimum; **C** = A with starts moved -20 days (offset learned on shards 000–004);
  **D** = C + 55-day minimum. Rows "(shards 005–009)" are held out from the offset estimation.

## Findings
1. Ends agree with Google within days for seasonal crops; starts are systematically late by ~20 days → Google's start ≈ sowing, before NDVI reaches 0.4.
2. The 55-day minimum applied to raw NDVI runs removes real Rabi seasons (B: missed 18.2%) → Google applies it to its own, longer season definition.
3. Long green periods (sugarcane, irrigated UNKNOWN) are split by Google but not by pure Appendix B → biggest start/end errors.
4. Small and edge-pixel fields are worse (48.0 vs 31.6 days start MAE small vs medium; 51.8 vs 21.8 days end MAE edge vs ≥3 px).
5. Monsoon: S2 is nearly blind in Jul–Aug (1.00 vs 6.67 obs per field-month, Jul–Aug vs Jan–Mar); 22% of Kharif seasons have < 3 cloud-free S2 images
   in their first 60 days, while S1 still has ~5. Median VH rises +1.1 dB after Kharif starts
   (canopy + monsoon soil moisture) vs +0.1 dB for Rabi → S1 + S2 fusion is needed for in-season Kharif work (Task 3).
6. Interpolation hides much of the cloud problem for *dates*: S2-blind seasons still reach mean IoU 0.67
   because the curve before/after the gap is clear — the damage is to *what happens inside* the gap (crop identity, in-season timing).
