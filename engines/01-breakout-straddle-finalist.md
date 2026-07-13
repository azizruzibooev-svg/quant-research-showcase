# Engine 1 — The Breakout-Straddle Finalist

**Class:** H1 breakout straddle + trailing runner
**Verdict:** Real but statistically unprovable thin trend edge; failed the real-tick PF
gate (1.06 < 1.30) and is prop-drawdown-incompatible. **Not deployed.**

*[Русская версия — ниже.]*

## The idea

On the open of each hour, place a `buy-stop` at `+600 pp` and a `sell-stop` at `−600 pp`
around the hourly open (OCO — one cancels the other). Whichever side the market breaks,
ride it with a wide trailing stop (`2400 pp` from the running extreme), holding for days —
typically across two nights. A new straddle is only armed from the *next* hour after the
previous position exits. It is the user's grid intuition and time-series momentum fused
into one mechanism: a symmetric breakout that lets the winner run.

## How it was found

This was **not** a first guess. It emerged from a 96-configuration joint optimization over
`entry × offset × trail × direction × session`, run because the working hypothesis was that
"the meaning is in the interactions between parameters." The optimization confirmed the
interactions are real — `stop ≫ limit`, `both-sides ≫ long/short`, `all-hours ≫ sessions`,
`trail 300 > 800` — but **0 of 96 configs were positive in both halves of history.** The
optimum did not transport through time. The finalist is the single cell of the parameter
map (the H1 horizon) that then survived everything the earlier cells failed.

## The battery it survived

Run on honest minute-resolved execution (entry clamped to `max(level, open)`, a new pair
only from the next hour, adverse-first ordering when both sides touch within a minute,
gap-exit on the open), XAUUSD 2015–2026, **swap-free** route only:

| Test | Result |
|---|---|
| N (trade sequences) | 2,319 |
| Per-trade (cost 40 pp) | +100 pp |
| In-sample / Out-of-sample | +30.7k / +201.3k |
| Jackknife by trades (drop top-5) | +160k ✅ |
| Without best year (2025) | +135.7k ✅ |
| Years positive | 9 / 12 ✅ |
| Pessimistic intrabar ordering + gap | survived ✅ |

Two lookahead bugs were caught and fixed on the way here — an H1-bar version that chose
direction on the bar's close (fake "IS −162k / OOS +3.6M"), and a first M1 version that
re-armed levels inside the hour without clamping entry (fake "+56M", which became 0/12
years once fixed). The numbers above are the post-fix, honest run.

## Why it still failed

Three independent gates it could not clear:

1. **The virgin exam.** Frozen and run on 2009–2014 data that no optimizer had ever seen
   (2.04M bars, sourced via Playwright from histdata.com because the primary feed was
   throttled). Result: mean **+62.8 pp**, 4/6 years positive, and the 2013 crash was
   captured by the short leg (+16.9k) — *it did not fall apart.* **But** the jackknife of
   the virgin sample was **−19k**: the entire positive result sat on the top-5 trades. The
   edge is a fat-tailed trend phenomenon, not a repeatable process.

2. **DSR.** The combined 2009–2026 t-statistic is **1.93**, against a bar of ~3.3 after the
   ~200 configurations tried across the project. To reach t > 3.3 would require roughly 3×
   more trades ≈ +30 years of history that does not exist.

3. **The real-tick gate.** Ported to an MQL5 EA and run on RoboForex real ticks (116M+
   ticks, 2020-09 → 2026-06) in two regime windows:
   - Chop (2020–2023): PF **0.92**, N=346, **−$273.50**
   - Trend (2024–2026): PF **1.06**, N=1715, **+$941.36**
   - Net over 5.7 years: **+$668 on 0.01 lot against ~$980 drawdown** → profit/DD < 1, and
     maxDD 9.8–9.9% sits right on the 10% prop limit.

   The model was honest (realized 83% of modeled trend profit; trade counts matched), but
   execution erosion — tick-trailing is harsher than M1-trailing because the extreme and
   the st-out both happen inside the minute — ate the *entire* idealized chop profit. This
   was predictable to the dollar: 86 pp/trade erosion × 346 trades ≈ the exact M1 chop
   profit.

## The lesson

The finalist is the honest ceiling of retail price-action trend on a single instrument:
the phenomenon is real (the trend window is confirmed on real ticks), but it is thin
(PF 1.06), drawdown-incompatible with a prop challenge, and statistically unprovable
(t 1.93 < 3.3). A demo-forward run is legal and would accumulate live sample slowly; risking
money is a bet on faith. The statistically honest home for this exact payoff is a daily CTA
on real futures across 50+ instruments — outside the retail CFD universe.

---
---

# Движок 1 — Страддл-финалист (RU)

**Класс:** H1 breakout-страддл + трейлинг-раннер
**Вердикт:** Реальный, но статистически недоказуемый тонкий тренд-эдж; провалил реал-тик
PF-гейт (1.06 < 1.30) и несовместим с проп-просадкой. **Не задеплоен.**

## Идея

На открытии каждого часа выставляем `buy-stop` на `+600 пп` и `sell-stop` на `−600 пп`
вокруг открытия часа (OCO — один отменяет другой). В какую сторону рынок пробивает — едем
за ним широким трейлинг-стопом (`2400 пп` от текущего экстремума), удерживая днями, обычно
через две ночи. Новый страддл взводится только со *следующего* часа после выхода прошлой
позиции. Это грид-интуиция юзера и тайм-серия момента, слитые в один механизм: симметричный
пробой, дающий победителю бежать.

## Как он найден

Это был **не** первый угад. Он выкристаллизовался из совместной оптимизации 96 конфигураций
по `вход × offset × трейл × направление × сессия`, запущенной из-за гипотезы, что «смысл во
взаимодействиях между параметрами». Оптимизация подтвердила, что взаимодействия реальны —
`stop ≫ limit`, `обе-стороны ≫ long/short`, `все-часы ≫ сессии`, `трейл 300 > 800` — но
**0 из 96 конфигов положительны в обеих половинах истории.** Оптимум не переносился во
времени. Финалист — единственная клетка карты параметров (горизонт H1), которая затем
пережила всё, на чём ранние клетки провалились.

## Батарея, которую он пережил

Прогон на честном поминутном исполнении (вход кламплен в `max(уровень, open)`, новая пара
только со следующего часа, адверс-первым при касании обеих сторон в минуту, гэп-выход по
open), XAUUSD 2015–2026, только **swap-free** маршрут:

| Тест | Результат |
|---|---|
| N (последовательностей сделок) | 2 319 |
| На сделку (кост 40 пп) | +100 пп |
| In-sample / Out-of-sample | +30.7k / +201.3k |
| Джекнайф по сделкам (убрать топ-5) | +160k ✅ |
| Без лучшего года (2025) | +135.7k ✅ |
| Лет в плюсе | 9 / 12 ✅ |
| Пессим. внутрибар. порядок + гэп | пережил ✅ |

По пути были пойманы и исправлены два лукахед-бага — H1-бар версия выбирала сторону по
close бара (фейк «IS −162k / OOS +3.6M») и первая M1-версия перевзводила уровни внутри часа
без клампа входа (фейк «+56M», ставший 0/12 лет после фикса). Числа выше — честный прогон
после фиксов.

## Почему он всё равно провалился

Три независимых гейта, которые он не взял:

1. **Девственный экзамен.** Заморожен и прогнан на данных 2009–2014, которых ни один
   оптимизатор не видел (2.04M баров, добыты через Playwright с histdata.com, потому что
   основной фид был задушен провайдером). Итог: среднее **+62.8 пп**, 4/6 лет в плюсе, а
   обвал 2013-го пойман короткой ногой (+16.9k) — *он не рассыпался.* **Но** джекнайф
   девственной выборки = **−19k**: весь плюс держался на топ-5 сделках. Эдж — это
   хвостовое тренд-явление, а не повторяемый процесс.

2. **DSR.** Объединённая t-статистика 2009–2026 = **1.93** против планки ~3.3 после ~200
   конфигураций, перепробованных за проект. Для t > 3.3 нужно примерно втрое больше сделок
   ≈ +30 лет истории, которых не существует.

3. **Реал-тик гейт.** Портирован в MQL5-советник и прогнан на реальных тиках RoboForex
   (116M+ тиков, 2020-09 → 2026-06) в двух режим-окнах:
   - Боковик (2020–2023): PF **0.92**, N=346, **−$273.50**
   - Тренд (2024–2026): PF **1.06**, N=1715, **+$941.36**
   - Нетто за 5.7 лет: **+$668 на 0.01 лота против ~$980 просадки** → profit/DD < 1, а
     maxDD 9.8–9.9% сидит ровно на 10% проп-лимите.

   Модель была честной (реализовано 83% модельной тренд-прибыли; счётчики сделок сошлись),
   но эрозия исполнения — тик-трейлинг жёстче M1-трейлинга, потому что экстремум и
   выбивание случаются внутри минуты — съела *всю* идеализированную прибыль боковика. Это
   было предсказуемо до доллара: эрозия 86 пп/сделку × 346 сделок ≈ ровно M1-прибыль
   боковика.

## Урок

Финалист — это честный потолок ритейл-прайс-экшн тренда на одном инструменте: явление
реально (тренд-окно подтверждено на реальных тиках), но оно тонкое (PF 1.06), несовместимо
с проп-просадкой и статистически недоказуемо (t 1.93 < 3.3). Демо-форвард легален и медленно
копил бы живую выборку; рисковать деньгами — это ставка на веру. Статистически честный дом
для ровно этого payoff — дневной CTA на реальных фьючерсах по 50+ инструментам, вне
ритейл-CFD-вселенной.
