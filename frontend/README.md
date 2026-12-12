# Frontend

React and TypeScript storefront for the e-commerce application.

## Technologies

- React 19
- TypeScript
- Vite
- React Router
- MUI
- Tailwind CSS
- Axios
- Stripe.js

## Setup

```bash
cd frontend
npm install
npm run dev
```

Create `.env`:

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

## Commands

```bash
npm run dev
npm run build
npm run lint
npm run preview
```
