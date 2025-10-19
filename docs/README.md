# POS Web Application - Complete Documentation

## 📋 Overview

Welcome to the comprehensive documentation for the POS (Point of Sale) Web Application. This MERN stack application provides a complete solution for managing retail transactions, inventory, and billing.

**Technology Stack**:
- **MongoDB** - NoSQL database
- **Express.js** - Backend framework
- **React** - Frontend library
- **Node.js** - Runtime environment
- **Redux** - State management
- **Ant Design** - UI component library

---

## 📚 Documentation Index

This documentation is organized into four main sections:

### 1. [API Documentation](./API_DOCUMENTATION.md)
Complete reference for all backend REST APIs including:
- User authentication endpoints (login/register)
- Item management APIs (CRUD operations)
- Bill/transaction APIs
- Data models and schemas
- Request/response examples
- Error handling
- Testing examples with cURL and JavaScript

**Quick Links**:
- [Authentication APIs](./API_DOCUMENTATION.md#authentication-apis)
- [Item APIs](./API_DOCUMENTATION.md#item-apis)
- [Bill APIs](./API_DOCUMENTATION.md#bill-apis)
- [Data Models](./API_DOCUMENTATION.md#data-models)

### 2. [Component Documentation](./COMPONENT_DOCUMENTATION.md)
Detailed documentation for all React components including:
- Component descriptions and features
- Props and state management
- Redux integration
- Usage examples
- Best practices
- Testing strategies

**Quick Links**:
- [DefaultLayout](./COMPONENT_DOCUMENTATION.md#defaultlayout)
- [ItemList](./COMPONENT_DOCUMENTATION.md#itemlist)
- [Redux State Management](./COMPONENT_DOCUMENTATION.md#redux-state-management)
- [Routing](./COMPONENT_DOCUMENTATION.md#routing)

### 3. [Setup and Usage Guide](./SETUP_AND_USAGE_GUIDE.md)
Complete guide for getting started including:
- Prerequisites and installation
- Configuration steps
- Running the application
- User guide and workflows
- Development guide
- Deployment instructions
- Troubleshooting

**Quick Links**:
- [Installation](./SETUP_AND_USAGE_GUIDE.md#installation)
- [Configuration](./SETUP_AND_USAGE_GUIDE.md#configuration)
- [Usage Guide](./SETUP_AND_USAGE_GUIDE.md#usage-guide)
- [Troubleshooting](./SETUP_AND_USAGE_GUIDE.md#troubleshooting)

### 4. [Project Examples](./EXAMPLES.md)
Practical examples and code snippets for common tasks

---

## 🚀 Quick Start

### Installation

```bash
# Clone repository
git clone <repository-url>
cd pos-web-app-project

# Install backend dependencies
npm install

# Install frontend dependencies
cd client
npm install
cd ..
```

### Configuration

Create `.env` file in root:

```env
PORT=8080
MONGODB_URI=mongodb://localhost:27017/pos_database
NODE_ENV=development
```

### Run Application

```bash
# Run both frontend and backend
npm run dev

# Or run separately:
# Backend: npm run server
# Frontend: npm run client
```

### Access Application

- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:8080
- **API Base**: http://localhost:8080/api

---

## 🏗️ Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Client (React)                      │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Components  │  Pages  │  Redux  │  Routing     │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────┘
                      │ HTTP Requests (Axios)
                      ▼
┌─────────────────────────────────────────────────────────┐
│               Express.js Server (Node.js)               │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Routes  │  Controllers  │  Middleware          │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────┘
                      │ Mongoose ODM
                      ▼
┌─────────────────────────────────────────────────────────┐
│                    MongoDB Database                     │
│  ┌──────────────────────────────────────────────────┐  │
│  │   Users   │   Items   │   Bills   │              │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Data Flow

1. **User Interaction** → React Component
2. **User Action** → Redux Action Dispatch
3. **API Call** → Axios HTTP Request
4. **Backend** → Express Route Handler
5. **Controller** → Business Logic
6. **Model** → MongoDB Query
7. **Response** → Controller → Route → Client
8. **State Update** → Redux Reducer
9. **UI Update** → React Re-render

---

## 📁 Project Structure

```
pos-web-app-project/
│
├── client/                         # React Frontend
│   ├── public/                    # Static assets
│   │   ├── index.html
│   │   ├── favicon.ico
│   │   └── manifest.json
│   │
│   ├── src/
│   │   ├── components/           # Reusable components
│   │   │   ├── DefaultLayout.js  # Main layout wrapper
│   │   │   ├── ItemList.js       # Item card component
│   │   │   └── Spinner.js        # Loading spinner
│   │   │
│   │   ├── pages/                # Page components
│   │   │   ├── Homepage.js       # Dashboard
│   │   │   ├── Login.js          # Login page
│   │   │   ├── Register.js       # Registration page
│   │   │   ├── ItemPage.js       # Inventory management
│   │   │   ├── TransaksiPage.js  # Transaction/POS page
│   │   │   └── BillsPage.js      # Bills history
│   │   │
│   │   ├── redux/                # State management
│   │   │   ├── store.js          # Redux store
│   │   │   └── rootReducer.js    # Root reducer
│   │   │
│   │   ├── styles/               # CSS files
│   │   │   ├── DefaultLayout.css
│   │   │   └── InvoiceStyle.css
│   │   │
│   │   ├── images/               # Image assets
│   │   │   └── LogoMJMAA.png
│   │   │
│   │   ├── App.js                # Main app component
│   │   ├── App.css               # Global styles
│   │   ├── index.js              # Entry point
│   │   └── index.css             # Root styles
│   │
│   └── package.json              # Frontend dependencies
│
├── config/                        # Configuration files
│   └── config.js                 # Database connection
│
├── controllers/                   # Route controllers
│   ├── userController.js         # User operations
│   ├── itemController.js         # Item CRUD
│   └── billController.js         # Bill operations
│
├── models/                        # Mongoose models
│   ├── userModel.js              # User schema
│   ├── itemModel.js              # Item schema
│   └── billModel.js              # Bill schema
│
├── routes/                        # API routes
│   ├── userRoutes.js             # /api/users/*
│   ├── itemRoutes.js             # /api/items/*
│   └── billRoutes.js             # /api/bills/*
│
├── docs/                          # Documentation
│   ├── README.md                 # This file
│   ├── API_DOCUMENTATION.md      # API reference
│   ├── COMPONENT_DOCUMENTATION.md # Component guide
│   ├── SETUP_AND_USAGE_GUIDE.md  # Setup guide
│   └── EXAMPLES.md               # Code examples
│
├── .env                          # Environment variables
├── .gitignore                    # Git ignore file
├── server.js                     # Express server
├── package.json                  # Backend dependencies
└── README.md                     # Main readme
```

---

## 🔌 API Endpoints

### User Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users/login` | Authenticate user |
| POST | `/api/users/register` | Create new user |

### Item Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/items/get-item` | Get all items |
| POST | `/api/items/add-item` | Create new item |
| PUT | `/api/items/edit-item` | Update item |
| POST | `/api/items/delete-item` | Delete item |

### Bill Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/bills/get-bill` | Get all bills |
| POST | `/api/bills/add-bill` | Create new bill |

For detailed API documentation, see [API_DOCUMENTATION.md](./API_DOCUMENTATION.md).

---

## 🎨 Frontend Features

### Components

- **DefaultLayout** - Main layout with navigation and cart
- **ItemList** - Product card with add to cart
- **Spinner** - Loading indicator
- **ProtectedRoute** - Route authentication wrapper

### Pages

- **Homepage** - Dashboard landing page
- **Login** - User authentication
- **Register** - New user registration
- **ItemPage** - Inventory management (CRUD)
- **TransaksiPage** - POS/Transaction page
- **BillsPage** - Transaction history

### State Management

Redux store managing:
- Cart items
- Loading states
- User authentication

For component details, see [COMPONENT_DOCUMENTATION.md](./COMPONENT_DOCUMENTATION.md).

---

## 🗄️ Database Schema

### Users Collection

```javascript
{
  _id: ObjectId,
  name: String,
  userId: String (unique),
  password: String,
  verified: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Items Collection

```javascript
{
  _id: ObjectId,
  name: String,
  price: Number,
  image: String (URL),
  createdAt: Date,
  updatedAt: Date
}
```

### Bills Collection

```javascript
{
  _id: ObjectId,
  totalAmount: Number,
  paymentMethod: String,
  cartItems: Array,
  date: Date,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 🔐 Security Considerations

### Current Implementation

⚠️ **Security Warnings**:
1. Passwords stored in plain text
2. No JWT authentication
3. No input validation
4. No rate limiting
5. CORS enabled for all origins

### Recommended Improvements

1. **Password Security**
   ```javascript
   const bcrypt = require('bcryptjs');
   const hashedPassword = await bcrypt.hash(password, 10);
   ```

2. **JWT Authentication**
   ```javascript
   const jwt = require('jsonwebtoken');
   const token = jwt.sign({ userId }, process.env.JWT_SECRET);
   ```

3. **Input Validation**
   ```javascript
   const { body, validationResult } = require('express-validator');
   ```

4. **Rate Limiting**
   ```javascript
   const rateLimit = require('express-rate-limit');
   ```

5. **Environment Variables**
   - Never commit `.env` file
   - Use strong secrets in production
   - Restrict CORS origins

---

## 🧪 Testing

### Backend Testing

```bash
# Install testing dependencies
npm install --save-dev jest supertest

# Run tests
npm test
```

**Example Test**:
```javascript
const request = require('supertest');
const app = require('./server');

describe('GET /api/items/get-item', () => {
  it('should return all items', async () => {
    const res = await request(app).get('/api/items/get-item');
    expect(res.statusCode).toBe(200);
    expect(Array.isArray(res.body)).toBe(true);
  });
});
```

### Frontend Testing

```bash
cd client
npm test
```

**Example Test**:
```javascript
import { render, screen } from '@testing-library/react';
import ItemList from './components/ItemList';

test('renders item name', () => {
  const item = { name: 'Test Item', price: 100, image: 'test.jpg' };
  render(<ItemList item={item} />);
  expect(screen.getByText('Test Item')).toBeInTheDocument();
});
```

---

## 🚀 Deployment

### Quick Deployment Options

1. **Heroku** (Full Stack)
   ```bash
   heroku create
   heroku config:set MONGODB_URI=<your-db-uri>
   git push heroku main
   ```

2. **Netlify** (Frontend) + **Heroku** (Backend)
   - Deploy backend to Heroku
   - Build frontend: `npm run build`
   - Deploy build folder to Netlify

3. **Vercel** (Frontend) + **DigitalOcean** (Backend)
   - Deploy backend to DigitalOcean Droplet
   - Deploy frontend to Vercel

For detailed deployment guide, see [SETUP_AND_USAGE_GUIDE.md#deployment](./SETUP_AND_USAGE_GUIDE.md#deployment).

---

## 📝 Development Guidelines

### Code Style

- Use functional components with hooks
- Follow ESLint configuration
- Write descriptive variable names
- Add comments for complex logic
- Keep components small and focused

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and commit
git add .
git commit -m "Add new feature"

# Push to remote
git push origin feature/new-feature

# Create pull request
```

### Commit Messages

Format: `<type>: <description>`

Types:
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation
- `style:` Formatting
- `refactor:` Code restructuring
- `test:` Adding tests
- `chore:` Maintenance

---

## 🐛 Common Issues

### Issue: MongoDB Connection Failed

**Solution**: Start MongoDB service
```bash
sudo systemctl start mongod
```

### Issue: Port Already in Use

**Solution**: Kill process or use different port
```bash
lsof -i :8080
kill -9 <PID>
```

### Issue: Frontend Not Connecting to Backend

**Solution**: Check proxy in `client/package.json`
```json
"proxy": "http://localhost:8080"
```

For more troubleshooting, see [SETUP_AND_USAGE_GUIDE.md#troubleshooting](./SETUP_AND_USAGE_GUIDE.md#troubleshooting).

---

## 📖 Additional Resources

### Official Documentation

- [MongoDB Docs](https://docs.mongodb.com/)
- [Express.js Docs](https://expressjs.com/)
- [React Docs](https://react.dev/)
- [Redux Docs](https://redux.js.org/)
- [Ant Design Docs](https://ant.design/)

### Tutorials

- [MERN Stack Tutorial](https://www.mongodb.com/languages/mern-stack-tutorial)
- [React + Redux Tutorial](https://redux.js.org/tutorials/essentials/part-1-overview-concepts)
- [MongoDB University](https://university.mongodb.com/)

### Tools

- [Postman](https://www.postman.com/) - API testing
- [MongoDB Compass](https://www.mongodb.com/products/compass) - Database GUI
- [React DevTools](https://react.dev/learn/react-developer-tools) - React debugging
- [Redux DevTools](https://github.com/reduxjs/redux-devtools) - Redux debugging

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests
5. Update documentation
6. Submit a pull request

---

## 📄 License

ISC License - See LICENSE file for details

---

## 👤 Author

**Bariq Abrar Ramadhan**

Project: Web App POS MERN

---

## 📞 Support

For issues, questions, or contributions:

1. Check the documentation
2. Search existing issues
3. Create a new issue with details
4. Contact the development team

---

## 🗺️ Roadmap

### Upcoming Features

- [ ] JWT authentication
- [ ] Password hashing
- [ ] Input validation
- [ ] User roles (admin, cashier)
- [ ] Product categories
- [ ] PDF invoice generation
- [ ] Sales reports and analytics
- [ ] Inventory alerts
- [ ] Multi-language support
- [ ] Dark mode
- [ ] Mobile responsive improvements
- [ ] PWA support

### Version History

- **v1.0.0** - Initial release
  - User authentication
  - Item management
  - Shopping cart
  - Bill generation
  - Transaction history

---

## 🎯 Getting Help

### Documentation

1. Start with [Setup Guide](./SETUP_AND_USAGE_GUIDE.md)
2. Review [API Documentation](./API_DOCUMENTATION.md) for backend
3. Check [Component Documentation](./COMPONENT_DOCUMENTATION.md) for frontend
4. See [Examples](./EXAMPLES.md) for code snippets

### Debugging

1. Check browser console for errors
2. Review Network tab for failed requests
3. Check Redux DevTools for state issues
4. Review server logs for backend errors

### Community

- Create GitHub issues for bugs
- Join discussions for questions
- Contribute to documentation
- Share your improvements

---

**Last Updated**: 2025-10-19

**Documentation Version**: 1.0.0
