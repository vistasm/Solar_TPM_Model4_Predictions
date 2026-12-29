# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-29 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (64.3%) is 22.2% HIGHER than DEGRADED (42.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.2%) is 3.2× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (8.7%) is 2.8× the overall rate (3.1%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 30.4% | 0.610 | 0.5 |       92 | 64.3% |  48.6% | 1.6× | 18.2% |   0.4022 |
|       OK |   52 |   35.8 | 9.6% | 0.507 | 0.1 |       52 | 20.0% |  14.3% | 1.5× | 8.9% |   0.1346 |
| DEGRADED |  148 |  125.4 | 12.8% | 0.420 | 0.1 |      144 | 42.1% |  30.8% | 2.3× | 9.3% |   0.1806 |
|      ALL |  292 |   73.8 | 17.8% | 0.495 | 0.2 |      288 | 51.9% |  38.6% | 2.1× | 11.5% |   0.2431 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 2.2% | 0.547 | 0.0 |       92 | 100.0% |  15.4% | 7.1× | 0.0% |   0.1413 |
|       OK |   52 |   35.8 | 0.0% | 0.400 | 0.0 |       52 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  148 |  125.4 | 0.0% | 0.342 | 0.0 |      144 |    - |   0.0% |    - | 0.0% |   0.0347 |
|      ALL |  292 |   73.8 | 0.7% | 0.417 | 0.0 |      288 | 100.0% |  11.1% | 16.0× | 0.0% |   0.0625 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   92 |   12.2 | 8.7% | 0.593 | 0.1 |       92 | 12.5% |  20.0% | 2.3× | 8.1% |   0.0543 |
|       OK |   52 |   35.8 | 1.9% | 0.528 | 0.0 |       52 | 0.0% |      - |    - | 1.9% |   0.0000 |
| DEGRADED |  148 |  125.4 | 0.0% | 0.471 | 0.0 |      144 |    - |   0.0% |    - | 0.0% |   0.0069 |
|      ALL |  292 |   73.8 | 3.1% | 0.519 | 0.0 |      288 | 11.1% |  16.7% | 5.3× | 2.8% |   0.0208 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   12.3 | 0.0% | 0.451 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   30.8 | 0.0% | 0.359 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   19 |  179.2 | 0.0% | 0.209 | 0.0 |       15 |    - |   0.0% |    - | 0.0% |   0.0667 |
|      ALL |   28 |  128.2 | 0.0% | 0.274 | 0.0 |       24 |    - |   0.0% |    - | 0.0% |   0.0417 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   12.3 | 0.0% | 0.363 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   30.8 | 0.0% | 0.407 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   19 |  179.2 | 0.0% | 0.173 | 0.0 |       15 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  128.2 | 0.0% | 0.240 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |    5 |   12.3 | 0.0% | 0.464 | 0.0 |        5 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    4 |   30.8 | 0.0% | 0.453 | 0.0 |        4 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   19 |  179.2 | 0.0% | 0.365 | 0.0 |       15 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   28 |  128.2 | 0.0% | 0.395 | 0.0 |       24 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available