# Engine 2 — TSMOM Regime Study

**Class:** Time-series momentum (always-in, sign of past return)
**Verdict:** The edge is **real and symmetric out-of-sample**, but fragile, regime-bound,
and only breakeven net of costs; every regime filter tried made it worse. **Not deployable
as-is.**

*[Русская версия — ниже.]*

## The idea

The simplest trend rule there is: be long when the past-`L` return is positive, short when
negative, always in the market. `L = 200` on H4 gold, stop at `2 × ATR(14)`, no take-profit
(let the trend run, exit on the opposite signal or the stop). This is the textbook
time-series momentum that pays CTAs — the question was whether it survives on a single
retail instrument.

## What is genuinely impressive here

Most "it works" claims are one lucky regime. This one was pushed hard enough to separate
the real part from the lucky part:

- **Stationarity confirmed out-of-sample.** The 2013–2015 bear market was held out and the
  rule run on it fresh: the **short** leg produced PF_R 1.76 on N=65 — a clean mirror of the
  bull-market long leg. A momentum edge that shows up *symmetrically* in an unseen bear
  regime is not curve-fit; the phenomenon is real and direction-agnostic.

- On clean Dukascopy data (2023–2026) the raw performance is striking: **PF 2.51,
  exp_R +0.597**, and an independent lookahead audit confirmed no CRT-class bug.

![TSMOM in-sample ideal equity](../assets/tsmom_xau_ideal_equity.png)

## Why it still does not deploy

The robustness battery is unforgiving, and it should be:

- **Jackknife fragile.** The edge dies when the **top-4 of 137 trades** are removed; the
  top-5 are 82% of the profit. Bootstrap `P(PF ≤ 1) = 4.3%` — borderline.
- **DSR not significant.** 82.3% against a 95% threshold (N_trials = 18, heavy tails:
  skew +5.2, kurtosis 31). It does not survive the correction for configuration search plus
  non-normality.
- **PBO 36.3%** — borderline overfit.
- **Regime filter FAIL.** The obvious fix — "only trade when trending" — was tested
  strictly (tune 2017–2022, validate on bear + bull + full). Kaufman's Efficiency Ratio
  actively *hurts* (PF_R 0.33–0.95: ER is high on the flip bar = a sharp reversal, so it
  cuts the very trends you want). `ADX ≥ 20` was the best filter but still PF_R 1.42–1.49
  (never ≥ 1.5) *and* it drops N below 100 in both verdict windows — failing the hard
  sample-size gate.
- **Prop-DD catastrophic.** maxDD_R of −28…−110 against a 10% limit.

A multi-instrument version (EUR/GBP/JPY/AUD + XAU) was also built to diversify the fragile
single-instrument edge. It failed too: the net-positive instruments (XAU/GBP/JPY) each flip
sign when 1–5 trades are removed, and a portfolio of fragile near-zero components averages
to a smooth zero, not a smooth positive.

## The lesson

TSMOM is the cleanest example in the project of a **real-but-breakeven** edge: the signal
is genuine and stationary, but on a single retail instrument it is too thin to clear costs,
too fat-tailed to be statistically provable, and too drawdown-heavy for a prop challenge.
This is exactly *why* real CTAs trade 50–100+ instruments — the per-instrument trend edge
only becomes bankable when diversified across a universe far wider than the retail CFD
menu. See also the [breakout-trail portfolio](05-breakout-trail-portfolio.md), which
reaches the same wall from the diversification side.

![TSMOM ADX-filtered equity](../assets/tsmom_adx20_equity.png)
![TSMOM out-of-sample 2013 bear equity](../assets/tsmom_oos_2013_equity.png)

---
---

# Движок 2 — TSMOM: разбор режимов (RU)

**Класс:** Тайм-серия момента (always-in, знак прошлой доходности)
**Вердикт:** Эдж **реален и симметричен вне выборки**, но хрупок, режим-зависим и лишь
безубыточен нетто издержек; каждый испробованный режим-фильтр делал только хуже. **Не
деплоится как есть.**

## Идея

Простейшее трендовое правило: лонг, когда доходность за прошлые `L` баров положительна,
шорт — когда отрицательна, всегда в рынке. `L = 200` на H4 золота, стоп `2 × ATR(14)`, без
тейк-профита (дать тренду бежать, выход по обратному сигналу или стопу). Это учебная
тайм-серия момента, которой платят CTA — вопрос был, переживёт ли она на одном ритейл-
инструменте.

## Что здесь по-настоящему сильно

Большинство заявлений «работает» — это один удачный режим. Здесь копали достаточно глубоко,
чтобы отделить реальную часть от удачной:

- **Стационарность подтверждена вне выборки.** Медвежий рынок 2013–2015 был отложен, и
  правило прогнано на нём начисто: **короткая** нога дала PF_R 1.76 на N=65 — чистое
  зеркало бычьей длинной ноги. Момент-эдж, проявляющийся *симметрично* в невиданном
  медвежьем режиме, — не подгонка; явление реально и не зависит от направления.

- На чистых данных Dukascopy (2023–2026) сырая доходность впечатляет: **PF 2.51,
  exp_R +0.597**, и независимый аудит лукахеда подтвердил отсутствие CRT-класса бага.

![TSMOM in-sample идеальная equity](../assets/tsmom_xau_ideal_equity.png)

## Почему всё равно не деплоится

Батарея робастности беспощадна — и правильно:

- **Джекнайф хрупок.** Эдж умирает при удалении **топ-4 из 137 сделок**; топ-5 = 82%
  профита. Bootstrap `P(PF ≤ 1) = 4.3%` — пограничный.
- **DSR не значим.** 82.3% против порога 95% (N_попыток = 18, тяжёлые хвосты: асимметрия
  +5.2, эксцесс 31). Не переживает поправку на перебор конфигов плюс не-нормальность.
- **PBO 36.3%** — пограничная переподгонка.
- **Режим-фильтр FAIL.** Очевидный фикс — «торговать только в тренде» — проверен строго
  (тюн 2017–2022, валидация на медведе + быке + полном). Efficiency Ratio Кауфмана активно
  *вредит* (PF_R 0.33–0.95: ER высок на баре флипа = резкий разворот, поэтому режет ровно те
  тренды, что нужны). `ADX ≥ 20` — лучший фильтр, но всё равно PF_R 1.42–1.49 (нигде ≥ 1.5)
  *и* роняет N ниже 100 в обоих verdict-окнах — проваливая твёрдый гейт по размеру выборки.
- **Проп-DD катастрофичен.** maxDD_R −28…−110 против 10% лимита.

Мульти-инструментная версия (EUR/GBP/JPY/AUD + XAU) тоже была построена, чтобы
диверсифицировать хрупкий одно-инструментный эдж. Она провалилась: нетто-плюсовые
инструменты (XAU/GBP/JPY) каждый флипают знак при удалении 1–5 сделок, а портфель из
хрупких near-zero усредняется в гладкий ноль, а не в гладкий плюс.

## Урок

TSMOM — чистейший в проекте пример **реального-но-безубыточного** эджа: сигнал настоящий и
стационарный, но на одном ритейл-инструменте он слишком тонок, чтобы перекрыть косты,
слишком хвостат, чтобы быть статистически доказуемым, и слишком просадочен для проп-
челленджа. Именно *поэтому* настоящие CTA торгуют 50–100+ инструментов — по-инструментный
тренд-эдж становится банкуемым только при диверсификации по вселенной, куда шире ритейл-CFD-
меню. См. также [портфель breakout-trail](05-breakout-trail-portfolio.md), приходящий к той
же стене со стороны диверсификации.

![TSMOM equity с ADX-фильтром](../assets/tsmom_adx20_equity.png)
![TSMOM вне выборки, медведь 2013](../assets/tsmom_oos_2013_equity.png)
