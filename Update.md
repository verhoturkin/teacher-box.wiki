# Обновление

Если портал поставлен установщиком:

```bash
sudo teacherbox update
```

Команда скачает свежий `compose.yaml` и новые образы и перезапустит портал; данные и `.env` остаются.

При установке вручную — в каталоге с `compose.yaml`:

```bash
curl -fsSLO https://raw.githubusercontent.com/verhoturkin/teacher-box/main/compose.yaml
docker compose pull
docker compose up -d --remove-orphans
```

Первая команда берёт свежий `compose.yaml` (в новых версиях он может измениться), вторая скачивает
новые образы. Если портал собран из исходников — `git pull` и
`docker compose -f compose.yaml -f compose.build.yaml up -d --build --remove-orphans`.

**Переход с `compose.split.yaml` (до 0.9.0).** Файл переименован в `compose.yaml` и берёт готовые
образы; проект и том данных (`teacherbox-data`) те же. В клоне репозитория выполните `git pull` и
`docker compose up -d --remove-orphans`, старые локальные образы можно удалить:
`docker image prune`. Клон больше не нужен: достаточно перенести `compose.yaml` и `.env` в любой
каталог и запускать команды оттуда. Чтобы обслуживать портал командой `teacherbox`, положите свой
`.env` в `/opt/teacher-box/` и запустите установщик — он оставит настройки как есть.

**Переход с `compose.single.yaml` (до 0.8.1).** Вариант «один контейнер» убран, данные остаются в
том же томе `teacherbox-data`. Обновитесь командами выше: `--remove-orphans` остановит и удалит
старый контейнер `app`, вместо него запустятся `backend` и `frontend`. Если перед порталом стоит
свой прокси с правилом `/livekit/` на `127.0.0.1:7880`, уберите это правило — теперь его выполняет
nginx контейнера `frontend`.

Перед обновлением сделайте резервную копию («Настройки» в меню пользователя → «Резервные копии» →
«Создать копию сейчас») и скачайте её. Миграции базы применяются автоматически при старте. Что
изменилось и что проверить после обновления —
[в журнале изменений](https://github.com/verhoturkin/teacher-box/blob/main/CHANGELOG.md).
