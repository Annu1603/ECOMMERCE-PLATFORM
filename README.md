# 🛒 E-Commerce Store

A modern full-stack E-Commerce web application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js).

The platform allows users to browse products, create accounts, authenticate securely, manage carts, and complete purchases through a clean and responsive interface.

---

## 🚀 Live Demo

Frontend: https://your-vercel-link.vercel.app

---

## 📸 Application Screenshots

### 🏠 Home Page

![Home Page](./screenshots/home-page.png)

### 👤 User Registration

![Register](./screenshots/register-page.png)

### 🔐 User Login

![Login](./screenshots/login-page.png)

### 🛒 Shopping Cart

![Cart](./screenshots/cart-page.png)

---

## ✨ Features

### User Features

- User Registration
- Secure Login Authentication
- JWT Authentication
- Product Browsing
- Category Filtering
- Shopping Cart Management
- Responsive UI
- Secure Checkout Flow

### Admin Features

- Product Management
- Category Management
- Order Management
- Dashboard Analytics

---

## 🛠️ Tech Stack

### Frontend

- React.js
- Redux Toolkit
- Tailwind CSS
- Axios

### Backend

- Node.js
- Express.js

### Database

- MongoDB

### Authentication

- JWT
- Refresh Tokens

### Media Storage

- Cloudinary

### Payments

- Stripe

---

## ⚙️ Environment Variables

Create a .env file:

```env
PORT=5000

MONGO_URI=your_mongodb_uri

ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

STRIPE_SECRET_KEY=your_stripe_secret_key

CLIENT_URL=http://localhost:5173

NODE_ENV=development
