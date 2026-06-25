# 👟 SneekSphere

SneekSphere is a full-stack e-commerce web application designed for luxury sneakers, apparel, and watches. The platform provides a modern, responsive, and user-friendly shopping experience with features such as product browsing, filtering, cart management, authentication, and order processing.

## 🚀 Features

- User Registration & Authentication
- Browse Luxury Sneakers, Apparel, and Watches
- Product Search & Filtering
- Product Details Page
- Shopping Cart Management
- Wishlist Functionality
- Order Placement & Checkout
- User Profile Management
- Order History Tracking
- Admin Dashboard
  - Manage Products
  - Manage Orders
- Responsive Design for Mobile & Desktop
- Secure Database Integration

## 🛠️ Tech Stack

### Frontend
- React.js
- HTML5
- CSS3
- Vite

### Backend
- Node.js
- Express.js
- Supabase

### Database
- PostgreSQL

### Development Tools
- VS Code
- Git & GitHub

## 📂 Project Structure

```bash
SneekSphere/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── routes/
│   │   └── api/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middlewares/
│   ├── config/
│   └── package.json
│
└── README.md
```

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/SneekSphere.git
cd SneekSphere
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Environment Variables

Create a `.env` file inside the backend folder and configure:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
JWT_SECRET=your_jwt_secret
PORT=5000
```

## 📊 System Workflow

```text
User
  ↓
Frontend (React)
  ↓
Backend (Node.js / Supabase)
  ↓
PostgreSQL Database
  ↓
Backend Response
  ↓
Frontend UI
  ↓
User
```

## 🎯 Objectives

- Develop a modern and responsive e-commerce platform.
- Implement secure user authentication.
- Enable efficient product browsing and filtering.
- Provide seamless cart and order management.
- Demonstrate full-stack web development concepts.

## 🧪 Testing

| Test Case | Status |
|------------|---------|
| Login | ✅ Passed |
| Browse Products | ✅ Passed |
| Add to Cart | ✅ Passed |
| Place Order | ✅ Passed |

## 🔮 Future Enhancements

- Online Payment Gateway Integration
- AI-Based Product Recommendations
- Mobile Application Development
- Advanced Analytics Dashboard
- Enhanced Security Features
- Third-Party API Integrations

## 📸 Screenshots

Add your project screenshots here:

- Home Page
- Product Listing
- Product Details
- Cart Page
- Admin Dashboard

## 📚 References

- React Documentation
- Supabase Documentation
- PostgreSQL Documentation
- Node.js Documentation

## 👨‍💻 Author

**Aditya Bhale**

B.Tech Computer Science & Engineering  
School of Computer Engineering & Technology

## 📄 License

This project is developed for educational and academic purposes as part of the Full Stack Web Development Lab course.
