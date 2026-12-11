# Электронная библиотека

Автор: Басуев Артём, группа ПИН-252т.

Автономный учебный проект, собранный на практике ОмГТУ 2026. В одном окружении Docker Compose запускаются статический сайт на Nginx и сервисы мониторинга: Blackbox Exporter, Prometheus и Grafana.

## Состав проекта

- `site/` — страницы учебного сервиса (`index.html`, `info.html`, `style.css`).
- `Dockerfile` и `compose.yaml` — сборка образа сайта и запуск четырёх контейнеров в общей внутренней сети.
- `blackbox/blackbox.yml` — модуль `http_2xx` для проверки HTTP-ответов.
- `prometheus/prometheus.yml` и `prometheus/targets.yml` — опрос страниц `http://web/index.html` и `http://web/info.html` каждые 10 секунд.
- `grafana/` — автоматическое подключение источника данных Prometheus и готовой панели графиков «Мониторинг моего сайта».

## Запуск

1. Запустите сервисы:

```sh
docker compose up -d --build
docker compose ps
```

2. Проверьте адреса в браузере:
   - Сайт: `http://localhost:8081/` и `http://localhost:8081/info.html`
   - Prometheus (`Status -> Targets`): `http://localhost:9090/targets`
   - Grafana (открывается сразу в режиме просмотра, для входа администратора — `admin` / `admin`): `http://localhost:3000`

## Проверка реакции на сбой

Остановите контейнер сайта и посмотрите на графики в Grafana через 10–20 секунд:

```sh
docker compose stop web
```

Показатель `probe_success` упадёт с `1` до `0`. Верните контейнер в работу:

```sh
docker compose start web
```

Для полной остановки стенда выполните `docker compose down`.
