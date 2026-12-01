---
type: issue
description: "Codex работает в vic3 наравне с Claude Code: правила агента — AGENTS.md в узле и репо (CLAUDE.md подключает его), навыки и v3 — списком, что Codex не получает сам"
project: vic3
tags: [документация, агенты]
kind: task
component: DOCS
epic: "[[Документация]]"
date: 2026-12-01
status: review
question: "Открой Codex в C:/ProjectData/vic3 и дай задачу из очереди: начинает с плана и метода, находит навыки ($vic3-modding и др.) и v3? Одобри хук в /hooks. Принято?"
touches: ["AGENTS.md", "CLAUDE.md", "vic3_mods/AGENTS.md", "vic3_mods/CLAUDE.md", "Economic-and-Financial-Ledgerdemain-Mod/AGENTS.md", "Economic-and-Financial-Ledgerdemain-Mod/CLAUDE.md"]
---
# DOCS-7 — Codex в проекте

Пользователь 01.12: «сделать так, чтобы ChatGPT / Codex мог так же работать в проекте». Codex читает `AGENTS.md` от
корня git до папки запуска; `CLAUDE.md`, хуки плагина vic3tools и навыки Claude Code он не видит. По
[[Перевод проекта на методологию (migration guide)|методу]] точка входа агента — `CLAUDE.md` и `AGENTS.md`, первым
блоком — работа по методу; [[Один вопрос — одно место (single source of truth)|одно место]] — значит, правила одни:
текст — в `AGENTS.md`, `CLAUDE.md` подключает его (`@AGENTS.md`) и добавляет только своё для Claude Code.

## Проверка

- в узле, `vic3_mods`, форке — `AGENTS.md` с правилами, `CLAUDE.md` — `@AGENTS.md` и своё Claude Code
- сессия Codex из `C:\ProjectData\vic3` без подсказок начинает с плана и метода, находит навыки и `v3`
- `v3 docs check` — 0 находок

## Ход

- 01.12 — прочитано: [[Перевод проекта на методологию (migration guide)]], [[Проект из нескольких репо (polyrepo)]], [[Окружение (infrastructure)]].
- 01.12 — AGENTS.md в узле (11df195), пачке (5f6a363), форке (0d2d8107; правила форка — по раскладке после ДОК: план в узле, ADR, audience); CLAUDE.md — @AGENTS.md и своё. Навыки для Codex — junction в `.agents/skills/` узла (не в git). Окружение: `v3 setup` (глоссарий 1.15.3), tiger 1.19.0 у рабочего — `v3 doctor` «всё готово». Игра — 1.15.3: [[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]]. Сама сессия Codex не проверена — Codex на ПК у рабочего не стоит.
