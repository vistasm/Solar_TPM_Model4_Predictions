# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-12 UTC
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
🟡 **X+**: FRESH alert rate (8.7%) is 2.7× the overall rate (3.2%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 30.4% | 0.610 | 0.5 |       90 | 64.3% |  48.6% | 1.6× | 18.9% |   0.4111 |
|       OK |   51 |   36.0 | 9.8% | 0.510 | 0.1 |       51 | 20.0% |  14.3% | 1.5× | 9.1% |   0.1373 |
| DEGRADED |  135 |  115.5 | 14.1% | 0.446 | 0.1 |      133 | 42.1% |  30.8% | 2.1× | 10.3% |   0.1955 |
|      ALL |  278 |   66.7 | 18.7% | 0.512 | 0.2 |      274 | 51.9% |  38.6% | 2.0× | 12.2% |   0.2555 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 2.2% | 0.547 | 0.0 |       90 | 100.0% |  15.4% | 6.9× | 0.0% |   0.1444 |
|       OK |   51 |   36.0 | 0.0% | 0.398 | 0.0 |       51 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.361 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0376 |
|      ALL |  278 |   66.7 | 0.7% | 0.429 | 0.0 |      274 | 100.0% |  11.1% | 15.2× | 0.0% |   0.0657 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 8.7% | 0.593 | 0.1 |       90 | 12.5% |  20.0% | 2.2× | 8.2% |   0.0556 |
|       OK |   51 |   36.0 | 2.0% | 0.529 | 0.0 |       51 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  135 |  115.5 | 0.0% | 0.482 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0075 |
|      ALL |  278 |   66.7 | 3.2% | 0.527 | 0.0 |      274 | 11.1% |  16.7% | 5.1× | 3.0% |   0.0219 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   12.0 | 8.3% | 0.448 | 0.1 |       10 | 0.0% |   0.0% |    - | 11.1% |   0.1000 |
|       OK |    7 |   31.9 | 0.0% | 0.418 | 0.0 |        7 |    - |   0.0% |    - | 0.0% |   0.1429 |
| DEGRADED |   12 |   87.7 | 0.0% | 0.246 | 0.0 |       10 |    - |   0.0% |    - | 0.0% |   0.1000 |
|      ALL |   31 |   45.8 | 3.2% | 0.363 | 0.0 |       27 | 0.0% |   0.0% |    - | 4.2% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   12.0 | 0.0% | 0.382 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.9 | 0.0% | 0.342 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   87.7 | 0.0% | 0.174 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.8 | 0.0% | 0.292 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   12 |   12.0 | 0.0% | 0.459 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.9 | 0.0% | 0.452 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   87.7 | 0.0% | 0.368 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.8 | 0.0% | 0.422 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available