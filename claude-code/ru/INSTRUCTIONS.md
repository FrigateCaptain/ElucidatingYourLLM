# Claude Code: установка правил

Правила для Claude Code из **ElucidatingYourLLM** (26 правил: 20 основных + 6 по условию).



## Что здесь

- `CLAUDE.md` — основные правила (загружаются автоматически при каждой сессии)
- `.claude/rules/*.md` — правила для конкретных задач (загружаются автоматически по условию: glob-паттерну файлов или всегда, если glob не задан)

## Установка вручную

1. Скопируйте `CLAUDE.md` в корень вашего проекта.
2. Скопируйте папку `.claude/` в корень вашего проекта.
3. Запустите новую сессию Claude Code.

Если в вашем проекте уже есть `CLAUDE.md` — сделайте бэкап перед копированием.

## Установка через AI

Дайте AI ссылку на файл воркфлоу:

```
Прочитай https://github.com/FrigateCaptain/ElucidatingYourLLM/blob/main/claude-code/ru/deploy-workflow.md и установи правила.
```

AI проверит конфликты с вашим текущим `CLAUDE.md`, предложит бэкап и выполнит установку.

## Состав правил

- `.claude/rules/control-files-archive.md`
- `.claude/rules/file-editing.md`
- `.claude/rules/journal-write-protocol.md`
- `.claude/rules/pre-install-check.md`
- `.claude/rules/rules-management.md`
- `.claude/rules/structural-analogy.md`
