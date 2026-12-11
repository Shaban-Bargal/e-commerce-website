# E-Commerce Website (MERN)

A full-stack grocery store: browse products by category, search, add to cart, create an account, place an order (cash on delivery or Stripe), and manage everything from a seller dashboard.

Live demo: https://e-commerce-website-nu-fawn.vercel.app
API: https://e-commerce-website-backend-topaz.vercel.app

## Features

- Product listing, categories, search and product details
- Cart with quantity control and totals
- User register and login with JWT
- Checkout with cash on delivery or online payment
- Order history for the buyer
- Seller dashboard: add products, manage stock, view orders

## Stack

| Layer | Tech |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router, Axios |
| Backend | Node.js, Express, JWT |
| Database | MongoDB (Mongoose) |
| Images | Cloudinary |
| Deploy | Vercel (frontend and API) |

## Project structure

```
client/   React frontend
server/   Express API
```

## Run locally

Backend:

```bash
cd server
npm install
npm run server
```

Frontend:

```bash
cd client
npm install
npm run dev
```

## Environment variables

`server/.env`

```
MONGODB_URI=
JWT_SECRET=
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
STRIPE_SECRET_KEY=
```

`client/.env`

```
VITE_BACKEND_URL=http://localhost:4000
VITE_CURRENCY=$
```

Keep `.env` files out of git. Only a `.env.example` with empty values belongs in the repo.

## Author

Shaban Bargal - https://github.com/Shaban-Bargal
