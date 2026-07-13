# Engine 5 — Breakout-Trail Portfolio

**Class:** Multi-asset trend (CTA-like)
**Verdict:** The decisive test of "does diversification rescue a regime-dependent trend
edge?" Answer, by number: **no.** A 9-instrument basket returns −16,942 R, positive in only
1 of 12 years. **Not deployed.**

*[Русская версия — ниже.]*

## The idea

The single-instrument breakout-with-trailing engine ([Engine 1](01-breakout-straddle-finalist.md))
is real but lives in rare parabolic episodes of one instrument. The standard CTA answer is
diversification: run the *same* trend rule across many uncorrelated instruments so that when
gold ranges, something else trends. This engine tests that hypothesis directly — the honest
"vector 1" out of the finalist's open questions.

## The setup

Nine instruments — XAU + 7 FX majors + BTC — run with **unified, volatility-normalized
parameters** (offset and trail both scaled to `ATR60`, `R = trail`), deliberately with **no
per-instrument tuning** (per-instrument tuning would be curve-fit). Pessimistic intrabar
ordering throughout.

## The result

| Metric | Value |
|---|---|
| Portfolio total | **−16,942 R** |
| Years positive | 1 / 12 |
| Without 2026 | **−79,416 R** |

The breakdown is the lesson:

- All **7 FX majors are negative in every year** (0/3 each).
- XAU is positive in 2/12 years — the 2025–2026 parabola only.
- BTC is +3/5 (the 2024–2025 crypto bull, small).
- The **single green year of the entire portfolio is 2026** — carried by gold alone.

Diversification is a mathematical operation that helps when you average *positive,
imperfectly-correlated* return streams. It cannot help a basket where 8 of 9 components have
negative expectation — averaging negatives yields a negative, and the annual-R correlation
was +0.29, so the streams were not even independent enough to smooth the one positive.

## The counterfactual that closes the vol-filter idea too

A natural rescue attempt is "only turn the trend engine on when volatility is high." The
data pre-empts it: 2020 was a high-volatility year *and* gold returned −3,984 R. The 2026
profit was not "high volatility" — it was a single sustained parabola (N=1 episode). Vol as
such does not predict the profitable regime.

## The lesson

This engine is where the retail trend arc terminates honestly. M1 breakout-trail is a bet
on rare parabolas of one instrument, statistically unconfirmable, and diversification within
the retail CFD universe cannot fix it because that universe does not contain enough
positive-expectation, independent trend streams. The genuine home of trend is a **daily CTA
on real futures across 50+ instruments** — a different data domain entirely, and the only
context where the trend payoff in [Engine 1](01-breakout-straddle-finalist.md) and
[Engine 2](02-tsmom-regime.md) becomes statistically honest.

---
---

# Движок 5 — Портфель breakout-trail (RU)

**Класс:** Мульти-актив тренд (CTA-подобный)
**Вердикт:** Решающий тест «спасает ли диверсификация режим-зависимый тренд-эдж?». Ответ
числом: **нет.** Портфель из 9 инструментов даёт −16 942 R, в плюсе лишь 1 год из 12. **Не
задеплоен.**

## Идея

Одно-инструментный движок пробоя-с-трейлингом ([Движок 1](01-breakout-straddle-finalist.md))
реален, но живёт в редких параболических эпизодах одного инструмента. Стандартный ответ CTA —
диверсификация: гнать *то же* трендовое правило по многим некоррелированным инструментам,
чтобы когда золото в боковике, трендило что-то другое. Этот движок проверяет гипотезу
напрямую — честный «вектор 1» из открытых вопросов финалиста.

## Постановка

Девять инструментов — XAU + 7 FX-мажоров + BTC — с **едиными, нормированными по волатильности
параметрами** (offset и трейл масштабированы к `ATR60`, `R = trail`), намеренно **без
пер-инструментного тюнинга** (пер-инструментный тюнинг был бы подгонкой). Пессимистичный
внутрибарный порядок везде.

## Результат

| Метрика | Значение |
|---|---|
| Итого портфель | **−16 942 R** |
| Лет в плюсе | 1 / 12 |
| Без 2026 года | **−79 416 R** |

Разбивка — и есть урок:

- Все **7 FX-мажоров отрицательны в каждом году** (0/3 каждый).
- XAU в плюсе 2/12 лет — только парабола 2025–2026.
- BTC +3/5 (крипто-булл 2024–2025, мелко).
- **Единственный зелёный год всего портфеля — 2026**, вытянутый одним золотом.

Диверсификация — математическая операция, помогающая при усреднении *положительных,
несовершенно коррелированных* потоков доходности. Она не может помочь корзине, где у 8 из 9
компонент отрицательное матожидание — усреднение отрицательных даёт отрицательное, а
корреляция годовых R была +0.29, так что потоки были даже недостаточно независимы, чтобы
сгладить единственный положительный.

## Контрфакт, закрывающий и идею vol-фильтра

Естественная попытка спасения — «включать трендовый движок только при высокой
волатильности». Данные упреждают её: 2020-й был годом высокой волатильности *и* золото дало
−3 984 R. Прибыль 2026-го — это не «высокая волатильность», а одна устойчивая парабола (эпизод
N=1). Волатильность как таковая не предсказывает прибыльный режим.

## Урок

На этом движке ритейл-трендовая арка честно завершается. M1 breakout-trail — это ставка на
редкие параболы одного инструмента, статистически неподтверждаемая, и диверсификация внутри
ритейл-CFD-вселенной её не чинит, потому что в этой вселенной недостаточно
положительно-ожидаемых независимых трендовых потоков. Настоящий дом тренда — **дневной CTA на
реальных фьючерсах по 50+ инструментам** — совсем другой домен данных и единственный контекст,
где трендовый payoff из [Движка 1](01-breakout-straddle-finalist.md) и
[Движка 2](02-tsmom-regime.md) становится статистически честным.
