---
type: issue
description: "Экономика 1.15 под модель форка"
project: vic3
tags: [форк]
kind: task
component: FORK
epic: "[[Этап Ф. Форк до 1.15]]"
date: 2026-11-20
status: done
question: "Принять: сравнительный прогон Швейцарии 1836–1848.1.1 на 1.15.3 пройден, 0 ошибок по файлам форка, двойная запись сходится, форк eeaa974a."
aliases: ["ОБН.Ф4"]
touches: ["Economic-and-Financial-Ledgerdemain-Mod/"]
answer: "принято"
verified_by: "пользователь 18.12 — принял Этап Ф (форк на 1.15.3, прогон 1848 без ошибок форка, docs-check-known.txt = 0)"
---
# FORK-4 — Экономика 1.15 под модель форка

**Экономика 1.15 под модель форка**: `NEconomy.BUILDING_PROFIT_TARGET_TO_HIRE_EMPLOYEES` 0,25 → 0,15,
`…_TO_RAISE_WAGES` 0,25 → 0,20, `…_TO_LOWER_WAGES` 0,15 → 0,10, `…_TO_WITHDRAW_CASH` 0,15 → 0,10,
`BUILDING_WAGES_AVERAGE_PRODUCTIVITY_THRESHOLD` 0,5 → 0,75; новые `NAI.MONEY_SPENDING_CONSTRUCTION_MAX_INVESTMENT_POOL_WEEKS`,
`NAI.GOVERNMENT_WAGE_LEVEL_CHANGES_ENABLED` и др.; убраны `NAI.PRODUCTION_BUILDING_AUTONOMOUS_INVESTMENT_BELOW_DESIRED_INFRASTRUCTURE_FACTOR_MULT` и `…_LOW_INVESTMENT_RESET_TIME`,
`NEconomy.BUILDING_MAX_PROFIT_TO_PAUSE_HIRES`, `PEASANT_STARTING_WAGE_RATE_FACTOR`. Сверить с понятиями форка
(касса предприятий, пул инвестиций) — прогоном 1.15.

Из отчёта [«1.13 → 1.15»](https://claude.ai/artifact/HspWQ1dxZhCURL6f27qC3J) — [[Этап ОБН. Обновление источников — до задач#Отчёт «1.13 → 1.15» и задачи из него (шаг 4, 12.11)|снимок этапа, «Отчёт „1.13 → 1.15“ и задачи из него»]].

**1.15.2 ([[SRC-6 — Снимок источников и граф на 1.15.2|SRC-6]]):** defines `NAI` — `AUTONOMOUS_INVESTMENT_COMPANY_TARGET_BUILDING_TYPE_CONSTRUCTION_FACTOR` 5 → 20 (выбор зданий автономных инвестиций компаний), новые `PRODUCTION_METHOD_EMPLOYMENT_CHANGE_NO_AVAILABLE_LABOR_MULT`, `…_ABUNDANT_LABOR_FRACTION`, `PRODUCTION_METHOD_SCORING_OVERRIDE_FACTOR`; `NEconomy` в 1.15.2 не менялся.

## Проверка

- `v3 lint`, `v3 conflicts` и прогон форка на 1.15 — без ошибок по затронутым записям

## Ход

- 20.11 — заведена при переводе на задачи ([[DOCS-1 — Перевод документов на метод ca31a1d|DOCS-1]]).
- 20.11 — уточнена по снимку 1.15.2 ([[SRC-6 — Снимок источников и граф на 1.15.2|SRC-6]]).

- 18.12 — [[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]], 1.15.2 → 1.15.3. Прямых совпадений по отдельным defines нет. Новые шаги массовой стройки 25/50/100, INCORPORATION_TIME_SAME_TRADITION = 15, снят INTEREST_CAPITAL_NEIGHBOR_TARGET_INVOLVEMENT. В прогоне проверить приоритет электростанций и расширение торговых центров. В апстриме E&F есть защиты деления и смена контекста множителей ([[FORK-35 — Контекст множителей модификаторов в 1.15|FORK-35]]).

- 18.12 — прочитано [[Частное строительство в форке]], [[Компания в форке]], [[Строительство в форке]]. Цель — игра и снимок 1.15.3 ([[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]]).
- 18.12 — Форк `d1f8dc16`, без правки баланса. У изменённых с `346a6482^` до `937baf1f` defines нет пересечений с ключами форка. Найм 0,15, повышение/снижение зарплаты 0,20/0,10, вывод кассы 0,10, порог производительности 0,75 и вес стройки компаний 20 наследуются. Эффект на кассу и кредит требует прогона.
- 18.12 — Форк `eeaa974a`. В игровых пробах 1.15.3 найдены и исправлены ошибки совместимости: `journal_entries` переведены на `activation_description` + `outcome` и снят дубль `add_journal_entry = financial_center_je_2` (было 9 ошибок), удалён несуществующий `building_financial_centre_hkh` из `gfx/map/city_data/city_types/*.txt`, добавлено экранирование `$concept_country_possessive|q$` во всех 11 языках, обновлены `.metadata/metadata.json` (`1.15.*`) и `v3-lint.toml`.
- 18.12 — Сравнительный прогон Швейцарии до конца 1847 года (`fswi1847` 1836–1846.1.1 + `fswi1847_p2` 1846.1.1–1848.2.27, сейв `1848.1.1`, 218 МБ): `v3 log sites` — **0 ошибок по файлам форка**; `v3 log diff` против базы CMF + ETF (`fbase`) — 0 новых ошибок форка; скорость (`v3 log speed`) — 22,48 с/мес (1836–1845) и 29,92 с/мес (1846–1848). По `save_money_check.py` (1848.1.1): SWI ВВП 0,953M, казна 5,332M, касса 0,181M, пул 2,405M, накопления 4,326M, кредит бизнесу 1,960M, долг 0; GBR ВВП 48,851M, пул 32,903M; FRA и RUS — двойная запись стабильна. `v3 lint` (0), все 19 `regen_*.py --check`, `ld_vitrine.py --check`, `ld_index.py`, `v3 docs check --repo .` (0) чистые.
- 18.12 — принято пользователем, закрыто и перенесено в историю (Этап Ф).
