# Iznanka для Final Fantasy XIV

Iznanka — плагин Dalamud с настройками ротаций, переводом чата и экспортом персонажей через Meddle. Команда `/iznanka` открывает меню, `/iznanka meddle` — панель экспорта.

## Установка и обновления

1. Скопируй адрес каталога: `https://github.com/Gedrain/Iznanka-Releases/releases/latest/download/repo.json`.
2. В игре открой `/xlsettings` → **Experimental** → **Custom Plugin Repositories**. Вставь полученную ссылку, добавь каталог и сохрани настройки.
3. Открой `/xlplugins`, найди **Iznanka** и установи. Для автоматической установки новых версий выбери **Always update this** для Iznanka в настройках **Auto-Updates**. В режиме **Only notify** Dalamud показывает уведомление и ждёт ручного обновления.

При переходе с dev-сборки выключи Iznanka в `/xlplugins`, сними флажок её DLL в **Dev Plugin Locations**, сохрани настройки и перезапусти игру перед установкой из каталога. Обе версии используют настройки плагина с именем `Iznanka`.

## Файл доступа

Получи у владельца `Iznanka.access.json` и ключ для своей роли. Помести файл в каталог конфигурации плагина: `%APPDATA%\XIVLauncher\pluginConfigs\Iznanka` на Windows или `~/.xlcore/pluginConfigs/Iznanka` в XIVLauncher Core. Открой `/iznanka` и введи ключ. При обновлении файл остаётся в каталоге настроек.
