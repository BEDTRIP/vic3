---
type: issue
description: "pm_arc_welded_buildings, pm_arcades"
project: vic3
tags: [форк]
kind: task
component: FORK
epic: "[[Этап Ф. Форк до 1.15]]"
date: 2026-11-20
status: done
question: "Принять: в ВМ на 1.15.3 pm_arc_welded_buildings, pm_arcades и base_values загружаются без ошибок, генератор стройки 19/19 чист, прогон 1836–1848 — 0 ошибок форка."
aliases: ["ОБН.Ф2"]
touches: ["Economic-and-Financial-Ledgerdemain-Mod/"]
answer: "принято"
verified_by: "пользователь 18.12 — принял Этап Ф (форк на 1.15.3, прогон 1848 без ошибок форка, docs-check-known.txt = 0)"
---
# FORK-2 — `pm_arc_welded_buildings`, `pm_arcades`

**`pm_arc_welded_buildings`, `pm_arcades`** (изменены `building_modifiers`), `static_modifiers/base_values`
— форк перекрывает копией 1.13: трёхстороннее слияние.

Из отчёта [«1.13 → 1.15»](https://claude.ai/artifact/HspWQ1dxZhCURL6f27qC3J) — [[Этап ОБН. Обновление источников — до задач#Отчёт «1.13 → 1.15» и задачи из него (шаг 4, 12.11)|снимок этапа, «Отчёт „1.13 → 1.15“ и задачи из него»]].

**1.15.2 ([[SRC-6 — Снимок источников и граф на 1.15.2|SRC-6]]):** `pm_arc_welded_buildings` изменён ещё раз — `goods_input_tools_add` 30 → 35, `goods_input_copper_add` 10 → 5 (форк — `common/production_methods/zz_PSC_construction.txt`).

## Проверка

- `v3 lint`, `v3 conflicts` и прогон форка на 1.15 — без ошибок по затронутым записям

## Ход

- 20.11 — заведена при переводе на задачи ([[DOCS-1 — Перевод документов на метод ca31a1d|DOCS-1]]).
- 20.11 — уточнена по снимку 1.15.2 ([[SRC-6 — Снимок источников и граф на 1.15.2|SRC-6]]).

- 18.12 — [[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]], 1.15.2 → 1.15.3. Методы производства с 1.15.2 не менялись. Из `base_values` убраны country_officers_pol_str_mult = 3 и country_soldiers_pol_str_mult = 1.5. В форке `00_ef_static_modifier.txt` дописывает чеканку через INJECT, удалённые множители не возвращает.

- 18.12 — прочитано [[Строительство в форке]], [[ADR-0247 — Лимит стройсекторов и домохозяйства — без изменений в R9|ADR-0247]]. Цель — игра и снимок 1.15.3 ([[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]]).
- 18.12 — Форк `b5888053`. Сектор берёт 35 инструментов и 5 меди, аркады — 1 + 170/70 ≈ 3,43 стройтовара и электричество. `base_values` уже INJECT. Линт чист, 19 совпадений генератора стройки. Отдельно расходится листинг, в параллельном графе 24 ссылки.
- 18.12 — Проверено в ВМ на 1.15.3 (`fclean`, `fswi1847` / `fswi1847_p2` до 1848.1.1): методы `pm_arc_welded_buildings`, `pm_arcades` и `base_values` загружаются и работают без ошибок (`error.log`: 0 ошибок форка), `regen_ef_household_construction.py --check` (19/19) и `v3 lint` чистые.
- 18.12 — принято пользователем, закрыто и перенесено в историю (Этап Ф).
