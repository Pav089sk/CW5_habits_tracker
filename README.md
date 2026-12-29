# Трекер полезных привычек (CW5)

REST API на Django + DRF. Запуск в Docker через docker compose.

## Развёрнутое приложение

http://46.21.246.156 # не актуально ВМ отключена

## Как проверить работу

### 1. Документация API

- Swagger: http://46.21.246.156/swagger/ # не актуально ВМ отключена
- Redoc: http://46.21.246.156/redoc/ # не актуально ВМ отключена


### 2. Админка

http://46.21.246.156/admin/ # не актуально ВМ отключена


### 3. Регистрация

```bash
curl -X POST http://46.21.246.156/users/register/ \
  -H "Content-Type: application/json" \
  -d '{"email": "example@example.com", "password": "Passw0rd!"}'
```

### 4. Авторизация (JWT)

Получить токен:

```bash
curl -X POST http://46.21.246.156/token/ \
  -H "Content-Type: application/json" \
  -d '{"username": "reviewer@example.com", "password": "Str0ngPassw0rd!"}'
```

В ответе придут `access` и `refresh`. Обновить токен:

```bash
curl -X POST http://46.21.246.156/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh": "<refresh_токен>"}'
```

Профиль текущего пользователя:

```bash
curl http://46.21.246.156/users/profile/ \
  -H "Authorization: Bearer <access_токен>"
```

### 5. Привычки

Все запросы к привычкам требуют заголовок:

```
Authorization: Bearer <access_токен>
```

Эндпоинты:

- `GET /api/habits/` — список своих привычек;
- `POST /api/habits/` — создать привычку;
- `GET /api/habits/<id>/` — детали;
- `PATCH /api/habits/<id>/` — изменить;
- `DELETE /api/habits/<id>/` — удалить;
- `GET /api/habits/public/` — публичные привычки (без токена).

Пример создания привычки с наградой:

```bash
curl -X POST http://46.21.246.156/api/habits/ \
  -H "Authorization: Bearer <access_токен>" \
  -H "Content-Type: application/json" \
  -d '{
    "place": "дом",
    "time": "07:00",
    "action": "зарядка",
    "is_pleasant": false,
    "reward": "кофе",
    "periodicity": 1,
    "execution_time": 120,
    "is_public": false
  }'
```

Пример создания приятной привычки (для связывания):

```bash
curl -X POST http://46.21.246.156/api/habits/ \
  -H "Authorization: Bearer <access_токен>" \
  -H "Content-Type: application/json" \
  -d '{
    "place": "дом",
    "time": "07:15",
    "action": "послушать любимую музыку",
    "is_pleasant": true,
    "is_public": true
  }'
```

Поля привычки: `place`, `time`, `action`, `is_pleasant`, `reward`, `linked_habit`, `periodicity`, `execution_time`, `is_public`.

## Валидация бизнес-логики (что проверить)

- нельзя одновременно указать `reward` и `linked_habit`;
- в `linked_habit` можно передать только приятную привычку (`is_pleasant = true`);
- у приятной привычки не может быть награды и связанной привычки;
- время выполнения — не больше 2 минут (`execution_time`);
- периодичность — от 1 до 7 дней;
- нельзя подписать на приятную привычку, созданную другим пользователем.

## CI/CD

Пайплайн GitHub Actions (`.github/workflows/deploy.yml`):

1. flake8 — линтер;
2. тесты Django (с PostgreSQL в service-контейнере);
3. автодеплой на ВМ по пушу в `main` или `deploy`.

## Локальный запуск

```bash
pip install poetry
poetry install
poetry run python manage.py migrate
poetry run python manage.py runserver
```

Переменные окружения — по образцу `.env.example`.

## Стек

Python 3.14, Django, DRF, SimpleJWT, PostgreSQL, Redis, Celery, Docker Compose, Gunicorn, GitHub Actions.
