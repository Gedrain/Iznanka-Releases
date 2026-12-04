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

## Как получить полный доступ

1. Скачай [Iznanka.access.json](https://raw.githubusercontent.com/Gedrain/Iznanka-Releases/main/Iznanka.access.json) и сохрани его с этим именем в папке настроек из таблицы.
2. Открой `/iznanka` и введи пароль **`1337`**.

| Где играешь | Куда положить файл |
| --- | --- |
| Windows | `%APPDATA%\XIVLauncher\pluginConfigs\Iznanka\` |
| Linux с XIVLauncher Core | `~/.xlcore/pluginConfigs/Iznanka/` |

Если ты уже скачивал файл ограниченного доступа, замени его новым. Если плагин уже открыт, нажми значок замка **«Заблокировать доступ»** и войди снова. При обновлении плагина файл остаётся на месте.

## Обновления

Новые версии я выкладываю в тот же каталог. Если хочешь, чтобы Dalamud устанавливал их автоматически, выбери для Iznanka **Always update this** в настройках **Auto-Updates**. В общем режиме **Only notify** обновление нужно подтвердить вручную.

Если раньше у тебя стояла dev-сборка, сначала выключи её в `/xlplugins`, отключи путь к её DLL в **Dev Plugin Locations**, сохрани настройки и перезапусти игру. После этого ставь Iznanka из каталога. Настройки плагина сохранятся.
