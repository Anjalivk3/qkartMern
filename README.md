# 🛒 QKart - MERN Stack E-Commerce Application

A full-stack e-commerce web application built using the **MERN stack**.  
QKart provides a complete shopping experience with user authentication, product browsing, cart management, checkout, order management, admin functionality, and cloud-based product image storage.

## 🌐 Live Demo

### Frontend
https://qkart-mern.vercel.app

### Backend API
https://qkart-mern-backend.onrender.com/api

---

## 📸 Features

### 👤 User Features

- ✅ User registration
- ✅ User login and logout
- ✅ JWT-based authentication
- ✅ Protected routes
- ✅ Browse products
- ✅ Search products
- ✅ Filter products by category
- ✅ Product pagination
- ✅ Product details
- ✅ Add products to cart
- ✅ Increase/decrease cart quantity
- ✅ Remove products from cart
- ✅ Address management
- ✅ Set default address
- ✅ Checkout
- ✅ Place orders
- ✅ View order history
- ✅ Stock automatically updated after placing an order

---

### 👨‍💼 Admin Features

- ✅ Admin authentication
- ✅ Role-based authorization
- ✅ Admin dashboard
- ✅ Product management
- ✅ Add products
- ✅ Edit products
- ✅ Delete products
- ✅ Product stock management
- ✅ Product image upload
- ✅ Cloudinary image storage
- ✅ Category management
- ✅ Order management
- ✅ Update order status

---

## 🛠️ Tech Stack

### Frontend

- React
- Vite
- React Router
- Redux Toolkit
- Axios
- CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs
- Multer
- Cloudinary
- CORS
- dotenv

### Database

- MongoDB Atlas

### Image Storage

- Cloudinary

### Deployment

- Vercel - Frontend
- Render - Backend
- MongoDB Atlas - Database
- Cloudinary - Product Images

---

# 🏗️ Project Structure

```text
QkartMern/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── routes/
│   │   ├── services/
│   │   └── styles/
│   │
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── server.js
│
├── .gitignore
└── README.md
```



## 🔐 Authentication & Authorization

QKart uses JWT (JSON Web Token) for authentication.

When a user logs in successfully:

```text
User Login
    ↓
Backend validates credentials
    ↓
JWT token generated
    ↓
Token stored on client
    ↓
Token sent with protected API requests
```

Protected features include:

✅ Cart
✅ Addresses
✅ Checkout
✅ Orders

Admin routes additionally use role-based authorization.
```text
User
 ↓
JWT Authentication
 ↓
Role Check
 ↓
Admin Access
```

## 🛍️ Product Flow
```text
Products Page
      ↓
Search / Category Filter
      ↓
Product Details
      ↓
Add to Cart
      ↓
Cart
      ↓
Checkout
```
Products support:

Product name
Description
Price
Category
Brand
Stock
Product image

## 🛒 Cart Flow
```text
Product
   ↓
Add to Cart
   ↓
Cart
   ↓
Increase / Decrease Quantity
   ↓
Remove Product
   ↓
Checkout
```
The cart is associated with the authenticated user.

## 📦 Order Flow
```text
Cart
 ↓
Checkout
 ↓
Check Default Address
 ↓
Place Order
 ↓
Check Product Stock
 ↓
Calculate Order Total
 ↓
Create Order
 ↓
Decrease Product Stock
 ↓
Clear Cart
 ↓
Order Created
```
The application checks product stock before placing an order.

After a successful order, the product stock is reduced according to the ordered quantity.

## 🏠 Address Management

Users can:

✅ Add an address
✅ View saved addresses
✅ Delete an address
✅ Set an address as default
✅ Change the default address

The default address is used during checkout.

## 🖼️ Product Image Management

Product images are managed using Multer and Cloudinary.

Image Upload Flow
```text
Admin selects image
       ↓
Frontend sends image
       ↓
Multer receives image
       ↓
Backend uploads image to Cloudinary
       ↓
Cloudinary returns image URL
       ↓
Image URL + public ID stored in MongoDB
```
Cloudinary is used to avoid storing image files directly inside the backend project.

When an existing product image is replaced:
```text
New Image
   ↓
Upload to Cloudinary
   ↓
Delete old Cloudinary image
   ↓
Save new image information
```
## 🔎 Product Search & Filtering

Products can be searched by name and filtered by category.

The backend supports pagination using query parameters such as:

?page=1&limit=8

Search example:

?search=phone

Category filtering and price sorting are also supported.

## 📡 API Structure

The backend follows a REST API structure.

### Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

### Products

```text
GET    /api/products
GET    /api/products/:id
POST   /api/products
PUT    /api/products/:id
DELETE /api/products/:id
```

### Cart

```text
GET    /api/cart
POST   /api/cart
PUT    /api/cart/:productId
DELETE /api/cart/:productId
```

### Addresses

```text
GET    /api/addresses
POST   /api/addresses
DELETE /api/addresses/:id
PUT    /api/addresses/:id/default
```

### Orders

```text
POST /api/orders
GET  /api/orders
```

### Categories

```text
GET    /api/categories
POST   /api/categories
PUT    /api/categories/:id
DELETE /api/categories/:id
```

> Some endpoints are protected and require JWT authentication.

## 🔒 Security

The application uses several security practices:

JWT authentication
Password hashing using bcryptjs
Protected API routes
Admin role authorization
Environment variables for sensitive configuration
MongoDB Atlas for cloud database storage
Cloudinary for image storage

Sensitive environment variables are not stored in the GitHub repository.

## 📚 Key Concepts Demonstrated

This project demonstrates practical knowledge of:

✅ MERN stack development
✅ REST API development
✅ React component architecture
✅ React Router
✅ Redux Toolkit
✅ Axios API integration
✅ JWT authentication
✅ Role-based authorization
✅ Express middleware
✅ MongoDB CRUD operations
✅ Mongoose models
✅ MongoDB relationships
✅ API pagination
✅ Search and filtering
✅ Cart management
✅ Order management
✅ Stock management
✅ File uploads
✅ Cloudinary integration
✅ Environment variables
✅ Production deployment
✅ Vercel deployment
✅ Render deployment
## 💡 Future Improvements

Possible future improvements include:

Payment gateway integration
Product reviews and ratings
Wishlist functionality
Advanced admin analytics
Sales reports
Email notifications
Order tracking
Multiple product images
Improved UI animations
Advanced product sorting

## 📸 Screenshots

### Products

![Products Page](./screenshots/products.png)

### Product Details

![Product Details](./screenshots/productDetails.png)

### Cart

![Cart](./screenshots/cart.png)

### Checkout

![Checkout](./screenshots/checkout.png)

### Orders
![Orders](./screenshots/orders.png)

### Admin Category Management

![Admin Dashboard](./screenshots/AdminCategories.png)

### Admin Product Management

![Admin Products](./screenshots/AdminProducts.png)



## 👨‍💻 Author

Anjali Jain

MERN Stack Developer

## ⭐ Project

If you found this project useful, feel free to explore the repository and provide feedback.

QKart - MERN Stack E-Commerce Application


