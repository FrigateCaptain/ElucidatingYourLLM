# Changelog

Все значимые изменения в канонической версии правил.

Формат: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), версии — [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Версия выпускается вместе с публикацией: каждый push получает номер и дату сразу, накопительной секции `Unreleased` здесь нет. Небольшие редакционные изменения документов (README и др.) без существенного изменения продукта относятся к PATCH.

Что означают разряды номера для этого репозитория:

- **MAJOR** — меняется раскладка папок, правило удаляется или переименовывается. Обновление с прежней версии требует ручных действий: старые файлы не заменяются новыми автоматически.
- **MINOR** — добавляются правила или существенные дополнения к существующим. Установка обновляется поверх прежней.
- **PATCH** — правятся формулировки без изменения состава набора и смысла правил; также небольшие редакционные изменения документов без существенного изменения продукта.

---

## [3.0.0] — 2026-11-28

### Изменено

- Существенные дополнения и правки смысла: AI Mandatory Requirements, AI Response Formats and Style, Autonomy Boundaries, Context and Code Grounding, Diagnostic Thoroughness, File Editing, Information Verification, Journal Write Protocol, Lists and Enumerations Clarity, Number Range Validation, Owner Choice Questions and Explanations, Owner Hands Instructions, Owner Reply Content, Owner Reply Wording, Pre-Installation Compatibility Check, Rules Management, Structural Analogy, Task Requirements Check — RU и EN, все три платформы
- В Owner Reply Wording раздел «Исключение, которое включает владелец» заменён разделом «Действие, которое агент делает только по слову владельца» — RU и EN, все три платформы
- Счётчик в `INSTRUCTIONS.md` и `deploy-workflow.md`: 27 правил (21 основных и 6 по условию) стало 26 (20 основных и 6 по условию) — RU и EN, все три платформы

### Удалено

- `Self-Reflection` — раздел `## Self-Reflection [MANDATORY]` убран из собранных `.cursorrules`, `CLAUDE.md` и `agents-rules.md` — RU и EN, все три платформы

## [2.6.0] — 2026-10-11

### Добавлено

- `Command Exit Classification` — код завершения 0 не означает, что результат совпал с ожиданием агента — RU и EN, все три платформы
- `Owner Choice Questions and Explanations` — вопрос выбора и пояснение развёрнутым блоком — RU и EN, все три платформы
- `Owner Hands Instructions` — инструкция для рук владельца — RU и EN, все три платформы
- `Owner Reply Content` — состав реплики владельцу — RU и EN, все три платформы
- `Owner Reply Wording` — деятель, статус, ярлыки, словарь, мнение вместо рекомендации — RU и EN, все три платформы
- Английские пары к правилам, которые в RU уже были: Confidentiality in Outputs, Disambiguation Triggers, Epistemic Honesty, Task Requirements Check, Transcription Fidelity; companion `task-requirements` — EN, все три платформы

### Изменено

- Существенные дополнения к AI Mandatory Requirements, AI Response Formats and Style, Autonomy Boundaries, Context and Code Grounding, Diagnostic Thoroughness, Execution, Not Instruction, Information Verification, Lists and Enumerations Clarity, Rules Management, Self-Reflection — RU и EN, все три платформы
- README, раздел совместимости с моделями: корпус проверен и доработан под модели до Opus 5.5 и Sonnet 5.5 включительно; хорошие результаты на GPT 5.4, 5.5 и 5.6 семейства luna-terra-sol — RU и EN
- Стал много эксплуатировать доставшуюся «по дешевке» модель Grok 4.7 (он доступен в большом объёме внутри Cursor), и выяснилось, что эта модель гораздо более буквально воспринимает правила. Поэтому обновлённый корпус правил содержит правки, которые чрезмерную жёсткость для этой модели убавляют; работа более старших моделей при этом остаётся нормальной.

## [2.4.0] — 2026-09-04

### Добавлено
- `Control Files Archive` — архивация управляющих файлов (устаревшая версия в `архив/`, двусторонние ссылки) — RU и EN, все три платформы
- `Journal Write Protocol` — один субагент / один журнал / один жанр; отказ вместо подгонки под ближайший жанр — RU и EN, все три платформы
- `Rules Management` вошло в набор principal (раньше только advanced): процесс буфера, changelog без досочинения полей META — RU и EN, все три платформы

### Изменено
- `AI Response Formats and Style`: мягкий тон при передаче хода владельцу — полные предложения, без повелительного наклонения — RU и EN, все три платформы

---

## [2.3.3] — 2026-09-04

### Добавлено

- Корневой файл `LICENSE`: MIT, copyright FrigateCaptain 2026 (служебный файл репозитория, не правило набора)

---

## [2.3.2] — 2026-08-17

### Изменено

- README (EN и RU): формулировка связки «правила + структура» — разметка среды «где что лежит» и передача контекста «в долгую»; согласовано с README публичного шаблона структуры

---

## [2.3.1] — 2026-08-03

### Добавлено
- README: двуязычный раздел «Rules + structure» / «Правила + структура» со ссылкой на публичный шаблон структуры [`00_Hum-Mach_Readable_StructureTemplate`](https://github.com/FrigateCaptain/00_Hum-Mach_Readable_StructureTemplate)

---

## [2.3.0] — 2026-08-01

### Добавлено
- `Information Verification`: Триггер 3 (цитирование и оценка пригодности источников) и Триггер 4 (перепроверка содержимого конкретного файла перед утверждением о нём; проверка HTTP-статуса внешней ссылки перед включением в публикуемый документ) — RU и EN, во всех трёх платформенных наборах
- `Agent Mode Triggers`: блок явных триггеров чтения доменных правил в агентном режиме (scripts, rules, hooks, markdown-dates, ODP) — в наборах Cursor

### Удалено
- `README.md.bak` — черновая копия README, попавшая в репозиторий по недосмотру 23 мая 2026; резервные копии в публичном репозитории не хранятся

---

## [2.2.0] — 2026-05-23

*Записано задним числом 1 августа 2026 по истории коммитов: изменения были опубликованы, но в changelog не попали.*

### Добавлено
- Набор principal вырос с 14 до 19 правил RU: `task-requirements-check`, `transcription-fidelity`, `disambiguation-triggers`, `epistemic-honesty`, `confidentiality-in-outputs`
- Companion-файл `task-requirements.md` с чеклистом требований к задаче

### Изменено
- Правило `technical-claims-verification` переименовано в `information-verification`. При обновлении с прежней версии старый файл удаляется вручную — автоматической миграции нет
- EN-версии пяти новых правил на момент выпуска отсутствовали; добавлены позже

---

## [2.1.0] — 2026-03-25

*Записано задним числом 1 августа 2026 по истории коммитов: изменения были опубликованы, но в changelog не попали.*

### Добавлено
- Платформенная структура репозитория: `cursor/`, `claude-code/`, `openclaw/`, в каждой — `ru/` и `en/` с правилами, `INSTRUCTIONS.md` и `deploy-workflow.md`
- Англоязычный набор правил и подстановка EN-тела в RU-деплой для правил, адресованных субагентам
- README: разделы о контекстном окне и совместимости моделей, описание AI-Lucidability Framework, блоки курсов и аудитории

### Изменено
- Раскладка `ru/` и `en/` в корне репозитория, описанная в версии 2.0.0, заменена платформенной: пути к правилам изменились для всех платформ

### Удалено
- Корневые `INSTRUCTIONS.en.md` и `INSTRUCTIONS.ru.md` — заменены платформенными `INSTRUCTIONS.md`

---

## [2.0.0] — 2026-03-11

### Добавлено
- Двуязычная структура репозитория: папки `ru/` и `en/` с полным набором правил, воркфлоу и скиллов
- Инструкции по установке на двух языках: `INSTRUCTIONS.ru.md`, `INSTRUCTIONS.en.md`

### Удалено
- Корневые папки `rules/`, `workflows/`, `skills/` — устаревшие дубли, заменены структурой `ru/`

---

## [1.0.0] — 2026-03-10

### Добавлено
- Базовые правила: поведение AI, защита от ошибок, коммуникация (`rules/core.md`)
- Архитектура информации и качество контента (`rules/information-architecture.md`)
- Управление файлами и документами (`rules/file-management.md`)
- Управление скриптами (`rules/scripts-management.md`)
- Git-воркфлоу (`rules/git-workflow.md`)
- Доменные правила: python-proxy, video-editing, markdown-dates, excel-files, generated-docs, pre-install-check, settings-change-tracking, technical-documents
- Воркфлоу деплоя для Cursor, Claude Code, OpenClaw
- Скилл `deploy-elucidating-rules`

---

[3.0.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.6.0...v3.0.0
[2.6.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.4.0...v2.6.0
[2.4.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.3.3...v2.4.0
[2.3.3]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/FrigateCaptain/ElucidatingYourLLM/releases/tag/v1.0.0
