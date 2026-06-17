# Fashion eCommerce Platform

A modern, responsive eCommerce website for a fashion brand selling clothing, footwear, bags, jewelry, watches, sunglasses, and fashion accessories.

## 🎯 Project Overview

This is a full-stack eCommerce application with:
- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express, MongoDB
- **Payment**: Stripe integration
- **Authentication**: JWT-based
- **Admin Panel**: Role-based dashboard

## 📁 Project Structure

```
fashion-ecommerce/
├── frontend/          # Next.js frontend application
├── backend/           # Express.js backend API
├── docs/              # Documentation
└── docker-compose.yml # Docker orchestration
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- npm or yarn
- MongoDB Atlas account
- Stripe account

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
# Open http://localhost:3000
```

### Backend Setup
```bash
cd backend
npm install
npm run dev
# Server runs on http://localhost:5000
```

## 📋 Features

### Customer Features
- Product browsing and search
- Advanced filtering (category, price, size, color)
- Shopping cart management
- Secure checkout with Stripe
- Order tracking
- User account management
- Wishlist functionality

### Admin Features
- Product management
- Order management
- Category management
- Customer management
- Coupon & discount management
- Sales analytics

## 🔐 Security
- JWT authentication
- Password hashing with bcryptjs
- HTTPS/SSL support
- Environment variables for secrets
- Input validation

## 📱 Responsive Design
- Mobile-first approach
- Dark/Light mode support
- Smooth animations
- Accessibility compliant

## 🚢 Deployment
- Frontend: Vercel
- Backend: Railway/Render
- Database: MongoDB Atlas

## 📝 License
MIT
