# Frontend Developer Task - Scalable Web App

A full-stack web application with authentication, user profiles, and task management (CRUD operations). Built with Next.js frontend and Node.js/Express backend.

## 🚀 Features

### Frontend
- ✅ Modern UI with Next.js 14 and TailwindCSS
- ✅ Responsive design (mobile-first)
- ✅ User authentication (Login/Register)
- ✅ Protected routes
- ✅ Client-side form validation
- ✅ Dashboard with user profile
- ✅ Task management (Create, Read, Update, Delete)
- ✅ Search and filter functionality
- ✅ Real-time task updates

### Backend
- ✅ RESTful API with Express.js
- ✅ JWT-based authentication
- ✅ Password hashing with bcrypt
- ✅ MongoDB database integration
- ✅ Server-side validation
- ✅ Error handling middleware
- ✅ Protected API routes
- ✅ User profile management
- ✅ Task CRUD operations with filtering

## 📋 Prerequisites

- Node.js (v18 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd "Frontend Developer Task"
```

### 2. Install dependencies

```bash
# Install root dependencies
npm install

# Install all dependencies (frontend + backend)
npm run install:all
```

Or install separately:

```bash
# Backend dependencies
cd backend
npm install

# Frontend dependencies
cd ../frontend
npm install
```

### 3. Environment Setup

#### Backend Environment Variables

Create a `.env` file in the `backend` directory:

```bash
cd backend
```

Create `.env` with your configuration:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/frontend-task
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRE=7d
NODE_ENV=development
```

**For MongoDB Atlas:**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/frontend-task
```

#### Frontend Environment Variables

Create a `.env.local` file in the `frontend` directory:

```bash
cd frontend
```

Create `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### 4. Start MongoDB

**Local MongoDB:**
```bash
# Make sure MongoDB is running
mongod
```

**Or use MongoDB Atlas** (cloud) - no local installation needed.

### 5. Run the Application

#### Option 1: Run both frontend and backend together

```bash
# From root directory
npm run dev
```

#### Option 2: Run separately

**Terminal 1 - Backend:**
```bash
cd backend
npm run dev
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

### 6. Access the Application

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:5000/api
- **Health Check**: http://localhost:5000/api/health

## 📁 Project Structure

```
Frontend Developer Task/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── profile.js
│   │   └── tasks.js
│   ├── middleware/
│   │   └── auth.js
│   ├── utils/
│   │   └── generateToken.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── app/
│   │   ├── dashboard/
│   │   ├── login/
│   │   ├── register/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── DashboardContent.tsx
│   │   ├── TaskList.tsx
│   │   ├── TaskForm.tsx
│   │   ├── ProfileModal.tsx
│   │   └── ProtectedRoute.tsx
│   ├── contexts/
│   │   └── AuthContext.tsx
│   ├── lib/
│   │   └── api.ts
│   ├── package.json
│   └── .env.local
├── API_DOCUMENTATION.md
├── SCALING_NOTES.md
├── README.md
└── package.json
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user

### Profile
- `GET /api/profile` - Get user profile
- `PUT /api/profile` - Update user profile

### Tasks
- `GET /api/tasks` - Get all tasks (with filters)
- `GET /api/tasks/:id` - Get single task
- `POST /api/tasks` - Create task
- `PUT /api/tasks/:id` - Update task
- `DELETE /api/tasks/:id` - Delete task

**Query Parameters for GET /api/tasks:**
- `status` - Filter by status (pending, in-progress, completed)
- `priority` - Filter by priority (low, medium, high)
- `search` - Search in title and description
- `sortBy` - Sort field (default: createdAt)
- `sortOrder` - Sort order (asc, desc)

For detailed API documentation, see [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)

## 🧪 Testing the API

### Using cURL

**Register:**
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"password123"}'
```

**Login:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"password123"}'
```

**Get Tasks (with token):**
```bash
curl -X GET http://localhost:5000/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### Using Postman

Import the API collection (see Postman collection section below) or manually test endpoints.

## 📦 Postman Collection

A Postman collection is available for testing all API endpoints. You can create one by:

1. Import the endpoints into Postman
2. Set up environment variables:
   - `base_url`: `http://localhost:5000/api`
   - `token`: (will be set after login)

**Example Postman Collection Structure:**
```
Frontend Task API
├── Auth
│   ├── Register
│   ├── Login
│   └── Get Me
├── Profile
│   ├── Get Profile
│   └── Update Profile
└── Tasks
    ├── Get All Tasks
    ├── Get Single Task
    ├── Create Task
    ├── Update Task
    └── Delete Task
```

## 🔒 Security Features

- ✅ Password hashing with bcrypt (12 rounds)
- ✅ JWT token authentication
- ✅ Protected API routes with middleware
- ✅ Input validation (client & server-side)
- ✅ CORS configuration
- ✅ Error handling without exposing sensitive data

## 🎨 UI/UX Features

- Modern, clean design with TailwindCSS
- Responsive layout (mobile, tablet, desktop)
- Form validation with error messages
- Loading states
- Modal dialogs for forms
- Search and filter functionality
- Task status and priority indicators
- User-friendly error messages

## 📈 Scalability

For detailed information on scaling this application to production, see [SCALING_NOTES.md](./SCALING_NOTES.md)

Key scaling strategies include:
- Redis caching
- Database indexing and optimization
- API pagination
- Load balancing
- CDN for static assets
- Monitoring and logging
- Containerization with Docker

## 🐛 Troubleshooting

### MongoDB Connection Error

**Problem:** `MongoServerError: connect ECONNREFUSED`

**Solution:**
- Make sure MongoDB is running locally, or
- Update `MONGODB_URI` in `.env` to use MongoDB Atlas

### Port Already in Use

**Problem:** `Error: listen EADDRINUSE: address already in use :::5000`

**Solution:**
- Change the PORT in backend `.env` file
- Or kill the process using the port:
  ```bash
  # Windows
  netstat -ano | findstr :5000
  taskkill /PID <PID> /F
  
  # Mac/Linux
  lsof -ti:5000 | xargs kill
  ```

### CORS Errors

**Problem:** CORS policy errors in browser

**Solution:**
- Make sure `NEXT_PUBLIC_API_URL` in frontend `.env.local` matches backend URL
- Check backend CORS configuration in `server.js`

### JWT Token Errors

**Problem:** `Invalid token` or `Not authorized`

**Solution:**
- Clear browser localStorage
- Login again to get a new token
- Check `JWT_SECRET` in backend `.env`

## 🚀 Deployment

### Backend Deployment

**Recommended Platforms:**
- Heroku
- Railway
- Render
- AWS Elastic Beanstalk
- DigitalOcean App Platform

**Environment Variables to Set:**
- `MONGODB_URI`
- `JWT_SECRET`
- `PORT` (usually auto-set by platform)
- `NODE_ENV=production`

### Frontend Deployment

**Recommended Platforms:**
- Vercel (recommended for Next.js)
- Netlify
- AWS Amplify
- Self-hosted with Docker

**Environment Variables to Set:**
- `NEXT_PUBLIC_API_URL` (your backend URL)

## 📝 Development Notes

- Backend uses CommonJS (require/module.exports)
- Frontend uses ES6 modules (import/export)
- TypeScript is used in the frontend
- MongoDB Mongoose ODM for database operations
- Axios for HTTP requests in frontend

## 📄 License

This project is created for the Frontend Developer Intern assignment.

## 👤 Author

Created as part of the Frontend Developer Intern application process.

---

## ✅ Assignment Checklist

- [x] Frontend (React/Next.js) + Basic Backend (Node.js/Express)
- [x] Functional authentication (register/login/logout with JWT)
- [x] Dashboard with CRUD-enabled entity (Tasks)
- [x] API documentation
- [x] Scaling notes for production
- [x] Responsive design with TailwindCSS
- [x] Form validation (client + server side)
- [x] Protected routes
- [x] Password hashing (bcrypt)
- [x] JWT authentication middleware
- [x] Error handling & validation
- [x] Scalable code structure

---

**Note:** Make sure to change the `JWT_SECRET` in production to a strong, random string!

