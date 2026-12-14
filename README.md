# Золота Рибка

Сайт для рибалок: сесії та улови, карта водойм, підбір снастей і поради.

Використано Python 3.13, Django 5.2.18 і PostgreSQL 16.

## Запуск у Docker (2 команди)

Створіть `.env` із шаблону та підніміть контейнери (`cp` працює і в bash, і в PowerShell):

```bash
cp .env.example .env
docker compose up --build
```

Після запуску застосунок доступний за адресою `http://localhost:8000/`. Міграції бази даних виконуються автоматично під час старту контейнера `web` після проходження `healthcheck` сервісу `db`.

Для фонового запуску додайте `-d`: `docker compose up --build -d`.

### Сервіси

| Сервіс | Образ / збірка | Порт | Де лежать дані |
| --- | --- | --- | --- |
| `web` | Збірка з `Dockerfile` (`python:3.13-slim`, multi-stage, `appuser`) | `8000:8000` (`http://localhost:8000`) | Код в образі (`/app`), медіафайли примонтовані з `./media` |
| `db` | `postgres:16-alpine` | `5432` (лише всередині мережі Compose) | Іменований Docker volume `postgres_data` (`/var/lib/postgresql/data`) |

### Контейнер і логи

- Відкрити інтерактивну оболонку в контейнері веб-сервісу:

  ```bash
  docker compose exec web bash
  ```

- Переглянути логи сервісів у реальному часі:

  ```bash
  docker compose logs -f
  docker compose logs -f web
  docker compose logs -f db
  ```

- Завантажити демонстраційні дані (логін `demo_fisher`, пароль `DemoFish123`):

  ```bash
  docker compose exec web python manage.py seed_demo_data
  ```

### Зупинка і збереження даних (`down` vs `down -v`)

- `docker compose down` зупиняє і видаляє контейнери та мережу Compose, але **зберігає** іменований volume `postgres_data`. Після наступного `docker compose up -d` усі створені записи в базі залишаються на місці.
- `docker compose down -v` додатково **видаляє всі volumes** разом із `postgres_data`, тобто повністю стирає базу даних; наступний запуск створить порожню БД і застосує міграції з нуля.

### Продакшн-варіант (`gunicorn`)

Для запуску з `gunicorn` та вимкненим `DJANGO_DEBUG`:

```bash
docker compose -f compose.yml -f compose.prod.yml up --build -d
```

### Що довелось змінити порівняно із запуском без Docker і чому

1. У [`config/settings.py`](config/settings.py) читання `SECRET_KEY`, `DEBUG` (через `DJANGO_DEBUG`, за замовчуванням вимкнено), `ALLOWED_HOSTS` і всіх параметрів бази даних переведено на `os.environ` без прописаних літералом адрес (`127.0.0.1`) чи паролів, а обов'язковий HTTPS-редирект (`SECURE_SSL_REDIRECT`) увімкнено лише для хмарного деплою (або через `DJANGO_SECURE_SSL_REDIRECT=1`), щоб локальний HTTP-запуск із `DJANGO_DEBUG=0` не ламався.
2. Усередині контейнера `127.0.0.1` вказує на сам контейнер, а не на окремий контейнер бази даних, тому в `.env.example` адресу `DB_HOST` задано як ім'я сервісу `db` у мережі Docker Compose.
3. Оскільки `depends_on` без перевірки стану не гарантує готовності PostgreSQL приймати з'єднання, у `compose.yml` для `db` додано `healthcheck` (`pg_isready`) і `condition: service_healthy`, а міграції запущено при старті контейнера `web` замість етапу збірки образу.

## Локальний запуск без Docker

1. Створіть середовище та встановіть залежності:

   ```powershell
   py -3.13 -m venv venv
   .\venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

2. Створіть PostgreSQL-базу `fishing_system`, скопіюйте `.env.example` у `.env` і змініть `DB_HOST=127.0.0.1` та параметри підключення.
3. Застосуйте міграції та запустіть сервер:

   ```powershell
   python manage.py migrate
   python manage.py runserver
   ```

## Деплой на Render + Neon

1. Створіть PostgreSQL-проєкт у Neon і скопіюйте його connection string.
2. Завантажте репозиторій у GitHub та створіть на Render новий Web Service з цього репозиторію (`render.yaml`).
3. У змінних середовища Render задайте `DATABASE_URL` та `SECRET_KEY`.

## Ключі сервісів у `.env`

- `GOOGLE_MAPS_API_KEY` — карта.
- `WEATHER_API` — погода.
- `OPENROUTER_API` і `OPENROUTER_MODEL` — поради ШІ (наприклад, `openai/gpt-4o-mini`).
- `GOOGLE_OAUTH2_KEY` і `GOOGLE_OAUTH2_SECRET` — вхід через Google.

Адреса повернення для Google OAuth: `http://127.0.0.1:8000/social-auth/complete/google-oauth2/`.
