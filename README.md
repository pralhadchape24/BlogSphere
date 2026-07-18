# 📝 BlogSphere

<p align="center">

![React](https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge\&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge\&logo=node.js)
![Express](https://img.shields.io/badge/Express.js-API-black?style=for-the-badge\&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge\&logo=mongodb)
![JWT](https://img.shields.io/badge/JWT-Authentication-black?style=for-the-badge\&logo=jsonwebtokens)

</p>

<p align="center">
A full-stack blogging platform where users can create, edit, manage, and explore blogs with secure authentication and category-based organization.
</p>

---

# 📖 Overview

**BlogSphere** is a full-stack blog management application built using the **MERN stack**. It provides a clean interface for publishing blogs while offering secure user authentication and role-based access for managing content.

---

# ✨ Features

### 👤 User Authentication

* User Registration
* Secure Login
* JWT Authentication
* Protected Routes

### 📝 Blog Management

* Create Blog
* Edit Blog
* Delete Blog
* View Blog Details
* Rich Blog Content

### 📂 Category Management

* Create Categories
* Browse Blogs by Category
* Organize Posts

### 🔍 User Experience

* Responsive UI
* Search-Friendly Layout
* Modern Interface
* Fast Navigation

---

# 🛠 Tech Stack

| Technology | Purpose        |
| ---------- | -------------- |
| React.js   | Frontend       |
| Node.js    | Backend        |
| Express.js | REST API       |
| MongoDB    | Database       |
| JWT        | Authentication |
| CSS        | Styling        |

---

# 🏗 Architecture

```text
User
   │
   ▼
React Frontend
   │
HTTP Requests
   │
   ▼
Express REST API
   │
   ▼
MongoDB Database
```

---

# 📂 Project Structure

```text
BlogSphere
│
├── blog-frontend
│   ├── src
│   ├── public
│   └── package.json
│
├── blog-backend
│   ├── Controller
│   ├── Middleware
│   ├── Model
│   ├── Routes
│   ├── app.js
│   └── package.json
│
└── README.md
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/BlogSphere.git
```

```bash
cd BlogSphere
```

---

## Backend Setup

```bash
cd blog-backend
npm install
```

Create a `.env` file and configure:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

Run the backend:

```bash
npm start
```

---

## Frontend Setup

```bash
cd blog-frontend
npm install
npm start
```

---

# 🔄 Workflow

```text
User Login
     │
     ▼
Authentication
     │
     ▼
Create / Edit Blog
     │
     ▼
Store in MongoDB
     │
     ▼
Display Blogs
```

---

# 📌 Main Functionalities

* User Authentication
* Blog Publishing
* Blog Editing
* Blog Deletion
* Category Management
* Protected Routes
* REST APIs
* MongoDB Storage

---

# 🎯 Learning Outcomes

* Full Stack Development
* React.js
* Node.js
* Express.js
* MongoDB
* JWT Authentication
* REST API Development
* MVC Architecture

---

# 🔮 Future Enhancements

* Image Upload
* Comments System
* Likes & Reactions
* User Profiles
* Dark Mode
* Rich Text Editor
* Bookmark Blogs
* Email Verification

---

# 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# 👨‍💻 Author

**Pralhad Shivaji Chape**

B.Tech Computer Engineering

Vishwakarma Institute of Technology (VIT), Pune

GitHub: https://github.com/pralhadchape24

---

# 📜 License

This project is licensed under the MIT License.

---

<p align="center">

⭐ If you like this project, consider giving it a Star!

Made with ❤️ using React, Node.js, Express.js, and MongoDB.

</p>
