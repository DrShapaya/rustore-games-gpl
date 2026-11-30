# RuStore Games — исходники GPL-игр

Публичный репозиторий с исходным кодом модифицированных версий GPL-игр, которые
публикуются в RuStore. Это выполнение требования GPL-3.0: каждый, кто получил
собранное приложение, имеет право получить соответствующий исходный код.

## Что здесь лежит

| Игра (slug) | Upstream | Лицензия | Статус |
|---|---|---|---|
| `dropcount` | [jdanders/dropcount](https://github.com/jdanders/dropcount) | GPL-3.0 | готовится первый релиз; исходник появится тегом `dropcount-v1.0.0` |

Другие игры портфеля выходят под MIT, Unlicense и Apache-2.0 — для них публикация
исходников не требуется, они остаются в своих upstream-репозиториях.

## Как получить исходник конкретной сборки

1. Найдите версию приложения в RuStore (например, 1.0.0).
2. В этом репозитории откройте тег `<slug>-v<versionName>` (например, `dropcount-v1.0.0`).
3. В теге лежит полный исходник, из которого собран именно этот APK/AAB: код, ресурсы,
   скрипты сборки, лицензии и инструкция сборки.

Теги не удаляются и не переписываются: старая версия исходника остаётся доступной
и после выхода новых.

## Структура

```
games/<slug>/        полный исходник модифицированной версии
  LICENSE            лицензия upstream, без изменений
  NOTICE.md          авторы upstream и список наших изменений
  CREDITS            авторы ассетов
  BUILD.md           как собрать
NOTICE.md            сводка по авторам и лицензиям
LICENSES.md          как устроены лицензии в этом репозитории
```

## Изменения

Список изменений относительно upstream ведётся в `NOTICE.md` каждой игры и в истории
коммитов. Мы не удаляем копирайты и не меняем лицензию upstream.

## Контакты

Вопросы по исходникам — через Issues этого репозитория.

---

## English

Public source repository for GPL-licensed games published on RuStore. Each store
release is tagged `<slug>-v<versionName>` and contains the complete corresponding
source for that exact build, as required by GPL-3.0. Upstream licenses and copyright
notices are preserved. Older tags are never deleted or rewritten.
