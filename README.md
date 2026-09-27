# Task Manager Platform

> A full-stack MERN app where users sign up, log in with JWT auth, manage their profile and create, view, edit and delete their own tasks.

---

## Overview

Task Manager Platform is a full-stack MERN (MongoDB, Express, React, Node.js) web application designed to give each user a private, authenticated workspace for tracking tasks with titles, descriptions and deadlines.

The project started from a course starter template that provided authentication, profile management and the app shell. The task management layer (adding, viewing, updating and deleting tasks) is the part built on top of it. The task routes, the `Task` model and the frontend task screens are in place. The backend task controller is not committed yet (see the note under Run).

### Problem
* **The Challenge:** Personal and study tasks get scattered across notes, chats and memory, with no single place to see what is due and when.
* **The Impact:** Deadlines slip, and without per-user accounts a shared tool cannot keep one person's tasks separate from another's.

### Solution & Key Metrics
Task Manager Platform addresses this issue by pairing a React interface with a JWT-protected REST API, so every task request must carry a valid token, and each task document stores the `userId` of its owner.

* **🔌 API surface:** 8 REST endpoints, 4 for auth/profile and 4 for tasks.
* **🔒 Protected routes:** 6 of the 8 endpoints require a valid `Bearer` token. Only register and login are public.
* **🗂️ CRUD coverage:** All 4 task operations (create, read, update, delete) have a registered route and a matching frontend API call.
* **✅ Schema validation:** 5 required fields are enforced in Mongoose (user `name`, `email`, `password`; task `userId`, `title`), plus a unique index on user `email`.
* **🖥️ Frontend:** 4 routed pages (Login, Register, Profile, Tasks) and 3 shared components (Navbar, TaskForm, TaskList).

---

## How It Works

Here is a high-level overview of the system architecture and data flow:

```mermaid
flowchart LR
    subgraph Client["React client"]
        UI["Pages: Login, Register, Profile, Tasks"]
        CTX["AuthContext (stores user + token)"]
        AX["axiosInstance (Authorization: Bearer JWT)"]
        UI --> CTX
        UI --> AX
    end

    subgraph Server["Express API (port 5001)"]
        R1["/api/auth routes"]
        R2["/api/tasks routes"]
        MW["protect middleware (jwt.verify)"]
        C1["authController"]
        C2["taskController"]
    end

    subgraph Data["Persistence"]
        M["Mongoose models: User, Task"]
        DB[("MongoDB")]
    end

    AX -->|"register, login, profile"| R1
    AX -->|"tasks + JWT"| R2
    R1 -->|"public"| C1
    R1 -->|"/profile"| MW
    R2 --> MW
    MW --> C1
    MW --> C2
    C1 --> M
    C2 --> M
    M --> DB
```

1. A user registers or logs in on the React client. The API hashes the password with bcrypt (on register) or checks it (on login) and returns a JWT that expires after 30 days.
2. `AuthContext` keeps the returned user object and token in React state.
3. Every profile and task request goes through `axiosInstance` with an `Authorization: Bearer <token>` header.
4. The `protect` middleware verifies the token, loads the user (without the password) onto `req.user`, and rejects missing or invalid tokens with `401`.
5. Controllers read and write `User` and `Task` documents through Mongoose, and the client updates its task list from the response.

---

## Features

* **Authentication:** sign up, log in, log out (clears client-side auth state).
* **Profile:** view and update name, email, university and address.
* **Tasks:** add, view, edit and delete tasks with a title, description and deadline date.
* **Security:** bcrypt password hashing (salt rounds: 10), JWT-protected profile and task endpoints.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 18, React Router 6, Axios, Tailwind CSS (Create React App) |
| Backend | Node.js, Express 4, JSON Web Tokens, bcrypt, CORS, dotenv |
| Database | MongoDB with Mongoose 6 |
| Tooling | concurrently, nodemon, mocha / chai / sinon (dev dependencies) |

## API Reference

Base URL (local): `http://localhost:5001`

| Method | Endpoint | Description | Auth required |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Create an account and return a JWT | No |
| POST | `/api/auth/login` | Log in and return a JWT | No |
| GET | `/api/auth/profile` | Get the current user's profile | Yes |
| PUT | `/api/auth/profile` | Update the current user's profile | Yes |
| GET | `/api/tasks` | List tasks | Yes |
| POST | `/api/tasks` | Create a task | Yes |
| PUT | `/api/tasks/:id` | Update a task | Yes |
| DELETE | `/api/tasks/:id` | Delete a task | Yes |

## Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/en)
* [Git](https://git-scm.com/)
* [VS Code](https://code.visualstudio.com/) or another editor
* A [MongoDB Atlas account](https://account.mongodb.com/account/login) and database (or a local MongoDB instance)
* A [GitHub account](https://github.com/signup)

### Setup

```bash
git clone https://github.com/matt94317/task_manager_platform.git
cd task_manager_platform

# Install root, backend and frontend dependencies
npm run install-all
```

Create `backend/.env` based on `backend/.env.example` with these variables:

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign JWTs (use your own value) |
| `PORT` | API port (defaults to `5001`) |

### Run

```bash
# Backend with nodemon + React dev server
npm run dev

# Or: backend with node + React dev server
npm start
```

The React app runs on `http://localhost:3000` and calls the API at the `baseURL` set in `frontend/src/axiosConfig.jsx` (`http://localhost:5001` by default).

> **Note:** `backend/routes/taskRoutes.js` imports `backend/controllers/taskController.js`, which is not in the repository yet. The backend will not start until that file is added and exports `getTasks`, `addTask`, `updateTask` and `deleteTask`.

## Project Structure

```
task_manager_platform/
├── package.json              # Root scripts (install-all, dev, start)
├── backend/
│   ├── server.js             # Express app, mounts /api/auth and /api/tasks
│   ├── config/db.js          # MongoDB connection
│   ├── controllers/
│   │   └── authController.js # register, login, getProfile, updateUserProfile
│   ├── middleware/
│   │   └── authMiddleware.js # protect (JWT verification)
│   ├── models/
│   │   ├── User.js
│   │   └── Task.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── taskRoutes.js
│   └── .env.example
└── frontend/
    └── src/
        ├── App.js            # Routes: /login, /register, /profile, /tasks
        ├── axiosConfig.jsx   # Axios instance (API base URL)
        ├── context/AuthContext.js
        ├── components/       # Navbar, TaskForm, TaskList
        └── pages/            # Login, Register, Profile, Tasks
```
