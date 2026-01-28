# Subscription Tracker API

<div align="center">
  
  <img src="https://img.shields.io/badge/node.js-339933?style=for-the-badge&logo=Node.js&logoColor=white" alt="node.js" />
  <img src="https://img.shields.io/badge/express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="express.js" />
  <img src="https://img.shields.io/badge/-MongoDB-13aa52?style=for-the-badge&logo=mongodb&logoColor=white" alt="mongodb" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white" alt="jwt" />

</div>

## 📖 Overview

A **production-ready RESTful API** for managing user subscriptions with enterprise-level features including authentication, automated workflows, rate limiting, and email notifications. Built with a focus on scalability, security, and clean architecture principles.

## 🏗️ Architecture & Backend Features

### **Authentication & Authorization**
- **JWT-based Authentication**: Secure token-based authentication system with Bearer token validation
- **Password Encryption**: BCrypt hashing with salt rounds for secure password storage
- **Protected Routes**: Middleware-based route protection ensuring authenticated access
- **Session Management**: Token expiration and refresh mechanisms

### **Database Design**
- **MongoDB with Mongoose ODM**: Flexible NoSQL database with schema validation
- **Transaction Support**: Database transactions for data consistency (sign-up flow)
- **Data Modeling**: Well-structured schemas with validation rules
  - User Model: Email validation, password constraints, timestamps
  - Subscription Model: Multiple currency support, status tracking, renewal date calculations
- **Database Relationships**: User-subscription relationships with population support

### **API Security**
- **Rate Limiting**: Arcjet integration for advanced rate limiting per endpoint
- **Bot Protection**: Automated bot detection and blocking
- **Input Validation**: Schema-based validation for all incoming requests
- **Global Error Handling**: Centralized error handling middleware with custom error codes

### **Automated Workflows**
- **Background Jobs**: Upstash QStash integration for scheduled tasks
- **Email Reminder System**: Multi-stage reminder workflow (7, 5, 2, 1 days before renewal)
- **Smart Scheduling**: Context-aware workflow execution with sleep capabilities
- **Nodemailer Integration**: Automated email notifications with custom templates

### **RESTful API Design**
- **Resource-based Routing**: Clean, intuitive endpoint structure
  - `/api/v1/auth` - Authentication endpoints
  - `/api/v1/users` - User management
  - `/api/v1/subscriptions` - Subscription CRUD operations
  - `/api/v1/workflows` - Background job triggers
- **HTTP Methods**: Proper use of GET, POST, PUT, DELETE
- **Response Format**: Consistent JSON responses with success/error indicators
- **Status Codes**: Appropriate HTTP status codes (201, 401, 404, 429, etc.)

### **Code Quality & Maintainability**
- **MVC Architecture**: Separation of concerns (Models, Controllers, Routes)
- **Middleware Pattern**: Reusable authentication and error handling middleware
- **Configuration Management**: Environment-based configuration with dotenv
- **ES6 Modules**: Modern JavaScript with import/export syntax
- **ESLint Integration**: Code linting and quality standards

## ⚙️ Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB + Mongoose
- **Authentication**: JWT (jsonwebtoken) + BCrypt
- **Security**: Arcjet (rate limiting & bot protection)
- **Task Queue**: Upstash QStash Workflow
- **Email**: Nodemailer
- **Development**: Nodemon, ESLint
- **Date Handling**: Day.js

## 🚀 API Endpoints

### Authentication
```
POST   /api/v1/auth/signup    - Register new user
POST   /api/v1/auth/signin    - User login
POST   /api/v1/auth/signout   - User logout
```

### Users
```
GET    /api/v1/users          - Get all users (protected)
GET    /api/v1/users/:id      - Get user by ID (protected)
PUT    /api/v1/users/:id      - Update user (protected)
DELETE /api/v1/users/:id      - Delete user (protected)
```

### Subscriptions
```
GET    /api/v1/subscriptions           - Get all subscriptions (protected)
POST   /api/v1/subscriptions           - Create subscription (protected)
GET    /api/v1/subscriptions/:id       - Get subscription by ID (protected)
PUT    /api/v1/subscriptions/:id       - Update subscription (protected)
DELETE /api/v1/subscriptions/:id       - Delete subscription (protected)
```

### Workflows
```
POST   /api/v1/workflows/reminders     - Trigger reminder workflow
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Installation Steps

1. **Clone the repository**
```bash
git clone <repository-url>
cd subscription-tracker-api
```

2. **Install dependencies**
```bash
npm install
```

3. **Environment Configuration**

Create a `.env` file in the root directory:

```env
# Server Configuration
PORT=5500
SERVER_URL=http://localhost:5500
NODE_ENV=development

# Database
DB_URI=mongodb://localhost:27017/subscription-tracker
# Or use MongoDB Atlas: mongodb+srv://username:password@cluster.mongodb.net/dbname

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRES_IN=1d

# Arcjet Security
ARCJET_KEY=your_arcjet_api_key
ARCJET_ENV=development

# Upstash QStash
QSTASH_URL=http://127.0.0.1:8080
QSTASH_TOKEN=your_qstash_token

# Email Configuration (Nodemailer)
EMAIL_PASSWORD=your_email_app_password
```

4. **Run the application**
```bash
# Development mode with auto-restart
npm run dev

# Production mode
npm start
```

5. **Test the API**
```bash
curl http://localhost:5500
# Response: Welcome to the Subscription Tracker API!
```

## 📝 API Usage Examples

### Register a User
```bash
curl -X POST http://localhost:5500/api/v1/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securePassword123"
  }'
```

### Create a Subscription
```bash
curl -X POST http://localhost:5500/api/v1/subscriptions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "name": "Netflix Premium",
    "price": 15.99,
    "currency": "USD",
    "frequency": "monthly",
    "category": "entertainment",
    "startDate": "2025-01-20T00:00:00.000Z",
    "paymentMethod": "Credit Card"
  }'
```

## 🛡️ Security Features

- **Password Hashing**: BCrypt with 10 salt rounds
- **JWT Tokens**: Secure, stateless authentication
- **Rate Limiting**: Prevents abuse and DDoS attacks
- **Bot Detection**: Arcjet-powered bot protection
- **Input Validation**: Mongoose schema validation
- **Error Handling**: No sensitive data in error responses

## 📊 Data Models

### User Schema
```javascript
{
  name: String (2-50 chars, required),
  email: String (unique, validated, required),
  password: String (hashed, min 6 chars, required),
  timestamps: true
}
```

### Subscription Schema
```javascript
{
  name: String (2-100 chars, required),
  price: Number (>= 0, required),
  currency: Enum ['USD', 'EUR', 'GBP'],
  frequency: Enum ['daily', 'weekly', 'monthly', 'yearly'],
  category: Enum ['sports', 'news', 'entertainment', etc.],
  paymentMethod: String (required),
  status: Enum ['active', 'cancelled', 'expired'],
  startDate: Date (required, validated),
  renewalDate: Date (auto-calculated),
  user: ObjectId (ref: User)
}
```

## 🎯 Key Backend Highlights

✅ **Scalable Architecture** - Modular design with clear separation of concerns  
✅ **Secure Authentication** - Industry-standard JWT + BCrypt implementation  
✅ **Database Transactions** - ACID compliance for critical operations  
✅ **Automated Workflows** - Background job processing with email notifications  
✅ **API Security** - Rate limiting, bot protection, and input validation  
✅ **Error Handling** - Global error middleware with custom error codes  
✅ **RESTful Design** - Clean, intuitive API structure  
✅ **Production Ready** - Environment configuration and logging

## 📁 Project Structure

```
subscription-tracker-api/
├── app.js                          # Application entry point
├── config/                         # Configuration files
│   ├── arcjet.js                  # Rate limiting config
│   ├── env.js                     # Environment variables
│   ├── nodemailer.js              # Email configuration
│   └── upstash.js                 # Workflow queue config
├── controllers/                    # Business logic
│   ├── auth.controller.js         # Authentication logic
│   ├── user.controller.js         # User CRUD operations
│   ├── subscription.controller.js # Subscription management
│   └── workflow.controller.js     # Background jobs
├── database/                       # Database connection
│   └── mongodb.js                 # MongoDB setup
├── middlewares/                    # Express middlewares
│   ├── auth.middleware.js         # JWT verification
│   ├── arcjet.middleware.js       # Security middleware
│   └── error.middleware.js        # Global error handler
├── models/                         # Data models
│   ├── user.model.js              # User schema
│   └── subscription.model.js      # Subscription schema
├── routes/                         # API routes
│   ├── auth.routes.js             # Auth endpoints
│   ├── user.routes.js             # User endpoints
│   ├── subscription.routes.js     # Subscription endpoints
│   └── workflow.routes.js         # Workflow endpoints
└── utils/                          # Helper functions
    ├── email-template.js          # Email HTML templates
    └── send-email.js              # Email sender utility
```

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Built with focus on backend engineering best practices, security, and scalability.**
