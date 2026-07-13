# The Validation Gate — the engine that kills the others

*[English below is followed by the Russian version. / Русская версия — ниже.]*

Every strategy in this project is guilty until proven innocent. A candidate does not earn
a place in the registry by producing a pretty equity curve — it earns it by surviving a
sequence of tests each designed to *expose* a specific, well-known way that backtests lie.

## The five gates

**1. Lookahead audit.** Before any performance number is trusted, the order generator is
audited line-by-line against a written checklist: does it ever use a bar's close to decide
an action taken *during* that bar? Does a limit fill assume execution at a level before the
level was confirmed on a closed bar? Three separate lookahead bugs were caught this way in
the project — each one had been the "edge". Example: a limit fill taken from the *open* of
a break-of-structure bar (before confirmation on close) turned a PF of 1.61 into 1.07 once
fixed. The edge *was* the bug.

**2. Cost-loaded M1 screen.** The candidate is run on minute data twice: once ideal (no
costs) and once with realistic spread + slippage + commission for the target prop broker.
If `PF_real < 1.3`, it is dead and does not proceed. This alone eliminates the entire class
of small-target scalps, whose thin per-trade edge is smaller than the round-trip cost.

**3. Real-tick MT5 gate.** The survivor is ported to an MQL5 Expert Advisor and run in the
MetaTrader 5 Strategy Tester on the broker's **real ticks** (100M+ ticks for the gold
finalist), with server-side stops, OCO, and real swaps. This is where idealized M1
execution meets reality: intrabar trailing exits fire on the true extreme-then-reversal
sequence within a minute, buy-stops fill at the ask, and the "clean" chop profit measured
on M1 evaporates. The finalist lost its *entire* idealized chop profit here — a difference
that was predictable to the dollar (86 pp/trade erosion × 346 trades ≈ the exact M1 chop
profit).

**4. Robustness statistics.** A surviving edge must also be *statistically* real, not a
lucky draw:

- **Jackknife by trades** — remove the top-5 trades. If the edge dies, it lived in a fat
  tail, not in a repeatable process. (The finalist's virgin sample: `jk5 = −19k` — the
  entire positive result sat on 5 trades.)
- **Jackknife by year** — remove the single best year. If the edge dies, it was one regime,
  not a stationary phenomenon. (Killed the breakout-trail portfolio: without 2026, −79,416R.)
- **IS / OOS split** — optimize in-sample, verify out-of-sample. An optimum that does not
  transport through time is curve-fit.
- **Deflated Sharpe Ratio (DSR)** — the Sharpe threshold rises with the number of
  configurations tried. After ~200 trials the bar is a t-statistic of ~3.3. The finalist
  reached t = 1.93 — real-looking, but not past the multiple-testing correction.
- **PBO (Probability of Backtest Overfitting)** and **block bootstrap** — guard against
  autocorrelation-driven false positives.

**5. The registry.** Only a candidate that clears every gate above earns a row. The
registry currently holds **zero** validated strategies. That number is the whole point:
it is what honesty looks like.

## The demonstrated law

The most valuable single result of the project is not a strategy — it is a *proof by
experiment* that management cannot manufacture edge:

- A trailing "runner" exit was bolted onto the TSMOM entry (a known graveyard). Across
  every trail multiplier, the jackknife-by-trades stayed negative — the runner amplified
  the tail fragility, it did not create reliability.
- A pyramid of 81 scalp+runner configurations was screened: **0 of 81** were positive; the
  gradient was monotone in cost.
- Adding a pyramid to the finalist scaled profit *and* risk proportionally and left the
  provability untouched (t = 1.94 ≈ 1.93).

Conclusion, established by number rather than argument: **exits and sizing reshape the
equity curve; they do not change the sign of a zero-expectation entry.** A live paying
mechanism must exist at the entry, or there is nothing to manage.

---
---

# Гейт валидации — движок, который убивает остальные (RU)

Каждая стратегия в этом проекте виновна, пока не доказана её невиновность. Кандидат не
получает место в реестре за красивую equity-кривую — он получает его, пережив
последовательность тестов, каждый из которых создан, чтобы *вскрыть* конкретный,
хорошо известный способ, которым бэктест врёт.

## Пять гейтов

**1. Аудит лукахеда.** Прежде чем доверять любой цифре доходности, генератор ордеров
построчно сверяется с письменным чек-листом: не использует ли он close бара для решения,
принимаемого *внутри* того же бара? Не предполагает ли лимитный филл исполнение на уровне
до того, как уровень подтверждён на закрытом баре? Так в проекте было поймано три отдельных
лукахед-бага — и каждый оказывался тем самым «эджем». Пример: лимитный филл, взятый с
*открытия* бара слома структуры (до подтверждения на close), после фикса уронил PF с 1.61
до 1.07. Эджем *был* баг.

**2. M1-скрин с костами.** Кандидат прогоняется на минутных данных дважды: идеал (без
издержек) и с реальным спредом + слиппеджем + комиссией целевого проп-брокера. Если
`PF_real < 1.3` — труп, дальше не идёт. Одно это отсеивает целый класс мелкоцелевых
скальпов, у которых тонкий эдж на сделку меньше round-trip издержек.

**3. Реал-тик гейт MT5.** Выживший портируется в MQL5-советник и прогоняется в тестере
MetaTrader 5 на **реальных тиках** брокера (100M+ тиков у золотого финалиста), с серверными
стопами, OCO и реальными свопами. Здесь идеализированное M1-исполнение встречается с
реальностью: внутрибарные трейлинг-выходы срабатывают по настоящей последовательности
«экстремум-затем-разворот» внутри минуты, buy-stop-и наливаются по ask, а «чистая» прибыль
в боковике, замеренная на M1, испаряется. Финалист потерял здесь *всю* идеализированную
прибыль боковика — расхождение, предсказуемое до доллара (эрозия 86 пп/сделку × 346 сделок
≈ ровно M1-прибыль боковика).

**4. Статистика робастности.** Выживший эдж должен быть ещё и *статистически* реальным, а
не удачным вытягиванием:

- **Джекнайф по сделкам** — убрать топ-5 сделок. Если эдж умирает — он жил в толстом
  хвосте, а не в повторяемом процессе. (Девственная выборка финалиста: `jk5 = −19k` — весь
  плюс держался на 5 сделках.)
- **Джекнайф по годам** — убрать единственный лучший год. Если эдж умирает — это был один
  режим, а не стационарное явление. (Убил портфель breakout-trail: без 2026 года −79,416R.)
- **Сплит IS / OOS** — оптимизируем в одной половине, проверяем на другой. Оптимум, не
  переносящийся во времени, — это подгонка.
- **Deflated Sharpe Ratio (DSR)** — порог Шарпа растёт с числом перепробованных
  конфигураций. После ~200 попыток планка — t-статистика ~3.3. Финалист дошёл до t = 1.93 —
  выглядит реально, но не проходит поправку на множественное тестирование.
- **PBO (вероятность переподгонки бэктеста)** и **block bootstrap** — защита от ложных
  срабатываний, вызванных автокорреляцией.

**5. Реестр.** Строку получает только кандидат, прошедший каждый гейт выше. Сейчас в реестре
**ноль** валидированных стратегий. Это число — и есть весь смысл: так выглядит честность.

## Доказанный закон

Самый ценный единичный результат проекта — не стратегия, а *доказательство экспериментом*,
что управление не способно произвести эдж:

- Трейлинг-выход «раннер» был навешен на вход TSMOM (известную могилу). При любом множителе
  трейла джекнайф-по-сделкам оставался отрицательным — раннер усилил хвостовую хрупкость, а
  не создал надёжность.
- Пирамида из 81 конфигурации скальп+раннер была прогнана: **0 из 81** в плюсе; градиент
  монотонен по косту.
- Добавление пирамиды к финалисту масштабировало прибыль *и* риск пропорционально и не
  сдвинуло доказуемость (t = 1.94 ≈ 1.93).

Вывод, установленный числом, а не рассуждением: **выходы и сайзинг переформовывают
equity-кривую; они не меняют знак входа с нулевым матожиданием.** На входе должен
существовать живой платящий механизм — иначе управлять нечем.
