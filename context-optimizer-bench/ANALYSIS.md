# Context-optimizer benchmark — páros elemzés


## A1_headroom

**Adoption:** 24/24 (100%)

| Metrika | Medián rel. delta | p (Wilcoxon) | n |
|---|---|---|---|
| cost_usd ⭐ | +15.6% | 0.028 | 12 |
| new_input | +300.4% | 0.006 | 12 |
| cache_read | -24.5% | 0.002 | 12 |
| num_turns | +0.0% | 0.529 | 6 |
| output_tokens | -1.6% | 0.534 | 11 |

**Minőség:** medián delta +0.000 · 0 jobb / 0 rosszabb / 12 döntetlen · sign-test p=1.000

**Verdikt:** ❌ nem éri el a 15%-os küszöböt


## A2_leanctx

**Adoption:** 25/25 (100%)

| Metrika | Medián rel. delta | p (Wilcoxon) | n |
|---|---|---|---|
| cost_usd ⭐ | +182.5% | 0.002 | 12 |
| new_input | +996.0% | 0.002 | 12 |
| cache_read | +28.8% | 0.004 | 12 |
| num_turns | +32.5% | 0.131 | 11 |
| output_tokens | +92.4% | 0.002 | 12 |

**Minőség:** medián delta +0.000 · 0 jobb / 0 rosszabb / 12 döntetlen · sign-test p=1.000

**Verdikt:** ❌ nem éri el a 15%-os küszöböt


## A3_rtk

**Adoption:** 30/36 (83%)

| Metrika | Medián rel. delta | p (Wilcoxon) | n |
|---|---|---|---|
| cost_usd ⭐ | +8.0% | 0.041 | 12 |
| new_input | -2.1% | 0.937 | 12 |
| cache_read | +1.9% | 0.388 | 12 |
| num_turns | +0.0% | 0.529 | 6 |
| output_tokens | +3.0% | 0.239 | 12 |

**Minőség:** medián delta +0.000 · 0 jobb / 0 rosszabb / 12 döntetlen · sign-test p=1.000

**Verdikt:** ❌ nem éri el a 15%-os küszöböt


## A4_openwolf

**Adoption:** 27/27 (100%)

| Metrika | Medián rel. delta | p (Wilcoxon) | n |
|---|---|---|---|
| cost_usd ⭐ | +150.8% | 0.002 | 12 |
| new_input | +407.3% | 0.002 | 12 |
| cache_read | +109.3% | 0.002 | 12 |
| num_turns | +87.3% | 0.003 | 11 |
| output_tokens | +135.1% | 0.002 | 12 |

**Minőség:** medián delta +0.000 · 0 jobb / 1 rosszabb / 11 döntetlen · sign-test p=1.000

**Verdikt:** ❌ nem éri el a 15%-os küszöböt


## A5_tokopt

**Adoption:** 30/30 (100%)

| Metrika | Medián rel. delta | p (Wilcoxon) | n |
|---|---|---|---|
| cost_usd ⭐ | +107.0% | 0.002 | 12 |
| new_input | +592.0% | 0.002 | 12 |
| cache_read | +40.3% | 0.005 | 12 |
| num_turns | +28.6% | 0.012 | 12 |
| output_tokens | +55.6% | 0.003 | 12 |

**Minőség:** medián delta +0.000 · 0 jobb / 0 rosszabb / 12 döntetlen · sign-test p=1.000

**Verdikt:** ❌ nem éri el a 15%-os küszöböt

