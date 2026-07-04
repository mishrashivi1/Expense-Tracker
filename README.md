# 💰 Expense Tracker (MERN Stack)

![React](https://img.shields.io/badge/React-19-blue?logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Express-green?logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green?logo=mongodb)
![License](https://img.shields.io/badge/License-MIT-blue)

A modern **Expense Tracker** built using the **MERN Stack** that allows users to securely manage their daily income and expenses. The application features JWT authentication, MongoDB storage, and a responsive React frontend.

---

## ✨ Features

- 🔐 Secure JWT Authentication
- 👤 User Registration & Login
- ➕ Add New Expenses
- 🗑️ Delete Expenses
- 📊 Dashboard with Total Income, Expenses & Balance
- 💾 MongoDB Database
- 📱 Responsive UI
- ⚡ REST API using Express.js

---

## 🎥 Demo

https://drive.google.com/file/d/1il--qw7mOsiKrJ1nLIgteTigAxICH4dg/view?usp=sharing



---


## 🛠️ Tech Stack

### Frontend

- React.js
- React Router DOM
- Axios
- CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcryptjs

---

## 📂 Folder Structure

```text
Expense-Tracker/
│
├── backend/
│   ├── Controllers/
│   ├── Models/
│   ├── Routes/
│   ├── Middleware/
│   ├── Config/
│   └── index.js
│
├── frontend/
│   ├── src/
│   ├── Components/
│   ├── Pages/
│   └── Assets/
│
├── README.md
└── .gitignore
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/mishrashivi1/Expense-Tracker.git
```

```bash
cd Expense-Tracker
```

---

### Backend

```bash
cd backend
npm install
```

Create a `.env`

```env
PORT=8080
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
```

Start backend

```bash
npm run dev
```

---

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register User |
| POST | `/auth/login` | Login User |
| GET | `/expenses` | Get Expenses |
| POST | `/expenses` | Add Expense |
| DELETE | `/expenses/:id` | Delete Expense |

---

## 🌟 Future Enhancements

- ✏️ Update Expense
- 📈 Charts & Analytics
- 🔍 Search & Filter
- 📅 Date Filter
- 🌙 Dark Mode
- 📤 Export PDF/CSV
- 👤 User Profile

---

## 👩‍💻 Author

**Pragya Mishra**

- GitHub: https://github.com/mishrashivi1

---

⭐ If you like this project, don't forget to star the repository!
