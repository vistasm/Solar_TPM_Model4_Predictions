# 🔬 Freshness Impact Report (C2 Monitoring)

**Generated:** 2026-12-09 UTC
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
| DEGRADED |  134 |  115.7 | 14.2% | 0.448 | 0.1 |      133 | 42.1% |  30.8% | 2.1× | 10.3% |   0.1955 |
|      ALL |  275 |   67.0 | 18.9% | 0.512 | 0.2 |      271 | 51.9% |  38.6% | 2.0× | 12.4% |   0.2583 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 2.2% | 0.547 | 0.0 |       88 | 100.0% |  15.4% | 6.8× | 0.0% |   0.1477 |
|       OK |   51 |   36.0 | 0.0% | 0.398 | 0.0 |       50 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |  134 |  115.7 | 0.0% | 0.362 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0376 |
|      ALL |  275 |   67.0 | 0.7% | 0.430 | 0.0 |      271 | 100.0% |  11.1% | 15.1× | 0.0% |   0.0664 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   90 |   12.2 | 8.9% | 0.594 | 0.1 |       88 | 12.5% |  20.0% | 2.2× | 8.4% |   0.0568 |
|       OK |   51 |   36.0 | 2.0% | 0.529 | 0.0 |       50 | 0.0% |      - |    - | 2.0% |   0.0000 |
| DEGRADED |  134 |  115.7 | 0.0% | 0.483 | 0.0 |      133 |    - |   0.0% |    - | 0.0% |   0.0075 |
|      ALL |  275 |   67.0 | 3.3% | 0.528 | 0.0 |      271 | 11.1% |  16.7% | 5.0× | 3.0% |   0.0221 |

## Last 30 Days

### M+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.4 | 18.2% | 0.463 | 0.2 |        9 | 0.0% |   0.0% |    - | 25.0% |   0.1111 |
|       OK |    8 |   32.3 | 12.5% | 0.486 | 0.1 |        7 | 0.0% |   0.0% |    - | 16.7% |   0.1429 |
| DEGRADED |   12 |   85.6 | 8.3% | 0.304 | 0.1 |       11 | 100.0% |  50.0% | 5.5× | 0.0% |   0.1818 |
|      ALL |   31 |   45.5 | 12.9% | 0.407 | 0.1 |       27 | 25.0% |  25.0% | 1.7× | 13.0% |   0.1481 |

### M5+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.4 | 0.0% | 0.405 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.413 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   85.6 | 0.0% | 0.233 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.5 | 0.0% | 0.340 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

### X+

| Bucket | Days | Lag(h) | Alert% | MaxProb | AR/day | Verified | Prec | Recall | Lift | FAR | BaseRate |
|--------|------|--------|--------|---------|--------|----------|------|--------|------|-----|----------|
|    FRESH |   11 |   11.4 | 0.0% | 0.481 | 0.0 |        9 |    - |      - |    - | 0.0% |   0.0000 |
|       OK |    8 |   32.3 | 0.0% | 0.503 | 0.0 |        7 |    - |      - |    - | 0.0% |   0.0000 |
| DEGRADED |   12 |   85.6 | 0.0% | 0.402 | 0.0 |       11 |    - |      - |    - | 0.0% |   0.0000 |
|      ALL |   31 |   45.5 | 0.0% | 0.456 | 0.0 |       27 |    - |      - |    - | 0.0% |   0.0000 |

---

**How to read:** Compare FRESH vs DEGRADED. If FRESH has lower precision or much higher alert rate, fresher Same_AR may be causing calibration drift. If FRESH has equal/better precision, the dynamic best-available strategy is working.

**Action thresholds:**
- 🔴 FRESH precision >10pp below DEGRADED → consider enforcing 48h lag
- 🟡 FRESH alert rate >2× overall → score distribution shift, monitor closely
- 🟢 FRESH precision ≥ DEGRADED → fresher data is helping, keep best-available