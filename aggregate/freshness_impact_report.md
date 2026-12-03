# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-03 UTC
**Purpose:** Monitor whether fresher DONKI Same_AR data helps or hurts prediction quality.
**Training regime:** 48h Same_AR lag (worst-case). Production: dynamic best-available.

**Lag Buckets:**
- **FRESH:** effective lag < 24h (stronger Same_AR signal than training assumed)
- **OK:** 24–48h lag (similar to training regime)
- **DEGRADED:** ≥48h lag (matches training worst-case)

---

## ⚠️ Decision Signals

🟢 **M+**: FRESH precision (64.3%) is 22.2% HIGHER than DEGRADED (42.1%) — fresher data is helping
🟡 **M5+**: FRESH alert rate (2.3%) is 3.1× the overall rate (0.7%) — score distribution shift detected
🟡 **X+**: FRESH alert rate (9.1%) is 2.7× the overall rate (3.4%) — score distribution shift detected

## Cumulative

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.2 | 31.8% | 0.614 | 0.5 |       87 | 64.3% |  48.6% | 1.5× | 20.0% |   0.4253 |
|       OK |   49 |   36.2 | 10.2% | 0.513 | 0.1 |       49 | 20.0% |  14.3% | 1.4× | 9.5% |   0.1429 |
| DEGRADED |  132 |  116.7 | 14.4% | 0.449 | 0.1 |      129 | 42.1% |  32.0% | 2.2× | 10.6% |   0.1938 |
|      ALL |  269 |   67.8 | 19.3% | 0.514 | 0.3 |      265 | 51.9% |  39.1% | 2.0× | 12.8% |   0.2604 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.2 | 2.3% | 0.554 | 0.0 |       87 | 100.0% |  15.4% | 6.7× | 0.0% |   0.1494 |
|       OK |   49 |   36.2 | 0.0% | 0.394 | 0.0 |       49 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  132 |  116.7 | 0.0% | 0.362 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0388 |
|      ALL |  269 |   67.8 | 0.7% | 0.431 | 0.0 |      265 | 100.0% |  11.1% | 14.7× | 0.0% |   0.0679 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   88 |   12.2 | 9.1% | 0.598 | 0.1 |       87 | 12.5% |  20.0% | 2.2× | 8.5% |   0.0575 |
|       OK |   49 |   36.2 | 2.0% | 0.531 | 0.0 |       49 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  132 |  116.7 | 0.0% | 0.484 | 0.0 |      129 |    - |   0.0% |    - | 0.0% |   0.0078 |
|      ALL |  269 |   67.8 | 3.4% | 0.530 | 0.0 |      265 | 11.1% |  16.7% | 4.9× | 3.1% |   0.0226 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 36.4% | 0.552 | 0.4 |       10 | 25.0% |  50.0% | 1.2× | 37.5% |   0.2000 |
|       OK |    7 |   33.3 | 28.6% | 0.545 | 0.3 |        7 | 50.0% |  50.0% | 1.8× | 20.0% |   0.2857 |
| DEGRADED |   13 |  117.5 | 7.7% | 0.327 | 0.1 |       10 | 100.0% |  50.0% | 5.0× | 0.0% |   0.2000 |
|      ALL |   31 |   60.9 | 22.6% | 0.456 | 0.2 |       27 | 42.9% |  50.0% | 1.9× | 19.1% |   0.2222 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 0.0% | 0.539 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.3 | 0.0% | 0.461 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |  117.5 | 0.0% | 0.247 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   60.9 | 0.0% | 0.399 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.7 | 0.0% | 0.520 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    7 |   33.3 | 0.0% | 0.519 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   13 |  117.5 | 0.0% | 0.419 | 0.0 |       10 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   60.9 | 0.0% | 0.477 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available