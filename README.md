# Дневник

Школьный дневник для Android и iPhone: расписание уроков, домашние задания, оценки и напоминания о начале урока и перемены. Работает полностью локально — без аккаунта, сервера и синхронизации.

## Скачать

| Платформа | Файл | Ссылка |
|---|---|---|
| Android | `SchoolDiary-android.apk` — 55,6 МБ | [Скачать](https://github.com/Zhoklavvv/school-diary/releases/latest/download/SchoolDiary-android.apk) |
| iOS | `SchoolDiary-ios-unsigned.ipa` — 7,9 МБ | [Скачать](https://github.com/Zhoklavvv/school-diary/releases/latest/download/SchoolDiary-ios-unsigned.ipa) |

Все релизы: [github.com/Zhoklavvv/school-diary/releases](https://github.com/Zhoklavvv/school-diary/releases/latest)

Ссылки «latest/download» всегда отдают файл из последнего релиза.

## Установка на Android

1. Скачайте APK на телефон (или перекиньте файл любым способом).
2. Откройте файл и разрешите установку из этого источника, если Android спросит.
3. Запустите «Дневник» и разрешите уведомления.

Требования: Android 7.0 и новее (minSdk 24). Версия 1.0.0.

## Установка на iPhone

IPA собран без подписи Apple Developer, поэтому обычным нажатием он не установится. Подписать его можно бесплатным Apple ID через AltStore (AltServer на ПК) или Sideloadly.

1. Установите AltStore на iPhone по официальной инструкции [altstore.io](https://altstore.io) — нужен AltServer на компьютере и бесплатный Apple ID.
2. Включите на iPhone режим разработчика: Настройки → Конфиденциальность и безопасность → Режим разработчика (iOS 16+).
3. Скачайте IPA на iPhone (Safari сохранит файл в «Файлы» → «Загрузки»).
4. Откройте AltStore → вкладка **My Apps** → **+** → выберите `SchoolDiary-ios-unsigned.ipa`.
5. Дождитесь установки; если iOS попросит — доверьте разработчику в Настройках → Основные → VPN и управление устройством.
6. Запустите «Дневник», разрешите уведомления. В настройках приложения есть кнопка тестового уведомления.

Требования: iOS 15.0 и новее. Версия 1.0.0.

Ограничения бесплатного Apple ID: подпись действует 7 дней, максимум 3 приложения, 10 новых App ID в неделю. Продление — AltStore → Refresh All, пока AltServer запущен и iPhone в той же Wi-Fi-сети. Данные приложения при продлении подписи не теряются.

Bundle ID: `com.pizdabol.schoolDiary`.

## Возможности

- Расписание по дням недели с уроками и переменами.
- Домашние задания и оценки.
- Уведомления о начале урока и о перемене, с отдельными выключателями.
- Тестовое уведомление для проверки разрешений.
- Все данные хранятся на устройстве.

## Проверка файлов

SHA-256:

```
SchoolDiary-android.apk
853BDD42D99A89BF031EE866BC076B234FC35D60DF0769433491098765B61384

SchoolDiary-ios-unsigned.ipa
19FC1E5D7B7FD933831BEB8BBCC0E33565E24805AD03480C674AE36369510A5A
```

Проверить на Windows: `Get-FileHash .\SchoolDiary-android.apk -Algorithm SHA256`, на macOS/Linux: `shasum -a 256 <файл>`.
