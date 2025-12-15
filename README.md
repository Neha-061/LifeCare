# LifeCare - Healthcare Management System

A comprehensive healthcare management platform built with React, Node.js, Express, and MongoDB. This application allows users to book appointments, explore medical tests, manage their health profiles, and make secure payments.

## 📋 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Running the Project](#running-the-project)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### User Features
- **User Authentication**
  - Sign up and login with email verification
  - Secure password reset functionality
  - JWT token-based authentication

- **Appointment Booking**
  - Browse available appointment slots
  - Book appointments with healthcare providers
  - View appointment history
  - Manage appointment status

- **Health Tests**
  - Explore available medical tests
  - View test descriptions and pricing
  - Book tests online
  - Download test reports (PDF)

- **User Profile Management**
  - Create and update profile information
  - Upload profile picture
  - Manage health records
  - View personal health history

- **Payment Integration**
  - Razorpay payment gateway integration
  - Stripe payment option
  - Secure transaction handling
  - Payment history tracking

- **Feedback & Support**
  - Submit feedback on services
  - Contact support team
  - FAQs page for common questions

### Admin Features
- **Admin Dashboard**
  - Manage users
  - View and manage appointments
  - Manage medical tests
  - Handle feedback and inquiries
  - Generate reports

---

## 🛠️ Tech Stack

### Frontend
- **React 18.2** - UI library
- **React Router DOM 6.30** - Client-side routing
- **Redux Toolkit 1.9** - State management
- **Material-UI (MUI) 5.11** - UI components
- **Axios 1.3** - HTTP client
- **Stripe/Razorpay** - Payment processing
- **Styled Components 5.3** - CSS-in-JS styling

### Backend
- **Node.js** - Runtime environment
- **Express 4.18** - Web framework
- **MongoDB 6.10** - NoSQL database
- **Mongoose 6.10** - MongoDB ODM
- **JWT (jsonwebtoken)** - Authentication
- **bcryptjs** - Password hashing
- **Nodemailer 6.9** - Email service
- **Multer 2.0** - File upload handling
- **html-pdf 3.0** - PDF generation
- **Razorpay 2.8** - Payment gateway

---

## 📁 Project Structure

```
LifeCare/
├── backend/
│   ├── models/                 # MongoDB schemas
│   │   ├── User.js
│   │   ├── Appointment.js
│   │   ├── Test.js
│   │   ├── Profile.js
│   │   ├── Feedback.js
│   │   ├── Contact.js
│   │   └── token.js
│   ├── routes/                 # API endpoints
│   │   ├── auth.js
│   │   ├── user.js
│   │   ├── appointment.js
│   │   ├── tests.js
│   │   ├── profile.js
│   │   ├── feedback.js
│   │   ├── contact.js
│   │   ├── razorpay.js
│   │   └── reports.js
│   ├── middleware/             # Custom middleware
│   │   └── verifyToken.js
│   ├── utils/                  # Utility functions
│   │   ├── sendEmail.js
│   │   └── document.js
│   ├── uploads/                # Uploaded files storage
│   │   ├── profiles/
│   │   └── reports/
│   ├── index.js                # Main server file
│   ├── server.js               # Server configuration
│   ├── package.json
│   └── .env                    # Environment variables
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/         # Reusable components
│   │   │   ├── Home/
│   │   │   ├── Navbar/
│   │   │   └── Feedback/
│   │   ├── pages/              # Page components
│   │   │   ├── Login/
│   │   │   ├── Register/
│   │   │   ├── BookAppointment/
│   │   │   ├── ExploreTests/
│   │   │   ├── UserProfile/
│   │   │   ├── Payment/
│   │   │   ├── AdminManagement/
│   │   │   └── ...
│   │   ├── App.js              # Main app component
│   │   ├── index.js            # Entry point
│   │   ├── CartProvider.js     # Cart context
│   │   └── package.json
│   │
│   └── build/                  # Production build (generated)
│
└── docs/
    └── LifeCare_Backend_Full.md
```

---

## 🚀 Installation

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager
- MongoDB (local or Atlas cloud)
- Git

### Step 1: Clone/Download the Project
```bash
cd LifeCare
```

### Step 2: Install Backend Dependencies
```bash
cd LifeCare/backend
npm install
```

### Step 3: Install Frontend Dependencies
```bash
cd ../LifeCare/frontend
npm install
```

---

## ▶️ Running the Project

### Option 1: Run Both Backend and Frontend

**Terminal 1 - Start Backend:**
```bash
cd LifeCare/backend
npm start
```
The backend server will start on **http://localhost:5000**

**Terminal 2 - Start Frontend:**
```bash
cd LifeCare/frontend
npm start
```
The React app will start on **http://localhost:3000**

### Option 2: Start Frontend on Different Port
If port 3000 is busy:
```bash
cd LifeCare/frontend
PORT=3001 npm start
```

---

## 🔐 Environment Variables

Create a `.env` file in the `backend/` folder:

```env
# Database
MONGO_URI=mongodb://localhost:27017/lifecare
# Or use MongoDB Atlas
# MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/lifecare?retryWrites=true&w=majority

# Server
PORT=5000
NODE_ENV=development

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d

# Email Configuration (for Nodemailer)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_app_password

# Payment Gateway - Razorpay
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret

# Payment Gateway - Stripe
STRIPE_SECRET_KEY=your_stripe_secret_key

# Frontend URL
FRONTEND_URL=http://localhost:3000
```

---

## 📡 API Endpoints

### Authentication Routes (`/api/auth`)
- `POST /register` - User registration
- `POST /login` - User login
- `POST /forgot-password` - Forgot password request
- `POST /reset-password` - Reset password
- `GET /verify-email` - Email verification

### User Routes (`/api/users`)
- `GET /` - Get all users (admin)
- `GET /:id` - Get user by ID
- `PUT /:id` - Update user
- `DELETE /:id` - Delete user

### Appointment Routes (`/api/appointment`)
- `POST /` - Book appointment
- `GET /` - Get appointments
- `GET /:id` - Get appointment by ID
- `PUT /:id` - Update appointment
- `DELETE /:id` - Cancel appointment

### Test Routes (`/api/tests`)
- `GET /` - Get all tests
- `POST /` - Create test (admin)
- `GET /:id` - Get test by ID
- `PUT /:id` - Update test
- `DELETE /:id` - Delete test

### Profile Routes (`/api/profile`)
- `POST /upload` - Upload profile picture
- `GET /` - Get user profile
- `PUT /` - Update profile

### Payment Routes (`/api/checkout`)
- `POST /razorpay` - Razorpay payment
- `POST /stripe` - Stripe payment

### Feedback Routes (`/api/feedback`)
- `POST /` - Submit feedback
- `GET /` - Get all feedback

### Contact Routes (`/api/contact`)
- `POST /` - Send contact message
- `GET /` - Get all messages

---

## 💡 Usage

### 1. **Register/Login**
   - Navigate to the login page
   - Create a new account or login with existing credentials
   - Verify your email

### 2. **Book an Appointment**
   - Go to "Book Appointment"
   - Select date, time, and specialist
   - Confirm booking

### 3. **Explore Tests**
   - Browse available medical tests
   - Add tests to cart
   - Proceed to payment

### 4. **Make Payment**
   - Choose payment method (Razorpay or Stripe)
   - Enter payment details
   - Confirmation will be sent to your email

### 5. **View Profile**
   - Update personal information
   - Upload profile picture
   - View appointment and test history

### 6. **Admin Panel** (if admin)
   - Access admin dashboard
   - Manage users, appointments, tests
   - View reports and feedback

---

## 🔧 Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running locally or check connection string in `.env`
- For MongoDB Atlas: Verify IP whitelist and connection string

### Port Already in Use
```bash
# Kill process on port 3000 (frontend)
npx kill-port 3000

# Kill process on port 5000 (backend)
npx kill-port 5000
```

### Dependencies Not Installed
```bash
# Clear npm cache and reinstall
npm cache clean --force
rm -rf node_modules
npm install
```

### Email Not Sending
- Verify SMTP credentials in `.env`
- For Gmail: Enable "Less secure app access" or use App Password
- Check email logs in backend console

---

## 📝 Contributing

1. Create a feature branch (`git checkout -b feature/AmazingFeature`)
2. Commit your changes (`git commit -m 'Add AmazingFeature'`)
3. Push to the branch (`git push origin feature/AmazingFeature`)
4. Open a Pull Request

---

## 📜 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Support

For issues, questions, or suggestions, please contact the development team or open an issue in the repository.

---

