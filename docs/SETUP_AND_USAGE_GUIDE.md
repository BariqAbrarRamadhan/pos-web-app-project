# Setup and Usage Guide

## Overview

Complete guide for setting up, running, and using the POS (Point of Sale) Web Application built with MERN stack (MongoDB, Express.js, React, Node.js).

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
4. [Running the Application](#running-the-application)
5. [Usage Guide](#usage-guide)
6. [Development Workflow](#development-workflow)
7. [Deployment](#deployment)
8. [Troubleshooting](#troubleshooting)
9. [FAQ](#faq)

---

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

- **Node.js** (v14 or higher)
  ```bash
  node --version
  ```

- **npm** (comes with Node.js)
  ```bash
  npm --version
  ```

- **MongoDB** (v4.4 or higher)
  - Local installation OR
  - MongoDB Atlas account (cloud database)
  ```bash
  mongod --version
  ```

- **Git** (for version control)
  ```bash
  git --version
  ```

### Recommended Tools

- **Postman** - API testing
- **VS Code** - Code editor
- **MongoDB Compass** - Database GUI
- **Chrome DevTools** - Frontend debugging

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd pos-web-app-project
```

### 2. Install Backend Dependencies

```bash
# Install root-level dependencies
npm install
```

**Dependencies installed**:
- `express` - Web framework
- `mongoose` - MongoDB ODM
- `cors` - Cross-Origin Resource Sharing
- `dotenv` - Environment variables
- `bcryptjs` - Password hashing
- `body-parser` - Request body parsing
- `morgan` - HTTP request logger
- `colors` - Console colors
- `concurrently` - Run multiple commands
- `nodemon` - Auto-restart server (dev)

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

**Key Frontend Dependencies**:
- `react` - UI library
- `react-dom` - React rendering
- `react-router-dom` - Routing
- `redux` - State management
- `react-redux` - React-Redux bindings
- `axios` - HTTP client
- `antd` - UI component library
- `@ant-design/icons` - Icon library

### 4. Return to Root Directory

```bash
cd ..
```

---

## Configuration

### 1. Environment Variables

Create a `.env` file in the root directory:

```bash
touch .env
```

Add the following variables:

```env
# Server Configuration
PORT=8080
NODE_ENV=development

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/pos_database

# Or use MongoDB Atlas
# MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/pos_database?retryWrites=true&w=majority

# Optional: Additional Configuration
# JWT_SECRET=your_jwt_secret_key_here
# SESSION_SECRET=your_session_secret_here
```

### 2. Database Configuration

**Option A: Local MongoDB**

1. Start MongoDB service:
   ```bash
   # On macOS
   brew services start mongodb-community
   
   # On Ubuntu
   sudo systemctl start mongod
   
   # On Windows
   net start MongoDB
   ```

2. Verify MongoDB is running:
   ```bash
   mongo
   # or
   mongosh
   ```

**Option B: MongoDB Atlas (Cloud)**

1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get connection string
4. Add to `.env` file
5. Whitelist your IP address

### 3. Database Connection

**File**: `config/config.js`

```javascript
const mongoose = require('mongoose');

const connectDb = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/pos_database', {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log('MongoDB Connected Successfully'.bgGreen.white);
  } catch (error) {
    console.error('MongoDB Connection Error:'.bgRed.white, error.message);
    process.exit(1);
  }
};

module.exports = connectDb;
```

### 4. Client Proxy Configuration

**File**: `client/package.json`

Add proxy to connect frontend to backend:

```json
{
  "proxy": "http://localhost:8080"
}
```

This allows axios to use relative URLs like `/api/items` instead of `http://localhost:8080/api/items`.

---

## Running the Application

### Development Mode

#### Option 1: Run Both Frontend and Backend Concurrently

```bash
npm run dev
```

This command runs both servers simultaneously:
- Backend: `http://localhost:8080`
- Frontend: `http://localhost:3000`

#### Option 2: Run Separately

**Terminal 1 - Backend**:
```bash
npm run server
```

**Terminal 2 - Frontend**:
```bash
npm run client
```

### Production Mode

#### Backend Only

```bash
npm start
```

#### Build Frontend

```bash
cd client
npm run build
```

This creates an optimized production build in `client/build/`.

### Available Scripts

```json
{
  "start": "node server.js",           // Start backend server
  "server": "nodemon server.js",       // Start backend with auto-reload
  "client": "npm start --prefix client", // Start frontend
  "dev": "concurrently \"npm run server\" \"npm run client\"", // Run both
  "seed": "node seeder.js"             // Seed database (if available)
}
```

---

## Usage Guide

### First Time Setup

#### 1. Register a User

1. Navigate to `http://localhost:3000/register`
2. Fill in the registration form:
   - **Name**: Your full name
   - **User ID**: Unique username
   - **Password**: Secure password
3. Click "Register"
4. You'll see "Register Berhasil" (Registration Successful)

**Example**:
```
Name: Admin User
User ID: admin123
Password: admin123
```

#### 2. Login

1. Navigate to `http://localhost:3000/login`
2. Enter credentials:
   - **User ID**: Your registered user ID
   - **Password**: Your password
3. Click "Login"
4. On success, you'll be redirected to the homepage

#### 3. Add Items to Inventory

1. Navigate to `/items` from the sidebar menu
2. Click "Add Item" button
3. Fill in item details:
   - **Name**: Product name
   - **Price**: Product price (in Rupiah)
   - **Image**: Image URL
4. Click "Submit"

**Example Item**:
```json
{
  "name": "Laptop HP",
  "price": 8500000,
  "image": "https://example.com/laptop.jpg"
}
```

### Making a Transaction

#### Step 1: Add Items to Cart

1. Navigate to `/transaksi` (Transaction page)
2. Browse available items
3. Click "Add to Cart" on desired items
4. Cart sidebar will show added items

#### Step 2: Manage Cart

1. Click shopping cart icon in header
2. View cart items with quantities
3. Use `+` button to increase quantity
4. Use `-` button to decrease quantity
5. Use trash icon to remove item
6. View real-time subtotal

#### Step 3: Generate Bill

1. Click "Bayar" (Pay) button in cart
2. Select payment method:
   - **Card**
   - **Cash**
3. Review subtotal
4. Click "Bayar" (Pay) to confirm
5. Bill is generated and saved
6. Redirected to Bills page

### Viewing Bills

1. Navigate to `/bills` from sidebar
2. View list of all transactions
3. See details:
   - Date and time
   - Total amount
   - Payment method
   - Items purchased
4. Filter or search bills (if implemented)
5. Print invoice (if implemented)

### Managing Inventory

#### Add Item

1. Go to `/items`
2. Click "Add Item"
3. Fill form and submit

#### Edit Item

1. Go to `/items`
2. Find item in table
3. Click "Edit" button
4. Update details
5. Submit changes

#### Delete Item

1. Go to `/items`
2. Find item in table
3. Click "Delete" button
4. Confirm deletion

### Logout

1. Click "Logout" in sidebar
2. Authentication is cleared
3. Redirected to login page

---

## Development Workflow

### Project Structure

```
pos-web-app-project/
├── client/                 # React frontend
│   ├── public/            # Static files
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── redux/         # State management
│   │   ├── styles/        # CSS files
│   │   ├── images/        # Image assets
│   │   ├── App.js         # Main app component
│   │   └── index.js       # Entry point
│   └── package.json
├── config/                # Configuration files
│   └── config.js          # Database config
├── controllers/           # Route controllers
│   ├── userController.js
│   ├── itemController.js
│   └── billController.js
├── models/                # Mongoose models
│   ├── userModel.js
│   ├── itemModel.js
│   └── billModel.js
├── routes/                # API routes
│   ├── userRoutes.js
│   ├── itemRoutes.js
│   └── billRoutes.js
├── docs/                  # Documentation
│   ├── API_DOCUMENTATION.md
│   ├── COMPONENT_DOCUMENTATION.md
│   └── SETUP_AND_USAGE_GUIDE.md
├── .env                   # Environment variables
├── server.js              # Express server
├── package.json           # Backend dependencies
└── README.md              # Project readme
```

### Adding New Features

#### 1. Add New API Endpoint

**Step 1**: Create Model (`models/newModel.js`)
```javascript
const mongoose = require('mongoose');

const newSchema = mongoose.Schema({
  field1: { type: String, required: true },
  field2: { type: Number, required: true }
}, { timestamps: true });

module.exports = mongoose.model('newcollection', newSchema);
```

**Step 2**: Create Controller (`controllers/newController.js`)
```javascript
const NewModel = require('../models/newModel');

const getDataController = async (req, res) => {
  try {
    const data = await NewModel.find();
    res.status(200).send(data);
  } catch (error) {
    res.status(400).send(error);
  }
};

module.exports = { getDataController };
```

**Step 3**: Create Routes (`routes/newRoutes.js`)
```javascript
const express = require('express');
const { getDataController } = require('../controllers/newController');

const router = express.Router();
router.get('/get-data', getDataController);

module.exports = router;
```

**Step 4**: Register Route (`server.js`)
```javascript
app.use('/api/newroute', require('./routes/newRoutes'));
```

#### 2. Add New React Component

**Step 1**: Create Component (`client/src/components/NewComponent.js`)
```jsx
import React, { useState } from 'react';

const NewComponent = ({ prop1, prop2 }) => {
  const [state, setState] = useState(initialValue);

  const handleAction = () => {
    // Logic here
  };

  return (
    <div>
      {/* JSX here */}
    </div>
  );
};

export default NewComponent;
```

**Step 2**: Import and Use
```jsx
import NewComponent from './components/NewComponent';

<NewComponent prop1="value" prop2={variable} />
```

#### 3. Add New Redux Action

**Update Reducer** (`client/src/redux/rootReducer.js`)
```javascript
case 'NEW_ACTION':
  return {
    ...state,
    newField: action.payload
  }
```

**Dispatch Action**
```javascript
dispatch({
  type: 'NEW_ACTION',
  payload: data
});
```

### Code Style Guidelines

#### JavaScript/React

```javascript
// Use functional components
const MyComponent = ({ prop }) => {
  // Component logic
  return <div>Content</div>;
};

// Use descriptive names
const handleSubmit = () => { };
const fetchUserData = async () => { };

// Use async/await
const fetchData = async () => {
  try {
    const response = await axios.get('/api/data');
    return response.data;
  } catch (error) {
    console.error(error);
  }
};
```

#### Backend

```javascript
// Use descriptive controller names
const getUserController = async (req, res) => {
  try {
    // Logic here
    res.status(200).send(data);
  } catch (error) {
    res.status(400).send(error);
  }
};

// Use proper error handling
// Use appropriate HTTP status codes
// Validate input data
```

---

## Deployment

### Deploy Backend (Node.js)

#### Option 1: Heroku

1. Install Heroku CLI
2. Login to Heroku:
   ```bash
   heroku login
   ```

3. Create Heroku app:
   ```bash
   heroku create your-app-name
   ```

4. Set environment variables:
   ```bash
   heroku config:set MONGODB_URI=your_mongodb_uri
   heroku config:set PORT=8080
   ```

5. Deploy:
   ```bash
   git push heroku main
   ```

#### Option 2: DigitalOcean

1. Create droplet
2. SSH into server
3. Install Node.js and MongoDB
4. Clone repository
5. Install dependencies
6. Set up PM2 for process management
7. Configure Nginx as reverse proxy

#### Option 3: AWS EC2

1. Launch EC2 instance
2. Configure security groups
3. Install Node.js
4. Set up application
5. Use PM2 for process management
6. Configure load balancer (optional)

### Deploy Frontend (React)

#### Option 1: Netlify

1. Build production version:
   ```bash
   cd client
   npm run build
   ```

2. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

3. Deploy:
   ```bash
   netlify deploy --prod --dir=build
   ```

#### Option 2: Vercel

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   cd client
   vercel --prod
   ```

#### Option 3: Serve from Backend

1. Build React app:
   ```bash
   cd client
   npm run build
   ```

2. Update `server.js`:
   ```javascript
   const path = require('path');

   // Serve static files
   app.use(express.static(path.join(__dirname, 'client/build')));

   // Handle React routing
   app.get('*', (req, res) => {
     res.sendFile(path.join(__dirname, 'client/build', 'index.html'));
   });
   ```

### Environment Configuration

**Production .env**:
```env
NODE_ENV=production
PORT=8080
MONGODB_URI=your_production_mongodb_uri
```

**Update CORS for production**:
```javascript
app.use(cors({
  origin: process.env.CLIENT_URL || 'https://your-frontend-url.com',
  credentials: true
}));
```

---

## Troubleshooting

### Common Issues

#### 1. MongoDB Connection Error

**Problem**: Cannot connect to MongoDB

**Solution**:
```bash
# Check if MongoDB is running
sudo systemctl status mongod

# Start MongoDB
sudo systemctl start mongod

# Check connection string in .env
MONGODB_URI=mongodb://localhost:27017/pos_database
```

#### 2. Port Already in Use

**Problem**: `Error: listen EADDRINUSE: address already in use :::8080`

**Solution**:
```bash
# Find process using port 8080
lsof -i :8080

# Kill the process
kill -9 <PID>

# Or use different port
PORT=8081 npm start
```

#### 3. Proxy Error in Frontend

**Problem**: API calls fail with 404 or network error

**Solution**:
1. Verify proxy in `client/package.json`:
   ```json
   "proxy": "http://localhost:8080"
   ```

2. Restart both servers
3. Check CORS configuration

#### 4. Authentication Not Persisting

**Problem**: User gets logged out on page refresh

**Solution**:
1. Check localStorage:
   ```javascript
   localStorage.getItem('auth')
   ```

2. Verify ProtectedRoute implementation
3. Check browser console for errors

#### 5. Cart Items Not Saving

**Problem**: Cart empties on page refresh

**Solution**:
1. Verify localStorage implementation in DefaultLayout
2. Check Redux initial state:
   ```javascript
   const initialState = {
     cartItems: JSON.parse(localStorage.getItem('cartItems')) || []
   }
   ```

#### 6. Build Errors

**Problem**: Frontend build fails

**Solution**:
```bash
# Clear cache
cd client
rm -rf node_modules
rm package-lock.json
npm install

# Clear build directory
rm -rf build
npm run build
```

### Debug Mode

#### Enable Debug Logs

**Backend**:
```javascript
// Add to server.js
if (process.env.NODE_ENV === 'development') {
  app.use((req, res, next) => {
    console.log(`${req.method} ${req.path}`);
    next();
  });
}
```

**Frontend**:
```javascript
// Add to Redux reducer
export const rootReducer = (state = initialState, action) => {
  console.log('Action:', action.type, 'Payload:', action.payload);
  // reducer logic
}
```

#### Chrome DevTools

1. Open DevTools (F12)
2. Network tab - Check API calls
3. Console tab - Check errors
4. Application tab - Check localStorage
5. Redux DevTools - Monitor state changes

---

## FAQ

### General Questions

**Q: What database does this use?**
A: MongoDB with Mongoose ODM

**Q: Can I use PostgreSQL instead?**
A: Yes, but you'll need to change models and use Sequelize or TypeORM

**Q: Is this production-ready?**
A: Basic functionality is complete, but needs:
- Authentication middleware (JWT)
- Password hashing
- Input validation
- Error handling improvements
- Security enhancements
- Testing

### Technical Questions

**Q: How do I add authentication middleware?**
A: 
```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');

const auth = (req, res, next) => {
  try {
    const token = req.header('Authorization').replace('Bearer ', '');
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.userId = decoded.userId;
    next();
  } catch (error) {
    res.status(401).send({ error: 'Please authenticate' });
  }
};

module.exports = auth;
```

**Q: How do I implement password hashing?**
A:
```javascript
const bcrypt = require('bcryptjs');

// When registering
const hashedPassword = await bcrypt.hash(password, 10);

// When logging in
const isMatch = await bcrypt.compare(password, user.password);
```

**Q: How do I add form validation?**
A:
```javascript
// Install express-validator
npm install express-validator

// Use in route
const { body, validationResult } = require('express-validator');

router.post('/register',
  body('userId').isLength({ min: 3 }),
  body('password').isLength({ min: 6 }),
  async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    // Continue with registration
  }
);
```

### Feature Requests

**Q: How do I add user roles (admin, cashier)?**
A: Add `role` field to user model and create authorization middleware

**Q: How do I add product categories?**
A: Add `category` field to item model and create category filter

**Q: How do I export bills to PDF?**
A: Use `jspdf` or `pdfmake` libraries

**Q: How do I add search functionality?**
A: Implement text search with MongoDB text indexes

---

## Additional Resources

### Documentation
- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [Ant Design Documentation](https://ant.design/)
- [Redux Documentation](https://redux.js.org/)

### Tutorials
- [MERN Stack Tutorial](https://www.mongodb.com/languages/mern-stack-tutorial)
- [React Router Tutorial](https://reactrouter.com/en/main/start/tutorial)
- [Redux Tutorial](https://redux.js.org/tutorials/essentials/part-1-overview-concepts)

### Tools
- [Postman](https://www.postman.com/)
- [MongoDB Compass](https://www.mongodb.com/products/compass)
- [VS Code](https://code.visualstudio.com/)
- [React DevTools](https://react.dev/learn/react-developer-tools)
- [Redux DevTools](https://github.com/reduxjs/redux-devtools)

---

## Support

For issues and questions:
1. Check this documentation
2. Review error logs
3. Check browser console
4. Check API responses in Network tab
5. Review Redux state in DevTools

---

## Contributing

If you'd like to contribute:
1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

---

## License

ISC License - See package.json for details

---

## Author

Bariq Abrar Ramadhan
