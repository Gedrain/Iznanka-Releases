# Iznanka для Final Fantasy XIV

Я собрал Iznanka, чтобы работать с ротациями, читать перевод чата и забирать модели персонажей в Blender из одного окна. Здесь выкладываю готовые сборки для Dalamud. Весь код выпущенной версии тоже лежит в [последнем релизе](https://github.com/Gedrain/Iznanka-Releases/releases/latest).

## Как поставить через Dalamud

Скопируй адрес моего каталога целиком.

```text
https://github.com/Gedrain/Iznanka-Releases/releases/latest/download/repo.json
```

1. В игре введи `/xlsettings`. Во вкладке **Experimental** найди **Custom Plugin Repositories**, вставь ссылку и сохрани настройки.
2. Открой `/xlplugins`, найди **Iznanka** и нажми **Install**.
3. Введи `/iznanka`, чтобы открыть меню. Команда `/iznanka meddle` ведёт прямо к экспорту персонажей. Для него понадобится включённый Meddle.

## Как войти

Для полного доступа введи **`1337`**. Подписанный файл `Iznanka.access.json` я передаю отдельно. Положи свой файл в папку настроек Iznanka, открой `/iznanka` и введи пароль для своей роли.

| Где играешь | Куда положить файл |
| --- | --- |
| Windows | `%APPDATA%\XIVLauncher\pluginConfigs\Iznanka\` |
| Linux с XIVLauncher Core | `~/.xlcore/pluginConfigs/Iznanka/` |

При обновлении файл остаётся на месте.

## Обновления

Новые версии я выкладываю в тот же каталог. Если хочешь, чтобы Dalamud устанавливал их автоматически, выбери для Iznanka **Always update this** в настройках **Auto-Updates**. В общем режиме **Only notify** обновление нужно подтвердить вручную.

Если раньше у тебя стояла dev-сборка, сначала выключи её в `/xlplugins`, отключи путь к её DLL в **Dev Plugin Locations**, сохрани настройки и перезапусти игру. После этого ставь Iznanka из каталога. Настройки плагина сохранятся.
