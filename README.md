# 💰 Personal Finance Manager - GraphQL Application

A modern full-stack personal finance management application built with GraphQL, React, and Node.js. This project demonstrates advanced web development concepts including real-time data management, authentication, and responsive design.

![Tech Stack](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

## 🚀 Live Demo

[Demo Link - Coming Soon]

## ✨ Features

### 🔐 Authentication & Security
- **User Registration & Login** with secure password hashing
- **Session Management** using Express sessions with MongoDB store
- **Protected Routes** with GraphQL context-based authentication
- **Passport.js Integration** for robust authentication flow

### 💳 Financial Management
- **Transaction Tracking** with detailed categorization
- **Multiple Payment Types** (Cash, Card)
- **Smart Categories** (Saving, Expense, Investment)
- **Location Tracking** for transaction history
- **Date-based Organization** with timestamps

### 📊 Analytics & Visualization
- **Interactive Charts** using Chart.js and React-Chartjs-2
- **Real-time Data Updates** with GraphQL subscriptions
- **Responsive Dashboard** with modern UI/UX
- **Data Export Capabilities**

### 🎨 Modern UI/UX
- **Responsive Design** that works on all devices
- **Smooth Animations** with Framer Motion
- **Toast Notifications** for user feedback
- **Modern Styling** with Tailwind CSS
- **Dark/Light Mode** support

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Apollo Server** - GraphQL server implementation
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **Passport.js** - Authentication middleware
- **bcryptjs** - Password hashing
- **Express Session** - Session management

### Frontend
- **React 19** - UI library with latest features
- **Vite** - Fast build tool and dev server
- **Apollo Client** - GraphQL client
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **Chart.js** - Data visualization
- **React Hot Toast** - Notification system

### Development Tools
- **ESLint** - Code linting
- **Nodemon** - Development server with auto-reload
- **PostCSS** - CSS processing

## 📁 Project Structure

```
graphql-learn/
├── backend/
│   ├── models/              # MongoDB schemas
│   │   ├── user.model.js    # User data model
│   │   └── transaction.model.js # Transaction data model
│   ├── typeDefs/            # GraphQL schema definitions
│   │   ├── user.typeDef.js  # User GraphQL types
│   │   ├── transaction.typeDef.js # Transaction GraphQL types
│   │   └── index.js         # Merged type definitions
│   ├── resolvers/           # GraphQL resolvers
│   ├── passport/            # Authentication configuration
│   ├── db/                  # Database connection utilities
│   ├── dummyData/           # Sample data for development
│   └── index.js             # Main server file
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable React components
│   │   ├── pages/           # Page components
│   │   │   ├── HomePage.jsx # Dashboard page
│   │   │   ├── LoginPage.jsx # Authentication page
│   │   │   ├── SignUpPage.jsx # Registration page
│   │   │   └── TransactionPage.jsx # Transaction details
│   │   ├── graphql/         # GraphQL queries and mutations
│   │   ├── utils/           # Utility functions
│   │   └── assets/          # Static assets
│   ├── public/              # Public assets
│   └── package.json         # Frontend dependencies
└── package.json             # Root project configuration
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/graphql-finance-manager.git
   cd graphql-finance-manager
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install frontend dependencies
   npm install --prefix frontend
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory:
   ```env
   MONGO_URI=your_mongodb_connection_string
   SESSION_SECRET=your_session_secret_key
   NODE_ENV=development
   ```

4. **Database Setup**
   - Ensure MongoDB is running
   - The application will automatically create collections on first run

5. **Run the application**
   ```bash
   # Development mode
   npm run dev
   
   # Production build
   npm run build
   npm start
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - GraphQL Playground: http://localhost:4000/graphql

## 📚 API Documentation

### GraphQL Schema

The application uses GraphQL for all data operations. Key types include:

#### User Type
```graphql
type User {
  id: ID!
  username: String!
  name: String!
  profilePicture: String
  gender: String
  createdAt: String!
  updatedAt: String!
}
```

#### Transaction Type
```graphql
type Transaction {
  id: ID!
  userId: User!
  description: String!
  paymentType: String!
  category: String!
  amount: Float!
  location: String
  date: String!
}
```

### Key Queries & Mutations

- `getAuthenticatedUser` - Get current user info
- `getTransactions` - Fetch user transactions
- `createTransaction` - Add new transaction
- `updateTransaction` - Modify existing transaction
- `deleteTransaction` - Remove transaction
- `registerUser` - User registration
- `loginUser` - User authentication

## 🎯 Key Features Implementation

### 1. GraphQL Schema Design
- Modular type definitions with proper relationships
- Input validation and error handling
- Optimized queries with field selection

### 2. Authentication Flow
- Secure password hashing with bcryptjs
- Session-based authentication with MongoDB store
- Protected GraphQL resolvers
- Automatic token refresh

### 3. Real-time Data Management
- Apollo Client cache management
- Optimistic UI updates
- Error boundary implementation
- Loading states and error handling

### 4. Responsive Design
- Mobile-first approach with Tailwind CSS
- Smooth animations and transitions
- Accessible UI components
- Cross-browser compatibility

## 🔧 Development

### Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm start           # Start production server

# Frontend specific
npm run dev --prefix frontend    # Start frontend dev server
npm run build --prefix frontend  # Build frontend
npm run lint --prefix frontend   # Lint frontend code
```

### Code Quality

- **ESLint** configuration for consistent code style
- **Prettier** for code formatting
- **Type checking** with JSDoc comments
- **Error boundaries** for graceful error handling

## 🚀 Deployment

### Environment Variables
Ensure all required environment variables are set:
- `MONGO_URI` - MongoDB connection string
- `SESSION_SECRET` - Secret key for sessions
- `NODE_ENV` - Environment (development/production)

### Build Process
```bash
# Build the entire application
npm run build

# Start production server
npm start
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- Portfolio: [Your Portfolio](https://yourportfolio.com)

## 🙏 Acknowledgments

- Apollo GraphQL team for excellent documentation
- React team for the amazing framework
- Tailwind CSS for the utility-first approach
- MongoDB team for the robust database solution

---

⭐ **Star this repository if you found it helpful!**