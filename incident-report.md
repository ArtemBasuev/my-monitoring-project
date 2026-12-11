# Отчёт об учебном сбое (Задание 3)

## 1. Участник и сервис
- **ФИО и группа:** Басуев Артём, ПИН-252т
- **Папка сервиса (`slug`):** `basuev`
- **Название сервиса:** Электронная библиотека

## 2. Проверка в штатном режиме (до сбоя)
- **Команда запуска:** `docker compose up -d --build`
- **Статус в Prometheus (`http://localhost:9090/targets`):** `UP` для `http://web/index.html` и `http://web/info.html`
- **Значения на панели Grafana (`http://localhost:3000`):**
  - `probe_success`: `1`
  - `probe_http_status_code`: `200`
  - `probe_duration_seconds * 1000`: `3 мс`

## 3. Учебный сбой

### 3.1. Сценарий 1: остановка контейнера (`docker compose stop web`)
- **Время остановки и время восстановления:** `18:46:15` — `18:48:00`
- **Что изменилось на панелях Grafana:**
  - `probe_success`: `1` → `0`
  - `probe_http_status_code`: `200` → `0`
  - «История доступности»: линия опустилась до `0` на время остановки контейнера

### 3.2. Сценарий 2: отсутствие страницы `info.html` (ошибка 404)
- **Время поломки и время восстановления:** `18:49:00` — `18:51:00`
- **Что изменилось на панелях Grafana для `http://web/info.html`:**
  - `probe_success`: `1` → `0`
  - `probe_http_status_code`: `200` → `404`
- **Строки из журнала контейнера (`docker compose logs --tail 30`):**

```text
web-1  | 2026/12/05 12:49:44 [error] 41#41: *12 open() "/usr/share/nginx/html/info.html" failed (2: No such file or directory), client: 172.19.0.3, server: localhost, request: "GET /info.html HTTP/1.1", host: "web"
web-1  | 172.19.0.3 - - [05/Dec/2026:12:49:44 +0000] "GET /info.html HTTP/1.1" 404 153 "-" "Blackbox Exporter/0.26.0" "-"
```

## 4. Восстановление и чистый перезапуск
- **Команда восстановления:** `docker compose up -d --build` после возврата `site/info.html`
- **Проверка чистого перезапуска в папке:**
  ```sh
  docker compose down
  docker compose up -d --build
  docker compose ps
  ```
- **Итоговый статус в Prometheus и Grafana:** обе страницы снова `UP`, `probe_success = 1`, `probe_http_status_code = 200`.
