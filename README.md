<p align="center"><img src="assets/platforms.png" width="100%" alt="AFTSwitcher для Mac и Windows · ghbdtn → привет · RU ↔ EN"></p>

<h3 align="center">Пишите на двух языках, не отвлекаясь на раскладку.</h3>
<p align="center">Наберите слово и нажмите пробел. AFTSwitcher исправит раскладку прямо в тексте.<br>Дважды нажмите <kbd>Shift</kbd>, чтобы отменить замену.</p>

<p align="center">
<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v5.2.0/AFTSwitcher-5.2.0-arm64.dmg"><img src="assets/download.png" width="275" alt="Скачать для Mac"></a>
<a href="https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/windows-v2.2.0/AFTSwitcher-2.2.0-windows-x64.zip"><img src="assets/windows.png" width="275" alt="Скачать для Windows"></a>
</p>

| Платформа | Версия | Первый запуск |
| --- | --- | --- |
| macOS 13+ · Apple Silicon | 5.2.0 · бета | [Установка](#install) · [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v5.2.0/SHA256SUMS.txt) |
| Windows 11 · x64 | 2.2.0 · бета | [Установка](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/tag/windows-v2.2.0) · [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/windows-v2.2.0/SHA256SUMS.txt) |

## Названия, которых нет в словаре

Включите автосмену раскладки. Попробуйте одно из вымышленных названий в пустом документе. Наберите его по клавишам и нажмите пробел после последнего слова.

| Набрано | После пробела |
| --- | --- |
| `Мфдьщкф ыегвшщ` | `Valmora studio` |
| `Адщкутшч ч` | `Florenix x` |
| `Тщкмуыыф Дгтфмшк` | `Norvessa Lunavir` |
| `Dtkfyjh wtynh` | `Веланор центр` |
| `Vbhjkbc gfhr` | `Миролис парк` |
| `Fhdtkbz Nfkjyjh` | `Арвелия Талонор` |

AFTSwitcher сравнивает, как часто сочетания букв встречаются в каждом языке. Второе слово может помочь исправить первое, даже если название программе незнакомо. Для обычных фраз переключение иногда происходит уже после первого слова. Продолжайте печатать в новом языке.

Всё вычисляется на устройстве. Если варианты близки, программа может пропустить замену. Выделите фрагмент и дважды нажмите **Shift** для ручной правки. Сразу после автозамены этот же жест отменит последнюю правку.

Встроенная проверка орфографии редактора тоже может менять незнакомые имена. Чтобы отличить её правку, поставьте AFTSwitcher на паузу и повторите пример в пустом документе.

### Проверка распознавания

В симуляции последовательного ввода на 100 синтетических фразах точный результат получили в 96 случаях на Mac и в 98 на Windows. В эту сотню вошли 40 вымышленных названий, на каждой платформе распознаны 39. Все 150 контрольных строк сохранились. В отдельных фразах возможны пропуски и частичные замены.

## Знакомые фразы и названия

Включите автосмену раскладки и наберите пример в пустом документе. После последнего слова нажмите пробел. Если первое слово похоже на начало знакомого названия, программа может подождать продолжения. Например, буква `ч` в конце `ьувшфыефешщт ч` превращается в `x` вместе с названием.

| Набрано | После пробела |
| --- | --- |
| `ьувшфыефешщт ч` | `mediastation x` |
| `шзрщту ч` | `iphone x` |
| `чищч ыукшуы ч` | `xbox series x` |
| `Zyltrc Rfhns` | `Яндекс Карты` |
| `yf cdzpb` | `на связи` |

Регистр соответствует нажатым клавишам. Программа проверяет до пяти слов и может сменить раскладку уже в середине фразы. Двойной **Shift** сразу после замены отменяет последнюю правку. Если название поменялось целиком, вернутся все его слова.

Отдельные слова вроде `apple` могут ждать продолжения. Для ручного исправления выделите нужный фрагмент и дважды нажмите **Shift**. В macOS режим можно отключить в **Настройки → Исправления → Исправлять несколько слов**. Не все названия и фразы распознаются автоматически.

## Исправление адреса без пробела

Включите автосмену раскладки и наберите в пустом документе `https://`, оставив русскую раскладку. После последней клавиши AFTSwitcher исправит префикс и переключится на английский. Пробел не нужен.

На Mac и Windows программа распознаёт заглавную **Ж** и два слеша. В стандартной русской раскладке Windows клавиши `://` дают **Ж..**. Этот вариант работает для известных протоколов, чтобы избежать случайных замен перед многоточием.

| Mac и Windows | Windows с двумя точками | Результат |
| --- | --- | --- |
| `реезыЖ//` | `реезыЖ..` | `https://` |
| `аезЖ//` | `аезЖ..` | `ftp://` |
| `ыьиЖ//` | `ыьиЖ..` | `smb://` |
| `ыаезЖ//` | `ыаезЖ..` | `sftp://` |
| `ыырЖ//` | `ыырЖ..` | `ssh://` |

Программа распознаёт префикс по форме и не открывает адрес. Сразу дважды нажмите **Shift**, чтобы отменить исправление. Если в имени смешаны русские и английские буквы, замена пропускается. На Mac это правило отключено в терминалах, профилях редакторов кода и режиме «Только мои ошибки». На Windows оно отключено в Office.

## Всё под рукой

<p align="center"><img src="assets/panel.png" width="376" alt="Панель Mac с кнопкой паузы и переключателями раскладки, Т9 и терминала"></p>

**Левый клик** по значку открывает панель. **Правый клик** сразу ставит AFTSwitcher на паузу или возобновляет работу. Отдельное главное окно больше не нужно. На Mac дополнительные команды и диагностика доступны через **•••**.

### Как узнать о новой версии

На Mac откройте **Настройки → Основные → Проверить обновления**, в Windows — **Настройки → Проверить обновления**. Включите ежедневную проверку, чтобы узнавать о новых версиях. На Mac появится точка на значке и ссылка в панели. В Windows программа покажет уведомление, а ссылка появится в настройках. Установка вручную по ссылке на выпуск для вашей системы. Если у вас Mac 4.x или Windows 1.x, скачайте новую версию кнопкой вверху страницы.

По умолчанию проверка выключена. При проверке приложение запрашивает публичный список выпусков GitHub, включая беты. GitHub видит сетевой адрес запроса. Текст, словарь и статистика набора остаются на устройстве.

## Т9 для русского и английского

Наберите фразу и нажмите пробел. Дважды нажмите Shift сразу после исправления, чтобы вернуть исходное слово.

| Вы набрали | После пробела |
| --- | --- |
| ПРивет | **Привет** |
| какдела | **как дела** |
| goodmorning | **good morning** |
| она вчера утром уже успешно рабоатл | она вчера утром уже успешно **работала** |
| two really interesting new local proejct | two really interesting new local **projects** |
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

Для некоторых фраз Т9 учитывает до семи предыдущих слов. В примерах выше одно и то же «подстригат» получает три разных окончания. Если подходящих вариантов несколько и контекст не помогает, Т9 может оставить слово как есть.

При пропуске буквы Т9 учитывает родственные формы и предыдущий предлог. В английских словах он также может восстановить последнюю согласную в окончаниях вроде -ness и -less.

Для некоторых редких слов Т9 распознаёт перестановку, повтор или пропуск буквы. В словах длиной 8–22 буквы он также ищет варианты с двумя опечатками. В частотных словах из 12–22 букв Т9 распознаёт и некоторые сочетания трёх ошибок, если как минимум две из них — перестановки соседних букв. Незнакомые имена и термины иногда исправляются ошибочно. Для кода выбирайте ручной режим.

Одна опечатка исправляется в текущей раскладке.

| Соседняя клавиша | Пропуск | Повтор | Перестановка |
| --- | --- | --- | --- |
| `приыет` → **привет** | `спсибо` → **спасибо** | `helllo` → **hello** | `teh` → **the** |

Включайте Т9 прямо в панели. На Mac он работает вместе с автосменой раскладки. В Windows переключатели независимы, поэтому можно оставить только Т9. При первом запуске снимите паузу.

В TextEdit системная проверка иногда исправляет слово первой. Если до пробела Т9 распознал пропущенную букву, он проверяет результат редактора и может выбрать свой вариант. Например, из «overedicated» может получиться «overmedicated» вместо «overeducated». Эти слова означают разное. Если Т9 ошибся, сразу дважды нажмите Shift. Отдельную правку самого редактора можно отменить через ⌘Z.

## Windows

<p align="center"><img src="assets/windows-panel.png" width="382" alt="Быстрая панель AFTSwitcher в трее Windows"> <img src="assets/windows-settings.png" width="382" alt="Настройки профилей и обновлений в Windows"></p>

Распакуйте весь ZIP, запустите **AFTSwitcher.exe** и снимите паузу через значок в трее. Проверить первое слово можно сразу во встроенном поле. Если Блокнот прервал замену, AFTSwitcher снимает своё выделение только после проверки активного поля, текста, границ выделения и раскладки. Для работы нужны стандартные раскладки English (US) и Русская. Наберите `ghbdtn` и пробел в Блокноте или текстовом поле Edge или Chrome. Дважды нажмите Shift для отмены. Пауза и выход доступны через значок в трее.

Сборка без цифровой подписи. Проверялась на Windows 11 ARM64 под эмуляцией x64. Поддержка Word, Excel и мессенджеров экспериментальная, выключена по умолчанию и пока не проверена в самих приложениях. В Excel предусмотрена только ручная замена в одной текстовой ячейке. [Ограничения и инструкция](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/tag/windows-v2.2.0).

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

1. [Скачайте DMG](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v5.2.0/AFTSwitcher-5.2.0-arm64.dmg) из официального выпуска. Сверьте [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v5.2.0/SHA256SUMS.txt).
2. Откройте образ и перетащите **AFTSwitcher** в папку **Applications**.
3. В Finder откройте **Программы** и дважды нажмите **AFTSwitcher**. Если приложение открылось, переходите к настройке.

### Если macOS не может проверить разработчика

Бета подписана ad hoc и не прошла нотарификацию Apple. Если вы доверяете этой копии, можно разрешить запуск только для AFTSwitcher.

1. Закройте предупреждение. Откройте меню ** → Системные настройки → Конфиденциальность и безопасность**.
2. Прокрутите до раздела **Безопасность**. Рядом с **AFTSwitcher** нажмите **«Открыть»**, затем **«Всё равно открыть»**. В некоторых версиях macOS сразу видна вторая кнопка.
3. Подтвердите действие по запросу macOS. В дальнейшем запускайте приложение обычным двойным щелчком.

Кнопка доступна примерно час после попытки запуска. Если прошло больше времени, снова откройте приложение из «Программ». Если macOS сообщает о вредоносном ПО или повреждении файла, не запускайте его. [Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)

### Настройка

1. Нажмите значок AFTSwitcher в строке меню вверху экрана.
2. Проверьте, что в macOS добавлены ABC или US и «Русская» или «Русская — ПК». В настройках приложения откройте «Песочница» → «Проверить раскладки».
3. При первом запуске включена пауза. Для исправления текста ей нужен «Универсальный доступ». Это широкое разрешение на управление Mac. Выдавайте его только при доверии к приложению в «Конфиденциальность и безопасность».
4. В панели включите «Раскладка». Если программа на паузе, нажмите «Включить». В новом пустом документе TextEdit наберите ghbdtn и пробел. Ожидается «привет». Сразу дважды нажмите Shift для отмены. В ручном режиме двойной Shift исправляет последнее слово или выделение.
5. Если замена не подтвердилась, проверьте текст и курсор, смените поле и вернитесь. Для удаления завершите приложение, отзовите доступ и удалите его из «Программ».

[Сообщить об ошибке / Report a bug](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/issues) — укажите версию macOS, редактор и вымышленный пример. Не публикуйте личные данные.

## English

Try a made-up name in a blank document. Type Мфдьщкф ыегвшщ using
the Russian layout and press Space. Expect Valmora studio. The app
compares local letter patterns for both layouts. An uncertain match
may be skipped. Double-tap Shift immediately to undo the last edit.

With automatic layout switching on, type ьувшфыефешщт ч using Russian
and press Space to get mediastation x. The app may wait for another
word when it recognizes the start of a name. Double-tap Shift to undo
the last edit. The app checks up to five words and preserves key case.

Type the keys for `https://` with the Russian layout active. Both `реезыЖ//` and, on standard Russian Windows keyboards, `реезыЖ..` switch to `https://` without a space. The app does not open the address. Double-tap Shift to undo.

Local Russian ↔ English layout correction and spelling repair. Left-click the tray icon for controls, right-click to pause or resume. Double-tap Shift immediately to undo. Optional daily update checks use the public GitHub releases API. Typing data stays on your device. Download and install updates manually. The Mac beta is ad hoc signed and has not been notarized by Apple.

Verify the DMG checksum, drag the app to Applications and launch it there. If the developer cannot be verified, go to **System Settings → Privacy & Security → Security** and choose **Open Anyway** for AFTSwitcher. Confirm when prompted. This option is available for about an hour after the launch attempt. Do not open files flagged as damaged or malicious. [Apple guide](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

Enable ABC or US and Russian or Russian PC input sources. Only grant Accessibility if you trust the app. It allows control of your Mac. Enable «Раскладка» and click «Включить». Try ghbdtn followed by a space in a blank TextEdit document. Double-tap Shift immediately to undo or use it in manual mode to convert a selection. Report only synthetic examples.

## Data credits

FrequencyWords © Hermit Dave and contributors, OpenSubtitles 2016 (OPUS). Original lists and AFTeam filtered indexes and trigram tables are available in Contents/Resources/Lexicon under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The embedded T9 indexes use the same data license. See NOTICE.txt there for sources and changes. This license applies to the data only.


<p align="center"><img src="assets/icon.png" width="72" alt="AFTSwitcher"><br><strong>Сделано AFTeam в 2027</strong></p>
