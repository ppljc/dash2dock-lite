# Phase 0 Research: Поддержка GNOME 51

## Findings & Decisions

### 1. Как GNOME 51.2 реагирует на текущий `metadata.json`
- **Факт (проверено на хосте 2026-12-23)**: на машине работает GNOME Shell / Mutter **51.2**. В `~/.local/share/gnome-shell/extensions/dash2dock-lite@icedman.github.com/metadata.json` указан `shell-version` `["45".."50"]`.
- При запуске `tools/smoke-shell.sh 5` headless-оболочка 51.2 стартует штатно, но расширение даже не попадает в список видимых: `gnome-extensions info` возвращает пустое `State`, тоглы не применяются, probe-строк `0/0` и сообщений enable/disable `0/0`. Это подтверждает, что первичный блокер — фильтр версии оболочки до исполнения JS-кода.
- **Decision**: добавить `"51"` в `shell-version` в корневом `metadata.json`, сохранив все существующие версии `"45"`–`"50"`. Значение `version` (100) и прочие поля манифеста без необходимости релиза не менять.
- **Rationale**: прямое и минимальное требование FR-001; фильтр версии находится в оболочке и не обходится кодом.
- **Alternatives considered**: полагаться на авто-добавление версии в `install.sh` (строки 253–260) — отклонено, потому что `Makefile` (`install`) и пакет EGO используют `metadata.json` напрямую.

### 2. Документация и сопутствующие скрипты
- `README.md:22` содержит строку `Supports GNOME 42, 43, 44, 45, 46, 47, 48, 49, 50`.
- `tools/transpile.py` при сборке legacy-пакета заменяет строку, содержащую `"45"`, на `"42", "43", "44"`. Пока форматирование массива `shell-version` в `metadata.json` не меняется (одна строка с `"45"`), legacy-сборка продолжает работать как прежде.
- **Decision**: дополнить список в README значением 51. Не трогать `tools/transpile.py` и форматирование массива `shell-version`.
- **Rationale**: минимальный дифф (принцип IV), отсутствие непреднамеренной поломки legacy-транспиляции.

### 3. Слой совместимости и проверка на реальном GNOME 51.2
- Проект уже концентрирует приватные обращения к Shell в `compat.js` (например, `_iconBin.child` для GNOME 50, `getFavorites()`/`getFavoriteMap()` с fallback на `_getIds()`). Конституция запрещает version sniffing и требует feature detection и логирование исключений с префиксом `d2da:`.
- До включения `"51"` поведение JS на 51.2 не выполнялось (оболочка блокирует загрузку). Возможные поломки приватных структур (DashIcon/AppIcon, BaseIcon, Main.overview, AppFavorites) будут видны только после первого реального прогона smoke.
- **Decision**: двухшаговый подход — сначала включить `"51"` и установить рабочую копию, затем прогнать `tools/smoke-shell.sh 5` и разбирать `/tmp/d2da-smoke.log` (JS errors, CRITICAL, probe-счётчики `live*` Dock/Dash/Animator). Только реально обнаруженные сбои исправлять в `compat.js` (либо точечными вызовами feature detection) с fallback на старые пути.
- **Rationale**: соответствует ответу уточнения (вариант A) и принципам I, III, IV конституции; исключает превентивные правки «на всякий случай».

### 4. Особенности инструментария окружения
- Первоначально `make` и `node` отсутствовали, затем пользователь их установил: проверено `make` 4.4.1 и `node` v22.23.4, `make check` проходит (`check: OK`).
- `make smoke` (цель зависит от `make install`) копирует рабочее дерево в `~/.local/share/gnome-shell/extensions/<uuid>/` и запускает `tools/smoke-shell.sh 5`. Сам smoke использует `gnome-shell --headless --no-x11 --virtual-monitor 1200x800` и не требует `mutter-devkit`; в диагностическом прогоне shell стартовал за ~2 с и штатно завершился по SIGTERM.
- **Decision**: использовать стандартные `make check` и `make smoke` как основные ворота приёмки, плюс `gjs -m tests/compat_baseline_check.js`.
- **Rationale**: полное соответствие принципу V конституции без обходных процедур.

## Unresolved NEEDS CLARIFICATION
Нет — все неизвестные закрыты фактическими замерами или решениями выше.
