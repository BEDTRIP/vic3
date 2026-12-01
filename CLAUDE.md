@AGENTS.md

## Только Claude Code

Правила проекта — `AGENTS.md` выше (одни для Claude Code и Codex: правишь правило — правишь там). Здесь — то, что
есть только у Claude Code:

- Карту метода кладёт в контекст хук `SessionStart` узла (`.claude/settings.json`); меню `v3`, подсказку индекса
  вместо grep и быстрый `v3 lint` после правки файла мода — хуки плагина vic3tools (`vic3_tools/claude-plugin/`).
  Навыки из таблицы `AGENTS.md` подгружаются сами — плагин и `.claude/skills/` репо.
- Облако (claude.ai/code): плагин ставит скрипт окружения `vic3_tools/claude-plugin/cloud-setup.sh`, мост `vic3-pc` —
  `.mcp.json` пачки; без MCP — `python3 tools/pc_bridge/pc_call.py call v3 '<JSON>'`.
- Работа без человека — `/loop` по «Порядку» этапа.
