---
description: "Task list for GNOME 51 support"
---

# Tasks: Поддержка GNOME 51

**Input**: Design documents from `specs/001-gnome-51-support/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/compatibility.md, quickstart.md

**Tests**: В спецификации явно закреплены проверки работоспособности (`make check`, `make smoke` на GNOME 51.2, `gjs -m tests/compat_baseline_check.js`); новые тесты добавляются только при фактическом изменении `compat.js`.

**Organization**: Задачи сгруппированы по пользовательским историям из spec.md. Отдельной Foundational-инфраструктуры нет — фаза Foundational не требуется (см. research.md, минимальность диффа по принципу IV).

## Format: `[ID] [P?] [Story] Description`

- **[P]**: параллельно выполняемая задача (другие файлы, нет зависимостей)
- **[Story]**: идентификатор пользовательской истории (`[US1]`, `[US2]`)
- Пути указаны относительно корня репозитория

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Проверка окружения и исходного состояния перед изменениями

- [X] T001 Проверить окружение и рабочее дерево через терминал из корня репозитория: `gnome-shell --version` (ожидается GNOME Shell 51.2 или 51.x), `make --version`, `node --version` и `git status --short`; убедиться, что чужие незакоммиченные изменения не будут затронуты (рабочие файлы задачи — `metadata.json`, `README.md`, возможно `compat.js` и `tests/compat_baseline_check.js`)

---

## Phase 2: User Story 1 - Установка и работа расширения на GNOME 51 (Priority: P1) 🎯 MVP

**Goal**: Оболочка GNOME 51.2 признаёт расширение совместимым, загружает его в состояние `ACTIVE` и проходит 5 циклов enable/disable без новых ошибок сверх `agents/smoke-baseline.txt`.

**Independent Test**: `make check` и `make smoke` на установленном GNOME Shell 51.2 завершаются с кодом 0 (`check: OK`, `SMOKE: PASS`, `initial state: ACTIVE`, `enable/disable messages: 6/5`, `probe lines after-enable/after-disable: 6/5`, `no new error signatures`).

### Implementation for User Story 1

- [X] T002 [P] [US1] В `metadata.json` добавить `"51"` в массив `shell-version` к существующим `"45"`–`"50"` согласно ограничениям `Metadata.shell-version`, `Metadata.uuid` и `Metadata.version` из `data-model.md`; оставить массив одной строкой (требование `tools/transpile.py`), поле `version` и `uuid` не менять, другие поля манифеста оставить без изменений
- [X] T003 [P] [US1] В `README.md` (строка 22, список `Supports GNOME ...`) добавить `51` в конец перечня поддерживаемых версий (FR-002), не удаляя ранее указанные версии
- [X] T004 [US1] После завершения T002 выполнить в терминале `make check` и `make smoke` (цель сама обновит копию в `~/.local/share/gnome-shell/extensions/dash2dock-lite@icedman.github.com/` через `make install` и прогонит `tools/smoke-shell.sh 5` на GNOME 51.2); зафиксировать вывод и, при падении, разобрать `/tmp/d2da-smoke.log` (строки `JS ERROR`, `CRITICAL`, `d2da:`, сравнение сигнатур с `agents/smoke-baseline.txt`) и сводку probe (`live*` счётчики Dock/Dash/Animator). `D2DA_SMOKE_REAL_DCONF` не включать (контракт из `contracts/compatibility.md`)
- [X] T005 [US1] Если T004 выявил реальные ошибки загрузки, отрисовки или teardown на GNOME 51.2 — устранить их первопричину минимальной правкой в `compat.js` (новые приватные члены `_foo` — только здесь, с кратким комментарием об особенности GNOME; выбор веток строго через feature detection `typeof ... === 'function'` / `'prop' in obj` с fallback на старый путь, без сравнения номера версии). Логирование исключений сохранять в формате `console.error('d2da: <context>', e)`, обработчики снимать в `disable()`. Если T004 уже прошёл с `SMOKE: PASS` и без скрытых сбоев дока — правки `compat.js` не вносить (принцип минимального диффа)
- [X] T006 [US1] Прогнать офлайн-проверку `gjs -m tests/compat_baseline_check.js` (ожидается `all baseline checks passed`, exit 0). Если в T005 менялся `compat.js`: сначала добавить в `tests/compat_baseline_check.js` регрессионный случай на mock-структуру GNOME 51 и убедиться, что на старом `compat.js` он падает; затем после правки `compat.js` повторно прогнать `gjs -m tests/compat_baseline_check.js` и добиться прохождения всех проверок (включая прежние случаи GNOME 45–50). Если `compat.js` не менялся — достаточно одного успешного прогона существующего файла
- [X] T007 [US1] Повторно выполнить `make check` и `make smoke` до получения полного успеха на GNOME 51.2 по логу `/tmp/d2da-smoke.log`: код возврата `0`, `SMOKE: PASS`, `initial state: ACTIVE`, все 5 тогглов применены, `6/5` сообщений enable/disable и `6/5` probe-строк, `no new error signatures`, без роста `live*` дельт after-disable (контракт из `contracts/compatibility.md`)

**Checkpoint**: User Story 1 полностью проверена на реальном GNOME 51.2 — расширение загружается и переживает циклы жизненного цикла.

---

## Phase 3: User Story 2 - Сохранение поддержки предыдущих версий GNOME (Priority: P2)

**Goal**: Поддержка GNOME 45–50 (и заявленных ранее версий в README) не отменена, существующие пути совместимости и legacy-сборка не сломаны.

**Independent Test**: В `metadata.json` и `README.md` сохранены прежние версии; офлайн-тест `tests/compat_baseline_check.js` (покрывающий структуры GNOME 45–50) и `make check` проходят.

### Implementation for User Story 2

- [X] T008 [P] [US2] Проверить содержимое `metadata.json` и `README.md`: массив `shell-version` по-прежнему содержит `"45"`, `"46"`, `"47"`, `"48"`, `"49"`, `"50"` и записан одной строкой с подстрокой `"45"` (чтобы условие `if '"45"' in l:` в `tools/transpile.py` продолжало подменять версии для legacy-пакета), а список версий в `README.md` не потерял ранее указанные пункты. Исправить файл при обнаружении расхождения с `Metadata.shell-version` из `data-model.md`
- [X] T009 [US2] Выполнить `gjs -m tests/compat_baseline_check.js` и `make check` — обе проверки должны пройти без ошибок; убедиться по `git diff compat.js` (если файл менялся в T005), что старые fallback-ветки для GNOME 45–50 не удалены и не перекрыты проверкой версии (живые оболочки GNOME 45–50 на хосте с 51.2 недоступны, поэтому проверка обратной совместимости в рамках окружения — mock-тесты и сохранность веток feature detection)

**Checkpoint**: Обратная совместимость манифеста и кода подтверждена на доступных проверках.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Финальная сквозная валидация и проверка чистоты диффа

- [X] T010 Пройти сценарии из `specs/001-gnome-51-support/quickstart.md` (п. 1–4: `make check`, `make smoke` с `SMOKE: PASS` на GNOME 51.2, `gjs -m tests/compat_baseline_check.js`, проверка манифеста и README) и проверить `git status --short` / `git diff`: в диффе только `metadata.json`, `README.md` и (при подтверждённой необходимости) `compat.js` / `tests/compat_baseline_check.js`, без правок `schemas/gschemas.compiled`, без записей в реальный dconf и без временных логов в рабочем дереве

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: без зависимостей, начинается сразу.
- **User Story 1 (Phase 2)**: зависит от Setup; T002 и T003 независимы и могут идти параллельно; T004 ждёт T002 (и лучше T003); T005 (если нужно) → T006 → T007.
- **User Story 2 (Phase 3)**: зависит от изменений манифеста из US1 (T002), но проверяет другую цель — неизменность старых версий; рекомендуется после US1.
- **Polish (Phase 4)**: после завершения US1 и US2.

### User Story Dependencies

- **User Story 1 (P1)**: не зависит от других историй — это самостоятельный MVP.
- **User Story 2 (P2)**: использует итоговый манифест из US1 и проверяет, что расширение диапазона не отняло поддержку 45–50; фактически выполняется на том же минимальном диффе.

### Parallel Opportunities

- Внутри US1 параллельны только T002 (`metadata.json`) и T003 (`README.md`) — разные файлы, нет пересечений.
- Остальные задачи трогают общий результат сборки/установки (`make install` перезаписывает одну и ту же папку расширения), поэтому прогоны `make smoke` выполняются **строго последовательно**.

---

## Parallel Example: User Story 1

```bash
# Можно выполнить одновременно (разные файлы):
Task: "T002 Добавить \"51\" в shell-version в metadata.json"
Task: "T003 Добавить GNOME 51 в список версий README.md"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Выполнить T001 (проверка окружения).
2. Выполнить T002 + T003 (манифест и README).
3. Прогнать T004 → (при сбоях T005 и кейс T006) → T007 до `SMOKE: PASS` на GNOME 51.2.
4. Остановиться и валидировать: расширение работает на GNOME 51.2 — это готовый MVP.

### Incremental Delivery

1. MVP (US1) подтверждён на GNOME 51.2 → выполнить проверки обратной совместимости US2 (T008–T009) → финальный прогон Polish (T010).
2. Никаких превентивных изменений `compat.js` до первого реального прогона `make smoke` с `"51"` в манифесте.
