# Quick Start Guide

## Local Development Setup (Windows PowerShell)

### 1. Install Prerequisites

Make sure you have the following installed:
- Node.js (https://nodejs.org) - v14 or higher
- MongoDB (https://www.mongodb.com/try/download/community) OR MongoDB Compass
- Git (https://git-scm.com)
- Code Editor (VS Code recommended)

### 2. Clone/Download the Project

```powershell
# Navigate to your desired directory
cd D:\Elwinsanto

# If you cloned from GitHub
git clone https://github.com/your-username/todo-app.git
cd todo-app
```

### 3. Setup Backend

```powershell
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Update .env file with your MongoDB connection
# For local MongoDB:
# MONGODB_URI=mongodb://localhost:27017/todo-app

# Start the backend server
npm run dev
```

The backend will run on `http://localhost:5000`

### 4. Setup Frontend

Open a new PowerShell terminal and run:

```powershell
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the frontend development server
npm start
```

The frontend will open automatically at `http://localhost:3000`

## Features to Test

### 1. Add a Todo
- Type description: "Complete project assignment"
- Select status: "ongoing"
- Click "+ Add Todo"

### 2. Mark as Complete
- Click the checkbox next to a todo
- Notice the strikethrough effect
- Status changes to "completed"

### 3. Delete a Todo
- Click the trash icon (🗑️) next to any todo
- Confirm deletion

### 4. View Progress
- Progress bar shows completion percentage
- Stats show "X/Y completed"

## MongoDB Setup

### Option A: Local MongoDB

1. Install MongoDB Community Server
2. Start MongoDB service
3. Use connection string: `mongodb://localhost:27017/todo-app`

### Option B: MongoDB Atlas (Cloud)

1. Create account at https://www.mongodb.com/cloud/atlas
2. Create a cluster
3. Create a database user
4. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/todo-app`
5. Update `.env` file in backend

## Troubleshooting

### Port Already in Use

```powershell
# Check what's using port 5000
netstat -ano | findstr :5000

# Kill the process
taskkill /PID <PID> /F

# Or change port in backend/.env
PORT=5001
```

### MongoDB Connection Issues

```powershell
# Check if MongoDB is running
mongosh

# Connection string format
mongodb://username:password@host:port/database
mongodb+srv://username:password@cluster.mongodb.net/database
```

### npm Dependencies Issues

```powershell
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
Remove-Item -Recurse -Force node_modules
npm install
```

## Project Structure

```
todo-app/
├── backend/
│   ├── models/         # MongoDB schemas
│   ├── routes/         # API routes
│   ├── middleware/     # Custom middleware
│   ├── server.js       # Express server
│   ├── .env            # Environment variables
│   └── package.json
├── frontend/
│   ├── public/         # Static files
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── api.js      # API client
│   │   └── App.jsx     # Main app
│   └── package.json
└── README.md
```

## API Endpoints Reference

```
GET  /api/todos        - Get all todos
GET  /api/todos/:id    - Get single todo
POST /api/todos        - Create new todo
PUT  /api/todos/:id    - Update todo
DEL  /api/todos/:id    - Delete todo
```

## Useful Commands

```powershell
# Backend
cd backend
npm install          # Install dependencies
npm start            # Start production server
npm run dev          # Start development server (with auto-reload)

# Frontend
cd frontend
npm install          # Install dependencies
npm start            # Start development server
npm run build        # Build for production
npm test             # Run tests

# Git
git status           # Check status
git add .            # Stage all changes
git commit -m "msg"  # Commit with message
git push             # Push to GitHub
```

## Next Steps

1. ✅ Complete local setup
2. ✅ Test all features
3. ✅ Setup GitHub repository
4. ✅ Deploy to Render/Vercel
5. ✅ Add custom domain (optional)
6. ✅ Monitor and maintain

## Need Help?

- Check README.md for full documentation
- Check DEPLOYMENT_GUIDE.md for hosting options
- Review code comments for implementation details
- Debug using browser DevTools and server logs

---

Happy coding! 🚀
