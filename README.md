# Казна Королевства — проект Android APK

Это готовый проект Android-приложения (WebView) с игрой «Казна Королевства».
Изображение монеты и вся логика уже встроены в `app/src/main/assets/index.html`, поэтому игра работает офлайн.

## Способ 1: Собрать APK автоматически через GitHub (без Android Studio)
1. Создайте новый репозиторий на GitHub и загрузите туда все файлы из этого архива (включая папку `.github`).
2. Откройте вкладку **Actions** в репозитории.
3. Дождитесь завершения задачи **Build Android APK** (1–3 минуты).
4. Скачайте готовый файл `kazna-korolevstva-apk` (внутри будет `app-debug.apk`) и установите его на телефон Android.

## Способ 2: Собрать APK в Android Studio
1. Распакуйте архив и откройте папку в **Android Studio**.
2. Дождитесь синхронизации Gradle.
3. Нажмите **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Готовый `.apk` появится в `app/build/outputs/apk/debug/app-debug.apk`.
