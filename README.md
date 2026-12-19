# НЕБЕСНЫЙ ЩИТ — Android APK project

Проект упаковывает исходную HTML-игру `index.html` в Android-приложение через встроенный WebView.
Игра загружается локально из `app/src/main/assets/index.html` и не требует интернета.

## Сборка APK через GitHub с телефона

1. Создайте новый публичный или приватный репозиторий на GitHub.
2. Загрузите содержимое этой папки в корень репозитория (не саму ZIP-папку).
3. Откройте вкладку **Actions** репозитория.
4. Выберите **Build Android APK** и нажмите **Run workflow** (или дождитесь запуска после push).
5. Откройте завершённый запуск workflow, прокрутите до **Artifacts**.
6. Скачайте `Nebesny-Shchit-debug-apk.zip`, распакуйте его и установите `app-debug.apk` на Android.

## Требования
- Android 6.0 (API 23) или новее.
- APK собирается в GitHub Actions с JDK 17, Gradle 8.9 и Android Gradle Plugin 8.7.3.

Это debug APK для личной установки и тестирования. Для публикации в Google Play потребуется отдельная release-сборка и подпись.
