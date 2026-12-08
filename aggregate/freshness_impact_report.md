# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-08 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (64.3%) is 22.2% HIGHER than DEGRADED (42.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.2%) is 3.0× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (8.9%) is 2.7× the overall rate (3.3%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 31.1% | 0.609 | 0.5 |       88 | 64.3% |  48.6% | 1.5× | 19.6% |   0.4205 |
|       OK |   51 |   36.0 | 9.8% | 0.510 | 0.1 |       50 | 20.0% |  14.3% | 1.4× | 9.3% |   0.1400 |
| DEGRADED |  133 |  116.1 | 14.3% | 0.449 | 0.1 |      132 | 42.1% |  30.8% | 2.1× | 10.4% |   0.1970 |
|      ALL |  274 |   67.1 | 19.0% | 0.513 | 0.3 |      270 | 51.9% |  38.6% | 2.0× | 12.5% |   0.2593 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 2.2% | 0.547 | 0.0 |       88 | 100.0% |  15.4% | 6.8× | 0.0% |   0.1477 |
|       OK |   51 |   36.0 | 0.0% | 0.398 | 0.0 |       50 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  133 |  116.1 | 0.0% | 0.363 | 0.0 |      132 |    - |   0.0% |    - | 0.0% |   0.0379 |
|      ALL |  274 |   67.1 | 0.7% | 0.430 | 0.0 |      270 | 100.0% |  11.1% | 15.0× | 0.0% |   0.0667 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 8.9% | 0.594 | 0.1 |       88 | 12.5% |  20.0% | 2.2× | 8.4% |   0.0568 |
|       OK |   51 |   36.0 | 2.0% | 0.529 | 0.0 |       50 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  133 |  116.1 | 0.0% | 0.484 | 0.0 |      132 |    - |   0.0% |    - | 0.0% |   0.0076 |
|      ALL |  274 |   67.1 | 3.3% | 0.529 | 0.0 |      270 | 11.1% |  16.7% | 5.0× | 3.0% |   0.0222 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.4 | 25.0% | 0.496 | 0.2 |       10 | 33.3% |  50.0% | 1.7× | 25.0% |   0.2000 |
|       OK |    8 |   32.3 | 12.5% | 0.486 | 0.1 |        7 | 0.0% |   0.0% |    - | 16.7% |   0.1429 |
| DEGRADED |   11 |   87.9 | 9.1% | 0.302 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   43.9 | 16.1% | 0.424 | 0.2 |       27 | 40.0% |  40.0% | 2.2× | 13.6% |   0.1852 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.4 | 0.0% | 0.452 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.413 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   87.9 | 0.0% | 0.226 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   43.9 | 0.0% | 0.362 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   11.4 | 0.0% | 0.485 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.503 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   11 |   87.9 | 0.0% | 0.403 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   43.9 | 0.0% | 0.460 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available