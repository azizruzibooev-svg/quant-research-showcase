# Engine 4 — Overnight Carry (COMEX → Asia)

**Class:** Structural time-of-day carry
**Verdict:** The phenomenon is **real and unusually strong** (t = 4.8, positive every
single year) — but it nets to a **regime-dependent carry**, fails the flat/bear stress
test, and decomposes into a single leg that is partly trend in disguise. **Not deployed.**

*[Русская версия — ниже.]*

## The idea

Go long gold from the COMEX-close / Asia-open handover (20:45 → 01:30 London time),
Monday–Thursday. The hypothesis: as market-makers step back at the COMEX close, a
structural drift appears in the thin Asian session. This was the leading survivor of an
adversarial "court" of 13 hypotheses across 5 domains — 9 were killed on paper by
prosecutors, and the 4 survivors were run through pre-registered detection tests.

## Why it is the strongest phenomenon in the project

On clean Dukascopy data (2023–2026, N=618 nights), the raw signal is the best any candidate
produced:

- **gross +7.72 bp/night, t = 4.83**, hit rate 61.7%
- **Positive in every year** (2023 +4.3/t=3.2, 2024 +4.1/t=3.4, 2025 +7.4, 2026 +21.3) and
  in 7/7 half-years
- Net survives even a 76 pp swap (+167 pp, t=2.39)
- Placebo clean: EURUSD t=1.0, USDJPY t=−0.8 — the drift is gold-specific, not a
  time-of-day artifact present everywhere
- Jackknife 36% < 40%, ex-top-5 t=4.38

By the standards of retail research this is a very loud signal. It is included here
precisely *because* it looked deployable and still failed — that is the instructive case.

## Why it fails the gate

Three prosecutors, pre-registered, that it could not answer:

1. **Flat/bear stress FAIL.** In 60-night windows where the full day closed flat-or-down
   (N=83), the net is **negative even swap-free** (−43.6 pp, hit 51.8% against a 57%
   threshold). The net edge lives **only when gold is rising** — it is a regime-dependent
   carry, the same class as TSMOM, not an all-weather structural drift.

2. **Decomposition FAIL.** Split into its two legs, the COMEX-close leg is **−1.08 bp
   (t=−1.78)** and *all* the drift is in the Asia leg (+8.34, t=5.57). The proposed
   mechanism — "market-makers leaving COMEX" — is refuted; only one leg carries the effect,
   and it is not the one the story predicted.

3. **Trend-in-disguise.** A regression of the night return on the previous day's return is
   significant at **t = 7.04** (β = +0.09). Part of the "overnight drift" is simply
   yesterday's trend continuing — and the court's own control required this to be
   insignificant.

On top of this, the real swap on the held long is −76 pp/night, above the 60 pp kill
threshold; a swap-free add-on removes the swap but not the stress-test failure.

## The lesson

"Positive every year with t = 4.8" is not sufficient — a loud raw signal can still be a
regime-conditioned carry wearing a structural costume. The pre-registered stress and
decomposition tests are what separate a real *tradable* structural edge from a trend that
happens to show up at a particular hour. The whole overnight-gold family (this, plus PM→AM
fix and day/night variants) was closed by the same logic.

---
---

# Движок 4 — Overnight-carry (COMEX → Азия) (RU)

**Класс:** Структурный carry по времени суток
**Вердикт:** Явление **реально и необычно сильно** (t = 4.8, плюс каждый год) — но нетто это
**режим-зависимый carry**, проваливает стресс на флэте/медведе и раскладывается в одну ногу,
частично являющуюся трендом в маске. **Не задеплоен.**

## Идея

Лонг золота от передачи COMEX-close / Asia-open (20:45 → 01:30 по Лондону), понедельник–
четверг. Гипотеза: когда маркет-мейкеры отступают на закрытии COMEX, в тонкой азиатской
сессии появляется структурный дрейф. Это был лидер-выживший адверсариального «суда» из 13
гипотез в 5 доменах — 9 убиты на бумаге прокурорами, 4 выживших прогнаны через
пре-регистрированные детекты.

## Почему это сильнейшее явление проекта

На чистых данных Dukascopy (2023–2026, N=618 ночей) сырой сигнал — лучший из всех, что дал
любой кандидат:

- **gross +7.72 bp/ночь, t = 4.83**, hit 61.7%
- **Плюс в каждом году** (2023 +4.3/t=3.2, 2024 +4.1/t=3.4, 2025 +7.4, 2026 +21.3) и в 7/7
  полугодиях
- Нетто переживает даже своп 76 пп (+167 пп, t=2.39)
- Плацебо чисто: EURUSD t=1.0, USDJPY t=−0.8 — дрейф специфичен золоту, а не время-суток-
  артефакт, присутствующий везде
- Джекнайф 36% < 40%, ex-top-5 t=4.38

По меркам ритейл-ресёрча это очень громкий сигнал. Он включён сюда именно *потому*, что
выглядел деплоящимся и всё равно провалился — это поучительный случай.

## Почему он проваливает гейт

Три прокурора, пре-регистрированных, на которых он не смог ответить:

1. **Стресс на флэте/медведе FAIL.** В 60-ночных окнах, где полный день закрылся флэтом или
   вниз (N=83), нетто **отрицателен даже swap-free** (−43.6 пп, hit 51.8% против порога
   57%). Нетто-эдж живёт **только когда золото растёт** — это режим-зависимый carry, тот же
   класс, что TSMOM, а не всепогодный структурный дрейф.

2. **Декомпозиция FAIL.** Разложенный на две ноги, COMEX-close нога = **−1.08 bp
   (t=−1.78)**, и *весь* дрейф в Asia-ноге (+8.34, t=5.57). Предложенный механизм — «уход
   маркет-мейкеров с COMEX» — опровергнут; эффект несёт лишь одна нога, и не та, что
   предсказывала история.

3. **Тренд в маске.** Регрессия ночной доходности на доходность предыдущего дня значима при
   **t = 7.04** (β = +0.09). Часть «overnight-дрейфа» — это просто продолжающийся вчерашний
   тренд, а собственный контроль суда требовал, чтобы это было незначимо.

Вдобавок реальный своп на удерживаемом лонге −76 пп/ночь, выше kill-порога 60 пп; swap-free
аддон снимает своп, но не проваленный стресс-тест.

## Урок

«Плюс каждый год при t = 4.8» — недостаточно: громкий сырой сигнал всё ещё может быть
режим-обусловленным carry в структурном костюме. Пре-регистрированные стресс и декомпозиция —
это то, что отделяет реальный *торгуемый* структурный эдж от тренда, случайно проявляющегося
в конкретный час. Всё семейство overnight-золота (это, плюс варианты PM→AM fix и day/night)
закрыто той же логикой.
