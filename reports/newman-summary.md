# Результат прогона Newman

**Коллекция:** Restful Booker — API QA Portfolio  
**Окружение:** Restful Booker — QA  
**Начало:** 1798028954575  
**Завершение:** 1798028957801  

## Итог

- Запросов выполнено: **12**, ошибок выполнения: **0**
- Assertions: **25**, пройдено: **25**, провалено: **0**
- Период выполнения: **3226 мс**
- Среднее время ответа: **186 мс**

## Запросы

| Метод | Запрос | HTTP | Время, мс | Assertions |
|---|---|---:|---:|---|
| GET | GET /ping — health check | 201 | 567 | 2 |
| POST | POST /auth — get token | 200 | 155 | 2 |
| POST | POST /auth — invalid credentials | 200 | 150 | 3 |
| POST | POST /booking — create booking | 200 | 150 | 3 |
| GET | GET /booking/{id} — read created booking | 200 | 152 | 2 |
| GET | GET /booking?firstname=... — filter | 200 | 151 | 3 |
| PUT | PUT /booking/{id} — full update | 200 | 150 | 2 |
| PATCH | PATCH /booking/{id} — partial update | 200 | 151 | 3 |
| DELETE | DELETE /booking/{id} — delete booking | 201 | 152 | 2 |
| GET | GET /booking/{id} — deleted booking returns 404 | 404 | 152 | 1 |
| GET | GET /booking/{missing id} — 404 | 404 | 152 | 1 |
| PUT | PUT /booking/{id} — without token is rejected | 403 | 153 | 1 |

> Отчёт сформирован автоматически из `newman-report.json` после реального прогона 23.12.2026. Публичный демо-стенд может менять поведение со временем; для повторного подтверждения выполните `npm test`.
