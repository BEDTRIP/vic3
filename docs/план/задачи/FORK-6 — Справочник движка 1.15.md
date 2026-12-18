---
type: issue
description: "Справочник движка 1.15"
project: vic3
tags: [форк]
kind: task
component: FORK
epic: "[[Этап Ф. Форк до 1.15]]"
date: 2026-11-20
status: review
question: "В отладочной панели рынка проверить общий список модификаторов без пустого поля сухопутной торговли."
assignee: Codex
claimed: 2026-12-18T17:32:01
aliases: ["ОБН.Ф6"]
touches: ["Economic-and-Financial-Ledgerdemain-Mod/"]
depends: ["[[SRC-1 — Дамп движка 1.15 и справочник движка]]"]
---
# FORK-6 — Справочник движка 1.15

**Справочник движка 1.15**: после дампа (Д.ОБН.7) — `v3 refs` эффектов, триггеров и модификаторов
форка против справочника 1.15 (убраны, судя по `common/`: `add_war_exhaustion`, `damage_ship*`,
`country_war_exhaustion_casualties_mult`).

Из отчёта [«1.13 → 1.15»](https://claude.ai/artifact/HspWQ1dxZhCURL6f27qC3J) — [[Этап ОБН. Обновление источников — до задач#Отчёт «1.13 → 1.15» и задачи из него (шаг 4, 12.11)|снимок этапа, «Отчёт „1.13 → 1.15“ и задачи из него»]].

## Проверка

- `v3 lint`, `v3 conflicts` и прогон форка на 1.15 — без ошибок по затронутым записям

## Ход

- 18.12 — прочитаны [[Этап Ф. Форк до 1.15]] и [[Проверка (docs lint)]].

- 20.11 — заведена при переводе на задачи ([[DOCS-1 — Перевод документов на метод ca31a1d|DOCS-1]]).
- 18.12 — Форк `45f5bcb1`. По 906 файлам common, events, gui, gfx и localization сверены имена из effects.log, triggers.log, modifiers.log дампа 1.15.3 против 1.13 и 1.15.2 (граф `954f41a3`, `a75a29b0`). Из исчезнувших совпали только 187 модификаторов с определениями форка или его товарами.
- `v3 refs` — в форке нет `add_war_exhaustion`, `damage_ship*`, `country_war_exhaustion_casualties_mult`. Отдельная проверка ключей вне дампа выявила `market_land_trade_capacity_add` в GUI. Поле убрано, активных ссылок 0. `country_private_construction_allocation_add` определён в PSC.
- `v3 conflicts` с CMF и ETF — общих ключей записей 0, у CMF один общий файл и три GUI-типа. После перехода на абсолютные пути зависимостей `v3 lint` с Tiger — новых 0, 19 генераторов и витрина прошли проверку. ВМ не запускалась.
