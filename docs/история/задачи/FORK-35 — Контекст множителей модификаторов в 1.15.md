---
type: issue
description: "Проверить в игре, где вычисляется multiplier у add_modifier для здания и региона, и сохранить расчёт от страны там, где он нужен форку"
project: vic3
tags: [форк]
kind: task
component: FORK
epic: "[[Этап Ф. Форк до 1.15]]"
date: 2026-12-18
status: done
question: "Принять: гипотеза 1.15 подтверждена зондом fprobe в ВМ, множители финцентров перенесены на local_var страны (форк 4c19f8a8), все 558 ошибок сняты."
touches: ["Economic-and-Financial-Ledgerdemain-Mod/", "ВМ-песочница"]
answer: "принято"
verified_by: "пользователь 18.12 — принял Этап Ф (форк на 1.15.3, прогон 1848 без ошибок форка, docs-check-known.txt = 0)"
---
# FORK-35 — Контекст множителей модификаторов в 1.15

По [[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]] автор E&F в `common/scripted_effects/00_ef_root_mult.txt` связывает переход на 1.15 с вычислением
`multiplier` в текущей области. Если значение страны читается у здания, сила модификатора может оказаться неверной.
В форке начать с `common/scripted_effects/09_introduction_building_lvl.txt` (`central_bank_metal_purchases`,
`value_for_has_financial_center`), проверить эффекты экономики, финансов, `ld_*` и `scripted_guis`.
Разобрать отдельно историю без root и обычный тик. Исправить только подтверждённые расхождения.

## Проверка

- В ВМ на 1.15.3 различить значения страны и цели контрольной пробой, записать фактический множитель и ожидаемый.
- Для затронутых мест сверить инициализацию и следующий пересчёт, ошибки по областям в логах, выполнить проверки форка.

## Ход

- 18.12 — из сравнения апстрима [[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]], out `b1167626`. Гипотеза автора требует проверки.

- 18.12 — прочитано [[Металл]], [[Финцентр]], [[Мост GUI]]. Цель — игра и снимок 1.15.3 ([[SRC-28 — Игра на ПК обновилась до 1.15.3|SRC-28]]).
- 18.12 — Форк `5d5affb4`, без правки до пробы. В `09_introduction_building_lvl.txt` строки 22101 и 22303 на уровне страны. Различать столицу (22173, gdp_view_fc) и здание (22327/33 и 22383/89, облигации и паи с base_demande_bond_fix). Сравнить историю `00_ef_building.txt:2879` до GLOBAL и тик `01_economic_scripted_effects.txt:6958`. В ld_metal_accounts явно root, в ld_cb_bond_issuance owner, в финансовом GUI scope:buyer.
- 18.12 — Форк `4c19f8a8`. Проба `fprobe` в ВМ на 1.15.3 (`fcheck`, сейв 1836.7.1) подтвердила гипотезу: `add_modifier.multiplier` вычисляется в целевой области (`fprobe_s = 3` от области и `fprobe_b = 11/2` от уровня здания против `fprobe_sc = 7` и `fprobe_bc = 7` через `local_var` страны). В `09_introduction_building_lvl.txt` расчёт `gdp_view_fc`, `target_demand_bond_for_modifier` и `target_supply_mutual_fund_for_modifier` вынесен в `local_var` на стране (`ld_fc_limit`, `ld_fc_bonds`, `ld_fc_funds`), в `00_financial_scripted_value.txt` заменено `market.owner = root` → `this`. Все 558 ошибок (`00_financial_scripted_value.txt` и `09_introduction_building_lvl.txt`) сняты; в сейве `financial_center_place` ненулевой (55×1, 2×5), `central_bank_metal_purchases` — 27 ненулевых (`2019–11572`). `bond_deemande` / `mutual_fund_supply` равны 0 по дизайну форка (биржи используют `pm_zz_ef_fc_exchange` без `goods_input_bond_add`).
- 18.12 — принято пользователем, закрыто и перенесено в историю (Этап Ф).
