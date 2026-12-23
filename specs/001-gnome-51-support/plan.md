# Implementation Plan: Поддержка GNOME 51

**Branch**: `001-gnome-51-support` (фактическая рабочая ветка репозитория сейчас `main` — Spec Kit записал путь в `.specify/feature.json`, переключение веток не требуется) | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

## Summary

Добавить официальную поддержку GNOME Shell 51 в Dash2Dock Animated. На хосте уже установлен GNOME Shell **51.2**, и предварительный запуск `tools/smoke-shell.sh 5` подтвердил корневую первичную блокировку: оболочка игнорирует манифест с `shell-version` `45–50` (расширение вообще не загружается, `State` пуст, probe-сообщений нет). Подход: (1) добавить `"51"` в `metadata.json` (сохранив однострочный массив `"45"`–`"50"`) и дополнить список версий в `README.md`; (2) установить обновлённую копию по правилам цели `Makefile:install` и прогнать `tools/smoke-shell.sh 5` на реальном GNOME 51.2; (3) реально выявленные сбои API исправлять точечно через feature detection в `compat.js` (без version sniffing и широкого рефакторинга), повторяя smoke до `SMOKE: PASS` без новых сигнатур ошибок сверх `agents/smoke-baseline.txt`.

## Technical Context

**Language/Version**: JavaScript (GJS ES-модули, GNOME 45+); вспомогательные скрипты — POSIX shell, Python 3

**Primary Dependencies**: GNOME Shell / Mutter 51.2 (целевая проверка) с обратной совместимостью 45–50; `St`, `Shell`, `Gio`, `GLib` через `compat.js`; скрипт `tools/smoke-shell.sh` + `probe.js`

**Storage**: N/A (изменения схем GSettings и dconf не производятся; smoke — в изолированном `GSETTINGS_BACKEND=memory`)

**Testing**: стандартные цели `make check` (синтаксис через `node --check`, проверено: `check: OK`) и `make smoke` (выполняет `make install` и `tools/smoke-shell.sh 5` — headless nested shell, 5 циклов enable/disable, сравнение сигнатур с `agents/smoke-baseline.txt` и probe-счётчиками); офлайн-тест `gjs -m tests/compat_baseline_check.js` (проверен: проходит, exit 0). `make` 4.4.1 и `node` v22.23.4 установлены пользователем.

**Target Platform**: Linux, GNOME Shell 51 (фактическая цель проверки — 51.2 на хосте), сохранение поддержки GNOME 45–50

**Project Type**: Расширение GNOME Shell (desktop extension, ESM GJS)

**Performance Goals**: 0% CPU в покое; без новых холостых таймеров/опросов и аллокаций в горячих путях `Animator.animate` / `Dock.layout` (конституция II); утечек экземпляров Dock/Dash/Animator между циклами smoke нет (probe `live*`).

**Constraints**: Запрет version sniffing; feature detection и централизация приватных членов в `compat.js`; логирование исключений `console.error('d2da: ...', e)`; полная очистка в `disable()`; минимальный локальный дифф; массив `shell-version` в `metadata.json` оставить одной строкой из-за проверки `'"45"' in l` в `tools/transpile.py`.

**Scale/Scope**: Обязательные правки — `metadata.json` (1 элемент массива) и `README.md` (строка списка версий); опционально `compat.js` (и при необходимости регрессионный кейс в `tests/compat_baseline_check.js`) только под фактически воспроизведённые на GNOME 51.2 ошибки.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Принцип | Статус (до и после Phase 1) | Обоснование |
|---------|------------------------------|-------------|
| I. Совместимость, жизненный цикл, feature detection, без version sniffing | PASS | Добавление `"51"` расширяет список поддерживаемых; адаптации API только по наличию методов/свойств и через `compat.js`; очистка ресурсов проверяется 5 циклами smoke и probe `live*`. Упоминание диапазона «45–50» в тексте конституции описательное; поддержка 51 расширяет множество, а не отменяет старые версии. |
| II. Производительность, 0% в простое | PASS | Никаких новых таймеров, polling и работы в покадровых горячих путях план не добавляет. |
| III. Безопасность, изоляция, `d2da:`-логирование | PASS | Smoke работает на изолированном memory backend GSettings; `D2DA_SMOKE_REAL_DCONF` не используется; `eval`, запись в `/tmp` в коде расширения и внешние обёртки не вводятся. |
| IV. Минимальность и локальность | PASS | План запрещает превентивный рефакторинг: правится только манифест, README и конкретные подтверждённые точки несовместимости. Формат `shell-version` сохранён под `transpile.py`. |
| V. Обязательная проверка (`make check`, `make smoke`) | PASS | `make` и `node` установлены; ворота выполняются стандартными командами `make check` и `make smoke` (изолированный smoke на 5 тогглов со сравнением с baseline). Дополнительно прогоняется `gjs -m tests/compat_baseline_check.js`. |

## Project Structure

### Documentation (this feature)

```text
specs/001-gnome-51-support/
├── plan.md              # Этот файл
├── spec.md              # Спецификация с Clarifications
├── research.md          # Phase 0: результаты замеров на GNOME 51.2 и решения
├── data-model.md        # Phase 1: манифест и состояния жизненного цикла
├── contracts/
│   └── compatibility.md # Phase 1: контракт shell-version и выполнения на 51
├── quickstart.md        # Phase 1: пошаговая проверка (make check / make smoke)
├── checklists/
│   └── requirements.md  # Чек-лист качества спецификации
└── tasks.md             # Phase 2 (/skill:speckit-tasks, сейчас не создаётся)
```

### Source Code (repository root)

```text
metadata.json                       # shell-version: добавить "51" к "45".."50"
README.md                           # строка 22: добавить GNOME 51 в список поддерживаемых
compat.js                           # (условно) точечные адаптации приватных API с feature detection
tests/compat_baseline_check.js      # (условно) регрессионный кейс mock-структуры GNOME 51 при правке compat.js
tools/smoke-shell.sh                # существующий инструмент smoke-проверки (без изменений)
agents/smoke-baseline.txt           # базовые сигнатуры ошибок (без обновления, если новых ошибок нет)
```

**Structure Decision**: Существующая однопакетная структура расширения в корне репозитория; новых исходных каталогов не создаётся. Изменения ограничены перечисленными файлами; правки `compat.js` и теста вносятся только при подтверждённой неисправности на GNOME 51.2.

## Complexity Tracking

> Нарушений конституции, требующих исключения, нет — таблица не требуется.
