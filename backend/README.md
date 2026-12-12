# Backend API

Django REST Framework API for the e-commerce application.

## Technologies

- Django 5.2
- Django REST Framework
- Simple JWT
- PostgreSQL/SQLite
- django-filter
- drf-spectacular
- Cloudinary
- Stripe and Razorpay

## Setup

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Create a `.env` file with the required settings:

```dotenv
ENV=DEV
DEBUG=True
SECRET_KEY=replace-with-a-long-random-secret
DATABASE_URL=
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:5173
CSRF_TRUSTED_ORIGINS=http://localhost:5173
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
LOGGING_ENABLED=true
LOG_LEVEL=INFO
FRONTEND_LOGS_ENABLED=true
```

The backend uses SQLite when `DATABASE_URL` is empty.

## API Routes

- `/api/auth/`
- `/api/roles/`
- `/api/products/`
- `/api/cart/`
- `/api/wishlist/`
- `/api/orders/`
- `/api/stripe/`
- `/api/frontend_logs/`

OpenAPI documentation is available at `/api/schema/swagger-ui/` and `/api/schema/redoc/`.

## Commands

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py test
python manage.py createsuperuser
gunicorn config.wsgi:application
```
