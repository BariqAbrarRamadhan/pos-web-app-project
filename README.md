# POS Web Application

A full-stack Point of Sale (POS) web application built with the MERN stack (MongoDB, Express.js, React, Node.js).

## 📋 Overview

This application provides a complete solution for managing retail transactions, inventory, and billing operations. It features a modern React frontend with Redux state management, a RESTful Express.js backend, and MongoDB for data persistence.

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Installation

```bash
# Install backend dependencies
npm install

# Install frontend dependencies
cd client
npm install
cd ..
```

### Configuration

Create a `.env` file in the root directory:

```env
PORT=8080
MONGODB_URI=mongodb://localhost:27017/pos_database
NODE_ENV=development
```

### Running the Application

```bash
# Run both frontend and backend concurrently
npm run dev

# Or run separately:
# Backend: npm run server
# Frontend: npm run client
```

The application will be available at:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:8080

## 📚 Documentation

Comprehensive documentation is available in the `docs/` directory:

### [📖 Complete Documentation Index](./docs/README.md)
Main documentation hub with links to all guides

### [🔌 API Documentation](./docs/API_DOCUMENTATION.md)
Complete REST API reference including:
- Authentication endpoints (login/register)
- Item management APIs (CRUD operations)
- Bill/transaction APIs
- Data models and schemas
- Request/response examples
- cURL and JavaScript usage examples

### [⚛️ Component Documentation](./docs/COMPONENT_DOCUMENTATION.md)
React components and pages reference:
- Component descriptions and features
- Props and state management
- Redux integration guide
- Routing configuration
- Testing strategies

### [🛠️ Setup and Usage Guide](./docs/SETUP_AND_USAGE_GUIDE.md)
Step-by-step setup and usage instructions:
- Installation and configuration
- Running the application
- User workflows and features
- Development guidelines
- Deployment instructions
- Troubleshooting tips

### [💡 Code Examples](./docs/EXAMPLES.md)
Practical code snippets and examples:
- Backend API implementation
- Frontend component patterns
- Redux integration examples
- Full feature implementations

## ✨ Features

- **User Authentication**: Login and registration system
- **Inventory Management**: Complete CRUD operations for items
- **Shopping Cart**: Add, update, and remove items with real-time calculation
- **Transaction Processing**: Generate bills with multiple payment methods
- **Transaction History**: View and manage past transactions
- **Responsive UI**: Modern interface built with Ant Design
- **State Management**: Redux for global state handling
- **Data Persistence**: MongoDB for reliable data storage

## 🏗️ Technology Stack

### Backend
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **CORS** - Cross-origin resource sharing
- **Morgan** - HTTP request logger

### Frontend
- **React** - UI library
- **Redux** - State management
- **React Router** - Navigation
- **Axios** - HTTP client
- **Ant Design** - UI component library

## 📁 Project Structure

```
pos-web-app-project/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── redux/         # State management
│   │   └── styles/        # CSS files
│   └── package.json
├── controllers/           # Route controllers
├── models/               # Mongoose models
├── routes/               # API routes
├── config/               # Configuration files
├── docs/                 # Documentation
│   ├── README.md
│   ├── API_DOCUMENTATION.md
│   ├── COMPONENT_DOCUMENTATION.md
│   ├── SETUP_AND_USAGE_GUIDE.md
│   └── EXAMPLES.md
├── server.js             # Express server
└── package.json          # Backend dependencies
```

## 🎯 Available Scripts

### Root Directory

```bash
npm start        # Start backend server
npm run server   # Start backend with auto-reload (nodemon)
npm run client   # Start frontend development server
npm run dev      # Run both frontend and backend concurrently
```

### Client Directory

```bash
npm start        # Start development server
npm run build    # Build for production
npm test         # Run tests
```

## 🔌 API Endpoints

### Authentication
- `POST /api/users/login` - User login
- `POST /api/users/register` - User registration

### Items
- `GET /api/items/get-item` - Get all items
- `POST /api/items/add-item` - Create new item
- `PUT /api/items/edit-item` - Update item
- `POST /api/items/delete-item` - Delete item

### Bills
- `GET /api/bills/get-bill` - Get all bills
- `POST /api/bills/add-bill` - Create new bill

For detailed API documentation with examples, see [API_DOCUMENTATION.md](./docs/API_DOCUMENTATION.md).

## 🔐 Security Notes

**Important**: The current implementation needs security improvements:
- Passwords are stored in plain text (implement bcrypt hashing)
- No JWT authentication (add token-based auth)
- No input validation (add express-validator)
- CORS enabled for all origins (restrict in production)

See the documentation for security enhancement examples.

## 📝 Usage

1. **Register/Login**: Create an account or login
2. **Manage Items**: Add products to inventory via Items page
3. **Make Transactions**: Add items to cart from Transaction page
4. **Generate Bills**: Complete purchase and generate invoice
5. **View History**: Access past transactions in Bills page

For detailed usage instructions, see [SETUP_AND_USAGE_GUIDE.md](./docs/SETUP_AND_USAGE_GUIDE.md).

## 🚀 Deployment

The application can be deployed to various platforms:
- **Heroku** - Full stack deployment
- **Netlify/Vercel** - Frontend deployment
- **DigitalOcean** - Backend deployment
- **AWS** - Full infrastructure

See the [deployment guide](./docs/SETUP_AND_USAGE_GUIDE.md#deployment) for detailed instructions.

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests
5. Update documentation
6. Submit a pull request

## 📄 License

ISC License

## 👤 Author

**Bariq Abrar Ramadhan**

## 📞 Support

For questions and support:
- Check the [documentation](./docs/README.md)
- Review the [troubleshooting guide](./docs/SETUP_AND_USAGE_GUIDE.md#troubleshooting)
- Create an issue in the repository

---

**For comprehensive documentation, examples, and guides, visit the [docs directory](./docs/README.md).**
