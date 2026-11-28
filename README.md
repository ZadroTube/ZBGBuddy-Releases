# ZadroTube'Z BG Buddy — релизы

[![Release](https://img.shields.io/github/v/release/ZadroTube/ZBGBuddy-Releases?label=Release&color=blue)](https://github.com/ZadroTube/ZBGBuddy-Releases/releases/latest)

Официальные сборки **ZadroTube'Z BG Buddy** — самостоятельного приложения-ассистента для режима «Поля сражений» в Hearthstone (работает напрямую поверх `Hearthstone.exe`, без Hearthstone Deck Tracker). Исходный код закрыт: здесь публикуются только подписанные релизы и файлы баз данных.

## Требования

- Windows 10 / 11 (x64)
- .NET Framework 4.8 Runtime
- Установленный клиент Hearthstone для Windows (HDT больше не требуется)

## Установка

1. Скачайте `ZBGBuddy-v<версия>.zip` из [последнего релиза](https://github.com/ZadroTube/ZBGBuddy-Releases/releases/latest).
2. Распакуйте содержимое папки `ZBGBuddy` из архива в рабочий каталог (или любую удобную папку):
   ```text
   %LOCALAPPDATA%\ZBGBuddy
   ```
3. Запустите **`ZBGBuddy.exe`**. Значок приложения появится в трее Windows; горячая клавиша по умолчанию для окна анализа — **`Alt+C`**.

> **Переход с HS Comps Plugin v4.x:** при первом запуске `ZBGBuddy.exe` автоматически перенесёт ваши настройки (`hs_comps_settings.json`) и кэш изображений из `%APPDATA%\HearthstoneDeckTracker\Plugins\HSCompsPlugin` в `%LOCALAPPDATA%\ZBGBuddy`.

## Обновление

- **Приложение целиком:** в трее или в настройках нажмите «Проверить обновления». `ZBGBuddyUpdater.exe` скачает последний релиз отсюда, проверит подпись `SHA256SUMS.sig` и SHA-256 архива и заменит файлы.
- **Только базы данных:** базы patch-релизов своей версии приложение обновляет автоматически (или по кнопке «Обновить базы» в настройках, либо командой `ZBGBuddyUpdater.exe --db-only`). Python не требуется.

## Состав релиза

| Файл | Назначение |
| --- | --- |
| `ZBGBuddy-v<версия>.zip` | Приложение целиком: `ZBGBuddy.exe`, `ZBGBuddyUpdater.exe`, базы данных, UI-ассеты |
| `ZBGBuddy-v<версия>.zip.sha256` | Контрольная сумма архива |
| `ZBGBuddyUpdater.exe` | Автономный апдейтер и проверщик подписи |
| `SHA256SUMS`, `SHA256SUMS.sig` | Подписанный ECDSA P-256 список SHA-256 всех файлов релиза |
| `comps_vector_db.json`, `meta_stats_db.json`, `supplementary_cards.json`, `bg_cards_official.json` | Базы данных для автообновления |

## Проверка целостности

Апдейтер сам проверяет подпись `SHA256SUMS.sig` и SHA-256 скачанных файлов и прерывает обновление при несовпадении. Вручную проверить скачанную папку релиза можно так:

```powershell
.\ZBGBuddyUpdater.exe --verify-release <папка_с_файлами_релиза> --tag v<версия>
Get-FileHash .\ZBGBuddy-v<версия>.zip -Algorithm SHA256
```

## Ошибки и предложения

Пишите в [Issues](https://github.com/ZadroTube/ZBGBuddy-Releases/issues). Укажите версию `ZadroTube'Z BG Buddy` и при возможности приложите лог из `%LOCALAPPDATA%\ZBGBuddy\logs\`.

## Лицензия

Проприетарное ПО, все права защищены. Официальные сборки можно бесплатно использовать в личных некоммерческих целях рядом с Hearthstone; копирование, распространение, модификация и коммерческое использование — только с письменного разрешения автора (`LICENSE.txt`).

Hearthstone® — товарный знак Blizzard Entertainment, Inc. Проект не связан с Blizzard Entertainment.

<!-- Релизы публикуются автоматически workflow release.yml из закрытого репозитория (секрет RELEASES_TOKEN). Исходный код сюда не загружается. -->