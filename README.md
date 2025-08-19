# digiKIT - E-commerce Website

A modern e-commerce platform built with two different technical approaches to demonstrate various web development patterns and technologies.

## 🚀 Project Overview

digiKIT is a comprehensive e-commerce website that showcases the same UI and functionality implemented using two distinct technical stacks:

1. **MERN Stack (mern2021)**: React + Redux + Express.js + MongoDB
2. **Next.js 15 (next15)**: Next.js 15 + Server Components + Server Actions + SQLite + Prisma

Both implementations feature identical user interfaces and business logic, making it an excellent case study for comparing different architectural approaches.

## 🏗️ Architecture Comparison

### MERN Stack (mern2021)

_Developed in 2021 as my first React learning project._

- **Frontend**: React 17 with Redux Toolkit for state management
- **Backend**: Express.js REST API
- **Database**: MongoDB with Mongoose ODM
- **Styling**: Styled Components + SCSS
- **State Management**: Redux with RTK Query patterns
- **Routing**: React Router DOM v5

### Next.js 15 (next15)

_Developed in 2025 using modern Next.js 15 patterns, best practices and TypeScript._

- **Frontend**: Next.js 15 with React 19
- **Backend**: Server Components + Server Actions
- **Database**: SQLite with Prisma ORM
- **Styling**: CSS Modules
- **State Management**: Server-side state with client-side hydration
- **Routing**: Next.js App Router

## ✨ Features

### Customer Features

- **Product Browsing**: Browse products by category and brand
- **Shopping Cart**: Add/remove items, quantity management
- **User Authentication**: Login/register with JWT
- **Checkout Process**: Multi-step checkout (cart → shipping → payment)
- **Order Management**: View order history and status
- **User Profile**: Manage personal information and addresses

### Admin Features

- **Product Management**: CRUD operations for products
- **Category Management**: Organize products by categories
- **Order Management**: Process and track orders
- **User Management**: View and manage customer accounts
- **Image Upload**: Product image management

### Technical Features

- **Responsive Design**: Mobile-first responsive layouts
- **Image Gallery**: Product image lightbox and galleries
- **Form Validation**: Client and server-side validation
- **Error Handling**: Comprehensive error management
- **Loading States**: Skeleton loaders and progress indicators

## 🛠️ Technology Stack

### Frontend Technologies

- **React 17/19**: Component-based UI library
- **Redux Toolkit**: State management (MERN)
- **Next.js 15**: Full-stack React framework
- **TypeScript**: Type safety (Next.js)
- **CSS Modules**: Scoped styling (Next.js)
- **Styled Components**: CSS-in-JS (MERN)

### Backend Technologies

- **Express.js**: Node.js web framework (MERN)
- **Next.js API Routes**: Server-side API endpoints
- **Server Actions**: Form handling and mutations (Next.js)
- **JWT Authentication**: Secure user sessions
- **bcrypt**: Password hashing

### Database & ORM

- **MongoDB**: NoSQL database (MERN)
- **Mongoose**: MongoDB ODM (MERN)
- **SQLite**: Lightweight SQL database (Next.js)
- **Prisma**: Type-safe database client (Next.js)

### Development Tools

- **ESLint**: Code linting
- **Prettier**: Code formatting
- **Storybook**: Component development (MERN)
- **TypeScript**: Static type checking (Next.js)

## 📁 Project Structure

```
project-repo/
├── mern2021/                    # MERN Stack Implementation
│   ├── frontend/               # React + Redux Frontend
│   │   ├── src/
│   │   │   ├── components/    # Reusable UI components
│   │   │   ├── pages/         # Page components
│   │   │   ├── slices/        # Redux slices
│   │   │   ├── styles/        # Global styles and constants
│   │   │   └── utils/         # Utility functions
│   │   └── public/            # Static assets
│   └── server/                # Express.js Backend
│       ├── controllers/       # Route controllers
│       ├── models/            # Mongoose models
│       ├── routes/            # API routes
│       └── utils/             # Helper functions
│
└── next15/                     # Next.js 15 Implementation
    ├── src/
    │   ├── app/               # App Router pages
    │   │   ├── (client)/      # Customer-facing pages
    │   │   ├── admin/         # Admin dashboard
    │   │   └── api/           # API routes
    │   ├── components/        # Reusable UI components
    │   ├── actions/           # Server actions
    │   ├── lib/               # Database and utilities
    │   └── styles/            # Global CSS
    ├── prisma/                # Database schema and migrations
    └── scripts/               # Database seeding
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- Package managers:
  - **yarn** for MERN stack (mern2021)
  - **pnpm** for Next.js 15 (next15)
- MongoDB (for MERN stack)
- Git

### MERN Stack Setup

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd project-repo/mern2021
   ```

2. **Install dependencies**

   ```bash
   # Install backend dependencies
   cd server
   yarn install

   # Install frontend dependencies
   cd ../frontend
   yarn install
   ```

3. **Environment setup**

   ```bash
   # In server directory, create .env file
   MONGODB_URI=mongodb://localhost:27017/digikit
   JWT_SECRET=your_jwt_secret
   PORT=5000
   ```

4. **Start the application**

   ```bash
   # Start backend (from server directory)
   npm run dev

   # Start frontend (from frontend directory)
   npm start
   ```

### Next.js 15 Setup

1. **Navigate to Next.js directory**

   ```bash
   cd project-repo/next15
   ```

2. **Install dependencies**

   ```bash
   pnpm install
   ```

3. **Environment setup**

   ```bash
   # Create .env.local file
   DATABASE_URL="file:./dev.db"
   JWT_SECRET=your_jwt_secret
   ```

4. **Database setup**

   ```bash
   # Generate Prisma client
   npm run prisma:gen

   # Run database migrations
   npm run prisma:db

   # Seed the database
   npm run seed
   ```

5. **Start the application**
   ```bash
   npm run dev
   ```

## 🔧 Available Scripts

### MERN Stack

- **Frontend**: `yarn start`, `yarn build`, `yarn test`
- **Backend**: `yarn run dev`
- **Storybook**: `yarn run storybook`

### Next.js 15

- **Development**: `pnpm run dev`
- **Build**: `pnpm run build`
- **Production**: `pnpm start`
- **Linting**: `pnpm run lint`
- **Formatting**: `pnpm run format`
- **Database**: `pnpm run prisma:gen`, `pnpm run prisma:db`

## 🌟 Key Differences & Benefits

### MERN Stack Advantages

- **Separation of Concerns**: Clear frontend/backend separation
- **Scalability**: Independent scaling of frontend and backend
- **Technology Flexibility**: Can easily swap frontend or backend technologies
- **Team Structure**: Frontend and backend teams can work independently
- **Deployment**: Can deploy frontend and backend to different services

### Next.js 15 Advantages

- **Performance**: Server-side rendering and static generation
- **Developer Experience**: Single codebase, unified tooling
- **Type Safety**: End-to-end TypeScript support
- **Modern Patterns**: Server Components, Server Actions
- **SEO**: Better search engine optimization out of the box
- **Bundle Optimization**: Automatic code splitting and optimization

## 📱 Features Implementation

### Authentication System

Both implementations use JWT-based authentication with bcrypt password hashing.

### State Management

- **MERN**: Redux Toolkit with slices for cart, categories, and user state
- **Next.js**: Server-side state with client-side hydration and context

### Database Operations

- **MERN**: Mongoose models with REST API endpoints
- **Next.js**: Prisma ORM with Server Actions

### Image Handling

- **MERN**: File upload to server with MongoDB storage
- **Next.js**: File upload with Server Actions and local storage

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 👨‍💻 Author

**CY** - [cyishere@gmail.com](mailto:cyishere@gmail.com)

## 🙏 Acknowledgments

- React team for the amazing frontend library
- Next.js team for the full-stack framework
- MongoDB and Prisma teams for excellent database tools
- The open-source community for various packages and tools

---

**Note**: This project serves as a learning resource and comparison tool for different web development approaches. Both implementations are production-ready and can be used as starting points for real e-commerce applications.
