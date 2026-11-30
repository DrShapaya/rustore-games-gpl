# Сборка

Общие требования: JDK 17, Android SDK с нужной платформой и build-tools, доступ к сети
для загрузки зависимостей Gradle. Точные версии фиксируются в `games/<slug>/BUILD.md`
и в `gradle-wrapper.properties` проекта.

## dropcount

Инструкция появится вместе с первым релизом. Ориентир для Android-проекта на Gradle:

```powershell
cd games/dropcount
./gradlew assembleRelease
```

Статус: **не проверено**. Команда и версии инструментов будут записаны после первой
сборки; до этого тега `dropcount-v1.0.0` в репозитории нет.
