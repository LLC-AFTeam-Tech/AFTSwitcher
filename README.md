<p align="center"><img src="assets/platforms.png" width="100%" alt="AFTSwitcher для Mac и Windows · ghbdtn → привет · RU ↔ EN"></p>

<h3 align="center">Пишите на двух языках, не отвлекаясь на раскладку.</h3>
<p align="center">Наберите слово и нажмите пробел. AFTSwitcher исправит раскладку прямо в тексте.<br>Дважды нажмите <kbd>Shift</kbd>, чтобы отменить замену.</p>

<p align="center">
<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v4.2.3/AFTSwitcher-4.2.3-arm64.dmg"><img src="assets/download.png" width="275" alt="Скачать для Mac"></a>
<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/windows-v1.2.3/AFTSwitcher-1.2.3-windows-x64.zip"><img src="assets/windows.png" width="275" alt="Скачать для Windows"></a>
</p>

| Платформа | Версия | Первый запуск |
| --- | --- | --- |
| macOS 13+ · Apple Silicon | 4.2.3 · бета | [Установка](#install) · [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v4.2.3/SHA256SUMS.txt) |
| Windows 11 · x64 | 1.2.3 · бета | [Установка](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/tag/windows-v1.2.3) · [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/windows-v1.2.3/SHA256SUMS.txt) |

## Т9 для русского и английского

**До двух опечаток в слове** · Наберите фразу и нажмите пробел. Дважды нажмите Shift сразу после исправления, чтобы вернуть исходное слово.

| Вы набрали | После пробела |
| --- | --- |
| они подстригат | они **подстригают** |
| она подстригат | она **подстригает** |
| нужно подстригат | нужно **подстригать** |
| к космонавтм | к **космонавтам** |
| с космонавтм | с **космонавтом** |
| нужна автоматизция | нужна **автоматизация** |
| check the bibliogaphy | check the **bibliography** |
| на холме обсреватория | на холме **обсерватория** |
| two small telescpoe | two small **telescopes** |
| мне нужна инфомраиця | мне нужна **информация** |
| save the docuemntt | save the **document** |

Т9 учитывает до трёх предыдущих слов. В примерах выше одно и то же «подстригат» получает три разных окончания. Если подходящих вариантов несколько и контекст не помогает, Т9 может оставить слово как есть.

При пропуске буквы Т9 учитывает родственные формы и предыдущий предлог. В английских словах он также может восстановить последнюю согласную в окончаниях вроде -ness и -less.

Для некоторых редких слов Т9 распознаёт перестановку, повтор или пропуск буквы. В словах длиной 8–22 буквы он также ищет варианты с двумя опечатками. Незнакомые имена и термины иногда исправляются ошибочно. Для кода выбирайте ручной режим.

Одна опечатка исправляется в текущей раскладке.

| Соседняя клавиша | Пропуск | Повтор | Перестановка |
| --- | --- | --- | --- |
| `приыет` → **привет** | `спсибо` → **спасибо** | `helllo` → **hello** | `teh` → **the** |

Т9 включён по умолчанию в режиме «Авто». На Mac переключатель находится в «Настройки → Исправления», в Windows — в меню значка AF в трее. В Windows выбор Т9 сохраняется после перезапуска. Приложение запускается на паузе. Чтобы начать работу, выберите «Авто».

В TextEdit системная проверка иногда исправляет слово первой. Если до пробела Т9 распознал пропущенную букву, он проверяет результат редактора и может выбрать свой вариант. Например, из «overedicated» может получиться «overmedicated» вместо «overeducated». Эти слова означают разное. Если Т9 ошибся, сразу дважды нажмите Shift. Отдельную правку самого редактора можно отменить через ⌘Z.

## Windows

<p align="center"><img src="assets/windows-panel.png" width="484" alt="Панель AFTSwitcher для Windows с режимами Авто, Вручную и Пауза"></p>

Распакуйте весь ZIP, запустите **AFTSwitcher.exe** и выберите **«Авто»**. Проверить первое слово можно сразу во встроенном поле. Если Блокнот прервал замену, AFTSwitcher снимает своё выделение только после проверки активного поля, текста, границ выделения и раскладки. Для работы нужны стандартные раскладки English (US) и Русская. Наберите `ghbdtn` и пробел в Блокноте или текстовом поле Edge или Chrome. Дважды нажмите Shift для отмены. Пауза и выход доступны через значок в трее.

Сборка без цифровой подписи. Проверялась на Windows 11 ARM64 под эмуляцией x64. Поддержка Word, Excel и мессенджеров экспериментальная, выключена по умолчанию и пока не проверена в самих приложениях. В Excel предусмотрена только ручная замена в одной текстовой ячейке. [Ограничения и инструкция](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/tag/windows-v1.2.3).

## Mac

> **Первый запуск на Mac** · Если macOS не удаётся проверить разработчика, [вот как открыть AFTSwitcher](#install).

## Две раскладки, один пробел

В английской раскладке набрали `ghbdtn vbh`? Посмотрите, как «Песочница» исправляет фразу целиком. В другую сторону это тоже работает — `руддщ цщкдв` превращается в **hello world**.

[![Проверка фразы в Песочнице](assets/demo.png)](assets/sandbox.png)

## Настройте под себя

**В чате** оставьте автозамену. **В редакторе кода** выберите ручной режим и дважды нажимайте <kbd>Shift</kbd> для исправления выделения. **В Excel** включите «Только текст», чтобы пропускать числа, даты и адреса ячеек.

<table>
<tr>
<td width="50%" valign="top"><a href="assets/corrections.png"><img src="assets/corrections.png" width="100%" alt="Исправления"></a><br><strong>Исправления</strong><br>Т9, исправление раскладки и регистра</td>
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

## Установка и первый запуск

1. [Скачайте DMG](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v4.2.3/AFTSwitcher-4.2.3-arm64.dmg) из официального выпуска. Сверьте [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v4.2.3/SHA256SUMS.txt).
2. Откройте образ и перетащите **AFTSwitcher Native** в папку **Applications**.
3. В Finder откройте **Программы** и дважды нажмите **AFTSwitcher Native**. Если приложение открылось, переходите к настройке.

### Если macOS не может проверить разработчика

Бета подписана ad hoc и не прошла нотарификацию Apple. Если вы доверяете этой копии, можно разрешить запуск только для AFTSwitcher.

1. Закройте предупреждение. Откройте меню ** → Системные настройки → Конфиденциальность и безопасность**.
2. Прокрутите до раздела **Безопасность**. Рядом с **AFTSwitcher Native** нажмите **«Открыть»**, затем **«Всё равно открыть»**. В некоторых версиях macOS сразу видна вторая кнопка.
3. Подтвердите действие по запросу macOS. В дальнейшем запускайте приложение обычным двойным щелчком.

Кнопка доступна примерно час после попытки запуска. Если прошло больше времени, снова откройте приложение из «Программ». Если macOS сообщает о вредоносном ПО или повреждении файла, не запускайте его. [Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)

### Настройка

1. Нажмите значок AFTSwitcher в строке меню вверху экрана.
2. Проверьте, что в macOS добавлены ABC или US и «Русская» или «Русская — ПК». В настройках приложения откройте «Песочница» → «Проверить раскладки».
3. Программа запускается на паузе. Для исправления текста ей нужен «Универсальный доступ». Это широкое разрешение на управление Mac. Выдавайте его только при доверии к приложению в «Конфиденциальность и безопасность».
4. Выберите «Авто» и нажмите «Возобновить». В новом пустом документе TextEdit наберите ghbdtn и пробел. Ожидается «привет». Сразу дважды нажмите Shift для отмены. В ручном режиме двойной Shift исправляет последнее слово или выделение.
5. Если замена не подтвердилась, проверьте текст и курсор, смените поле и вернитесь. Для удаления завершите приложение, отзовите доступ и удалите его из «Программ».

[Сообщить об ошибке / Report a bug](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/issues) — укажите версию macOS, редактор и вымышленный пример. Не публикуйте личные данные.

## English

Local Russian ↔ English layout correction and offline spelling repair. Try two small telescpoe followed by a space to get two small telescopes. The spelling engine checks related forms and preceding words. In TextEdit, it can reconcile its missing-letter prediction with a competing native suggestion. Double-tap Shift immediately to restore the original input. Windows remembers your T9 preference and starts paused. On Windows, the built-in test field now handles the first space directly. The local engine checks up to three preceding words and can repair two typos in a single word. Double-tap Shift to undo. This ad hoc build is not notarized. If macOS cannot verify the developer, follow the steps below only for a trusted copy.

Verify the DMG checksum, drag the app to Applications and launch it there. If the developer cannot be verified, go to **System Settings → Privacy & Security → Security** and choose **Open Anyway** for AFTSwitcher Native. Confirm when prompted. This option is available for about an hour after the launch attempt. Do not open files flagged as damaged or malicious. [Apple guide](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

Enable ABC or US and Russian or Russian PC input sources. Only grant Accessibility if you trust the app. It allows control of your Mac. Choose «Авто» and click «Возобновить» to resume. Try ghbdtn followed by a space in a blank TextEdit document. Double-tap Shift immediately to undo or use it in manual mode to convert a selection. Report only synthetic examples.

## Data credits

FrequencyWords © Hermit Dave and contributors, OpenSubtitles 2016 (OPUS). Original lists and AFTeam filtered indexes and trigram tables are available in Contents/Resources/Lexicon under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The embedded T9 indexes use the same data license. See NOTICE.txt there for sources and changes. This license applies to the data only.


<p align="center"><img src="assets/icon.png" width="72" alt="AFTSwitcher"><br><strong>Сделано AFTeam в 2027</strong></p>
