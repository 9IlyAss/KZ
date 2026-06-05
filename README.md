# KZ — Full-Stack E-Commerce Platform

A modern, full-stack e-commerce application built with the **MERN** stack (MongoDB, Express, React, Node.js). KZ provides a complete online shopping experience with product browsing, cart management, PayPal checkout, and a powerful admin dashboard.

🌐 **Live Demo**: [kz-eight.vercel.app](https://kz-eight.vercel.app)

---

## Features
 
**Customer-facing**
- Browse products by collection, category, size, and color
- Product detail pages with image galleries
- Persistent shopping cart with quantity management
- Secure checkout with PayPal payment integration
- User registration, login, and profile management
- Order history and order detail tracking

**Admin dashboard** (role-protected)
- Product management — create, edit, delete products with image uploads via Cloudinary
- Order management — view and update order statuses
- User management — view and manage registered users

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS v4, Redux Toolkit, React Router v7 |
| Backend | Node.js, Express.js |
| Database | MongoDB (Mongoose ODM) |
| Auth | JWT (JSON Web Tokens) + bcrypt |
| Payments | PayPal (`@paypal/react-paypal-js`) |
| Image Uploads | Cloudinary + Multer |
| Notifications | Sonner (toast system) |

---

## Getting Started

### Prerequisites

- Node.js ≥ 18
- npm ≥ 9
- A running MongoDB instance (local or [MongoDB Atlas](https://www.mongodb.com/atlas))
- A [Cloudinary](https://cloudinary.com/) account (for image uploads)
- A [PayPal Developer](https://developer.paypal.com/) account (for payments)

### 1. Clone the repository

```bash
git clone https://github.com/9IlyAss/KZ.git
cd KZ
```

### 2. Configure the backend

Create a `.env` file inside the `backend/` directory:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Install dependencies and start the server:

```bash
cd backend
npm install
npm run dev        # uses nodemon for hot-reload
```

The API will be available at `http://localhost:3000`.

### 3. Configure the frontend

Create a `.env` file inside the `frontend/` directory:

```env
VITE_BACKEND_URL=http://localhost:3000
VITE_PAYPAL_CLIENT_ID=your_paypal_client_id
```

Install dependencies and start the dev server:

```bash
cd frontend
npm install
npm run dev
```

The app will be available at `http://localhost:5173`.

### 4. (Optional) Seed the database

To populate the database with sample products and an admin user:

```bash
cd backend
npm run seed
```

---

## Project Structure

```
KZ/
├── backend/
│   ├── config/          # Database connection
│   ├── middleware/       # Auth middleware (JWT protect)
│   ├── models/           # Mongoose schemas (User, Product, Order, Cart, Checkout)
│   ├── Routes/           # Express route handlers
│   └── server.js         # Entry point
│
└── frontend/
    └── src/
        ├── components/   # Reusable UI + Admin components
        ├── pages/        # Route-level page components
        └── redux/        # Redux Toolkit store & slices
```

---

## API Overview

| Method | Route | Description |
|---|---|---|
| POST | `/api/users/register` | Register a new user |
| POST | `/api/users/login` | Authenticate and receive JWT |
| GET/PUT | `/api/users/profile` | Get or update user profile |
| GET | `/api/products` | List all products |
| GET | `/api/products/:id` | Get a single product |
| POST/PUT/DELETE | `/api/admin/products` | Admin: manage products |
| GET/PUT | `/api/admin/orders` | Admin: view and update orders |
| POST | `/api/cart` | Add/sync cart items |
| POST | `/api/checkout` | Create a checkout session |
| PUT | `/api/checkout/:id/pay` | Mark checkout as paid |
| POST | `/api/checkout/:id/finalize` | Convert checkout to order |
| GET | `/api/orders/my-orders` | Get orders for logged-in user |

All protected routes require an `Authorization: Bearer <token>` header.

---


## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Open a Pull Request against `master`

For bugs or feature requests, [open an issue](https://github.com/9IlyAss/KZ/issues).

---

## Maintainer

**9IlyAss** — [@9IlyAss](https://github.com/9IlyAss)

**Anass KORSAN** — [@Elviye](https://github.com/Elviye)
