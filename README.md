![Iznanka — чёрная бабочка над шпилями города в окружении кристаллов](.github/cover.webp)

<a name="iznanka-для-final-fantasy-xiv"></a>**Плагин для Final Fantasy XIV** · Dalamud, C# и .NET

В одном окне можно настроить ротации, читать перевод чата и экспортировать персонажей в Blender.

[Последний релиз и исходники](https://github.com/Gedrain/Iznanka-Releases/releases/latest)  ·  [Файл доступа](https://raw.githubusercontent.com/Gedrain/Iznanka-Releases/main/Iznanka.access.json)

<a name="как-поставить-через-dalamud"></a>
### Установка через Dalamud

Скопируй адрес каталога плагинов.

```text
https://github.com/Gedrain/Iznanka-Releases/releases/latest/download/repo.json
```

1. Введи `/xlsettings` и открой **Experimental → Custom Plugin Repositories**. Вставь адрес и сохрани настройки.
2. Введи `/xlplugins`, найди **Iznanka** и нажми **Install**.
3. Открой меню командой `/iznanka`. Для экспорта включи Meddle и введи `/iznanka meddle`.

<a name="как-получить-полный-доступ"></a>
<details>
<summary>Полный доступ</summary>

Сохрани файл `Iznanka.access.json` без переименования в папке настроек.

- **Windows**  `%APPDATA%\XIVLauncher\pluginConfigs\Iznanka\`
- **Linux с XIVLauncher Core**  `~/.xlcore/pluginConfigs/Iznanka/`

Открой `/iznanka` и следуй подсказкам в окне входа. Если раньше использовался ограниченный доступ, замени файл, нажми на замок **Заблокировать доступ** и войди снова.

</details>

<a name="обновления"></a>
<details>
<summary>Обновления и переход с dev-сборки</summary>

В разделе **Auto-Updates** выбери **Always update this** для автоматических обновлений. В режиме **Only notify** установку нужно подтверждать вручную.

При переходе с dev-сборки отключи её в `/xlplugins`, убери путь к DLL из **Dev Plugin Locations** и перезапусти игру. Затем установи плагин из каталога. Настройки и файл доступа сохранятся.

</details>

---

<a name="the-export-receipt"></a>
<details>
<summary>SQL · The export receipt</summary>

A character leaves the game with a receipt tucked into its inventory. The three lines name tools from the plugin. Each line also carries a cursor position.

```sql
WITH receipt(line, label, cursor) AS (
  VALUES (1, 'Rotation settings', 3),
         (2, 'Chat translation',  2),
         (3, 'Meddle',            2)
)
SELECT 2 AS fragment, lower(group_concat(glyph, '')) AS word
FROM (
  SELECT substr(label, cursor, 1) AS glyph
  FROM receipt ORDER BY line
);
```

This standalone SQLite query returns one of five fragments. The [visitor register](https://github.com/Gedrain/GedRain#the-visitor-register) explains how to assemble them.

</details>
