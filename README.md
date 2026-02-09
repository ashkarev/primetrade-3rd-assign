# PrimeTrade Full-Stack Task Manager

A production-ready, clean, and modular full-stack web application built as a mentor-led assignment for a frontend developer intern.

## 🚀 Project Overview
This application is a task management system with user authentication. It features a React frontend and a Node.js/Express backend with MongoDB. Users can register, log in, and perform CRUD operations on their own tasks.

## 🛠 Tech Stack
- **Frontend**: React.js, Tailwind CSS, Axios, React Router, Context API
- **Backend**: Node.js, Express.js, MongoDB (Mongoose), JWT, Bcrypt
- **Testing**: Postman

## 📁 Project Structure
```
server/
 ├─ src/
 │   ├─ config/ (DB Connection)
 │   ├─ models/ (User & Task Schemas)
 │   ├─ controllers/ (Auth & Task Logic)
 │   ├─ routes/ (API Endpoints)
 │   ├─ middleware/ (JWT Protection)
 │   └─ app.js (Express Config)
 └─ server.js (Entry Point)

client/
 ├─ src/
 │   ├─ components/ (Navbar, ProtectedRoute)
 │   ├─ context/ (Auth State Management)
 │   ├─ pages/ (Login, Register, Dashboard)
 │   ├─ utils/ (Axios API Instance)
 │   ├─ App.jsx (Routing)
 │   └─ main.jsx
```

## ⚙️ Setup Instructions

### Backend Setup
1. Navigate to the `server` directory:
   ```bash
   cd server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file (one has been provided for you) and ensure `MONGODB_URI` and `JWT_SECRET` are set.
4. Start the server (development mode):
   ```bash
   npm run dev
   ```

### Frontend Setup
1. Navigate to the `client` directory:
   ```bash
   cd client
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## 🔒 Authentication Flow
1. **Register/Login**: User submits credentials to the backend.
2. **JWT Issuance**: Backend validates and returns a JWT token.
3. **Storage**: Frontend stores the token in `localStorage`.
4. **Authorized Requests**: All protected routes include the token in the `Authorization` header (`Bearer <token>`) via Axios interceptors.
5. **Validation**: Backend middleware validates the token for all protected API calls.

## 🧪 API Testing via Postman
- Import the `PrimeTrade-Frontend-Intern-APIs.postman_collection.json` file into Postman.
- Use the provided environment variables `base_url` (defaults to http://localhost:5000/api).
- The "Login" request automatically captures and sets the `token` variable upon success.

## 📈 Scaling Note
Frontend and backend can be deployed independently.
JWT enables stateless authentication, allowing horizontal scaling.
Backend services can be containerized and placed behind a load balancer.
Environment-based configuration supports multiple deployments.
