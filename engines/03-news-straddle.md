# Engine 3 — News Straddle

**Class:** Event-driven spike breakout with scalp pyramid
**Verdict:** A **genuine edge with the best year-robustness in the whole project** — and it
is killed precisely by the news-specific cost it is forced to trade into. **Not deployed.**

*[Русская версия — ниже.]*

## The idea

One to two minutes before a scheduled high-impact release (NFP, Core CPI, FOMC), place a
`buy-stop` at `ref + offset` and a `sell-stop` at `ref − offset`. The news spike breaks one
level; enter, then pyramid adds every few points up to a cap; each unit carries a fixed
`TP = 150 pp / SL = 50 pp` protective bracket. Close everything at the end of a 60-minute
window. Tested over 362 events, 2015–2026, with a pre-registered spec and pessimistic
intrabar ordering (SL checked before TP).

## Why it looked like the winner

At a 40 pp round-trip cost, `offset 200 / lead 1 min` produced **+296k pp**, averaging
**+821 pp per event**, and — the striking part — **9 of 12 years positive**. Every offset
from 100 to 300 gave the same 9/12. This is *not* the regime-concentration failure that
kills most trend candidates; the edge showed up stably, year after year, across bull and
bear gold. On year-robustness alone it was the best-behaved engine in the project.

## Why it dies anyway

The cost scan is brutal and it is the whole story:

| Round-trip cost | Total | Years positive |
|---|---|---|
| 40 pp | +296k | 9 / 12 |
| 80 pp | −312k | 2 / 12 |
| 150 pp | −1.38M | 0 / 12 |

The problem is structural, not a parameter choice. News trading incurs *exactly* this cost:
the gold spread blows from ~30 pp to 100–500 pp for seconds around NFP/CPI, and stop fills
execute **inside the spike at maximum spread**. The strategy trades precisely at the moment
it is most expensive to trade. Its honest cost is 80–150 pp — the region where it is deeply
negative.

And the 40 pp model even *understates* the damage: (1) the spike gaps straight through the
50 pp SL — a unit loses −150 pp, not −50, when price jumps 100–200 pp in one print; (2)
requotes are common; (3) prop firms explicitly forbid holding through the news window.

## The lesson

This is the cleanest counterexample to "just find an edge with good year-robustness." The
edge is real *and* robust across regimes — and still undeployable, because it is smaller
than the cost of the single moment where it must be captured. Reviving it would require a
broker with guaranteed news-window execution, which does not exist for retail. The engine
proves a subtler point than "no edge": *an edge that only exists at the most expensive
possible moment to trade is not a tradable edge.*

---
---

# Движок 3 — Новостной страддл (RU)

**Класс:** Событийный пробой спайка с пирамидой скальпов
**Вердикт:** **Настоящий эдж с лучшей год-робастностью за весь проект** — и убит ровно тем
новостным костом, в который вынужден торговать. **Не задеплоен.**

## Идея

За 1–2 минуты до запланированного релиза высокого импакта (NFP, Core CPI, FOMC) выставляем
`buy-stop` на `ref + offset` и `sell-stop` на `ref − offset`. Новостной спайк пробивает один
уровень; входим, затем доливаем пирамидой каждые несколько пунктов до потолка; каждый юнит
несёт фиксированный защитный бракет `TP = 150 пп / SL = 50 пп`. Всё закрываем в конце
60-минутного окна. Протестировано на 362 событиях, 2015–2026, с пре-регистрированной спекой
и пессимистичным внутрибарным порядком (SL проверяется раньше TP).

## Почему он выглядел победителем

При round-trip косте 40 пп `offset 200 / лид 1 мин` дал **+296k пп**, в среднем **+821 пп на
событие**, и — самое яркое — **9 из 12 лет в плюсе**. Каждый offset от 100 до 300 давал те же
9/12. Это *не* режим-концентрация, убивающая большинство трендовых кандидатов; эдж проявлялся
стабильно, год за годом, на бычьем и медвежьем золоте. По одной год-робастности это был
самый ровный движок проекта.

## Почему он всё равно умирает

Кост-скан беспощаден, и в нём вся суть:

| Round-trip кост | Итого | Лет в плюсе |
|---|---|---|
| 40 пп | +296k | 9 / 12 |
| 80 пп | −312k | 2 / 12 |
| 150 пп | −1.38M | 0 / 12 |

Проблема структурная, а не выбор параметра. Новостная торговля несёт *именно* этот кост:
спред золота раздувается с ~30 пп до 100–500 пп на секунды вокруг NFP/CPI, и стоп-филлы
исполняются **внутри спайка при максимальном спреде**. Стратегия торгует ровно в тот момент,
когда торговать дороже всего. Её честный кост — 80–150 пп, там, где она глубоко в минусе.

И модель на 40 пп даже *недооценивает* урон: (1) спайк гэпает прямо сквозь 50 пп SL — юнит
теряет −150 пп, а не −50, когда цена прыгает 100–200 пп в одном принте; (2) реквоты обычны;
(3) проп-фирмы прямо запрещают удержание через новостное окно.

## Урок

Это чистейший контрпример к «просто найди эдж с хорошей год-робастностью». Эдж реален *и*
робастен по режимам — и всё равно не деплоится, потому что он меньше стоимости единственного
момента, в который его надо захватить. Оживить его мог бы брокер с гарантированным
исполнением в новостном окне, которого для ритейла не существует. Движок доказывает мысль
тоньше, чем «эджа нет»: *эдж, существующий только в самый дорогой для торговли момент, —
это не торгуемый эдж.*
