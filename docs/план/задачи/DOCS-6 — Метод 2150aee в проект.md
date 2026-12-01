---
type: issue
description: "Обновление метода в узле до BEDTRIP/methodology 2150aee: копия целиком, документы, правила агента и v3 docs check — по изменённым правилам"
project: vic3
tags: [документация]
kind: task
component: DOCS
epic: "[[Документация]]"
date: 2026-12-01
status: in-progress
assignee: "сессия 01.12 (worker, ПК)"
claimed: 2026-12-01 12:00
touches: ["docs/methodology/", "CLAUDE.md", "vic3_tools/vic3tools/docs_lint.py"]
---
# DOCS-6 — Метод 2150aee в проект

Обновление метода по [[Перевод проекта на методологию (migration guide)#Обновление метода|процедуре]]: копия в узле
была 04bb4b5 + местные ca31a1d, 8442e0a. Основной метод с тех пор — 132b5b1 (разрешить → посмотреть → принять, цикл
бага с `in-progress` и `blocked`, «Прежде чем спросить», первая строка хода — прочитанное, своя мелочь — короткая
задача, заметка polyrepo); правила vic3 досланы в него коммитом 2150aee ([[DOCS-3 — Отправить правку метода ca31a1d в BEDTRIP methodology|DOCS-3]]).

## Проверка

- `docs/methodology/` совпадает с `BEDTRIP/methodology` 2150aee
- правила агента узла и `v3 docs check` — по изменённым правилам; `v3 docs check` из узла — 0 находок

## Ход

- 01.12 — прочитано: [[Перевод проекта на методологию (migration guide)]], [[Задача (issue)]], [[Очередь человека (review queue)]], [[Проверка (docs lint)]], [[Проект из нескольких репо (polyrepo)]]. Правила vic3 отправлены в метод — 2150aee (выбор пользователя 01.12: «дослать всё», с audience).
