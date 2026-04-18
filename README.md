# 📝 MERN To-Do App ⏰

A full-stack To-Do application built using the MERN stack that allows users to manage daily tasks with time scheduling.

---

## 🚀 Features

* ➕ Add tasks with **time range (Start → End)**
* 🕒 Supports **AM / PM format**
* 📋 View all tasks in real-time
* ❌ Delete tasks easily
* 💾 Data stored in **MongoDB**
* 🔄 Live updates using REST API

---

## 🛠️ Tech Stack

**Frontend:**

* React.js
* HTML5
* CSS3
* JavaScript (ES6)

**Backend:**

* Node.js
* Express.js

**Database:**

* MongoDB (Local / Atlas)

---

## 📂 Project Structure

```
mern-todo-app/
│
├── backend/
│   ├── server.js
│   └── models/
│
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   └── components/
│   └── public/
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```
git clone https://github.com/ravi1683/mern-todo-app.git
cd mern-todo-app
```

---

### 2️⃣ Setup Backend

```
cd backend
npm install
node server.js
```

Server runs on:

```
http://localhost:5000
```

---

### 3️⃣ Setup Frontend

```
cd frontend
npm install
npm start
```

App runs on:

```
http://localhost:3000
```

---

## 🔗 API Endpoints

| Method | Endpoint       | Description   |
| ------ | -------------- | ------------- |
| GET    | /api/tasks     | Get all tasks |
| POST   | /api/tasks     | Add new task  |
| DELETE | /api/tasks/:id | Delete a task |

---



## 🎯 Future Improvements

* ✏️ Edit task feature
* ✅ Mark task as completed
* 🔐 User authentication (Login/Signup)
* 🌐 Deploy on cloud (Render / Vercel / MongoDB Atlas)



* GitHub: https://github.com/ravi1683



