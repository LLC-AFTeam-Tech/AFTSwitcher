<p align="center"><img src="assets/cover.png" width="100%" alt="AFTSwitcher для Mac · ghbdtn → привет · RU ↔ EN"></p>

<h3 align="center">Пишите на двух языках, не отвлекаясь на раскладку.</h3>
<p align="center">Наберите слово и нажмите пробел. AFTSwitcher исправит раскладку прямо в тексте.<br>Дважды нажмите <kbd>Shift</kbd>, чтобы отменить замену.</p>

<p align="center"><a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v3.2.0/AFTSwitcher-3.2.0-arm64.dmg"><img src="assets/download.png" width="285" alt="Скачать AFTSwitcher для Mac в формате DMG"></a></p>
<p align="center"><strong>Apple Silicon · macOS 13+</strong>　·　Бета 3.2.0　·　5,2 МБ<br>
<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v3.2.0/SHA256SUMS.txt">SHA-256</a>　 ·　<a href="#install">Установка</a>　 ·　<a href="#english">English</a>　 ·　<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/issues">Обратная связь</a></p>

> Бета подписана ad hoc и не прошла нотарификацию Apple. Если macOS блокирует запуск, остановите установку и оставьте защиту включённой.

## Две раскладки, один пробел

В английской раскладке набрали `ghbdtn vbh`? Посмотрите, как «Песочница» исправляет фразу целиком. В другую сторону это тоже работает — `руддщ цщкдв` превращается в **hello world**.

[![Проверка фразы в Песочнице](assets/demo.png)](assets/sandbox.png)

## Настройте под себя

**В чате** оставьте автозамену. **В редакторе кода** выберите ручной режим и дважды нажимайте <kbd>Shift</kbd> для исправления выделения. **В Excel** включите «Только текст», чтобы пропускать числа, даты и адреса ячеек.

<table>
<tr>
<td width="50%" valign="top"><a href="assets/corrections.png"><img src="assets/corrections.png" width="100%" alt="Исправления"></a><br><strong>Исправления</strong><br>Распознавание редких слов и фраз</td>
<td width="50%" valign="top"><a href="assets/applications.png"><img src="assets/applications.png" width="100%" alt="Приложения"></a><br><strong>Приложения</strong><br>Свой режим для каждой программы</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="assets/keys.png"><img src="assets/keys.png" width="100%" alt="Клавиши"></a><br><strong>Клавиши</strong><br>Команды для слова, фразы и абзаца</td>
<td width="50%" valign="top"><a href="assets/appearance.png"><img src="assets/appearance.png" width="100%" alt="Оформление"></a><br><strong>Оформление</strong><br>Индикатор раскладки у курсора</td>
</tr>
</table>

### Ваш текст остаётся на Mac

Распознавание работает локально. Для исправления текста нужен «Универсальный доступ». Это широкое разрешение на управление Mac, поэтому предоставляйте его только приложению, которому доверяете.

<details><summary>Показать настройки данных и переноса на другой Mac</summary>

![Управление локальными данными](assets/data.png)

</details>

<a id="install"></a>

## Первый запуск

1. Сверьте SHA-256 образа. Откройте DMG, перетащите AFTSwitcher Native в Applications и запустите из «Программ».
2. Проверьте, что в macOS добавлены ABC или US и «Русская» или «Русская — ПК». В настройках приложения откройте «Песочница» → «Проверить раскладки».
3. Программа запускается на паузе. Для исправления текста ей нужен «Универсальный доступ». Это широкое разрешение на управление Mac. Выдавайте его только при доверии к приложению в «Конфиденциальность и безопасность».
4. Выберите «Авто» и нажмите «Возобновить». В новом пустом документе TextEdit наберите ghbdtn и пробел. Ожидается «привет». Сразу дважды нажмите Shift для отмены. В ручном режиме двойной Shift исправляет последнее слово или выделение.
5. Если замена не подтвердилась, проверьте текст и курсор, смените поле и вернитесь. Для удаления завершите приложение, отзовите доступ и удалите его из «Программ».

[Сообщить об ошибке / Report a bug](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/issues) — укажите версию macOS, редактор и вымышленный пример. Не публикуйте личные данные.

## English

Local Russian ↔ English keyboard layout correction. This ad hoc build is not notarized. If macOS blocks launch, stop installation and keep security protections enabled.

Verify the DMG checksum, drag the app to Applications and launch it there. Enable ABC or US and Russian or Russian PC input sources. Only grant Accessibility if you trust the app. It allows control of your Mac. Choose «Авто» and click «Возобновить» to resume. Try ghbdtn followed by a space in a blank TextEdit document. Double-tap Shift immediately to undo or use it in manual mode to convert a selection. Report only synthetic examples.

## Data credits

FrequencyWords © Hermit Dave and contributors, OpenSubtitles 2016 (OPUS). Original lists and AFTeam filtered indexes and trigram tables are available in Contents/Resources/Lexicon under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See NOTICE.txt there for sources and changes. This license applies to the data only.


<p align="center"><img src="assets/icon.png" width="72" alt="AFTSwitcher"><br><strong>Сделано AFTeam в 2027</strong></p>
