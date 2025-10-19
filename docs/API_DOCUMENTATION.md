# API Documentation

## Overview

This document provides comprehensive documentation for all public APIs in the POS (Point of Sale) Web Application built with MERN stack.

**Base URL**: `http://localhost:8080/api`

---

## Table of Contents

1. [Authentication APIs](#authentication-apis)
2. [User APIs](#user-apis)
3. [Item APIs](#item-apis)
4. [Bill APIs](#bill-apis)
5. [Data Models](#data-models)
6. [Error Handling](#error-handling)

---

## Authentication APIs

### Login

Authenticates a user and returns user data.

**Endpoint**: `POST /api/users/login`

**Request Body**:
```json
{
  "userId": "string (required)",
  "password": "string (required)"
}
```

**Success Response**:
- **Code**: 200 OK
- **Content**: `"Login Berhasil"`

**Error Response**:
- **Code**: 200 OK (note: should be 401)
- **Content**: 
```json
{
  "message": "Login Gagal",
  "user": null
}
```

**Example Usage**:
```javascript
// Using axios
const loginUser = async (userId, password) => {
  try {
    const response = await axios.post('/api/users/login', {
      userId: 'user123',
      password: 'password123'
    });
    console.log(response.data);
  } catch (error) {
    console.error('Login failed:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X POST http://localhost:8080/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"userId": "user123", "password": "password123"}'
```

---

### Register

Creates a new user account.

**Endpoint**: `POST /api/users/register`

**Request Body**:
```json
{
  "name": "string (required)",
  "userId": "string (required, unique)",
  "password": "string (required)"
}
```

**Success Response**:
- **Code**: 201 Created
- **Content**: `"Register Berhasil"`

**Error Response**:
- **Code**: 400 Bad Request
- **Content**: Error object

**Example Usage**:
```javascript
// Using axios
const registerUser = async (userData) => {
  try {
    const response = await axios.post('/api/users/register', {
      name: 'John Doe',
      userId: 'johndoe123',
      password: 'securePassword123'
    });
    console.log(response.data);
  } catch (error) {
    console.error('Registration failed:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X POST http://localhost:8080/api/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "userId": "johndoe123",
    "password": "securePassword123"
  }'
```

---

## Item APIs

### Get All Items

Retrieves all items from the database.

**Endpoint**: `GET /api/items/get-item`

**Request Parameters**: None

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of item objects
```json
[
  {
    "_id": "string",
    "name": "string",
    "price": number,
    "image": "string (URL)",
    "createdAt": "date",
    "updatedAt": "date"
  }
]
```

**Example Usage**:
```javascript
// Using axios
const getAllItems = async () => {
  try {
    const response = await axios.get('/api/items/get-item');
    console.log('Items:', response.data);
    return response.data;
  } catch (error) {
    console.error('Failed to fetch items:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X GET http://localhost:8080/api/items/get-item
```

**Example Response**:
```json
[
  {
    "_id": "64a1b2c3d4e5f6g7h8i9j0k1",
    "name": "Laptop",
    "price": 15000000,
    "image": "https://example.com/laptop.jpg",
    "createdAt": "2023-05-15T10:30:00.000Z",
    "updatedAt": "2023-05-15T10:30:00.000Z"
  },
  {
    "_id": "64a1b2c3d4e5f6g7h8i9j0k2",
    "name": "Mouse",
    "price": 250000,
    "image": "https://example.com/mouse.jpg",
    "createdAt": "2023-05-15T10:35:00.000Z",
    "updatedAt": "2023-05-15T10:35:00.000Z"
  }
]
```

---

### Add Item

Creates a new item in the database.

**Endpoint**: `POST /api/items/add-item`

**Request Body**:
```json
{
  "name": "string (required)",
  "price": "number (required)",
  "image": "string (required, URL)"
}
```

**Success Response**:
- **Code**: 201 Created
- **Content**: `"Item Created Successfully!"`

**Error Response**:
- **Code**: 400 Bad Request
- **Content**: Error object

**Example Usage**:
```javascript
// Using axios
const addNewItem = async (itemData) => {
  try {
    const response = await axios.post('/api/items/add-item', {
      name: 'Wireless Keyboard',
      price: 450000,
      image: 'https://example.com/keyboard.jpg'
    });
    console.log(response.data);
  } catch (error) {
    console.error('Failed to add item:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X POST http://localhost:8080/api/items/add-item \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Keyboard",
    "price": 450000,
    "image": "https://example.com/keyboard.jpg"
  }'
```

---

### Edit Item

Updates an existing item.

**Endpoint**: `PUT /api/items/edit-item`

**Request Body**:
```json
{
  "itemId": "string (required)",
  "name": "string (optional)",
  "price": "number (optional)",
  "image": "string (optional, URL)"
}
```

**Success Response**:
- **Code**: 201 OK
- **Content**: `"item Updated"`

**Error Response**:
- **Code**: 400 Bad Request
- **Content**: Error object

**Example Usage**:
```javascript
// Using axios
const updateItem = async (itemId, updates) => {
  try {
    const response = await axios.put('/api/items/edit-item', {
      itemId: '64a1b2c3d4e5f6g7h8i9j0k1',
      name: 'Gaming Laptop',
      price: 18000000
    });
    console.log(response.data);
  } catch (error) {
    console.error('Failed to update item:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X PUT http://localhost:8080/api/items/edit-item \
  -H "Content-Type: application/json" \
  -d '{
    "itemId": "64a1b2c3d4e5f6g7h8i9j0k1",
    "name": "Gaming Laptop",
    "price": 18000000
  }'
```

---

### Delete Item

Deletes an item from the database.

**Endpoint**: `POST /api/items/delete-item`

**Request Body**:
```json
{
  "itemId": "string (required)"
}
```

**Success Response**:
- **Code**: 200 OK
- **Content**: `"item Deleted"`

**Error Response**:
- **Code**: 400 Bad Request
- **Content**: Error object

**Example Usage**:
```javascript
// Using axios
const deleteItem = async (itemId) => {
  try {
    const response = await axios.post('/api/items/delete-item', {
      itemId: '64a1b2c3d4e5f6g7h8i9j0k1'
    });
    console.log(response.data);
  } catch (error) {
    console.error('Failed to delete item:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X POST http://localhost:8080/api/items/delete-item \
  -H "Content-Type: application/json" \
  -d '{"itemId": "64a1b2c3d4e5f6g7h8i9j0k1"}'
```

---

## Bill APIs

### Get All Bills

Retrieves all bills from the database.

**Endpoint**: `GET /api/bills/get-bill`

**Request Parameters**: None

**Success Response**:
- **Code**: 200 OK
- **Content**: Array of bill objects
```json
[
  {
    "_id": "string",
    "totalAmount": number,
    "paymentMethod": "string",
    "cartItems": [],
    "date": "date",
    "createdAt": "date",
    "updatedAt": "date"
  }
]
```

**Example Usage**:
```javascript
// Using axios
const getAllBills = async () => {
  try {
    const response = await axios.get('/api/bills/get-bill');
    console.log('Bills:', response.data);
    return response.data;
  } catch (error) {
    console.error('Failed to fetch bills:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X GET http://localhost:8080/api/bills/get-bill
```

**Example Response**:
```json
[
  {
    "_id": "64a1b2c3d4e5f6g7h8i9j0k3",
    "totalAmount": 15500000,
    "paymentMethod": "Card",
    "cartItems": [
      {
        "_id": "64a1b2c3d4e5f6g7h8i9j0k1",
        "name": "Laptop",
        "price": 15000000,
        "quantity": 1,
        "image": "https://example.com/laptop.jpg"
      },
      {
        "_id": "64a1b2c3d4e5f6g7h8i9j0k2",
        "name": "Mouse",
        "price": 250000,
        "quantity": 2,
        "image": "https://example.com/mouse.jpg"
      }
    ],
    "date": "2023-05-15T10:40:00.000Z",
    "createdAt": "2023-05-15T10:40:00.000Z",
    "updatedAt": "2023-05-15T10:40:00.000Z"
  }
]
```

---

### Add Bill

Creates a new bill (transaction record).

**Endpoint**: `POST /api/bills/add-bill`

**Request Body**:
```json
{
  "totalAmount": "number (required)",
  "paymentMethod": "string (required)",
  "cartItems": "array (required)",
  "subTotal": "number (optional)",
  "userId": "string (optional)"
}
```

**Success Response**:
- **Code**: 201 Created
- **Content**: `"Bill Created Successfully!"`

**Error Response**:
- **Code**: 200 OK
- **Content**: `"Error Boss"`

**Example Usage**:
```javascript
// Using axios
const createBill = async (billData) => {
  try {
    const response = await axios.post('/api/bills/add-bill', {
      totalAmount: 15500000,
      paymentMethod: 'Card',
      cartItems: [
        {
          _id: '64a1b2c3d4e5f6g7h8i9j0k1',
          name: 'Laptop',
          price: 15000000,
          quantity: 1,
          image: 'https://example.com/laptop.jpg'
        },
        {
          _id: '64a1b2c3d4e5f6g7h8i9j0k2',
          name: 'Mouse',
          price: 250000,
          quantity: 2,
          image: 'https://example.com/mouse.jpg'
        }
      ],
      subTotal: 15500000,
      userId: '64a1b2c3d4e5f6g7h8i9j0k0'
    });
    console.log(response.data);
  } catch (error) {
    console.error('Failed to create bill:', error);
  }
};
```

**Example with cURL**:
```bash
curl -X POST http://localhost:8080/api/bills/add-bill \
  -H "Content-Type: application/json" \
  -d '{
    "totalAmount": 15500000,
    "paymentMethod": "Card",
    "cartItems": [
      {
        "_id": "64a1b2c3d4e5f6g7h8i9j0k1",
        "name": "Laptop",
        "price": 15000000,
        "quantity": 1
      }
    ]
  }'
```

---

## Data Models

### User Model

```javascript
{
  name: {
    type: String,
    required: true
  },
  userId: {
    type: String,
    required: true,
    unique: true
  },
  password: {
    type: String,
    required: true
  },
  verified: {
    type: Boolean,
    required: true,
    default: false
  },
  timestamps: true  // Automatically adds createdAt and updatedAt
}
```

### Item Model

```javascript
{
  name: {
    type: String,
    required: true
  },
  price: {
    type: Number,
    required: true
  },
  image: {
    type: String,
    required: true
  },
  timestamps: true  // Automatically adds createdAt and updatedAt
}
```

### Bill Model

```javascript
{
  totalAmount: {
    type: Number,
    required: true
  },
  paymentMethod: {
    type: String,
    required: true
  },
  cartItems: {
    type: Array,
    required: true
  },
  date: {
    type: Date,
    default: Date.now()
  },
  timestamps: true  // Automatically adds createdAt and updatedAt
}
```

---

## Error Handling

### Common Error Responses

**400 Bad Request**:
```json
{
  "error": "Error message describing what went wrong"
}
```

**500 Internal Server Error**:
```
"Error Boss"
```

### Best Practices

1. Always wrap API calls in try-catch blocks
2. Handle both success and error responses appropriately
3. Validate data before sending requests
4. Use proper HTTP status codes (note: some endpoints need improvement)
5. Implement proper authentication middleware (currently missing)

### Example Error Handling:

```javascript
const apiCall = async () => {
  try {
    const response = await axios.post('/api/items/add-item', itemData);
    
    // Handle success
    if (response.status === 201) {
      console.log('Success:', response.data);
    }
  } catch (error) {
    // Handle error
    if (error.response) {
      // Server responded with error status
      console.error('Error:', error.response.status);
      console.error('Message:', error.response.data);
    } else if (error.request) {
      // Request made but no response
      console.error('No response from server');
    } else {
      // Something else went wrong
      console.error('Error:', error.message);
    }
  }
};
```

---

## API Testing Examples

### Using Postman

1. **Set Base URL**: `http://localhost:8080`
2. **Add Headers**: 
   - `Content-Type: application/json`
3. **Test Authentication**:
   - Method: POST
   - URL: `/api/users/login`
   - Body: `{"userId": "test123", "password": "test123"}`

### Using JavaScript Fetch API

```javascript
// GET Request
fetch('http://localhost:8080/api/items/get-item')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));

// POST Request
fetch('http://localhost:8080/api/items/add-item', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    name: 'Test Item',
    price: 100000,
    image: 'https://example.com/test.jpg'
  })
})
  .then(response => response.text())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

---

## Notes

1. **Authentication**: The current implementation stores authentication in localStorage but doesn't use JWT tokens or session management. Consider implementing proper authentication middleware.

2. **Password Security**: Passwords are stored in plain text. Implement bcrypt hashing (bcryptjs is already in dependencies).

3. **API Versioning**: Consider adding versioning to your API (e.g., `/api/v1/items`).

4. **Rate Limiting**: Implement rate limiting to prevent abuse.

5. **CORS**: CORS is enabled for all origins. Consider restricting this in production.

6. **Validation**: Add input validation middleware (e.g., express-validator).

7. **Documentation**: Consider using Swagger/OpenAPI for interactive API documentation.
