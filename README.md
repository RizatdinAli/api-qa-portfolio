# api-qa-portfolio — Restful Booker

Учебный проект по тестированию REST API. Показывает практический навык: проектирование
позитивных и негативных проверок, работу с коллекцией Postman, запуск через Newman и CI.

**Стенд:** [Restful Booker](https://restful-booker.herokuapp.com/) — публичный учебный API.
Он не связан с реальными бронированиями; `admin` / `password123` — документированные тестовые данные.

## Стек

- Postman Collection v2.1
- Newman 6.2.3
- JavaScript-проверки (`pm.test`, `pm.expect`)
- GitHub Actions

## Что проверяется

| Область | Проверки |
|---|---|
| Health | `GET /ping` → 201, тело `Created` |
| Auth | токен по валидным данным; невалидный пароль не возвращает токен и содержит `Bad credentials` |
| Create | `POST /booking` → 200, числовой `bookingid`, ответ повторяет отправленные поля |
| Read | `GET /booking/{id}` → 200, поля совпадают с созданными |
| Filter | `GET /booking?firstname=...&lastname=...` → 200, созданная бронь есть в выдаче |
| Update | `PUT` с токеном → 200, поля обновлены; `PATCH` меняет только `additionalneeds` |
| Delete | `DELETE` с токеном → 201; повторный `GET` → 404 |
| Negative | несуществующий id → 404; `PUT` без токена → 403 |

В коллекции **12 запросов** и **25 assertions**. Сценарий создания → изменения → удаления
очищает за собой тестовые данные. Для каждого запуска генерируется уникальное имя,
поэтому фильтрация не зависит от других пользователей стенда.

## Запуск

Требуется Node.js 18+.

```bash
npm ci
npm test
```

Или напрямую через Newman:

```bash
npx newman run postman/restful-booker.postman_collection.json \
  -e environments/restful-booker.postman_environment.json
```

После запуска создаются:

- `reports/newman-report.json`
- `reports/newman-junit.xml`
- `reports/newman-summary.md` — краткий итог запуска

## Результат прогона

Актуальный результат: **[reports/newman-summary.md](reports/newman-summary.md)**.
В CI сценарий запускается автоматически из [.github/workflows/api-tests.yml](.github/workflows/api-tests.yml),
отчёт загружается артефактом.

## Структура

```text
.
├── postman/
│   └── restful-booker.postman_collection.json
├── environments/
│   └── restful-booker.postman_environment.json
├── docs/
│   ├── test-approach.md
│   └── known-observations.md
├── reports/
│   ├── newman-report.json
│   ├── newman-junit.xml
│   └── newman-summary.md
├── .github/workflows/api-tests.yml
├── package.json
└── package-lock.json
```

## Что демонстрирует проект

- понимание REST, HTTP-методов, статус-кодов и JSON;
- тестирование CRUD-цепочки и состояния ресурса;
- негативные проверки и проверки авторизации;
- умение работать с Postman/Newman и CI;
- аккуратную работу с тестовыми данными: динамические переменные и очистка после сценария.

## Ограничения

- Проверяется публичный демо-стенд; его поведение может измениться без предупреждения.
- Тестируется функциональность API, а не UI.
- Нагрузочное тестирование, fuzzing и проверка безопасности не входят в проект.
