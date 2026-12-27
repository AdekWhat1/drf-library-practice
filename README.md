# Library Service API

REST API for a library: book stock, borrowings, Stripe payments, late fines and Telegram notifications.

## Features

- Book catalogue with stock: borrowing takes a copy, returning puts it back
- Borrowings with due dates; users see their own, staff can filter by user and status
- Stripe Checkout session for every borrowing
- Late returns create a fine: `overdue days × daily fee × 2`
- A book can't be returned while a payment is pending
- Telegram messages about new borrowings, returns, payments and fines
- Management command that reports overdue borrowings
- Email login with JWT, Swagger and ReDoc documentation

## Tech stack

Python 3.12 · Django 6 · Django REST Framework · SQLite · Stripe · Telegram Bot API · Simple JWT · drf-spectacular

## Run locally

Requires Python 3.12 or newer.

```bash
git clone https://github.com/AdekWhat1/drf-library-practice.git
cd drf-library-practice
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.sample .env
```

In `.env`, set `DEBUG=True`, any `DJANGO_SECRET_KEY` and your Stripe **test** keys. The Telegram variables are optional: leave them empty to turn notifications off.

```bash
python manage.py migrate
python manage.py populate_db
python manage.py createsuperuser
python manage.py runserver
```

| Page | URL |
| --- | --- |
| Swagger | http://127.0.0.1:8000/api/doc/swagger/ |
| ReDoc | http://127.0.0.1:8000/api/doc/redoc/ |
| Admin | http://127.0.0.1:8000/admin/ |

To pay in test mode, use card `4242 4242 4242 4242` with any future date and any CVC.

## API

| Endpoint | Description |
| --- | --- |
| `/api/users/register/`, `/api/users/me/`, `/api/users/token/` | Account and JWT tokens |
| `/api/books/` | Books |
| `/api/borrowings/` | Borrowings; filters `is_active`, `user_id` (staff) |
| `/api/borrowings/{id}/return/` | Return a book |
| `/api/payments/` | Payments |
| `/api/payments/success/?session_id=...` | Check the session in Stripe and mark the payment as paid |

Send the access token in the header: `Authorization: Bearer <token>`.

To report overdue borrowings, run `python manage.py check_overdue_borrowings`, for example daily from cron.

## Tests

```bash
coverage run manage.py test
coverage report
```

Stripe and Telegram are mocked, so no keys or network are needed.

## Next step

The success endpoint requires a JWT, so a plain browser redirect from Stripe can't confirm a payment. A Stripe webhook will replace it.
