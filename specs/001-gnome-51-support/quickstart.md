# Quickstart: Проверка поддержки GNOME 51

## Предусловия
- Linux с GNOME Shell 51.x (в текущем окружении установлен **GNOME Shell 51.2**, `gnome-shell --version`).
- Установлены `make` (4.4.1), `node` (v22.23.4), `gjs`, `glib-compile-schemas`, `python3`, `dbus-run-session` — все проверены на хосте.
- Проверки настроек выполняются только в изоляции: **не** включать `D2DA_SMOKE_REAL_DCONF=1` (по умолчанию smoke использует `GSETTINGS_BACKEND=memory` и не пишет пользовательский dconf).

## 1. Проверка синтаксиса поставляемых JS-файлов (`make check`)

Из корня репозитория:

```bash
make check
```

**Ожидаемый результат**: итоговая строка `check: OK`, код возврата `0`. (На текущем дереве уже проверено.)

## 2. Установка и дымовой тест жизненного цикла на GNOME 51.2 (`make smoke`)

```bash
make smoke
```

Цель `smoke` автоматически выполняет `make install` (сборку схем и копирование кода в `~/.local/share/gnome-shell/extensions/dash2dock-lite@icedman.github.com/`) и запускает `tools/smoke-shell.sh 5` — 5 циклов disable/enable в изолированном headless GNOME Shell с внешним `probe.js`.

**Ожидаемый результат (после реализации)**:
- `initial state: ACTIVE` (расширение распознано и загружено на GNOME 51.2);
- все 5 пар `disable`/`enable` применяются без строк `FAIL`;
- `enable/disable messages: 6/5` и `probe lines after-enable/after-disable: 6/5`;
- `no new error signatures` (новых сигнатур ошибок сверх `agents/smoke-baseline.txt` нет);
- итоговая строка `SMOKE: PASS`, код возврата `0`.

Дополнительно проверить лог `/tmp/d2da-smoke.log`: отсутствие `JS ERROR` / необработанных исключений и `d2da:`-ошибок, связанных с несовместимостью API GNOME 51; в сводке probe убедиться в отсутствии накопления экземпляров (`live*` дельты `after-disable (leak deltas first->last)` без роста).

> Для диагностики на раннем этапе (когда обновлённый код уже в репозитории, но копия в `~/.local` ещё старая) важно запускать именно `make smoke` (или `make install` перед `tools/smoke-shell.sh 5`): скрипт smoke тестирует **установленную** копию, а не рабочее дерево. Установленный до начала работ пакет (версия 92, `shell-version` 45–50) на GNOME 51.2 не загружался — это подтверждённая исходная точка.

## 3. Офлайн-тест слоя совместимости

```bash
gjs -m tests/compat_baseline_check.js
```

**Ожидаемый результат**: все проверки `ok`, финальная строка `all baseline checks passed`, код возврата `0` (проверено на исходном дереве). Если в ходе реализации правился `compat.js` под структуру GNOME 51, в этот файл добавляется регрессионный случай с mock-объектом новой формы.

## 4. Проверка манифеста и документации

- В `metadata.json` массив `shell-version` содержит `"45"`, `"46"`, `"47"`, `"48"`, `"49"`, `"50"` и `"51"` и по-прежнему записан одной строкой (совместимость с `tools/transpile.py`).
- В `README.md` (около строки 22) список поддерживаемых версий включает GNOME 51.

## Приёмочный критерий (Definition of Done)
Успешно проходят `make check`, `make smoke` (`SMOKE: PASS`) на GNOME Shell 51.2 и `gjs -m tests/compat_baseline_check.js`; выполнены условия `contracts/compatibility.md`.
