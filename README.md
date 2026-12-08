# KIKIBANI GOD 2026

Сайт голосования для KIKIBANI GOD 2026.

## Файлы
- `index.html` — сайт (его нужно загрузить в корень репозитория).
- `firestore.rules` — правила доступа Firestore.
- `INSTRUCTION-RU.txt` — подробная инструкция по настройке GitHub Pages и Firebase.

## Публикация
1. Загрузить `index.html` в корень репозитория.
2. В GitHub открыть **Settings → Pages**.
3. Выбрать **Deploy from a branch**, ветку `main`, папку `/(root)`.
4. Сохранить и дождаться публикации.

## Firebase
Проект Firebase: `hihi23-86cc9`.
Включить Google Authentication, добавить домен GitHub Pages в Authorized domains, создать Cloud Firestore и опубликовать правила из `firestore.rules`.

Подробности и проверка описаны в `INSTRUCTION-RU.txt`.

> Не загружайте в репозиторий приватные ключи сервисных аккаунтов, пароли или закрытые учётные данные. Firebase web config в клиентском сайте сам по себе не является секретом; доступ ограничивается правилами Firestore.
