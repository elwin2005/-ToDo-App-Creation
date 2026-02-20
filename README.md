# MEAN Stack Todo Application

A full-stack Todo application built with React, Node.js, Express, and MongoDB. This project demonstrates modern web development practices with an attractive user interface and comprehensive backend API.

## 🎯 Features

- ✅ Create, Read, Update, Delete (CRUD) todos
- ✅ Mark todos as completed or ongoing
- ✅ Real-time UI updates
- ✅ Strikethrough effect for completed tasks
- ✅ Progress tracking
- ✅ Responsive design
- ✅ Modern and attractive UI with gradient backgrounds
- ✅ Error handling and validation
- ✅ RESTful API with Express.js
- ✅ MongoDB database integration

## 🚀 Tech Stack

### Frontend
- **React 18** - JavaScript library for building user interfaces
- **Axios** - Promise-based HTTP client
- **CSS3** - Modern styling with animations and gradients

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **Mongoose** - MongoDB object modeling
- **CORS** - Cross-origin resource sharing middleware

### Database
- **MongoDB** - NoSQL database

## 📦 Installation

### Prerequisites
- Node.js (v14.0.0 or higher)
- npm or yarn
- MongoDB (local or MongoDB Atlas)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend directory:
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/todo-app?retryWrites=true&w=majority
PORT=5000
NODE_ENV=development
```

4. Start the server:
```bash
npm run dev
```

The server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The application will run on `http://localhost:3000`

## 📝 API Endpoints

### Base URL: `http://localhost:5000/api`

#### Get All Todos
- **Endpoint:** `GET /todos`
- **Response:**
```json
{
  "success": true,
  "count": 5,
  "data": [...]
}
```

#### Get Single Todo
- **Endpoint:** `GET /todos/:id`
- **Response:**
```json
{
  "success": true,
  "data": {...}
}
```

#### Create Todo
- **Endpoint:** `POST /todos`
- **Request Body:**
```json
{
  "description": "Buy groceries",
  "status": "ongoing"
}
```
- **Response:**
```json
{
  "success": true,
  "message": "Todo created successfully",
  "data": {...}
}
```

#### Update Todo
- **Endpoint:** `PUT /todos/:id`
- **Request Body:**
```json
{
  "description": "Buy groceries",
  "status": "completed"
}
```

#### Delete Todo
- **Endpoint:** `DELETE /todos/:id`
- **Response:**
```json
{
  "success": true,
  "message": "Todo deleted successfully"
}
```

## 🌐 Deployment

### Deploy Backend on Render.com

1. Create a Render account at https://render.com
2. Click "New +" and select "Web Service"
3. Connect your GitHub repo
4. Set the build command: `npm install`
5. Set the start command: `npm start`
6. Add environment variables from your `.env`
7. Deploy!

### Deploy Frontend on Vercel

1. Create a Vercel account at https://vercel.com
2. Import your GitHub repo
3. Set root directory to `frontend`
4. Add environment variable: `REACT_APP_API_URL=<your-backend-url>`
5. Deploy!

### Alternative: Deploy on Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create <app-name>`
4. Set environment variables: `heroku config:set KEY=VALUE`
5. Deploy: `git push heroku main`

## 📁 Project Structure

```
todo-app/
├── backend/
│   ├── models/
│   │   └── Todo.js
│   ├── routes/
│   │   └── todoRoutes.js
│   ├── middleware/
│   │   └── errorHandler.js
│   ├── server.js
│   ├── package.json
│   └── .env
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── TodoList.jsx
│   │   │   ├── TodoForm.jsx
│   │   │   ├── TodoItem.jsx
│   │   │   └── [CSS files]
│   │   ├── api.js
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.js
│   │   └── index.css
│   ├── package.json
│   └── .gitignore
└── README.md
```

## 🎨 UI Features

- **Gradient Background** - Eye-catching animated gradient
- **Smooth Animations** - Fade-in, slide-up animations
- **Status Badges** - Visual indicator for task status
- **Progress Bar** - Real-time completion progress
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Interactive Elements** - Hover effects and transitions

## 🛠️ Development

### Running Locally

Terminal 1 (Backend):
```bash
cd backend
npm run dev
```

Terminal 2 (Frontend):
```bash
cd frontend
npm start
```

### Environment Variables

Backend (`.env`):
```
MONGODB_URI=<your-mongodb-connection-string>
PORT=5000
NODE_ENV=development
```

Frontend (`.env`):
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 📊 Database Schema

### Todo Model

```javascript
{
  description: String (required, max 500 chars),
  status: String (enum: ['ongoing', 'completed']),
  completed: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

## 🐛 Troubleshooting

### MongoDB Connection Issues
- Ensure MongoDB is running locally or check your MongoDB Atlas connection string
- Verify network access permissions in MongoDB Atlas

### CORS Errors
- Make sure the backend is running on the correct port
- Check CORS configuration in `server.js`

### Port Already in Use
- Change the PORT in `.env` file
- Or kill the process: `lsof -i :5000`

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

Created as a MEAN Stack demonstration project.

## 🙏 Contributing

Contributions are welcome! Feel free to submit pull requests.

## 📞 Support

For support, please create an issue in the repository or contact the project maintainer.

---

**Happy Coding! 🎉**
