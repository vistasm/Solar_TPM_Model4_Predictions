# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-10 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (64.3%) is 22.2% HIGHER than DEGRADED (42.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.2%) is 3.1× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (8.9%) is 2.7× the overall rate (3.3%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 31.1% | 0.609 | 0.5 |       89 | 64.3% |  48.6% | 1.6× | 19.2% |   0.4157 |
|       OK |   51 |   36.0 | 9.8% | 0.510 | 0.1 |       50 | 20.0% |  14.3% | 1.4× | 9.3% |   0.1400 |
| DEGRADED |  135 |  115.5 | 14.1% | 0.446 | 0.1 |      133 | 42.1% |  30.8% | 2.1× | 10.3% |   0.1955 |
|      ALL |  276 |   67.1 | 18.8% | 0.511 | 0.2 |      272 | 51.9% |  38.6% | 2.0× | 12.4% |   0.2574 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 2.2% | 0.547 | 0.0 |       89 | 100.0% |  15.4% | 6.8× | 0.0% |   0.1461 |
|       OK |   51 |   36.0 | 0.0% | 0.398 | 0.0 |       50 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.361 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0376 |
|      ALL |  276 |   67.1 | 0.7% | 0.429 | 0.0 |      272 | 100.0% |  11.1% | 15.1× | 0.0% |   0.0662 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 8.9% | 0.594 | 0.1 |       89 | 12.5% |  20.0% | 2.2× | 8.3% |   0.0562 |
|       OK |   51 |   36.0 | 2.0% | 0.529 | 0.0 |       50 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.482 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0075 |
|      ALL |  276 |   67.1 | 3.3% | 0.527 | 0.0 |      272 | 11.1% |  16.7% | 5.0× | 3.0% |   0.0221 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 10.0% | 0.412 | 0.1 |        9 | 0.0% |   0.0% |    - | 12.5% |   0.1111 |
|       OK |    8 |   32.3 | 12.5% | 0.486 | 0.1 |        7 | 0.0% |   0.0% |    - | 16.7% |   0.1429 |
| DEGRADED |   13 |   85.5 | 7.7% | 0.297 | 0.1 |       11 | 100.0% |  50.0% | 5.5× | 0.0% |   0.1818 |
|      ALL |   31 |   47.9 | 9.7% | 0.383 | 0.1 |       27 | 33.3% |  25.0% | 2.2× | 8.7% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 0.0% | 0.348 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.413 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.5 | 0.0% | 0.227 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.9 | 0.0% | 0.314 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   10 |   11.5 | 0.0% | 0.445 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.503 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.5 | 0.0% | 0.398 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.9 | 0.0% | 0.440 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available