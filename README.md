# OTP Authentication API

A REST API for user registration and login with **email OTP (one-time password) verification**, built with Django REST Framework, Redis, Celery and PostgreSQL.

## 📌 What it does

- A user registers with a name, email and password.
- The API generates a **6-digit OTP**, stores it in Redis and emails it asynchronously via Celery.
- Registration data is held **temporarily in Redis** — the user is written to the database **only after the OTP is verified**.
- Verified users can log in; sessions are stored in Redis.
- Built-in protection against abuse: request throttling, OTP attempt limits and resend cooldowns.

### Authentication flow

```
Register ──► OTP emailed ──► Verify OTP ──► User created ──► Login ──► Session (Redis)
                 ▲                │
                 └── Resend OTP ◄─┘ (if expired / not received)
```

## 🔌 API Endpoints

Base URL: `http://localhost:8000/api/`

| Method | Endpoint           | Description                                  |
|--------|--------------------|----------------------------------------------|
| POST   | `/api/register/`   | Start registration and send OTP to email     |
| POST   | `/api/verify/`     | Verify OTP and create the user               |
| POST   | `/api/resend-otp/` | Send a new OTP for a pending registration    |
| POST   | `/api/login/`      | Log in with email and password (session)     |
| POST   | `/api/logout/`     | Log out and clear the session                |
| —      | `/admin/`          | Django admin panel                           |

### `POST /api/register/`

```json
{
  "name": "John Doe",
  "email": "user@example.com",
  "password": "strongpassword"
}
```

- Password must be at least 8 characters.
- Returns `201` — `"OTP sent. Please verify your email"`.
- Returns `400` if the user already exists or input is invalid.
- Throttled to **5 requests/hour** per client.
- Pending registration data expires in **10 minutes**.

### `POST /api/verify/`

```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

- Returns `201` with `user_id` and `email` on success.
- Returns `400` if the OTP is invalid/expired or registration data is missing.
- Returns `429` after **5 failed attempts**.

### `POST /api/resend-otp/`

```json
{
  "email": "user@example.com"
}
```

- Works only while a registration is pending.
- **30-second** cooldown between requests (`429`).
- Maximum **3 resends** per 10 minutes (`429`).

### `POST /api/login/`

```json
{
  "email": "user@example.com",
  "password": "strongpassword"
}
```

- Returns `200` — `"Login successful"` and creates a session.
- Returns `404` if the user is not found, `400` on wrong password.

### `POST /api/logout/`

No body. Clears the current session.

## 🔐 Security details

| Feature              | Value                                    |
|----------------------|------------------------------------------|
| OTP format           | 6 digits, generated with `secrets`       |
| OTP lifetime         | 2 minutes                                |
| Max verify attempts  | 5 per OTP window                         |
| Resend cooldown      | 30 seconds                               |
| Max resends          | 3 per 10 minutes                         |
| Register throttle    | 5 per hour                               |
| Global anon throttle | 100 per day                              |
| Password storage     | Hashed with Django `make_password()`     |
| Email delivery       | Async Celery task, 3 retries (30s delay) |

## 🛠 Tech Stack

- **Python 3.13**
- **Django 6** + **Django REST Framework**
- **PostgreSQL 14** — main database
- **Redis 8** — OTP storage, cache, sessions, Celery broker/result backend
- **Celery** — asynchronous email sending
- **SMTP (Gmail)** — email delivery
- **Docker** & **Docker Compose**, **Makefile** helpers

## 📁 Project Structure

```
.
├── config/                 # Django project (settings, urls, celery)
├── src/apps/Users/
│   ├── api/
│   │   ├── urls.py
│   │   └── views/          # register, verify, login, logout, resend_otp
│   ├── serializer/         # Input validation
│   ├── utils/
│   │   ├── otp.py          # OTP generation, limits, Redis helpers
│   │   └── email.py        # Email sending
│   ├── models.py           # User model
│   ├── redis_client.py     # Redis connection
│   └── tasks.py            # Celery tasks
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── requirements.txt
```

## ⚙️ Configuration

The app reads its configuration from a `.env` file in the project root. A template with all variable names is provided in [`.env.example`](.env.example) — copy it to `.env` and fill in your own values (**never commit real secrets**; `.env` is git-ignored):

| Variable               | Description                                   |
|------------------------|-----------------------------------------------|
| `SECRET_KEY`           | Django secret key                             |
| `DEBUG`                | `True` / `False`                              |
| `ALLOWED_HOSTS`        | Comma-separated hosts, e.g. `localhost,127.0.0.1` |
| `EMAIL_HOST_USER`      | SMTP sender email                             |
| `EMAIL_HOST_PASSWORD`  | SMTP app password                             |
| `REDIS_HOST`           | Redis host (`localhost`, or `redis` in Docker) |
| `REDIS_PORT`           | Redis port (default `6379`)                   |
| `REDIS_DB`             | Redis DB index (default `0`)                  |
| `DATABASES_ENGINE`     | e.g. `django.db.backends.postgresql`          |
| `DATABASES_NAME`       | Database name                                 |
| `DATABASES_USER`       | Database user                                 |
| `DATABASES_PASSWORD`   | Database password                             |
| `DATABASES_HOST`       | Database host (`localhost`, or `postgres` in Docker) |
| `DATABASES_PORT`       | Database port (default `5432`)                |

## 🚀 Installation & Running

### Option 1: Docker (recommended)

```bash
git clone https://github.com/faxriddinprof/OTP-Authentication-API.git
cd OTP-Authentication-API

# Create .env from the template and fill in your own values
cp .env.example .env

make build      # docker compose build
make up         # start postgres, redis, web, celery
```

The API will be available at `http://localhost:8000/`. Migrations run automatically on start.

Useful commands:

```bash
make up-d             # run in background
make logs             # follow all logs
make createsuperuser  # create an admin user
make test             # run tests
make down             # stop services
```

### Option 2: Local

Requirements: Python 3.13, PostgreSQL and Redis running locally.

```bash
git clone https://github.com/faxriddinprof/OTP-Authentication-API.git
cd OTP-Authentication-API

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Create .env from the template and fill in your own values
cp .env.example .env

python manage.py migrate
python manage.py runserver
```

In a second terminal, start the Celery worker (needed for sending emails):

```bash
celery -A config worker -l info
```

## 🗄️ Data Model

```python
class User(models.Model):
    name     = CharField(max_length=255)
    email    = EmailField(unique=True)
    password = CharField(max_length=255)   # hashed
    tg_id    = CharField(unique=True, null=True, blank=True)
```
