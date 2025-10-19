# Component Documentation

## Overview

This document provides comprehensive documentation for all React components, pages, and Redux state management in the POS Web Application.

---

## Table of Contents

1. [Components](#components)
   - [DefaultLayout](#defaultlayout)
   - [ItemList](#itemlist)
   - [Spinner](#spinner)
   - [ProtectedRoute](#protectedroute)
2. [Pages](#pages)
   - [Homepage](#homepage)
   - [Login](#login)
   - [Register](#register)
   - [ItemPage](#itempage)
   - [TransaksiPage](#transaksipage)
   - [BillsPage](#billspage)
3. [Redux State Management](#redux-state-management)
4. [Routing](#routing)
5. [Styling](#styling)

---

## Components

### DefaultLayout

The main layout component that wraps all protected pages and provides navigation, shopping cart functionality, and bill generation.

**Location**: `client/src/components/DefaultLayout.js`

**Props**:
- `children` (React.ReactNode): The content to be rendered inside the layout

**Features**:
- Left sidebar navigation with menu items
- Right sidebar shopping cart with item management
- Header with cart icon and item count
- Modal for bill payment
- Real-time subtotal calculation
- Cart persistence in localStorage

**State Management**:
- `subTotal`: Total amount of items in cart
- `billPopup`: Controls visibility of payment modal
- `cartItems`: Items in shopping cart (from Redux)
- `loading`: Loading state (from Redux)
- `collapsedLeft`: Left sidebar collapse state
- `collapsedRight`: Right sidebar collapse state
- `siderWidthRight`: Dynamic width for right sidebar
- `itemsData`: All available items from API

**Redux Actions Used**:
- `SHOW_LOADING`: Show loading spinner
- `HIDE_LOADING`: Hide loading spinner
- `UPDATE_CART`: Update item quantity in cart
- `DELETE_FROM_CART`: Remove item from cart

**Usage Example**:

```jsx
import DefaultLayout from './components/DefaultLayout';

function MyPage() {
  return (
    <DefaultLayout>
      <h1>My Page Content</h1>
      <p>This content will be wrapped in the layout</p>
    </DefaultLayout>
  );
}
```

**Menu Items**:
1. **Home** (`/`) - Dashboard/Homepage
2. **Transaksi** (`/transaksi`) - Transaction page for adding items to cart
3. **Bills** (`/bills`) - View all bills/invoices
4. **Items** (`/items`) - Manage inventory items
5. **Logout** - Clear authentication and redirect to login

**Cart Functionality**:

```jsx
// Increment item quantity
const handleIncreament = (record) => {
  dispatch({
    type: 'UPDATE_CART',
    payload: { ...record, quantity: record.quantity + 1 }
  });
}

// Decrement item quantity
const handleDecreament = (record) => {
  if (record.quantity !== 1) {
    dispatch({
      type: 'UPDATE_CART',
      payload: { ...record, quantity: record.quantity - 1 }
    });
  }
}

// Delete item from cart
dispatch({
  type: "DELETE_FROM_CART",
  payload: record,
})
```

**Bill Submission**:

```jsx
const handleSubmit = async (values) => {
  try {
    const newObject = {
      ...values,
      cartItems,
      subTotal,
      totalAmount: Number(subTotal),
      userId: JSON.parse(localStorage.getItem('auth'))._id,
    };
    await axios.post('/api/bills/add-bill', newObject);
    message.success("Bill Generated");
    navigate('/bills');
  } catch (error) {
    message.error('Ada yang salah!!!');
  }
}
```

**Cart Persistence**:

```jsx
// Save cart to localStorage whenever it changes
useEffect(() => {
  localStorage.setItem('cartItems', JSON.stringify(cartItems));
}, [cartItems, dispatch]);
```

---

### ItemList

A card component that displays individual items with an "Add to Cart" button.

**Location**: `client/src/components/ItemList.js`

**Props**:
- `item` (Object): Item object containing:
  - `_id`: Unique item identifier
  - `name`: Item name
  - `price`: Item price
  - `image`: Item image URL

**Features**:
- Card display with hover effect
- Item image, name, and price display
- Add to cart functionality

**Redux Actions Used**:
- `ADD_TO_CART`: Adds item to cart with quantity of 1

**Usage Example**:

```jsx
import ItemList from './components/ItemList';

function ProductDisplay() {
  const items = [
    {
      _id: '123',
      name: 'Laptop',
      price: 15000000,
      image: 'https://example.com/laptop.jpg'
    }
  ];

  return (
    <div>
      {items.map(item => (
        <ItemList key={item._id} item={item} />
      ))}
    </div>
  );
}
```

**Add to Cart Handler**:

```jsx
const handleAddToCart = () => {
  dispatch({
    type: 'ADD_TO_CART',
    payload: {...item, quantity: 1},
  })
}
```

**Styling**:
- Width: 240px
- Margin: 16px
- Image height: 200px
- Hoverable card effect

---

### Spinner

A loading spinner component displayed during asynchronous operations.

**Location**: `client/src/components/Spinner.js`

**Props**: None

**Features**:
- Centered loading indicator
- Positioned absolutely on top of content
- High z-index for overlay effect

**Usage Example**:

```jsx
import Spinner from './components/Spinner';

function MyComponent() {
  const [loading, setLoading] = useState(false);

  return (
    <div>
      {loading && <Spinner />}
      <div>Content here</div>
    </div>
  );
}
```

**Styling**:
```css
{
  zIndex: '100',
  position: 'absolute',
  top: '50%',
  left: '50%',
}
```

---

### ProtectedRoute

A wrapper component that protects routes from unauthorized access.

**Location**: `client/src/App.js`

**Props**:
- `children` (React.ReactNode): The protected content

**Features**:
- Checks for authentication in localStorage
- Redirects to login if not authenticated
- Allows access if authenticated

**Usage Example**:

```jsx
import { ProtectedRoute } from './App';

<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

**Implementation**:

```jsx
export function ProtectedRoute({ children }) {
  if (localStorage.getItem('auth')) {
    return children;
  } else {
    return <Navigate to='/login' />;
  }
}
```

**Authentication Check**:
- Checks for `auth` key in localStorage
- If exists: Renders children components
- If not exists: Redirects to `/login` page

---

## Pages

### Homepage

The landing page/dashboard after login.

**Location**: `client/src/pages/Homepage.js`

**Features**:
- Welcome message
- Wrapped in DefaultLayout
- Centered content display

**Usage Example**:

```jsx
import Homepage from './pages/Homepage';

// In App.js routes
<Route path="/" element={
  <ProtectedRoute>
    <Homepage />
  </ProtectedRoute>
} />
```

**Content**:
```jsx
<h1 style={{ fontSize: '30px' }}>
  Selamat Datang di<br />
  TOKO MAJU JAYA MAKMUR AGUNG ABADI
</h1>
```

---

### Login

User authentication page.

**Location**: `client/src/pages/Login.js`

**Features**:
- User ID and password input fields
- Form validation with Ant Design
- Loading state during authentication
- Automatic redirect if already logged in
- Link to registration page
- Stores user data in localStorage

**Form Fields**:
1. **User ID** (required)
2. **Password** (required, type="password")

**Usage Example**:

```jsx
import Login from './pages/Login';

<Route path="/login" element={<Login />} />
```

**Login Handler**:

```jsx
const handleSubmit = async (values) => {
  try {
    dispatch({ type: "SHOW_LOADING" });
    const res = await axios.post("/api/users/login", values);
    dispatch({ type: "HIDE_LOADING" });
    message.success('Login Berhasil');
    localStorage.setItem('auth', JSON.stringify(res.data));
    navigate('/');
  } catch (error) {
    dispatch({ type: "HIDE_LOADING" });
    message.error('Login Gagal!!!');
  }
}
```

**Auto-redirect Logic**:

```jsx
useEffect(() => {
  if (localStorage.getItem('auth')) {
    navigate('/');
  }
}, [navigate]);
```

**Success Flow**:
1. User submits credentials
2. Show loading spinner
3. API call to `/api/users/login`
4. Hide loading spinner
5. Store user data in localStorage
6. Show success message
7. Navigate to homepage

**Error Flow**:
1. API call fails
2. Hide loading spinner
3. Show error message
4. User remains on login page

---

### Register

New user registration page.

**Location**: `client/src/pages/Register.js`

**Features**:
- Name, User ID, and password input fields
- Form validation
- Loading state during registration
- Link to login page
- Success notification

**Form Fields**:
1. **Name** (required)
2. **User ID** (required, unique)
3. **Password** (required, type="password")

**Usage Example**:

```jsx
import Register from './pages/Register';

<Route path="/register" element={<Register />} />
```

**Registration Flow**:
1. User fills out form
2. Submit triggers API call
3. Show loading state
4. Create new user in database
5. Show success message
6. Can navigate to login

---

### ItemPage

Inventory management page for CRUD operations on items.

**Location**: `client/src/pages/ItemPage.js`

**Features**:
- View all items in table format
- Add new items
- Edit existing items
- Delete items
- Modal forms for add/edit operations
- Loading states
- Success/error notifications

**Expected Functionality**:
- Display items in table
- Add Item button opens modal
- Form with fields: Name, Price, Image URL
- Edit button opens pre-filled modal
- Delete button with confirmation
- Refresh list after operations

**Usage Example**:

```jsx
import ItemPage from './pages/ItemPage';

<Route path="/items" element={
  <ProtectedRoute>
    <ItemPage />
  </ProtectedRoute>
} />
```

**CRUD Operations**:

```jsx
// Add Item
const addItem = async (values) => {
  await axios.post('/api/items/add-item', values);
  message.success('Item Created Successfully!');
};

// Edit Item
const editItem = async (values) => {
  await axios.put('/api/items/edit-item', {
    itemId: selectedItem._id,
    ...values
  });
  message.success('Item Updated');
};

// Delete Item
const deleteItem = async (itemId) => {
  await axios.post('/api/items/delete-item', { itemId });
  message.success('Item Deleted');
};
```

---

### TransaksiPage

Transaction/sales page where users can add items to cart.

**Location**: `client/src/pages/TransaksiPage.js`

**Features**:
- Display all available items
- Grid layout of ItemList components
- Click to add items to cart
- Real-time cart update
- Uses DefaultLayout with cart sidebar

**Usage Example**:

```jsx
import TransaksiPage from './pages/TransaksiPage';

<Route path="/transaksi" element={
  <ProtectedRoute>
    <TransaksiPage />
  </ProtectedRoute>
} />
```

**Expected Implementation**:

```jsx
function TransaksiPage() {
  const [items, setItems] = useState([]);

  useEffect(() => {
    const fetchItems = async () => {
      const { data } = await axios.get('/api/items/get-item');
      setItems(data);
    };
    fetchItems();
  }, []);

  return (
    <DefaultLayout>
      <div className="item-grid">
        {items.map(item => (
          <ItemList key={item._id} item={item} />
        ))}
      </div>
    </DefaultLayout>
  );
}
```

---

### BillsPage

Page to view all generated bills/invoices.

**Location**: `client/src/pages/BillsPage.js`

**Features**:
- Display all bills in table format
- Show bill details: date, items, amount, payment method
- Filter and search capabilities
- Print/export invoice functionality
- Pagination

**Expected Table Columns**:
1. Bill ID
2. Date
3. Total Amount
4. Payment Method
5. Items Count
6. Actions (View Details)

**Usage Example**:

```jsx
import BillsPage from './pages/BillsPage';

<Route path="/bills" element={
  <ProtectedRoute>
    <BillsPage />
  </ProtectedRoute>
} />
```

**Expected Implementation**:

```jsx
function BillsPage() {
  const [bills, setBills] = useState([]);

  useEffect(() => {
    const fetchBills = async () => {
      const { data } = await axios.get('/api/bills/get-bill');
      setBills(data);
    };
    fetchBills();
  }, []);

  return (
    <DefaultLayout>
      <Table dataSource={bills} columns={columns} />
    </DefaultLayout>
  );
}
```

---

## Redux State Management

### Store Configuration

**Location**: `client/src/redux/store.js`

```jsx
import { createStore } from 'redux';
import { rootReducer } from './rootReducer';

const store = createStore(rootReducer);
export default store;
```

### Root Reducer

**Location**: `client/src/redux/rootReducer.js`

**Initial State**:

```javascript
const initialState = {
  loading: false,
  cartItems: []
}
```

**Available Actions**:

#### 1. SHOW_LOADING

Shows the loading spinner.

```javascript
dispatch({ type: "SHOW_LOADING" });
```

**State Update**:
```javascript
{
  ...state,
  loading: true
}
```

#### 2. HIDE_LOADING

Hides the loading spinner.

```javascript
dispatch({ type: "HIDE_LOADING" });
```

**State Update**:
```javascript
{
  ...state,
  loading: false
}
```

#### 3. ADD_TO_CART

Adds a new item to the cart.

```javascript
dispatch({
  type: 'ADD_TO_CART',
  payload: {
    _id: 'item123',
    name: 'Product Name',
    price: 100000,
    image: 'url',
    quantity: 1
  }
});
```

**State Update**:
```javascript
{
  ...state,
  cartItems: [...state.cartItems, action.payload]
}
```

#### 4. UPDATE_CART

Updates the quantity of an existing cart item.

```javascript
dispatch({
  type: 'UPDATE_CART',
  payload: {
    _id: 'item123',
    quantity: 3
  }
});
```

**State Update**:
```javascript
{
  ...state,
  cartItems: state.cartItems.map(
    (item) => item._id === action.payload._id 
      ? { ...item, quantity: action.payload.quantity }
      : item
  )
}
```

#### 5. DELETE_FROM_CART

Removes an item from the cart.

```javascript
dispatch({
  type: 'DELETE_FROM_CART',
  payload: { _id: 'item123' }
});
```

**State Update**:
```javascript
{
  ...state,
  cartItems: state.cartItems.filter(
    (item) => item._id !== action.payload._id
  )
}
```

### Using Redux in Components

**Setup**:

```jsx
import { useSelector, useDispatch } from 'react-redux';

function MyComponent() {
  const dispatch = useDispatch();
  const { cartItems, loading } = useSelector(state => state.rootReducer);

  // Use cartItems and loading in your component
}
```

**Complete Example**:

```jsx
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';

function CartComponent() {
  const dispatch = useDispatch();
  const { cartItems, loading } = useSelector(state => state.rootReducer);

  const addItem = (item) => {
    dispatch({
      type: 'ADD_TO_CART',
      payload: { ...item, quantity: 1 }
    });
  };

  const updateQuantity = (itemId, newQuantity) => {
    dispatch({
      type: 'UPDATE_CART',
      payload: { _id: itemId, quantity: newQuantity }
    });
  };

  const removeItem = (itemId) => {
    dispatch({
      type: 'DELETE_FROM_CART',
      payload: { _id: itemId }
    });
  };

  return (
    <div>
      {loading && <Spinner />}
      <h2>Cart Items: {cartItems.length}</h2>
      {cartItems.map(item => (
        <div key={item._id}>
          <p>{item.name} - Qty: {item.quantity}</p>
          <button onClick={() => updateQuantity(item._id, item.quantity + 1)}>
            +
          </button>
          <button onClick={() => removeItem(item._id)}>
            Remove
          </button>
        </div>
      ))}
    </div>
  );
}
```

---

## Routing

### App Router Configuration

**Location**: `client/src/App.js`

**Routes**:

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

<BrowserRouter>
  <Routes>
    {/* Protected Routes */}
    <Route path="/" element={
      <ProtectedRoute>
        <Homepage />
      </ProtectedRoute>
    } />
    
    <Route path="/items" element={
      <ProtectedRoute>
        <ItemPage />
      </ProtectedRoute>
    } />
    
    <Route path="/transaksi" element={
      <ProtectedRoute>
        <TransaksiPage />
      </ProtectedRoute>
    } />
    
    <Route path="/bills" element={
      <ProtectedRoute>
        <BillsPage />
      </ProtectedRoute>
    } />
    
    {/* Public Routes */}
    <Route path="/login" element={<Login />} />
    <Route path="/register" element={<Register />} />
  </Routes>
</BrowserRouter>
```

**Navigation**:

```jsx
import { useNavigate, Link } from 'react-router-dom';

// Using Link component
<Link to="/items">Go to Items</Link>

// Using navigate hook
const navigate = useNavigate();
navigate('/bills');
```

---

## Styling

### CSS Files

1. **App.css** - Global application styles
2. **index.css** - Root level styles
3. **DefaultLayout.css** - Layout component styles
4. **InvoiceStyle.css** - Bill/invoice specific styles

### Using Ant Design

The application uses Ant Design (antd) for UI components.

**Common Components Used**:
- Layout (Layout, Header, Sider, Content)
- Menu
- Button
- Card
- Table
- Modal
- Form
- Input
- Select
- Message (notifications)
- Spin (loading)

**Example Usage**:

```jsx
import { Button, Modal, Form, Input, message } from 'antd';

function MyForm() {
  const [visible, setVisible] = useState(false);

  const onFinish = (values) => {
    console.log(values);
    message.success('Form submitted!');
    setVisible(false);
  };

  return (
    <>
      <Button onClick={() => setVisible(true)}>
        Open Form
      </Button>
      
      <Modal
        title="My Form"
        open={visible}
        onCancel={() => setVisible(false)}
        footer={null}
      >
        <Form layout="vertical" onFinish={onFinish}>
          <Form.Item label="Name" name="name" rules={[{ required: true }]}>
            <Input />
          </Form.Item>
          <Button htmlType="submit">Submit</Button>
        </Form>
      </Modal>
    </>
  );
}
```

### Icons

Using Ant Design Icons:

```jsx
import {
  HomeOutlined,
  ShoppingCartOutlined,
  DeleteOutlined,
  PlusCircleOutlined,
  MinusCircleOutlined
} from '@ant-design/icons';

<Button icon={<HomeOutlined />}>Home</Button>
```

---

## Best Practices

### Component Guidelines

1. **Use Functional Components**: All components use React hooks
2. **Separate Concerns**: Keep business logic separate from presentation
3. **Prop Validation**: Consider adding PropTypes for better type safety
4. **Error Boundaries**: Implement error boundaries for better error handling
5. **Code Splitting**: Use React.lazy() for route-based code splitting

### State Management

1. **Local State**: Use useState for component-specific state
2. **Global State**: Use Redux for shared state (cart, loading)
3. **Side Effects**: Use useEffect for API calls and side effects
4. **Memoization**: Consider useMemo and useCallback for performance

### Performance Optimization

```jsx
import React, { memo, useMemo, useCallback } from 'react';

// Memoize component
const ItemList = memo(({ item }) => {
  // Component code
});

// Memoize expensive calculations
const totalPrice = useMemo(() => {
  return cartItems.reduce((sum, item) => sum + (item.price * item.quantity), 0);
}, [cartItems]);

// Memoize callbacks
const handleAddToCart = useCallback((item) => {
  dispatch({ type: 'ADD_TO_CART', payload: item });
}, [dispatch]);
```

### API Integration

```jsx
// Create axios instance with defaults
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:8080',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
});

// Use in components
const fetchData = async () => {
  try {
    const { data } = await api.get('/api/items/get-item');
    setItems(data);
  } catch (error) {
    console.error(error);
  }
};
```

---

## Testing

### Component Testing Example

```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Provider } from 'react-redux';
import ItemList from './ItemList';
import store from '../redux/store';

test('renders item and adds to cart', () => {
  const item = {
    _id: '123',
    name: 'Test Item',
    price: 100000,
    image: 'test.jpg'
  };

  render(
    <Provider store={store}>
      <ItemList item={item} />
    </Provider>
  );

  expect(screen.getByText('Test Item')).toBeInTheDocument();
  
  const addButton = screen.getByText('Add to Cart');
  fireEvent.click(addButton);
  
  // Assert cart state changed
});
```

---

## Troubleshooting

### Common Issues

1. **Cart not persisting**: Check localStorage implementation
2. **Authentication failing**: Verify API endpoint and credentials
3. **Items not loading**: Check API connection and CORS settings
4. **Redux state not updating**: Verify action types and reducer logic
5. **Routes not working**: Ensure BrowserRouter is properly configured

### Debug Tips

```jsx
// Log Redux state changes
const { cartItems } = useSelector(state => {
  console.log('Current state:', state.rootReducer);
  return state.rootReducer;
});

// Log API responses
const fetchData = async () => {
  try {
    const response = await axios.get('/api/items/get-item');
    console.log('API Response:', response);
  } catch (error) {
    console.error('API Error:', error.response || error);
  }
};
```
