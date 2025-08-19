# digiKIT Backend

Express.js backend API server for the digiKIT e-commerce website built with the MERN stack.

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- yarn package manager
- MongoDB instance running

### Installation

```bash
yarn install
```

### Environment Setup

Create a `.env` file in the root directory:

```bash
MONGODB_URI=mongodb://localhost:27017/digikit
JWT_SECRET=your_jwt_secret_here
PORT=5000
```

### Development

```bash
yarn run dev
```

Runs the server in development mode with nodemon at [http://localhost:5000](http://localhost:5000).

## 🛠️ Tech Stack

- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **CORS** - Cross-origin resource sharing
- **express-validator** - Input validation

## 📁 Project Structure

```
server/
├── controllers/      # Route controllers
├── models/          # Mongoose models
├── routes/          # API routes
├── utils/           # Helper functions
├── app.js           # Express app configuration
└── index.js         # Server entry point
```

## 🔧 Available Scripts

- `yarn run dev` - Start development server with nodemon

## 🗄️ Database Models

- **User** - User accounts and authentication
- **Product** - Product catalog
- **Category** - Product categories
- **Order** - Customer orders

## 🔌 API Endpoints

### Authentication

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Products

- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Categories

- `GET /api/categories` - Get all categories
- `POST /api/categories` - Create new category

### Orders

- `GET /api/orders` - Get all orders
- `POST /api/orders` - Create new order
- `PUT /api/orders/:id` - Update order status

## 🔐 Authentication

The API uses JWT tokens for authentication. Protected routes require a valid token in the Authorization header:

```
Authorization: Bearer <token>
```

## 🔗 Frontend Connection

This backend serves the React frontend running on port 3000. CORS is configured to allow requests from the frontend.

## 📝 Environment Variables

- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT signing
- `PORT` - Server port (default: 5000)
