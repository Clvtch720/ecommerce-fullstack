# Full-Stack E-Commerce Platform

A full-stack e-commerce application with a Django REST Framework API and a React/TypeScript storefront. It includes JWT authentication, role-based access, product management, cart and wishlist flows, order tracking, payment integrations, media storage, and API logging.

## Features

- User registration, login, logout, profile, and JWT refresh
- Customer and administrator roles
- Product listing, filtering, search, ordering, and pagination
- Shopping cart and wishlist management
- Stripe checkout and payment status handling
- Razorpay checkout support
- Order confirmation and order history
- Cloudinary product-image storage
- Django Admin and OpenAPI/Swagger documentation
- Frontend error reporting and request logging

## Stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router, MUI, Tailwind CSS, Axios, Stripe.js |
| Backend | Django 5.2, Django REST Framework, Simple JWT, django-filter, drf-spectacular |
| Data | SQLite for local development; PostgreSQL through `DATABASE_URL` |
| Services | Stripe, Razorpay, Cloudinary |

## Preview

<p align="center">
  <img src="docs/screenshots/thumbnail_e-commerce_PNG.png" alt="E-commerce application preview" width="700">
</p>

<p align="center">
  <img src="docs/screenshots/product-list.png" alt="Product listing" width="270">
  <img src="docs/screenshots/cart.png" alt="Shopping cart" width="270">
  <img src="docs/screenshots/checkout.png" alt="Checkout" width="270">
</p>

## Repository Structure

```text
ecommerce-fullstack/
├── backend/       # Django REST API
├── frontend/      # React and TypeScript client
└── docs/
    └── screenshots/
```

## Local Development

### Prerequisites

- Python 3.10 or newer
- Node.js 20 or newer
- npm

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
# Windows: .venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API uses SQLite when `DATABASE_URL` is not set.

Create `backend/.env` from the variables below:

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

API documentation is available at:

- `/api/schema/swagger-ui/`
- `/api/schema/redoc/`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Create `frontend/.env`:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
VITE_API_URL=http://127.0.0.1:8000
VITE_STRIPE_PUBLISHABLE_KEY=
VITE_RAZORPAY_KEY_ID=
VITE_LOGGING_ENABLED=false
VITE_LOG_LEVEL=info
VITE_FRONTEND_LOG_SAMPLE_RATE=1
VITE_APP_VERSION=development
```

The default Vite development URL is `http://localhost:5173`.

## Production Build

```bash
cd frontend
npm run build
```

The backend can be served with:

```bash
cd backend
gunicorn config.wsgi:application
```

Set `ENV=PROD`, `DEBUG=False`, `SECRET_KEY`, `DATABASE_URL`, allowed hosts, CORS origins, payment credentials, and Cloudinary credentials through the deployment environment.

## API Modules

| Module | Base route |
|---|---|
| Authentication | `/api/auth/` |
| Roles | `/api/roles/` |
| Products | `/api/products/` |
| Cart | `/api/cart/` |
| Wishlist | `/api/wishlist/` |
| Orders | `/api/orders/` |
| Payments | `/api/stripe/` |
| Frontend logs | `/api/frontend_logs/` |
