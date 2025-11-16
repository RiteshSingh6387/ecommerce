# E‑Commerce

This project is a MERN-stack e‑commerce demo that provides a production‑oriented backend (Node/Express + MongoDB) with a lightweight React frontend. It implements product management, user auth (JWT + role access), cart and order flows, Stripe payments and webhooks, Cloudinary image uploads, Redis caching, and analytics endpoints — useful as a portfolio piece or starter kit to build scalable commerce/transactional services.

### Key capabilities:

- Secure user registration, login, and role-based routes
- Product CRUD, image upload, and categories
- Cart, checkout and Stripe payment integration with webhook handling
- Redis caching for performance and analytics endpoints for sales/usage insights
### Who it’s for:

- Backend engineers/ candidates wanting to demonstrate SDE‑1 skills
- Recruiters/interviewers evaluating practical experience with payments, caching, and integrations
- Developers seeking a starter template for e‑commerce or transactional platforms


## Highlights 
- Implemented RESTful backend (Express + Node.js) with JWT authentication and role-based access.
- Integrated Stripe payments and webhook handling for order processing.
- Implemented Redis caching for performance-sensitive endpoints.
- Used Cloudinary for image storage/processing.
- Built analytics endpoints to capture product and sales metrics.
- Experienced with third‑party APIs, secure token flows, and production-ready error handling.

## Tech stack
- Backend: Node.js, Express
- Database: MongoDB (Mongoose)
- Cache: Redis
- Payments: Stripe
- File storage: Cloudinary
- Frontend (demo): React, Vite, Tailwind CSS

## Key files to review
- backend/server.js — server bootstrap
- backend/lib/stripe.js — Stripe integration & webhook handling
- backend/lib/redis.js — caching utilities
- backend/controllers/payment.controller.js — payment flow
- backend/controllers/analytics.controller.js — analytics endpoints
- backend/controllers/auth.controller.js — registration/login, JWT
- frontend/src — lightweight React demo UI and API client


## Setup.env file
```
PORT=5000
MONGO_URI=your_mongo_uri

UPSTASH_REDIS_URL=your_redis_url

ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```