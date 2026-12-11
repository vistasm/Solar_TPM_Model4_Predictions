# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-11 UTC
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
🟡 **X+**: FRESH alert rate (8.8%) is 2.7× the overall rate (3.2%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.3 | 30.8% | 0.608 | 0.5 |       90 | 64.3% |  48.6% | 1.6× | 18.9% |   0.4111 |
|       OK |   51 |   36.0 | 9.8% | 0.510 | 0.1 |       50 | 20.0% |  14.3% | 1.4× | 9.3% |   0.1400 |
| DEGRADED |  135 |  115.5 | 14.1% | 0.446 | 0.1 |      133 | 42.1% |  30.8% | 2.1× | 10.3% |   0.1955 |
|      ALL |  277 |   66.9 | 18.8% | 0.511 | 0.2 |      273 | 51.9% |  38.6% | 2.0× | 12.3% |   0.2564 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.3 | 2.2% | 0.545 | 0.0 |       90 | 100.0% |  15.4% | 6.9× | 0.0% |   0.1444 |
|       OK |   51 |   36.0 | 0.0% | 0.398 | 0.0 |       50 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.361 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0376 |
|      ALL |  277 |   66.9 | 0.7% | 0.428 | 0.0 |      273 | 100.0% |  11.1% | 15.2× | 0.0% |   0.0659 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   91 |   12.3 | 8.8% | 0.592 | 0.1 |       90 | 12.5% |  20.0% | 2.2× | 8.2% |   0.0556 |
|       OK |   51 |   36.0 | 2.0% | 0.529 | 0.0 |       50 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.482 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0075 |
|      ALL |  277 |   66.9 | 3.2% | 0.527 | 0.0 |      273 | 11.1% |  16.7% | 5.1× | 3.0% |   0.0220 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.6 | 9.1% | 0.421 | 0.1 |       10 | 0.0% |   0.0% |    - | 11.1% |   0.1000 |
|       OK |    7 |   31.9 | 0.0% | 0.418 | 0.0 |        6 |    - |   0.0% |    - | 0.0% |   0.1667 |
| DEGRADED |   13 |   85.5 | 7.7% | 0.297 | 0.1 |       11 | 100.0% |  50.0% | 5.5× | 0.0% |   0.1818 |
|      ALL |   31 |   47.5 | 6.5% | 0.368 | 0.1 |       27 | 50.0% |  25.0% | 3.4× | 4.3% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.6 | 0.0% | 0.352 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.9 | 0.0% | 0.342 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.5 | 0.0% | 0.227 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.5 | 0.0% | 0.298 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.6 | 0.0% | 0.445 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.9 | 0.0% | 0.452 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.5 | 0.0% | 0.398 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.5 | 0.0% | 0.427 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available