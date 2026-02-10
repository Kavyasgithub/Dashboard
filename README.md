# 🚀 Scalable Web App with Authentication & Dashboard

A full-stack web application built with **React.js**, **Node.js**, **Express**, and **MongoDB**. Features secure JWT authentication, task management with CRUD operations, and a responsive dashboard.

## ✨ Features

### Frontend
- ⚛️ **React.js** with modern hooks
- 🎨 **TailwindCSS** for responsive design
- 🔐 **JWT-based Authentication** (Login/Signup)
- 🛡️ **Protected Routes** with authentication guards
- ✅ **Form Validation** (client-side & server-side)
- 🔍 **Search & Filter** functionality
- 📱 **Fully Responsive** design

### Backend
- 🟢 **Node.js & Express** REST API
- 🍃 **MongoDB** database with Mongoose ODM
- 🔑 **JWT Authentication** middleware
- 🔒 **Password Hashing** with bcryptjs
- ✔️ **Input Validation** with express-validator
- 📋 **CRUD Operations** for tasks
- 🛡️ **Error Handling** & security best practices

### Dashboard Features
- 👤 **User Profile Management** (view/edit)
- ✏️ **Task CRUD Operations** (Create, Read, Update, Delete)
- 📊 **Task Statistics** (Total, Pending, In Progress, Completed)
- 🎯 **Priority Levels** (Low, Medium, High)
- 📝 **Status Tracking** (Pending, In Progress, Completed)
- 🏷️ **Tags System** for task organization
- 📅 **Due Date Management**
- 🔍 **Advanced Filtering** (by status, priority, search term)
- 🚪 **Secure Logout** flow

## 🏗️ Project Structure

```
dashboard/
├── backend/                    # Node.js/Express Backend
│   ├── models/                 # Mongoose models
│   │   ├── User.js            # User model with password hashing
│   │   └── Task.js            # Task model
│   ├── routes/                # API routes
│   │   ├── auth.js            # Authentication routes
│   │   ├── profile.js         # Profile management routes
│   │   └── tasks.js           # Task CRUD routes
│   ├── middleware/            # Custom middleware
│   │   └── auth.js            # JWT authentication middleware
│   ├── server.js              # Express server setup
│   ├── package.json           # Backend dependencies
│   └── .env                   # Environment variables
│
└── frontend/                  # React Frontend
    ├── src/
    │   ├── components/        # Reusable components
    │   │   ├── Navbar.jsx     # Navigation component
    │   │   ├── PrivateRoute.jsx  # Protected route wrapper
    │   │   ├── TaskCard.jsx   # Task display card
    │   │   └── TaskModal.jsx  # Task create/edit modal
    │   ├── context/          # React Context
    │   │   └── AuthContext.jsx   # Authentication state management
    │   ├── pages/            # Page components
    │   │   ├── Login.jsx     # Login page
    │   │   ├── Signup.jsx    # Registration page
    │   │   ├── Dashboard.jsx # Main dashboard
    │   │   └── Profile.jsx   # User profile page
    │   ├── App.jsx           # Main app component with routing
    │   ├── main.jsx          # React entry point
    │   └── index.css         # TailwindCSS styles
    ├── index.html            # HTML template
    ├── package.json          # Frontend dependencies
    ├── vite.config.js        # Vite configuration
    └── tailwind.config.js    # TailwindCSS configuration
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **MongoDB** (running locally or MongoDB Atlas)
- **npm** or **yarn**

### Installation

#### 1️⃣ Clone the repository (if applicable)
```bash
cd C:\Users\DELL\Desktop\dashboard
```

#### 2️⃣ Setup Backend

```bash
cd backend

# Install dependencies
npm install

# Configure environment variables
# Edit .env file with your settings:
# - MONGODB_URI: Your MongoDB connection string
# - JWT_SECRET: Your secret key (change in production!)
# - PORT: Backend server port (default: 5000)

# Start the backend server
npm run dev
```

Backend will run on **http://localhost:5000**

#### 3️⃣ Setup Frontend

```bash
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

Frontend will run on **http://localhost:3000**

### 🗄️ MongoDB Setup

**Option 1: Local MongoDB**
```bash
# Make sure MongoDB is installed and running
mongod
```

**Option 2: MongoDB Atlas (Cloud)**
1. Create account at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Get connection string
4. Update `MONGODB_URI` in backend `.env` file

## 🔐 Environment Variables

Create a `.env` file in the `backend` directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/dashboard-app
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d
NODE_ENV=development
```

⚠️ **Important**: Change `JWT_SECRET` to a strong random string in production!

## 📚 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user

### Profile
- `GET /api/profile` - Get user profile (Protected)
- `PUT /api/profile` - Update user profile (Protected)

### Tasks
- `GET /api/tasks` - Get all tasks with filters (Protected)
- `GET /api/tasks/:id` - Get single task (Protected)
- `POST /api/tasks` - Create new task (Protected)
- `PUT /api/tasks/:id` - Update task (Protected)
- `DELETE /api/tasks/:id` - Delete task (Protected)

### Query Parameters for Tasks
- `search` - Search in title and description
- `status` - Filter by status (pending/in-progress/completed)
- `priority` - Filter by priority (low/medium/high)
- `sortBy` - Sort field (default: createdAt)
- `order` - Sort order (asc/desc, default: desc)

## 🛡️ Security Features

- ✅ **Password Hashing** with bcryptjs (salt rounds: 10)
- ✅ **JWT Authentication** with expiration
- ✅ **Protected API Routes** with middleware
- ✅ **Input Validation** on all forms
- ✅ **CORS** enabled for cross-origin requests
- ✅ **Error Handling** middleware
- ✅ **MongoDB Injection Protection** via Mongoose
- ✅ **XSS Protection** via input sanitization

## 🎨 UI Features

- 📱 **Fully Responsive** - Works on mobile, tablet, and desktop
- 🎯 **Modern Design** - Clean and professional interface
- 🌈 **Color-Coded Status** - Visual task status indicators
- ⚡ **Fast Animations** - Smooth transitions
- 📊 **Statistics Dashboard** - Quick overview of tasks
- 🔔 **Toast Notifications** - User feedback for actions
- 🎭 **Loading States** - Skeleton screens and spinners

## 🧪 Testing the Application

1. **Start both servers** (backend and frontend)
2. **Navigate** to http://localhost:3000
3. **Create an account** on the signup page
4. **Login** with your credentials
5. **Create tasks** and test CRUD operations
6. **Try filtering** by status and priority
7. **Search tasks** using the search bar
8. **Edit profile** information
9. **Logout** and login again

## 📦 Production Build

### Backend
```bash
cd backend
npm start
```

### Frontend
```bash
cd frontend
npm run build
# Build files will be in the 'dist' folder
npm run preview  # Preview production build
```

## 🔧 Technologies Used

### Frontend
- React 18.2
- React Router DOM 6.20
- Axios 1.6
- TailwindCSS 3.3
- React Hot Toast 2.4
- Vite 5.0

### Backend
- Express 4.18
- Mongoose 8.0
- bcryptjs 2.4
- jsonwebtoken 9.0
- express-validator 7.0
- cors 2.8
- dotenv 16.3

## 📝 Development Notes

### Code Structure Best Practices
- ✅ **Modular Components** - Reusable and maintainable
- ✅ **Context API** - Centralized state management
- ✅ **Custom Hooks** - Logic separation
- ✅ **Error Boundaries** - Graceful error handling
- ✅ **Async/Await** - Clean asynchronous code
- ✅ **REST API Design** - Standard HTTP methods
- ✅ **MVC Pattern** - Separation of concerns

### Scalability Features
- 🔄 **Modular Architecture** - Easy to extend
- 📦 **Component-Based** - Reusable UI pieces
- 🗄️ **Database Indexing** - Optimized queries
- 🔌 **API Middleware** - Pluggable functionality
- 📊 **Pagination Ready** - Prepared for large datasets
- 🎯 **Code Splitting** - Optimized load times

## 🐛 Troubleshooting

### Backend won't start
- Check if MongoDB is running
- Verify `.env` file exists and has correct values
- Check if port 5000 is available

### Frontend won't start
- Make sure Node.js v16+ is installed
- Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
- Check if port 3000 is available

### Can't login/signup
- Check backend console for errors
- Verify MongoDB connection
- Check network tab in browser DevTools
- Ensure backend is running on port 5000

### Tasks not loading
- Check if you're logged in (JWT token present)
- Verify API endpoint in browser Network tab
- Check backend logs for errors

## 🚀 Future Enhancements

- [ ] Email verification
- [ ] Password reset functionality
- [ ] Task sharing between users
- [ ] File attachments for tasks
- [ ] Real-time notifications with WebSockets
- [ ] Task comments and activity log
- [ ] Calendar view for tasks
- [ ] Export tasks to CSV/PDF
- [ ] Dark mode theme
- [ ] Multi-language support

## 📄 License

This project is open source and available for learning purposes.

## 👨‍💻 Author

Built with ❤️ as a demonstration of modern full-stack development practices.

---

**Happy Coding! 🎉**
