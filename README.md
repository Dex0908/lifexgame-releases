# Сборки LifexGame

Здесь лежат только **собранные файлы** приложения — исходный код живёт в
приватном репозитории и сюда не попадает.

Репозиторий публичный по одной причине: приложение обновляет себя само, а
скачать файл из приватного релиза можно только по токену, и зашивать токен
в APK нельзя — его достанет любой, у кого этот APK есть.

## Скачать

Ссылки **постоянные**: тег `latest` перезаписывается каждой сборкой, поэтому
закладка всегда ведёт на свежую версию. Нажатие сразу начинает загрузку.

| Платформа | Ссылка |
|---|---|
| **Android** | [app-release.apk](https://github.com/Dex0908/lifexgame-releases/releases/download/latest/app-release.apk) |
| **Windows** | [lifexgame-windows-x64.zip](https://github.com/Dex0908/lifexgame-releases/releases/download/latest/lifexgame-windows-x64.zip) |
| **Linux** | [lifexgame-linux-x64.tar.gz](https://github.com/Dex0908/lifexgame-releases/releases/download/latest/lifexgame-linux-x64.tar.gz) |
| Мини-апп (для сервера) | [lifexgame-web.tar.gz](https://github.com/Dex0908/lifexgame-releases/releases/download/latest/lifexgame-web.tar.gz) |
| Что собрано | [version.json](https://github.com/Dex0908/lifexgame-releases/releases/download/latest/version.json) |

Полный список с датой и размерами — на
[странице релиза](https://github.com/Dex0908/lifexgame-releases/releases/latest).

**iPhone нет и не будет из этих файлов:** установка на iOS требует Apple
Developer Program, ссылкой это не обходится.

## Как поставить

- **Android** — открыть `.apk` с телефона и разрешить установку из
  браузера, когда система спросит. Дальше приложение обновляет себя само:
  Настройки → Данные → «Обновление».
- **Windows** — распаковать `.zip` в любую папку, запустить `lifexgame.exe`.
  Обновляется само оттуда же.
- **Linux** — распаковать `.tar.gz`, запустить `./lifexgame`. Обновляется
  само, если у приложения есть право писать в свою папку.
- **В Telegram** — ничего скачивать не нужно, приложение открывается
  кнопкой в боте.

## Это не самостоятельное приложение

Без сервера синхронизации и аккаунта в Telegram приложение работает только
локально — данные ниоткуда не возьмутся и между устройствами не поедут.
