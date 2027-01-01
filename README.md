# AFTSwitcher Native 3.2.0 · Публичная бета

Сделано AFTeam в 2027 · Apple Silicon · macOS 13+

[Скачать DMG / Download](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v3.2.0/AFTSwitcher-3.2.0-arm64.dmg) · [SHA-256](https://github.com/LLC-AFTeam-Tech/AFTSwitcher/releases/download/v3.2.0/SHA256SUMS.txt)

Исправляет слова, набранные в другой раскладке, между русским и английским. Обработка локальная. Бета подписана ad hoc без нотарификации Apple. macOS может заблокировать запуск. В таком случае остановите установку и оставьте настройки защиты включёнными.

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
