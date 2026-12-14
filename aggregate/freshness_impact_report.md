# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-14 UTC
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
🟡 **X+**: FRESH alert rate (8.7%) is 2.7× the overall rate (3.2%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 30.4% | 0.610 | 0.5 |       90 | 64.3% |  48.6% | 1.6× | 18.9% |   0.4111 |
|       OK |   52 |   35.8 | 9.6% | 0.507 | 0.1 |       51 | 20.0% |  14.3% | 1.5× | 9.1% |   0.1373 |
| DEGRADED |  136 |  115.0 | 14.0% | 0.444 | 0.1 |      135 | 42.1% |  30.8% | 2.2× | 10.1% |   0.1926 |
|      ALL |  280 |   66.5 | 18.6% | 0.510 | 0.2 |      276 | 51.9% |  38.6% | 2.0× | 12.1% |   0.2536 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 2.2% | 0.547 | 0.0 |       90 | 100.0% |  15.4% | 6.9× | 0.0% |   0.1444 |
|       OK |   52 |   35.8 | 0.0% | 0.400 | 0.0 |       51 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  136 |  115.0 | 0.0% | 0.359 | 0.0 |      135 |    - |   0.0% |    - | 0.0% |   0.0370 |
|      ALL |  280 |   66.5 | 0.7% | 0.428 | 0.0 |      276 | 100.0% |  11.1% | 15.3× | 0.0% |   0.0652 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 8.7% | 0.593 | 0.1 |       90 | 12.5% |  20.0% | 2.2× | 8.2% |   0.0556 |
|       OK |   52 |   35.8 | 1.9% | 0.528 | 0.0 |       51 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  136 |  115.0 | 0.0% | 0.482 | 0.0 |      135 |    - |   0.0% |    - | 0.0% |   0.0074 |
|      ALL |  280 |   66.5 | 3.2% | 0.527 | 0.0 |      276 | 11.1% |  16.7% | 5.1× | 3.0% |   0.0217 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.3 | 0.0% | 0.415 | 0.0 |        9 |    - |   0.0% |    - | 0.0% |   0.1111 |
|       OK |    7 |   31.4 | 0.0% | 0.362 | 0.0 |        6 |    - |   0.0% |    - | 0.0% |   0.1667 |
| DEGRADED |   13 |   85.0 | 0.0% | 0.242 | 0.0 |       12 |    - |   0.0% |    - | 0.0% |   0.0833 |
|      ALL |   31 |   47.1 | 0.0% | 0.331 | 0.0 |       27 |    - |   0.0% |    - | 0.0% |   0.1111 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.3 | 0.0% | 0.360 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.4 | 0.0% | 0.354 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.0 | 0.0% | 0.170 | 0.0 |       12 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.1 | 0.0% | 0.279 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   12.3 | 0.0% | 0.441 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   31.4 | 0.0% | 0.433 | 0.0 |        6 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |   85.0 | 0.0% | 0.371 | 0.0 |       12 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   47.1 | 0.0% | 0.409 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available