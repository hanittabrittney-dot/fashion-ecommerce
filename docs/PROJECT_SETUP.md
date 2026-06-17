# Project Setup Guide

## Initial Setup Steps

### 1. Prerequisites
- Node.js 18+ installed
- npm or yarn package manager
- Git installed
- MongoDB Atlas account (free tier available)
- Stripe account

### 2. Clone Repository
```bash
git clone https://github.com/hanittabrittney-dot/fashion-ecommerce.git
cd fashion-ecommerce
```

### 3. Frontend Setup
```bash
cd frontend

# Install dependencies
npm install

# Create .env.local file
cp .env.example .env.local

# Update .env.local with your values
# NEXT_PUBLIC_API_URL=http://localhost:5000/api
# NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_key

# Start development server
npm run dev
```

### 4. Backend Setup
```bash
cd ../backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Update .env with your MongoDB and Stripe keys

# Start development server
npm run dev
```

### 5. MongoDB Setup
1. Go to https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Get connection string
4. Add to backend/.env as MONGODB_URI

### 6. Stripe Setup
1. Go to https://stripe.com
2. Create account and get API keys
3. Add keys to backend/.env

## Verification

- Frontend: http://localhost:3000
- Backend: http://localhost:5000/api/health
- Should return: `{"status":"Server is running"}`
