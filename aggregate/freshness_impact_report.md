# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-19 UTC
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
🟡 **X+**: FRESH alert rate (8.7%) is 2.8× the overall rate (3.2%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 30.4% | 0.610 | 0.5 |       92 | 64.3% |  48.6% | 1.6× | 18.2% |   0.4022 |
|       OK |   52 |   35.8 | 9.6% | 0.507 | 0.1 |       52 | 20.0% |  14.3% | 1.5× | 8.9% |   0.1346 |
| DEGRADED |  141 |  115.4 | 13.5% | 0.433 | 0.1 |      137 | 42.1% |  30.8% | 2.2× | 9.9% |   0.1898 |
|      ALL |  285 |   67.6 | 18.2% | 0.503 | 0.2 |      281 | 51.9% |  38.6% | 2.1× | 11.8% |   0.2491 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 2.2% | 0.547 | 0.0 |       92 | 100.0% |  15.4% | 7.1× | 0.0% |   0.1413 |
|       OK |   52 |   35.8 | 0.0% | 0.400 | 0.0 |       52 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  141 |  115.4 | 0.0% | 0.351 | 0.0 |      137 |    - |   0.0% |    - | 0.0% |   0.0365 |
|      ALL |  285 |   67.6 | 0.7% | 0.423 | 0.0 |      281 | 100.0% |  11.1% | 15.6× | 0.0% |   0.0641 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 8.7% | 0.593 | 0.1 |       92 | 12.5% |  20.0% | 2.3× | 8.1% |   0.0543 |
|       OK |   52 |   35.8 | 1.9% | 0.528 | 0.0 |       52 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  141 |  115.4 | 0.0% | 0.475 | 0.0 |      137 |    - |   0.0% |    - | 0.0% |   0.0073 |
|      ALL |  285 |   67.6 | 3.2% | 0.523 | 0.0 |      281 | 11.1% |  16.7% | 5.2× | 2.9% |   0.0214 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   13.3 | 0.0% | 0.371 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    6 |   31.3 | 0.0% | 0.357 | 0.0 |        6 |    - |   0.0% |    - | 0.0% |   0.1667 |
| DEGRADED |   17 |   98.4 | 0.0% | 0.204 | 0.0 |       13 |    - |   0.0% |    - | 0.0% |   0.0769 |
|      ALL |   31 |   63.5 | 0.0% | 0.277 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.0741 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   13.3 | 0.0% | 0.343 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    6 |   31.3 | 0.0% | 0.363 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |   98.4 | 0.0% | 0.156 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   63.5 | 0.0% | 0.244 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    8 |   13.3 | 0.0% | 0.425 | 0.0 |        8 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    6 |   31.3 | 0.0% | 0.433 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   17 |   98.4 | 0.0% | 0.354 | 0.0 |       13 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   63.5 | 0.0% | 0.387 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available