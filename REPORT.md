# Отчёт по лабораторной работе «CI/CD: от коммита до деплоя»

**Кузнецов Дмитрий, МИНДА261, «Инженерия данных»**  
[Репозиторий работы](https://github.com/tasmbot/pipeline-lab) · [GitHub Actions](https://github.com/tasmbot/pipeline-lab/actions) · [Образы GHCR](https://github.com/tasmbot/pipeline-lab/pkgs/container/pipeline-lab/versions)

**Цель:** настроить CI для Flask-приложения, публиковать проверенные Docker-образы и разворачивать конкретную версию через Artifactory с возможностью отката без пересборки.

**Схема:** коммит или Git-тег → Ruff и pytest → сборка → Trivy → публикация в GHCR → smoke-тест → Artifactory staging → promotion в release → Docker Compose.

## Занятие 1. Базовый пайплайн

[Условия занятия 1](https://github.com/vladoky/pipeline-lab-students/blob/main/lesson1/README.md)

### Шаги 0–1. Репозиторий и локальный тест

Работа велась в форке учебного репозитория. Поэтому на начальном скриншоте видны стартовые файлы, а не пустой репозиторий. Локально команда `pytest app/tests -v` прошла три теста. Проверяются HTTP-ответ корневого маршрута, наличие версии и тело ответа `/health`.

![Исходное состояние форка](./step0.png)

### Шаги 2–3. CI и сборка Docker-образа

Первый [зелёный прогон lint и тестов](https://github.com/tasmbot/pipeline-lab/actions/runs/50633516949). В workflow `on` задаёт события запуска, `jobs` перечисляет джобы, а `runs-on` определяет среду выполнения. `uses` вызывает готовый action, например checkout или настройку Python; `run` выполняет команды, например Ruff и pytest.

Джоба сборки зависит от `lint-test` через `needs`: нет смысла публиковать образ, если проверка кода не прошла. `github.sha` указывает на проверяемый коммит. Тег с хэшем позволяет связать образ с конкретной ревизией, тогда как `latest` меняет своё значение после новых публикаций.

![Lint и все три теста прошли](./step2.png)

### Шаг 4. Сканирование Trivy

Trivy проверяет пакеты внутри образа. CVE — идентификатор известной уязвимости, а severity — уровень её серьёзности. В первой конфигурации порог был `CRITICAL`, а `exit-code: "1"` останавливал пайплайн при находках этого уровня. Базовый образ заменён с `python:3.8-slim` на `python:3.12-slim`, чтобы перейти на более свежие пакеты.

Ссылки на [красный прогон после добавления Trivy](https://github.com/tasmbot/pipeline-lab/actions/runs/50634370474) и [зелёный прогон после обновления образа](https://github.com/tasmbot/pipeline-lab/actions/runs/50635006012).

![Первый прогон Trivy завершился ошибкой](./step4.png)
![Таблица CVE](./trivy.png)
![Зелёный прогон после обновления образа](./step4_2.png)


### Шаг 5. Публикация в GHCR

Git хранит исходники и историю изменений. GHCR хранит готовые Docker-образы, которые можно скачать и запустить без сборки. На этом этапе один образ публиковался под двумя тегами: хэш коммита для точного выбора сборки и `latest` для получения текущей сборки основной ветки. [Прогон публикации](https://github.com/tasmbot/pipeline-lab/actions/runs/50635471103).

![У одного образа в GHCR два тега: latest и хэш коммита](./step5.png)

### Шаги 6–7. Artifactory и деплой

Docker-remote `docker-ghcr` обращается к GHCR, а виртуальный репозиторий `docker` выдаёт образ клиенту через Artifactory. Загруженный через этот путь образ появляется в кэше remote. На Apple Silicon для опубликованного amd64-образа использовано `platform: linux/amd64`. Порт приложения в контейнере — 8000, на хосте — 8080.

![Манифест образа latest в docker-ghcr-cache](./step6.png)

```
{"service":"demo-app","version":"bbdbf04d50f6a723fe98180969f629e131d60c94"}
NAME       IMAGE                                                                                 COMMAND                  SERVICE   CREATED         STATUS         PORTS
demo-app   localhost:8081/docker/tasmbot/pipeline-lab:bbdbf04d50f6a723fe98180969f629e131d60c94   "python -m flask --a…"   app       3 seconds ago   Up 2 seconds   0.0.0.0:8080->8000/tcp, [::]:8080->8000/tcp
```

## Занятие 2. Задания 01–08

[Условия занятия 2](https://github.com/vladoky/pipeline-lab-students/tree/main/lesson2)

### Task 01. Кэширование

Добавлен кэш pip с ключом, зависящим от `app/requirements-dev.txt`, и кэш слоёв Docker через Buildx (`type=gha`, экспорт `mode=max`). На повторном прогоне неизменившиеся зависимости и слои не нужно скачивать или собирать заново. По двум прогонам время джобы Docker сократилось с **62 до 36 секунд** (примерно на 42%). Это сравнение двух запусков, а не среднее время.

```
cache: pip
cache-dependency-path: app/requirements-dev.txt
cache-from: type=gha
cache-to: type=gha,mode=max
```

Сравнение: [первый прогон](https://github.com/tasmbot/pipeline-lab/actions/runs/50651219938/job/156293096984) · [повторный прогон](https://github.com/tasmbot/pipeline-lab/actions/runs/50651529604/job/156294031124).

В Docker Build Summary доля кэшированных шагов выросла с **0% до 33%**, а время самой сборки сократилось с **15 до 5 секунд**. Длительности всей джобы и самой сборки не следует смешивать.

![Первый запуск: Docker 62 с, кэш 0%](./pro01.png)

![Повторный запуск: Docker 36 с, кэш 33%](./pro01_2.png)

### Task 02. Автоматические теги и версия приложения

```yaml
- name: Generate image tags
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/tasmbot/pipeline-lab
    flavor: latest=false
    tags: |
      type=sha
      type=semver,pattern={{version}}
      type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
```

Тег `sha-…` привязывает сборку к коммиту. Git-тег `v0.1.0` даёт тег образа `0.1.0`, а `latest` обновляется только на `main`. В `APP_VERSION` для ветки передаётся полный SHA, для релиза — версия без префикса `v`. [Релизный прогон v0.1.0](https://github.com/tasmbot/pipeline-lab/actions/runs/50652921318).

![Теги образа 0.1.0, sha-5e53d47 и latest в GHCR](./pro02.png)

![Успешный Actions-прогон по Git-тегу v0.1.0](./pro02_2.png)

Проверка версии на запущенном контейнере: при повторном деплое того же образа `0.1.0` в Task 07 `curl` вернул фактический ответ `{"service":"demo-app","version":"0.1.0"}`. См. вывод отката ниже.

### Task 03. HIGH и находки без исправлений

```yaml
severity: 'CRITICAL,HIGH'
ignore-unfixed: true
exit-code: "1"
```

После добавления HIGH в отчёт попадают уязвимости, для части которых может не существовать исправленной версии пакета. Такие проблемы нельзя устранить простым обновлением. `ignore-unfixed` исключает из блокирующего прогона записи без доступного фикса, но не устраняет уязвимости.

По фактическому `Report Summary` второго прогона осталось **0 находок с доступным исправлением** для Debian 13.8 и проверенных Python-пакетов. Поэтому для Task 03 ничего не обновлялось в Dockerfile и не добавлялись исключения CVE. В Task 08 файл `.trivyignore` содержит только комментарий, без идентификаторов: "Исключений нет: Trivy не нашёл HIGH/CRITICAL с доступным исправлением."

Фрагмент фактической сводки второго прогона (сокращено до названий целей и числа находок):

| Цель | Найдено |
|---|---:|
| Образ `ghcr.io/tasmbot/pipeline-lab:latest` (Debian 13.8) | 0 |
| blinker 1.9.0 | 0 |
| click 8.5.1 | 0 |
| Flask 3.0.3 | 0 |
| itsdangerous 2.2.0 | 0 |

[Первый прогон](https://github.com/tasmbot/pipeline-lab/actions/runs/50653690061) · [Второй прогон](https://github.com/tasmbot/pipeline-lab/actions/runs/50654327912).

### Task 04. Диагностика сломанного workflow

| Ошибка | Правка |
|---|---|
| GitHub не мог разобрать YAML до старта джоб: шаг Ruff имел лишний отступ. | Выровнен `- run: ruff check app` по соседним элементам `steps`. |
| Docker не принимал имя репозитория образа `DEMO-APP` с заглавными буквами. | Имя изменено на `demo-app`. |
| При публикации в GHCR не хватало авторизации. | Перед публикацией добавлен `docker/login-action` с `GITHUB_TOKEN`; workflow уже имел `packages: write`. |

[Первый красный запуск](https://github.com/tasmbot/pipeline-lab/actions/runs/50655423332) · [Зелёный учебный запуск после трёх правок](https://github.com/tasmbot/pipeline-lab/actions/runs/50658269769). В финальной версии учебный `broken.yml` удалён.

![Зелёный прогон учебного broken.yml после исправлений](./pro04.png)

### Task 05. Smoke-тест опубликованного образа

Smoke зависит от джобы публикации, скачивает точный `sha-…` из GHCR и запускает контейнер. Проверка `/health` повторяется, если контейнер ещё стартует. Проверка `/` сравнивает фактическую версию с `APP_VERSION` сборки. При временном `HTTP 500` в `/health` smoke падает; после возврата штатного ответа проходит.

```yaml
smoke:
  needs: docker
  runs-on: ubuntu-latest
  permissions:
    packages: read
  steps:
    - name: Log in to GHCR
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    - name: Run and check the published image
      env:
        EXPECTED_VERSION: ${{ needs.docker.outputs.app-version }}
      run: |
        image="ghcr.io/tasmbot/pipeline-lab:sha-${GITHUB_SHA:0:7}"
        docker pull "$image"
        docker run -d --name smoke-app -p 8000:8000 "$image"
        curl -fsS --retry 5 --retry-delay 2 --retry-all-errors --max-time 5 \
          http://localhost:8000/health || { docker logs smoke-app; exit 1; }
        curl -fsS http://localhost:8000/ | jq -e --arg version "$EXPECTED_VERSION" '.version == $version'
```

[Намеренный HTTP 500](https://github.com/tasmbot/pipeline-lab/actions/runs/50660073975/job/156321106676) · [Зелёный после возврата](https://github.com/tasmbot/pipeline-lab/actions/runs/50660391333/job/156322058059).

![Красный smoke: HTTP 500 на health](./pro05.png)

![После возврата штатного ответа lint-test, docker и smoke зелёные](./pro05_2.png)


### Task 06. Promotion: staging → release

Версию `0.1.0` загрузили из GHCR в `docker-staging-local`. Из staging образ копируется в `docker-release-local` внутри Artifactory, без пересборки и без повторной публикации с компьютера. `--source-tag` выбирает версию, `--copy` оставляет копию в staging.

```bash
jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=0.1.0 --copy --server-id=pipeline-jcr
jf rt s 'docker-release-local/pipeline-lab/0.1.0/**' --server-id=pipeline-jcr
```

Настройка деплоя (секция сервиса):

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:0.1.0
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**Почему не прямой push в release?** Проверки и публикация кандидатов происходят в staging. После проверки в release попадает тот же образ, а не новая сборка или случайный образ с компьютера разработчика. Разделение прав на staging и release позволяет сделать этот порядок обязательным.

![Версия 0.1.0 присутствует в docker-release-local](./pro06.png)

```
21:10:40 [🔵Info] Promoted image pipeline-lab to: docker-release-local repository.
21:10:40 [🔵Info] Searching artifacts...
21:10:40 [🔵Info] Found 10 artifacts.
[
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__8a6e42ff463f8ca702ae3b8bb4e40e390aa80833dd8c68188e459febab6d8366",
    "type": "file",
    "size": 4992994,
    "created": "2026-12-20T18:10:22.038Z",
    "modified": "2026-12-20T18:10:22.038Z",
    "sha1": "f31d2dfb46b49e11ebe2e296b065536ba259349f",
    "sha256": "8a6e42ff463f8ca702ae3b8bb4e40e390aa80833dd8c68188e459febab6d8366",
    "md5": "a405ccd58b64c5a62359d2de082bc63a",
    "props": {
      "sha256": [
        "8a6e42ff463f8ca702ae3b8bb4e40e390aa80833dd8c68188e459febab6d8366"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__f17ef3ee7f2d9f33c53ed6b8ee69723844113e99e4ea31a7863c4388b3e46362",
    "type": "file",
    "size": 7257,
    "created": "2026-12-20T18:10:22.044Z",
    "modified": "2026-12-20T18:10:22.044Z",
    "sha1": "2c3b8eac80718333aaa752ab6f0c02ec89379ece",
    "sha256": "f17ef3ee7f2d9f33c53ed6b8ee69723844113e99e4ea31a7863c4388b3e46362",
    "md5": "0e00555a4ce84f1cb607964c079736ca",
    "props": {
      "sha256": [
        "f17ef3ee7f2d9f33c53ed6b8ee69723844113e99e4ea31a7863c4388b3e46362"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__363c626b4fb51988b4796a360f42e6a09d961b6ca4de6e18e28e860b01623e74",
    "type": "file",
    "size": 1003,
    "created": "2026-12-20T18:10:22.001Z",
    "modified": "2026-12-20T18:10:22.001Z",
    "sha1": "571b1a15cfd119fe55999a9f01d25011ec0275ee",
    "sha256": "363c626b4fb51988b4796a360f42e6a09d961b6ca4de6e18e28e860b01623e74",
    "md5": "2fd3f5c574be479b5de5c75b2a7cc132",
    "props": {
      "sha256": [
        "363c626b4fb51988b4796a360f42e6a09d961b6ca4de6e18e28e860b01623e74"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b",
    "type": "file",
    "size": 29929815,
    "created": "2026-12-20T14:39:59.362Z",
    "modified": "2026-12-19T02:25:09.000Z",
    "sha1": "d5d8f867fd2b8693ab78820d013be29d89089dd6",
    "sha256": "95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b",
    "md5": "5a096e47769c501b7a7d67368889ead9",
    "props": {
      "sha256": [
        "95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/manifest.json",
    "type": "file",
    "size": 1811,
    "created": "2026-12-20T18:10:22.238Z",
    "modified": "2026-12-20T18:10:22.238Z",
    "sha1": "5b5a84109b5b2237b77c678fade23a209a2c2fb0",
    "sha256": "17a09b43ecefd62086cac631bdd702a97523b8a96e1142557ebf783cab1f589c",
    "md5": "139613a15b8f37b9c41e7923c9f28151",
    "props": {
      "artifactory.content-type": [
        "application/vnd.oci.image.manifest.v1+json"
      ],
      "docker.architecture": [
        "amd64"
      ],
      "docker.config.media.type": [
        "application/vnd.oci.image.config.v1+json"
      ],
      "docker.manifest": [
        "0.1.0"
      ],
      "docker.manifest.digest": [
        "sha256:17a09b43ecefd62086cac631bdd702a97523b8a96e1142557ebf783cab1f589c"
      ],
      "docker.manifest.type": [
        "application/vnd.oci.image.manifest.v1+json"
      ],
      "docker.os": [
        "linux"
      ],
      "docker.repoName": [
        "pipeline-lab"
      ],
      "oci.artifact.type": [
        "application/vnd.oci.image.config.v1+json"
      ],
      "sha256": [
        "17a09b43ecefd62086cac631bdd702a97523b8a96e1142557ebf783cab1f589c"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__068ab2ad60e90aa40dedb24140bd71cd193ead85e77f8cd0b0d3e74bfc468c7d",
    "type": "file",
    "size": 93,
    "created": "2026-12-20T18:10:22.041Z",
    "modified": "2026-12-20T18:10:22.041Z",
    "sha1": "a500336e3fe148afe9109939decbb9b0bb8203b8",
    "sha256": "068ab2ad60e90aa40dedb24140bd71cd193ead85e77f8cd0b0d3e74bfc468c7d",
    "md5": "fe9796b76fda66f02dd6305a00668e5e",
    "props": {
      "sha256": [
        "068ab2ad60e90aa40dedb24140bd71cd193ead85e77f8cd0b0d3e74bfc468c7d"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964",
    "type": "file",
    "size": 12125748,
    "created": "2026-12-20T14:40:03.682Z",
    "modified": "2026-12-19T05:07:58.000Z",
    "sha1": "c15a3a9d88967a95aeedd6a66fd1e54e44980d43",
    "sha256": "00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964",
    "md5": "e6bcdeb2d414b6aeed2237304dc989ed",
    "props": {
      "sha256": [
        "00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158",
    "type": "file",
    "size": 248,
    "created": "2026-12-20T14:39:59.957Z",
    "modified": "2026-12-19T05:07:58.000Z",
    "sha1": "64b7fac40a352ed0c8b6213097452a978552a8c2",
    "sha256": "7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158",
    "md5": "325d628c0f849cc2b067e9a322e29926",
    "props": {
      "sha256": [
        "7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd",
    "type": "file",
    "size": 1249871,
    "created": "2026-12-20T14:39:59.299Z",
    "modified": "2026-12-19T05:07:56.000Z",
    "sha1": "01b1f7abfcd3029a1ee2078629670af01f6ca621",
    "sha256": "a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd",
    "md5": "39b5e8080174ed41a41fb0ee1b975d77",
    "props": {
      "sha256": [
        "a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd"
      ]
    }
  },
  {
    "path": "docker-release-local/pipeline-lab/0.1.0/sha256__21dbc796610319bdd0d83a01d41ac2c0896372f11d7edeee45133439468d5512",
    "type": "file",
    "size": 158,
    "created": "2026-12-20T18:10:22.001Z",
    "modified": "2026-12-20T18:10:22.001Z",
    "sha1": "d06a7458076ad9e4a3fad17a6f2a211fc24613cc",
    "sha256": "21dbc796610319bdd0d83a01d41ac2c0896372f11d7edeee45133439468d5512",
    "md5": "709d3dfd711a1f003f8fd74cc5ad1ecd",
    "props": {
      "sha256": [
        "21dbc796610319bdd0d83a01d41ac2c0896372f11d7edeee45133439468d5512"
      ]
    }
  }
]
```

### Task 07. Откат

Сначала разворачивается новая версия `0.1.1` ([релизный прогон](https://github.com/tasmbot/pipeline-lab/actions/runs/50662147418)). Для отката меняется только тег в `docker-compose.deploy.yml`: `0.1.1` → `0.1.0` в том же release-репозитории.

```bash
start=$(date +%s)
docker compose -f docker-compose.deploy.yml pull app &&
docker compose -f docker-compose.deploy.yml up -d app &&
curl -fsS --retry 5 --retry-delay 2 --retry-all-errors --max-time 5 http://localhost:8080/ &&
printf '\nОткат: %s с\n' "$(( $(date +%s) - start ))"
```

1. **Время.** Замер отката включает получение образа, запуск контейнера и проверку HTTP. Прогон Actions по `v0.1.1` занял **1 мин 34 с**; это время CI, не полный выпуск с локальным деплоем. Откат не ждёт линтера, тестов, сканирования и новой сборки.
2. **Без реестра.** Пришлось бы взять старый код и собирать его на сервере. Это медленнее; изменившийся базовый образ или пакеты могут привести к результату, отличному от ранее проверенного.
3. **Тег.** `latest` подвижен и может указывать на проблемную сборку. Не перезаписываемые теги версии или коммита позволяют выбрать известный образ; digest фиксирует образ ещё точнее.

**Фактический вывод из терминала VS Code:**

```text
До отката:
{"message":"Rollback demo","service":"demo-app","version":"0.1.1"}

После отката:
{"service":"demo-app","version":"0.1.0"}
Откат: 5 с
```

Откат занял **5 секунд** против **94 секунд** релизного CI. Замер включает ожидание первого успешного HTTP-ответа; CI и локальный откат измерены отдельно.

### Task 08. Полный цикл

[Зелёный прогон main](https://github.com/tasmbot/pipeline-lab/actions/runs/50663233911) · [Зелёный прогон v1.0.0](https://github.com/tasmbot/pipeline-lab/actions/runs/50663571080) · [Compose релиза](https://github.com/tasmbot/pipeline-lab/blob/v1.0.0/docker-compose.deploy.yml).

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:1.0.0
    platform: linux/amd64
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

| Пункт проверки | Подтверждение |
|---|---|
| Лишних workflow нет | ![В .github/workflows остался только ci.yml](./pro08_1.png) |
| Причина отсутствия исключений описана | ![Комментарий в .trivyignore](./pro08_trivyignore.png) |
| CI зелёный на ветке и теге | ![Успешный прогон main](./pro08_2.png) ![Успешный прогон v1.0.0](./pro08_3.png) |
| Деплой настроен на release Artifactory | ![Образ 1.0.0 из docker-release-local в Compose](./pro08_deploy.png) |
| Откат занимает меньше минуты | До отката приложение вернуло `1.0.1`, после отката — `1.0.0`. Замер от начала pull до первого ответа с версией 1.0.0: **4 секунды**. ![Ответы до и после отката и фактический замер](./pro08_6.png) |

**Публикация и кэширование образа 1.0.0**

![Теги 1.0.0 и sha-2cc902e в GHCR](./pro08_4.png)

![Образ 1.0.0 в docker-ghcr-cache](./pro08_5.png)

**Фактический вывод релизного деплоя (сокращено):**

```text
21:34:11 [Info] Promoted image pipeline-lab to: docker-release-local repository.

curl /health: {"status":"ok"}
curl /: {"message":"Rollback demo","service":"demo-app","version":"1.0.0"}

docker compose ps (сервис app, выбранные столбцы):
NAME       IMAGE                                                   SERVICE  STATUS
demo-app   localhost:8081/docker-release-local/pipeline-lab:1.0.0   app      Up 2 seconds
```

Первая попытка запроса получила сброс соединения при старте контейнера; повторная завершилась успешно.

## Вывод

Пайплайн отделяет проверку кода, сборку, проверку запущенного контейнера и допуск готового образа в release. Для смены версии или отката меняется ссылка на сохранённый образ, а не исходный код.
