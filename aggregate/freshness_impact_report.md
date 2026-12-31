# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-31 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (64.3%) is 22.2% HIGHER than DEGRADED (42.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.1%) is 3.2× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (8.6%) is 2.8× the overall rate (3.1%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.2 | 30.1% | 0.605 | 0.5 |       92 | 64.3% |  48.6% | 1.6× | 18.2% |   0.4022 |
|       OK |   53 |   35.6 | 9.4% | 0.502 | 0.1 |       52 | 20.0% |  14.3% | 1.5× | 8.9% |   0.1346 |
| DEGRADED |  148 |  125.4 | 12.8% | 0.420 | 0.1 |      146 | 42.1% |  30.8% | 2.4× | 9.2% |   0.1781 |
|      ALL |  294 |   73.4 | 17.7% | 0.493 | 0.2 |      290 | 51.9% |  38.6% | 2.1× | 11.4% |   0.2414 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.2 | 2.1% | 0.543 | 0.0 |       92 | 100.0% |  15.4% | 7.1× | 0.0% |   0.1413 |
|       OK |   53 |   35.6 | 0.0% | 0.396 | 0.0 |       52 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  148 |  125.4 | 0.0% | 0.342 | 0.0 |      146 |    - |   0.0% |    - | 0.0% |   0.0342 |
|      ALL |  294 |   73.4 | 0.7% | 0.415 | 0.0 |      290 | 100.0% |  11.1% | 16.1× | 0.0% |   0.0621 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   93 |   12.2 | 8.6% | 0.590 | 0.1 |       92 | 12.5% |  20.0% | 2.3× | 8.1% |   0.0543 |
|       OK |   53 |   35.6 | 1.9% | 0.525 | 0.0 |       52 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  148 |  125.4 | 0.0% | 0.471 | 0.0 |      146 |    - |   0.0% |    - | 0.0% |   0.0068 |
|      ALL |  294 |   73.4 | 3.1% | 0.518 | 0.0 |      290 | 11.1% |  16.7% | 5.4× | 2.8% |   0.0207 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.6 | 0.0% | 0.402 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   28.2 | 0.0% | 0.371 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  185.9 | 0.0% | 0.208 | 0.0 |       16 |    - |   0.0% |    - | 0.0% |   0.0625 |
|      ALL |   28 |  126.0 | 0.0% | 0.273 | 0.0 |       24 |    - |   0.0% |    - | 0.0% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.6 | 0.0% | 0.327 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   28.2 | 0.0% | 0.416 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  185.9 | 0.0% | 0.170 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.0 | 0.0% | 0.239 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    6 |   11.6 | 0.0% | 0.442 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   28.2 | 0.0% | 0.462 | 0.0 |        3 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   18 |  185.9 | 0.0% | 0.364 | 0.0 |       16 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  126.0 | 0.0% | 0.395 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available