# Code Examples and Snippets

## Overview

This document provides practical code examples for common tasks and operations in the POS Web Application.

---

## Table of Contents

1. [Backend Examples](#backend-examples)
2. [Frontend Examples](#frontend-examples)
3. [Redux Examples](#redux-examples)
4. [API Integration Examples](#api-integration-examples)
5. [Full Feature Examples](#full-feature-examples)

---

## Backend Examples

### 1. Creating a New API Endpoint

#### Step 1: Create the Model

```javascript
// models/categoryModel.js
const mongoose = require('mongoose');

const categorySchema = mongoose.Schema({
  name: {
    type: String,
    required: true,
    unique: true
  },
  description: {
    type: String,
    required: false
  },
  active: {
    type: Boolean,
    default: true
  }
}, { timestamps: true });

const Category = mongoose.model('categories', categorySchema);
module.exports = Category;
```

#### Step 2: Create the Controller

```javascript
// controllers/categoryController.js
const categoryModel = require('../models/categoryModel');

// Get all categories
const getCategoriesController = async (req, res) => {
  try {
    const categories = await categoryModel.find({ active: true });
    res.status(200).json(categories);
  } catch (error) {
    console.error('Error fetching categories:', error);
    res.status(500).json({ error: 'Failed to fetch categories' });
  }
};

// Add new category
const addCategoryController = async (req, res) => {
  try {
    const { name, description } = req.body;
    
    // Validate input
    if (!name) {
      return res.status(400).json({ error: 'Category name is required' });
    }
    
    // Check if category exists
    const existingCategory = await categoryModel.findOne({ name });
    if (existingCategory) {
      return res.status(409).json({ error: 'Category already exists' });
    }
    
    const newCategory = new categoryModel({ name, description });
    await newCategory.save();
    
    res.status(201).json({
      message: 'Category created successfully',
      category: newCategory
    });
  } catch (error) {
    console.error('Error creating category:', error);
    res.status(500).json({ error: 'Failed to create category' });
  }
};

// Update category
const updateCategoryController = async (req, res) => {
  try {
    const { categoryId, name, description, active } = req.body;
    
    const updatedCategory = await categoryModel.findByIdAndUpdate(
      categoryId,
      { name, description, active },
      { new: true, runValidators: true }
    );
    
    if (!updatedCategory) {
      return res.status(404).json({ error: 'Category not found' });
    }
    
    res.status(200).json({
      message: 'Category updated successfully',
      category: updatedCategory
    });
  } catch (error) {
    console.error('Error updating category:', error);
    res.status(500).json({ error: 'Failed to update category' });
  }
};

// Delete category (soft delete)
const deleteCategoryController = async (req, res) => {
  try {
    const { categoryId } = req.body;
    
    const category = await categoryModel.findByIdAndUpdate(
      categoryId,
      { active: false },
      { new: true }
    );
    
    if (!category) {
      return res.status(404).json({ error: 'Category not found' });
    }
    
    res.status(200).json({ message: 'Category deleted successfully' });
  } catch (error) {
    console.error('Error deleting category:', error);
    res.status(500).json({ error: 'Failed to delete category' });
  }
};

module.exports = {
  getCategoriesController,
  addCategoryController,
  updateCategoryController,
  deleteCategoryController
};
```

#### Step 3: Create Routes

```javascript
// routes/categoryRoutes.js
const express = require('express');
const {
  getCategoriesController,
  addCategoryController,
  updateCategoryController,
  deleteCategoryController
} = require('../controllers/categoryController');

const router = express.Router();

router.get('/get-categories', getCategoriesController);
router.post('/add-category', addCategoryController);
router.put('/update-category', updateCategoryController);
router.delete('/delete-category', deleteCategoryController);

module.exports = router;
```

#### Step 4: Register Routes in Server

```javascript
// server.js
app.use('/api/categories', require('./routes/categoryRoutes'));
```

### 2. Adding Authentication Middleware

```javascript
// middleware/auth.js
const jwt = require('jsonwebtoken');
const userModel = require('../models/userModel');

const auth = async (req, res, next) => {
  try {
    // Get token from header
    const token = req.header('Authorization')?.replace('Bearer ', '');
    
    if (!token) {
      return res.status(401).json({ error: 'No authentication token provided' });
    }
    
    // Verify token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Find user
    const user = await userModel.findById(decoded.userId);
    
    if (!user || !user.verified) {
      return res.status(401).json({ error: 'Invalid authentication' });
    }
    
    // Attach user to request
    req.user = user;
    req.userId = user._id;
    
    next();
  } catch (error) {
    console.error('Authentication error:', error);
    res.status(401).json({ error: 'Please authenticate' });
  }
};

module.exports = auth;
```

**Usage in Routes**:

```javascript
// routes/itemRoutes.js
const auth = require('../middleware/auth');

router.get('/get-item', auth, getItemController);
router.post('/add-item', auth, addItemController);
```

### 3. Input Validation Middleware

```javascript
// middleware/validation.js
const { body, validationResult } = require('express-validator');

// Validation rules for item
const itemValidationRules = () => {
  return [
    body('name')
      .trim()
      .notEmpty().withMessage('Item name is required')
      .isLength({ min: 3, max: 100 }).withMessage('Name must be 3-100 characters'),
    body('price')
      .notEmpty().withMessage('Price is required')
      .isNumeric().withMessage('Price must be a number')
      .isFloat({ min: 0 }).withMessage('Price must be positive'),
    body('image')
      .notEmpty().withMessage('Image URL is required')
      .isURL().withMessage('Must be a valid URL')
  ];
};

// Validation rules for user registration
const registerValidationRules = () => {
  return [
    body('name')
      .trim()
      .notEmpty().withMessage('Name is required')
      .isLength({ min: 2 }).withMessage('Name must be at least 2 characters'),
    body('userId')
      .trim()
      .notEmpty().withMessage('User ID is required')
      .isLength({ min: 3 }).withMessage('User ID must be at least 3 characters')
      .isAlphanumeric().withMessage('User ID must be alphanumeric'),
    body('password')
      .notEmpty().withMessage('Password is required')
      .isLength({ min: 6 }).withMessage('Password must be at least 6 characters')
  ];
};

// Check validation results
const validate = (req, res, next) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
  next();
};

module.exports = {
  itemValidationRules,
  registerValidationRules,
  validate
};
```

**Usage**:

```javascript
const { itemValidationRules, validate } = require('../middleware/validation');

router.post('/add-item', itemValidationRules(), validate, addItemController);
```

### 4. Error Handling Middleware

```javascript
// middleware/errorHandler.js
const errorHandler = (err, req, res, next) => {
  console.error('Error:', err);
  
  // Mongoose validation error
  if (err.name === 'ValidationError') {
    const errors = Object.values(err.errors).map(e => e.message);
    return res.status(400).json({
      error: 'Validation Error',
      details: errors
    });
  }
  
  // Mongoose duplicate key error
  if (err.code === 11000) {
    const field = Object.keys(err.keyPattern)[0];
    return res.status(409).json({
      error: `${field} already exists`
    });
  }
  
  // JWT errors
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).json({ error: 'Invalid token' });
  }
  
  if (err.name === 'TokenExpiredError') {
    return res.status(401).json({ error: 'Token expired' });
  }
  
  // Default error
  res.status(err.statusCode || 500).json({
    error: err.message || 'Internal Server Error'
  });
};

module.exports = errorHandler;
```

**Usage in Server**:

```javascript
// server.js
const errorHandler = require('./middleware/errorHandler');

// ... routes ...

// Error handler (must be last middleware)
app.use(errorHandler);
```

---

## Frontend Examples

### 1. Creating a Custom Hook for API Calls

```javascript
// hooks/useApi.js
import { useState, useCallback } from 'react';
import axios from 'axios';
import { message } from 'antd';
import { useDispatch } from 'react-redux';

const useApi = () => {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  const dispatch = useDispatch();

  const callApi = useCallback(async (config) => {
    try {
      setLoading(true);
      setError(null);
      dispatch({ type: 'SHOW_LOADING' });
      
      const response = await axios(config);
      
      dispatch({ type: 'HIDE_LOADING' });
      setLoading(false);
      
      return { success: true, data: response.data };
    } catch (err) {
      const errorMessage = err.response?.data?.error || err.message || 'An error occurred';
      setError(errorMessage);
      setLoading(false);
      dispatch({ type: 'HIDE_LOADING' });
      message.error(errorMessage);
      
      return { success: false, error: errorMessage };
    }
  }, [dispatch]);

  return { loading, error, callApi };
};

export default useApi;
```

**Usage**:

```javascript
import useApi from '../hooks/useApi';

function MyComponent() {
  const { loading, error, callApi } = useApi();

  const fetchItems = async () => {
    const result = await callApi({
      method: 'GET',
      url: '/api/items/get-item'
    });
    
    if (result.success) {
      console.log('Items:', result.data);
    }
  };

  const addItem = async (itemData) => {
    const result = await callApi({
      method: 'POST',
      url: '/api/items/add-item',
      data: itemData
    });
    
    if (result.success) {
      message.success('Item added successfully!');
    }
  };

  return (
    <div>
      {loading && <p>Loading...</p>}
      {error && <p>Error: {error}</p>}
    </div>
  );
}
```

### 2. Reusable Form Component

```javascript
// components/FormModal.js
import React from 'react';
import { Modal, Form, Input, InputNumber, Button } from 'antd';

const FormModal = ({ 
  visible, 
  onClose, 
  onSubmit, 
  title, 
  initialValues, 
  fields 
}) => {
  const [form] = Form.useForm();

  const handleSubmit = async (values) => {
    await onSubmit(values);
    form.resetFields();
    onClose();
  };

  const handleCancel = () => {
    form.resetFields();
    onClose();
  };

  return (
    <Modal
      title={title}
      open={visible}
      onCancel={handleCancel}
      footer={null}
      destroyOnClose
    >
      <Form
        form={form}
        layout="vertical"
        onFinish={handleSubmit}
        initialValues={initialValues}
      >
        {fields.map((field) => (
          <Form.Item
            key={field.name}
            label={field.label}
            name={field.name}
            rules={field.rules}
          >
            {field.type === 'number' ? (
              <InputNumber style={{ width: '100%' }} {...field.props} />
            ) : field.type === 'textarea' ? (
              <Input.TextArea {...field.props} />
            ) : (
              <Input {...field.props} />
            )}
          </Form.Item>
        ))}
        
        <div style={{ display: 'flex', justifyContent: 'flex-end', gap: '8px' }}>
          <Button onClick={handleCancel}>
            Cancel
          </Button>
          <Button type="primary" htmlType="submit">
            Submit
          </Button>
        </div>
      </Form>
    </Modal>
  );
};

export default FormModal;
```

**Usage**:

```javascript
import FormModal from '../components/FormModal';

function ItemManagement() {
  const [modalVisible, setModalVisible] = useState(false);

  const itemFields = [
    {
      name: 'name',
      label: 'Item Name',
      type: 'text',
      rules: [{ required: true, message: 'Please enter item name' }]
    },
    {
      name: 'price',
      label: 'Price',
      type: 'number',
      rules: [{ required: true, message: 'Please enter price' }],
      props: { min: 0, prefix: 'Rp' }
    },
    {
      name: 'image',
      label: 'Image URL',
      type: 'text',
      rules: [
        { required: true, message: 'Please enter image URL' },
        { type: 'url', message: 'Please enter valid URL' }
      ]
    }
  ];

  const handleAddItem = async (values) => {
    await axios.post('/api/items/add-item', values);
    message.success('Item added successfully!');
  };

  return (
    <div>
      <Button onClick={() => setModalVisible(true)}>Add Item</Button>
      
      <FormModal
        visible={modalVisible}
        onClose={() => setModalVisible(false)}
        onSubmit={handleAddItem}
        title="Add New Item"
        fields={itemFields}
      />
    </div>
  );
}
```

### 3. Protected Route with Role Check

```javascript
// components/ProtectedRoute.js
import React from 'react';
import { Navigate } from 'react-router-dom';
import { message } from 'antd';

const ProtectedRoute = ({ children, requiredRole }) => {
  const auth = localStorage.getItem('auth');
  
  if (!auth) {
    message.warning('Please login to access this page');
    return <Navigate to="/login" replace />;
  }
  
  if (requiredRole) {
    try {
      const user = JSON.parse(auth);
      if (user.role !== requiredRole) {
        message.error('You do not have permission to access this page');
        return <Navigate to="/" replace />;
      }
    } catch (error) {
      console.error('Error parsing auth:', error);
      return <Navigate to="/login" replace />;
    }
  }
  
  return children;
};

export default ProtectedRoute;
```

**Usage**:

```javascript
<Route
  path="/admin"
  element={
    <ProtectedRoute requiredRole="admin">
      <AdminPanel />
    </ProtectedRoute>
  }
/>
```

### 4. Custom Table Component with Actions

```javascript
// components/DataTable.js
import React, { useState } from 'react';
import { Table, Button, Space, Popconfirm, message } from 'antd';
import { EditOutlined, DeleteOutlined } from '@ant-design/icons';

const DataTable = ({ 
  data, 
  columns, 
  onEdit, 
  onDelete, 
  loading,
  rowKey = '_id' 
}) => {
  const [selectedRowKeys, setSelectedRowKeys] = useState([]);

  const handleDelete = async (record) => {
    try {
      await onDelete(record);
      message.success('Deleted successfully');
    } catch (error) {
      message.error('Failed to delete');
    }
  };

  const actionColumn = {
    title: 'Actions',
    key: 'actions',
    fixed: 'right',
    width: 120,
    render: (_, record) => (
      <Space size="small">
        <Button
          type="link"
          icon={<EditOutlined />}
          onClick={() => onEdit(record)}
        >
          Edit
        </Button>
        <Popconfirm
          title="Are you sure you want to delete this?"
          onConfirm={() => handleDelete(record)}
          okText="Yes"
          cancelText="No"
        >
          <Button
            type="link"
            danger
            icon={<DeleteOutlined />}
          >
            Delete
          </Button>
        </Popconfirm>
      </Space>
    )
  };

  const tableColumns = [...columns, actionColumn];

  const rowSelection = {
    selectedRowKeys,
    onChange: setSelectedRowKeys
  };

  return (
    <div>
      {selectedRowKeys.length > 0 && (
        <div style={{ marginBottom: 16 }}>
          <span>Selected {selectedRowKeys.length} items</span>
          <Button
            type="link"
            danger
            onClick={() => {
              // Bulk delete logic
              setSelectedRowKeys([]);
            }}
          >
            Delete Selected
          </Button>
        </div>
      )}
      
      <Table
        rowKey={rowKey}
        dataSource={data}
        columns={tableColumns}
        loading={loading}
        rowSelection={rowSelection}
        pagination={{
          pageSize: 10,
          showSizeChanger: true,
          showTotal: (total) => `Total ${total} items`
        }}
        scroll={{ x: 800 }}
      />
    </div>
  );
};

export default DataTable;
```

**Usage**:

```javascript
import DataTable from '../components/DataTable';

function ItemsTable() {
  const [items, setItems] = useState([]);
  const [loading, setLoading] = useState(false);

  const columns = [
    {
      title: 'Name',
      dataIndex: 'name',
      key: 'name',
      sorter: (a, b) => a.name.localeCompare(b.name)
    },
    {
      title: 'Price',
      dataIndex: 'price',
      key: 'price',
      render: (price) => `Rp ${price.toLocaleString()}`,
      sorter: (a, b) => a.price - b.price
    }
  ];

  const handleEdit = (record) => {
    console.log('Edit:', record);
    // Open edit modal
  };

  const handleDelete = async (record) => {
    await axios.post('/api/items/delete-item', { itemId: record._id });
    // Refresh data
  };

  return (
    <DataTable
      data={items}
      columns={columns}
      onEdit={handleEdit}
      onDelete={handleDelete}
      loading={loading}
    />
  );
}
```

---

## Redux Examples

### 1. Enhanced Redux Setup with Persist

```javascript
// redux/store.js
import { createStore, applyMiddleware, compose } from 'redux';
import { rootReducer } from './rootReducer';
import { persistStore, persistReducer } from 'redux-persist';
import storage from 'redux-persist/lib/storage';

const persistConfig = {
  key: 'root',
  storage,
  whitelist: ['cartItems'] // Only persist cartItems
};

const persistedReducer = persistReducer(persistConfig, rootReducer);

const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;

const store = createStore(
  persistedReducer,
  composeEnhancers()
);

export const persistor = persistStore(store);
export default store;
```

```javascript
// index.js
import { Provider } from 'react-redux';
import { PersistGate } from 'redux-persist/integration/react';
import store, { persistor } from './redux/store';

ReactDOM.render(
  <Provider store={store}>
    <PersistGate loading={null} persistor={persistor}>
      <App />
    </PersistGate>
  </Provider>,
  document.getElementById('root')
);
```

### 2. Redux Thunk for Async Actions

```javascript
// redux/actions/itemActions.js
import axios from 'axios';
import { message } from 'antd';

export const FETCH_ITEMS_REQUEST = 'FETCH_ITEMS_REQUEST';
export const FETCH_ITEMS_SUCCESS = 'FETCH_ITEMS_SUCCESS';
export const FETCH_ITEMS_FAILURE = 'FETCH_ITEMS_FAILURE';

export const fetchItems = () => {
  return async (dispatch) => {
    dispatch({ type: FETCH_ITEMS_REQUEST });
    
    try {
      const response = await axios.get('/api/items/get-item');
      dispatch({
        type: FETCH_ITEMS_SUCCESS,
        payload: response.data
      });
    } catch (error) {
      dispatch({
        type: FETCH_ITEMS_FAILURE,
        payload: error.message
      });
      message.error('Failed to fetch items');
    }
  };
};

export const addItem = (itemData) => {
  return async (dispatch) => {
    dispatch({ type: 'SHOW_LOADING' });
    
    try {
      await axios.post('/api/items/add-item', itemData);
      dispatch(fetchItems()); // Refresh items
      message.success('Item added successfully');
    } catch (error) {
      message.error('Failed to add item');
    } finally {
      dispatch({ type: 'HIDE_LOADING' });
    }
  };
};
```

**Usage**:

```javascript
import { useDispatch } from 'react-redux';
import { fetchItems, addItem } from '../redux/actions/itemActions';

function MyComponent() {
  const dispatch = useDispatch();

  useEffect(() => {
    dispatch(fetchItems());
  }, [dispatch]);

  const handleAddItem = (itemData) => {
    dispatch(addItem(itemData));
  };
}
```

---

## API Integration Examples

### 1. Axios Instance with Interceptors

```javascript
// utils/api.js
import axios from 'axios';
import { message } from 'antd';

const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:8080',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Request interceptor
api.interceptors.request.use(
  (config) => {
    // Add auth token to headers
    const auth = localStorage.getItem('auth');
    if (auth) {
      try {
        const user = JSON.parse(auth);
        if (user.token) {
          config.headers.Authorization = `Bearer ${user.token}`;
        }
      } catch (error) {
        console.error('Error parsing auth:', error);
      }
    }
    
    // Log request in development
    if (process.env.NODE_ENV === 'development') {
      console.log('Request:', config.method.toUpperCase(), config.url);
    }
    
    return config;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor
api.interceptors.response.use(
  (response) => {
    // Log response in development
    if (process.env.NODE_ENV === 'development') {
      console.log('Response:', response.status, response.config.url);
    }
    return response;
  },
  (error) => {
    // Handle specific error cases
    if (error.response) {
      switch (error.response.status) {
        case 401:
          message.error('Unauthorized. Please login again.');
          localStorage.removeItem('auth');
          window.location.href = '/login';
          break;
        case 403:
          message.error('You do not have permission to perform this action');
          break;
        case 404:
          message.error('Resource not found');
          break;
        case 500:
          message.error('Server error. Please try again later.');
          break;
        default:
          message.error(error.response.data?.error || 'An error occurred');
      }
    } else if (error.request) {
      message.error('Network error. Please check your connection.');
    } else {
      message.error('An unexpected error occurred');
    }
    
    return Promise.reject(error);
  }
);

export default api;
```

**Usage**:

```javascript
import api from '../utils/api';

// GET request
const getItems = async () => {
  const response = await api.get('/api/items/get-item');
  return response.data;
};

// POST request
const addItem = async (itemData) => {
  const response = await api.post('/api/items/add-item', itemData);
  return response.data;
};

// PUT request
const updateItem = async (itemId, itemData) => {
  const response = await api.put('/api/items/edit-item', {
    itemId,
    ...itemData
  });
  return response.data;
};

// DELETE request
const deleteItem = async (itemId) => {
  const response = await api.post('/api/items/delete-item', { itemId });
  return response.data;
};
```

---

## Full Feature Examples

### 1. Complete CRUD Implementation

```javascript
// pages/ProductManagement.js
import React, { useState, useEffect } from 'react';
import { Button, Space, Card } from 'antd';
import { PlusOutlined } from '@ant-design/icons';
import DataTable from '../components/DataTable';
import FormModal from '../components/FormModal';
import api from '../utils/api';
import { message } from 'antd';

const ProductManagement = () => {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(false);
  const [modalVisible, setModalVisible] = useState(false);
  const [editingProduct, setEditingProduct] = useState(null);

  // Fetch products
  const fetchProducts = async () => {
    setLoading(true);
    try {
      const response = await api.get('/api/items/get-item');
      setProducts(response.data);
    } catch (error) {
      message.error('Failed to fetch products');
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchProducts();
  }, []);

  // Table columns
  const columns = [
    {
      title: 'Image',
      dataIndex: 'image',
      key: 'image',
      width: 100,
      render: (image) => (
        <img src={image} alt="product" style={{ width: 60, height: 60, objectFit: 'cover' }} />
      )
    },
    {
      title: 'Name',
      dataIndex: 'name',
      key: 'name',
      sorter: (a, b) => a.name.localeCompare(b.name)
    },
    {
      title: 'Price',
      dataIndex: 'price',
      key: 'price',
      render: (price) => `Rp ${price.toLocaleString()}`,
      sorter: (a, b) => a.price - b.price
    }
  ];

  // Form fields
  const formFields = [
    {
      name: 'name',
      label: 'Product Name',
      type: 'text',
      rules: [{ required: true, message: 'Please enter product name' }]
    },
    {
      name: 'price',
      label: 'Price',
      type: 'number',
      rules: [{ required: true, message: 'Please enter price' }],
      props: { min: 0, prefix: 'Rp' }
    },
    {
      name: 'image',
      label: 'Image URL',
      type: 'text',
      rules: [
        { required: true, message: 'Please enter image URL' },
        { type: 'url', message: 'Please enter valid URL' }
      ]
    }
  ];

  // Handle add/edit product
  const handleSubmit = async (values) => {
    try {
      if (editingProduct) {
        await api.put('/api/items/edit-item', {
          itemId: editingProduct._id,
          ...values
        });
        message.success('Product updated successfully');
      } else {
        await api.post('/api/items/add-item', values);
        message.success('Product added successfully');
      }
      fetchProducts();
      setModalVisible(false);
      setEditingProduct(null);
    } catch (error) {
      message.error('Operation failed');
    }
  };

  // Handle edit
  const handleEdit = (record) => {
    setEditingProduct(record);
    setModalVisible(true);
  };

  // Handle delete
  const handleDelete = async (record) => {
    await api.post('/api/items/delete-item', { itemId: record._id });
    fetchProducts();
  };

  return (
    <Card
      title="Product Management"
      extra={
        <Button
          type="primary"
          icon={<PlusOutlined />}
          onClick={() => {
            setEditingProduct(null);
            setModalVisible(true);
          }}
        >
          Add Product
        </Button>
      }
    >
      <DataTable
        data={products}
        columns={columns}
        onEdit={handleEdit}
        onDelete={handleDelete}
        loading={loading}
      />

      <FormModal
        visible={modalVisible}
        onClose={() => {
          setModalVisible(false);
          setEditingProduct(null);
        }}
        onSubmit={handleSubmit}
        title={editingProduct ? 'Edit Product' : 'Add New Product'}
        initialValues={editingProduct}
        fields={formFields}
      />
    </Card>
  );
};

export default ProductManagement;
```

### 2. Shopping Cart with Local Storage

```javascript
// hooks/useCart.js
import { useState, useEffect } from 'react';

const useCart = () => {
  const [cart, setCart] = useState([]);

  // Load cart from localStorage on mount
  useEffect(() => {
    const savedCart = localStorage.getItem('cart');
    if (savedCart) {
      try {
        setCart(JSON.parse(savedCart));
      } catch (error) {
        console.error('Error loading cart:', error);
      }
    }
  }, []);

  // Save cart to localStorage whenever it changes
  useEffect(() => {
    localStorage.setItem('cart', JSON.stringify(cart));
  }, [cart]);

  // Add item to cart
  const addToCart = (item) => {
    setCart((prevCart) => {
      const existingItem = prevCart.find((i) => i._id === item._id);
      
      if (existingItem) {
        // Update quantity
        return prevCart.map((i) =>
          i._id === item._id
            ? { ...i, quantity: i.quantity + 1 }
            : i
        );
      } else {
        // Add new item
        return [...prevCart, { ...item, quantity: 1 }];
      }
    });
  };

  // Update item quantity
  const updateQuantity = (itemId, quantity) => {
    if (quantity <= 0) {
      removeFromCart(itemId);
      return;
    }
    
    setCart((prevCart) =>
      prevCart.map((item) =>
        item._id === itemId ? { ...item, quantity } : item
      )
    );
  };

  // Remove item from cart
  const removeFromCart = (itemId) => {
    setCart((prevCart) => prevCart.filter((item) => item._id !== itemId));
  };

  // Clear cart
  const clearCart = () => {
    setCart([]);
  };

  // Calculate totals
  const getTotal = () => {
    return cart.reduce((total, item) => total + item.price * item.quantity, 0);
  };

  const getTotalItems = () => {
    return cart.reduce((total, item) => total + item.quantity, 0);
  };

  return {
    cart,
    addToCart,
    updateQuantity,
    removeFromCart,
    clearCart,
    getTotal,
    getTotalItems
  };
};

export default useCart;
```

**Usage**:

```javascript
import useCart from '../hooks/useCart';

function CartComponent() {
  const {
    cart,
    addToCart,
    updateQuantity,
    removeFromCart,
    clearCart,
    getTotal,
    getTotalItems
  } = useCart();

  return (
    <div>
      <h2>Cart ({getTotalItems()} items)</h2>
      
      {cart.map((item) => (
        <div key={item._id}>
          <p>{item.name}</p>
          <p>Rp {item.price}</p>
          <input
            type="number"
            value={item.quantity}
            onChange={(e) => updateQuantity(item._id, parseInt(e.target.value))}
          />
          <button onClick={() => removeFromCart(item._id)}>Remove</button>
        </div>
      ))}
      
      <h3>Total: Rp {getTotal().toLocaleString()}</h3>
      <button onClick={clearCart}>Clear Cart</button>
    </div>
  );
}
```

---

This examples file provides practical, reusable code snippets that can be directly implemented in the POS application.
