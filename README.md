# Quant Research — Retail XAU / FX Edge Hunt

> A public **research log**, not a signal shop. Over ~15 strategy hypotheses on gold
> (XAUUSD) and FX majors were built, cost-loaded, and put through an adversarial
> validation gate. **None produced a deployable edge.** This repository documents *how*
> that verdict was reached — the honest, reproducible way — because the method is the
> asset, not any single "grail".
>
> **Source code is private for now.** These pages describe the engines, the tests, and
> the numbers so the work can be read and judged. Code access can be granted later on
> request.

---

## Why publish dead strategies?

Because "it doesn't work" is only worth anything when you can show *why* and *how you
know*. Most retail strategy content shows a single lucky equity curve and stops. This log
does the opposite: every candidate is pushed until it either survives a full battery of
robustness tests or reveals the exact reason it fails.

The recurring result — that clean price-action on retail-accessible instruments behaves
like a random walk net of costs — is itself the finding. The engineering that proves it
(a cost model, a lookahead-audited backtester, jackknife / DSR / PBO statistics, and a
real-tick MT5 gate) is reusable regardless of the verdict.

**One law falls out of the whole arc:** *exit and money-management logic multiplies an
existing edge — it can never create edge on a zero-expectation entry.* This is not an
opinion here; it was demonstrated by experiment (see [the methodology](methodology/validation-gate.md)).

---

## Featured engines

Curated to the **non-obvious** work. Textbook-dead classes that everyone already knows are
losers (plain martingale grids, RSI-dip scalps, naked opening-range breakout) were also
screened and discarded, but they get no dedicated page — there is nothing new to learn from
re-killing them.

| # | Engine | Class | Honest verdict |
|---|---|---|---|
| 1 | [Breakout-straddle finalist](engines/01-breakout-straddle-finalist.md) | H1 breakout straddle + trailing | Survived the *entire* battery except the final real-tick PF gate (1.06 < 1.30). Real but unprovable, prop-DD-incompatible. |
| 2 | [TSMOM regime study](engines/02-tsmom-regime.md) | Time-series momentum | Edge is **real and symmetric** (out-of-sample bear mirrors bull) but fragile and regime-bound; regime filters fail. |
| 3 | [News straddle](engines/03-news-straddle.md) | Event-driven spike breakout | Genuine edge and best year-robustness in the project — **killed by the news-specific cost** it is forced to trade into. |
| 4 | [Overnight carry (COMEX→Asia)](engines/04-overnight-carry.md) | Structural time-of-day carry | Phenomenon is real (t = 4.8, positive every year) but nets to a **regime-dependent carry**; flat/bear stress fails. |
| 5 | [Breakout-trail portfolio](engines/05-breakout-trail-portfolio.md) | Multi-asset trend (CTA-like) | Diversification across 9 instruments **cannot rescue** a basket where 8 of 9 have negative expectation. |

**Centerpiece:** [The validation gate](methodology/validation-gate.md) — the engine that
kills the others honestly.

---

## The pipeline every candidate must survive

```
idea
 └─ lookahead audit ............ is the signal generator using future information?
     └─ cost-loaded M1 screen .. ideal AND real spread/slippage/commission; PF_real < 1.3 → dead
         └─ real-tick MT5 gate . MQL5 EA on broker's real ticks; execution erosion measured
             └─ statistics ..... jackknife (drop top-5 trades / best year), IS/OOS,
                                  DSR (deflated Sharpe, ~3.3 bar after ~200 trials), PBO,
                                  block-bootstrap
                 └─ registry ... only a candidate clearing ALL of it earns a row
```

The registry currently has **one** survivor out of 50+ candidates — and honesty requires
saying it is *grey*: deflated Sharpe 0.822 (below the 0.95 bar), SPA p = 0.049 (borderline),
probability-of-backtest-overfitting ≈ a coin flip. It trades on a demo watch, unattended,
while forward data accumulates. Its rules are not published. Everything else below **is**.

---

## Part II — August 2026: forward experiments & field audits

The lab moved from backtesting to *live, pre-registered measurement* — and to auditing
the claims ecosystem around "AI trading":

| # | Study | One-line result |
|---|---|---|
| 6 | [Signal-channel forward audit](research/06-signal-channels-forward-audit.md) | A "VIP" channel's 89.9% win rate loses **−$52,572**; two weeks of forward-logged signals: buys 67%, sells 52% — pure trend beta, entry timing worse than random. |
| 7 | [Alpha Arena reconstructed on-chain](research/07-alpha-arena-onchain.md) | The famous "LLMs trade real money" leaderboard is a cutoff-date artifact: the winner's closed trades were net-negative (PF 0.97), fees ate 22% of deposit, **nobody swept out with a profit**. |
| 8 | [Pre-registered LLM observer experiment](research/08-llm-observer-experiment.md) | Everyone ships "AI watches the chart"; nobody measures it. Ours is live: autonomous agent, append-only journal, cost model, placebo controls, declared prior of survival <5%. Verdict at N=100 — whatever it is. |

---
---

# Квант-ресёрч — охота за эджем на золоте и форекс-мажорах (RU)

> Публичный **журнал исследования**, а не магазин сигналов. ~15 гипотез на золоте
> (XAUUSD) и FX-мажорах были построены, нагружены реальными издержками и прогнаны через
> адверсариальный гейт валидации. **Ни одна не дала деплой-эджа.** Этот репозиторий
> документирует, *как* получен такой вердикт — честно и воспроизводимо — потому что
> ценность в методе, а не в очередном «граале».
>
> **Исходный код пока приватный.** Эти страницы описывают движки, тесты и числа, чтобы
> работу можно было прочитать и оценить. Доступ к коду можно открыть позже по запросу.

## Зачем публиковать мёртвые стратегии?

Потому что «не работает» чего-то стоит только тогда, когда показано *почему* и *откуда ты
это знаешь*. Типичный ритейл-контент показывает одну удачную equity-кривую и на этом
останавливается. Этот журнал делает наоборот: каждый кандидат прогоняется до тех пор,
пока либо не переживёт полную батарею тестов на робастность, либо не вскроет точную
причину провала.

Повторяющийся итог — что чистый прайс-экшн на доступных ритейлу инструментах ведёт себя
как случайное блуждание нетто издержек — сам по себе является находкой. А инженерия,
которая это доказывает (модель издержек, бэктестер с аудитом лукахеда, статистика
jackknife / DSR / PBO и реал-тик гейт в MT5), переиспользуема независимо от вердикта.

**Из всей арки вытекает один закон:** *логика выходов и управления капиталом умножает
уже существующий эдж — но никогда не создаёт эдж на входе с нулевым матожиданием.* Здесь
это не мнение; это доказано экспериментом (см. [методологию](methodology/validation-gate.md)).

## Избранные движки

Отобрано **нетривиальное**. Общеизвестно-мёртвые классы (мартингейл-гриды, RSI-dip
скальпинг, голый пробой открытия) тоже были отсеяны, но отдельной страницы не получают —
повторно убивать очевидное нечему учить.

| # | Движок | Класс | Честный вердикт |
|---|---|---|---|
| 1 | [Страддл-финалист](engines/01-breakout-straddle-finalist.md) | H1 breakout-страддл + трейлинг | Пережил *всю* батарею, кроме финального реал-тик PF-гейта (1.06 < 1.30). Реальный, но недоказуемый и несовместимый с проп-просадкой. |
| 2 | [TSMOM: разбор режимов](engines/02-tsmom-regime.md) | Тайм-серия момента | Эдж **реален и симметричен** (медвежий OOS зеркалит бычий), но хрупок и режим-зависим; режим-фильтры проваливаются. |
| 3 | [Новостной страддл](engines/03-news-straddle.md) | Событийный пробой спайка | Настоящий эдж и лучшая год-робастность проекта — **убит новостным костом**, в который он вынужден торговать. |
| 4 | [Overnight-carry (COMEX→Азия)](engines/04-overnight-carry.md) | Структурный carry по времени суток | Явление реально (t = 4.8, плюс каждый год), но нетто = **режим-зависимый carry**; стресс на флэте/медведе проваливается. |
| 5 | [Портфель breakout-trail](engines/05-breakout-trail-portfolio.md) | Мульти-актив тренд (CTA-подобный) | Диверсификация по 9 инструментам **не спасает** корзину, где у 8 из 9 отрицательное матожидание. |

**Центр:** [Гейт валидации](methodology/validation-gate.md) — движок, который честно
убивает остальные.

## Конвейер, который обязан пройти каждый кандидат

```
идея
 └─ аудит лукахеда ............. использует ли генератор сигнала будущую информацию?
     └─ M1-скрин с костами ..... идеал И реальный спред/слиппедж/комиссия; PF_real < 1.3 → труп
         └─ реал-тик гейт MT5 .. MQL5-советник на реальных тиках брокера; эрозия исполнения замерена
             └─ статистика ..... jackknife (убрать топ-5 сделок / лучший год), IS/OOS,
                                  DSR (deflated Sharpe, планка ~3.3 после ~200 попыток), PBO,
                                  block-bootstrap
                 └─ реестр ..... строку получает только кандидат, прошедший ВСЁ
```

В реестре сейчас **один** выживший из 50+ кандидатов — и честность требует назвать его
*серым*: дефлированный Шарп 0.822 (ниже планки 0.95), SPA p = 0.049 (на границе),
вероятность переподгонки бэктеста ≈ монетка. Он торгует на демо-вахте, без участия
человека, пока копится форвард. Его правила не публикуются. Всё остальное ниже — да.

## Часть II — август 2026: форвард-эксперименты и полевые аудиты

Лаборатория перешла от бэктестов к *живым пре-регистрированным замерам* — и к аудиту
экосистемы заявлений вокруг «ИИ-трейдинга»:

| # | Работа | Результат одной строкой |
|---|---|---|
| 6 | [Форвард-аудит сигнальных каналов](research/06-signal-channels-forward-audit.md) | Винрейт «VIP»-канала 89.9% теряет **−$52 572**; две недели форвард-лога: покупки 67%, продажи 52% — чистая бета тренда, тайминг входов хуже случайного. |
| 7 | [Alpha Arena, реконструкция по блокчейну](research/07-alpha-arena-onchain.md) | Знаменитая таблица «LLM торгуют реальные деньги» — артефакт даты отсечки: закрытые сделки «победителя» убыточны (PF 0.97), комиссии съели 22% депозита, **с прибылью не ушёл никто**. |
| 8 | [Пре-регистрированный LLM-наблюдатель](research/08-llm-observer-experiment.md) | «ИИ смотрит на график» продают все — не меряет никто. Наш работает вживую: автономный агент, append-only журнал, модель издержек, плацебо, априори выживания <5%. Вердикт на N=100 — любой. |
