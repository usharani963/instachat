# 💬 MERN Chat App

A real-time messaging application built using the **MERN Stack (MongoDB, Express.js, React.js, and Node.js)**. The application allows users to communicate instantly, manage their profiles, and share profile pictures through a simple and user-friendly interface.

## 🚀 Features

- **Real-Time Messaging:** Send and receive messages instantly.
- **User Authentication:** Register and log in to your account.
- **Profile Picture Upload:** Upload and manage your profile picture.
- **Profile Management:** Update your username and bio.
- **Responsive UI:** Simple and user-friendly chat interface.
- **MongoDB Integration:** Store user details and chat messages.

## 🛠️ Tech Stack

| Technology | Purpose                 |
| ---------- | ----------------------- |
| MongoDB    | Database                |
| Express.js | Backend framework       |
| React.js   | Frontend library        |
| Node.js    | Runtime environment     |
| Socket.IO  | Real-time communication |
| JavaScript | Application development |

## 📁 Project Structure

```text
MERN-Chat-App/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── server.js
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── assets/
│       └── App.jsx
│
├── .gitignore
└── README.md
```

_Note: Adjust the folder structure to match your actual project._

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project

```bash
cd MERN-Chat-App
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Add other required environment variables if your application uses them.

### 5. Start the Backend

```bash
npm run dev
```

### 6. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 7. Start the Frontend

```bash
npm run dev
```

## 🔐 Environment Variables

Configure the required environment variables before running the application.

| Variable  | Description            |
| --------- | ---------------------- |
| PORT      | Backend server port    |
| MONGO_URI | MongoDB connection URL |

## 🎯 Project Objective

The main objective of this project is to develop a real-time communication platform where users can exchange messages and manage their personal profiles. It demonstrates practical implementation of full-stack web development concepts, REST APIs, database integration, and real-time communication.

## 👩‍💻 Author

**Usha Rani**

- GitHub: https://github.com/usharani963
- LinkedIn: https://linkedin.com/in/meenugausharani963
- Portfolio: https://meenuga-portfolio.vercel.app/

---

⭐ If you find this project useful, consider giving it a star!
