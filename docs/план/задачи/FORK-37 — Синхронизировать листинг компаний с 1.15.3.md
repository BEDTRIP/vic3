---
type: issue
description: "Обновить переключение владения штаб-квартирами по составу компаний 1.15.3"
project: vic3
tags: [форк]
kind: task
component: FORK
epic: "[[Этап Ф. Форк до 1.15]]"
date: 2026-12-18
status: in-progress
assignee: Codex-F-1812
claimed: 2026-12-18T11:33
touches: ["Economic-and-Financial-Ledgerdemain-Mod/common/scripted_effects/ld_listing_switch.txt"]
---
# FORK-37 — Синхронизировать листинг компаний с 1.15.3

Пересобрать диспетчер по текущим типам компаний. Проверить исключённые типы и добавленные штаб-квартиры.

## Проверка

- `regen_ef_listing.py --check`, линт и индекс. В игре проверить смену владения новой штаб-квартиры.

## Ход

- 18.12 — прочитано [[Компания в форке]], [[ADR-0228 — Выход на биржу — IPO|ADR-0228]]. Цель — игра и снимок 1.15.3 ([[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]]).
