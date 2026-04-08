# SneekSphere Server (Backend)

This is the Node.js / Express backend for the SneekSphere e-commerce application. It provides a secure API connecting to a PostgreSQL database (Supabase) to manage products, users, authentication, carts, and orders.

## Prerequisites
- **Node.js** (v18+)
- **PostgreSQL** database (We recommend [Supabase](https://supabase.com/))

## Setup Instructions

1. **Install Dependencies**
   Run the following command in this directory:
   ```bash
   npm install
   ```

2. **Environment Variables**
   Create a `.env` file in the root of the `sneeksphere-server` directory. Use the `.env.example` file as a reference. You will need:
   ```env
   PORT=3000
   DATABASE_URL="postgresql://postgres.[YOUR_PROJECT]:[YOUR_PASSWORD]@aws-1-ap-northeast-2.pooler.supabase.com:6543/postgres"
   JWT_ACCESS_SECRET="your_random_access_jwt_string_here"
   JWT_REFRESH_SECRET="your_random_refresh_jwt_string_here"
   CLIENT_ORIGIN="http://localhost:5173"
   ```

3. **Database Schema Setup**
   Run the SQL provided in `src/config/schema.sql` inside your PostgreSQL/Supabase SQL Editor to generate the necessary tables (users, products, orders, cart_items, etc.).

4. **Seed the Database (Optional but recommended)**
   Populate your database with the initial set of sneaker products:
   ```bash
   # Make sure your database is empty or test-ready
   node scripts/seed.js
   ```

   To create the default super admin account (`admin@sneeksphere.com` / `Admin@123`):
   ```bash
   node scripts/seed-admin.js
   ```

5. **Start the Development Server**
   ```bash
   npm run dev
   ```
   The backend should now be running on `http://localhost:3000`.

## Scripts
- `npm run dev` - Starts the server using `nodemon` for hot-reloading.
- `npm start` - Starts the server using Node directly (for production).
- `node scripts/seed.js` - Injects placeholder products from `products.json` into the DB.
- `node scripts/seed-admin.js` - Creates an admin user.

## Architecture & Security
- **Authentication**: JWT-based (short-lived access tokens with HttpOnly secure refresh tokens).
- **Passwords**: Uses `bcryptjs` for secure hashing.
- **Transactions**: Core routes (like order processing, product updates with sizes) use database transactions to ensure data integrity.
