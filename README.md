# 🚀 Job Portal & Applicant Tracking System

A secure and scalable full-stack recruitment platform that streamlines hiring workflows through JWT-based authentication, job management, application tracking, advanced search, filtering, analytics, and production-oriented backend security.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge\&logo=express\&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge\&logo=mongodb\&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge\&logo=jsonwebtokens\&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge\&logo=swagger\&logoColor=black)

---

## ✨ Key Features

* 🔐 JWT Authentication & Authorization
* 👤 Secure User Registration and Login
* 💼 Create, Update, Delete, and Manage Jobs
* 🔎 Advanced Search, Filtering, Sorting, and Pagination
* 📊 Job Statistics and Analytics Dashboard
* 🛡️ Production-Oriented Security Middleware
* 📄 RESTful API Architecture
* 📚 Interactive Swagger API Documentation
* ⚡ Modular and Scalable Backend Design

---

## 🏗️ System Architecture

The application follows a layered backend architecture for maintainability and scalability.

* Controllers Layer
* Routes Layer
* Authentication Middleware
* Error Handling Middleware
* MongoDB Data Models
* REST API Services

This modular design enables clean code organization, easier debugging, and future scalability.

---

## 🛠️ Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* JWT (JSON Web Tokens)
* bcrypt.js
* Helmet
* Express Rate Limit
* XSS Clean
* Express Mongo Sanitize

### Documentation

* Swagger UI
* Swagger JSDoc

### Development Tools

* Nodemon
* Morgan
* Dotenv

---

## 🔑 Core Functionalities

### Authentication Module

* User Registration
* User Login
* Password Hashing
* JWT Token Generation
* Protected Routes

### Job Management Module

* Create Job Listings
* Update Existing Jobs
* Delete Jobs
* View and Manage Jobs

### Search & Discovery

* Search by Job Position
* Filter by Status
* Filter by Work Type
* Sort by Date
* Sort Alphabetically
* Pagination Support

### Analytics Module

* Job Statistics
* Application Tracking
* Status Insights

---

## 📈 Engineering Highlights

* Implemented secure JWT-based authentication and authorization workflows.
* Designed MongoDB schemas for efficient user and job management.
* Built reusable middleware for authentication, validation, and error handling.
* Developed scalable REST APIs with search, filtering, sorting, and pagination support.
* Integrated multiple security layers to mitigate common web vulnerabilities.
* Generated interactive API documentation using Swagger.

---

## 📂 Project Structure

```text
job-portal-applicant-tracking-system/
│
├── config/
├── controllers/
├── middlewares/
├── models/
├── routes/
├── server.js
├── package.json
└── README.md
```

---

## 🚀 Installation

```bash
git clone https://github.com/Sourav-Grover/job-portal-applicant-tracking-system.git

cd job-portal-applicant-tracking-system

npm install

npm run server
```

---

## ⚙️ Environment Variables

Create a `.env` file in the root directory and add:

```env
PORT=8080
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key
DEV_MODE=development
```

---

## 📚 API Documentation

Swagger API documentation is available at:

```bash
/api-doc
```

---

## 🎯 Learning Outcomes

* Backend Development with Node.js & Express.js
* REST API Design and Development
* Authentication & Authorization
* MongoDB Schema Design
* Middleware Architecture
* API Security Best Practices
* Search, Filtering, Sorting & Pagination
* Production-Oriented Backend Development

---

## 👨‍💻 Author

**Sourav Grover**

B.Tech Computer Science & Engineering
KIIT University, Bhubaneswar

GitHub: https://github.com/Sourav-Grover
