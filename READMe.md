🔐 Lab Authentication API
📖 Overview

A simple authentication system built with Express.js and MySQL, secured using JWT (JSON Web Tokens) and bcrypt. It supports user signup, login, logout, and access to protected routes.
Tested and verified using Postman.

👨‍💻 Author

Drewmarlo Guadalupe

🛠️ Tech Stack

Backend Framework: Express.js

Database: MySQL

Authentication: JWT (JSON Web Tokens)

Password Security: bcrypt

API Testing: Postman

🚀 Features

✅ Secure user signup with password hashing
✅ User login with JWT token generation
✅ Logout functionality (client-side token removal)
✅ Protected profile route (accessible only with a valid token)
✅ Environment variables with .env support

⚙️ Installation & Setup

Initialize project and install dependencies:

npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv


Set up a MySQL database and create a users table:

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);


Create a .env file in your root directory:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=lab_auth
JWT_SECRET=your_jwt_secret
PORT=3000

▶️ Usage

Start the server:

node index.js


Available endpoints:

POST /auth/signup → Register a new user

POST /auth/login → Authenticate user & receive JWT

POST /auth/logout → End session (invalidate client-side token)

GET /profile → Access protected profile (requires Authorization: Bearer <token>)

🧪 Testing

Use Postman to test all endpoints:

Signup → Login → Copy JWT token

Add token to Authorization header as Bearer <token>

Access /profile route successfully

📌 Notes

JWT tokens are stateless; logout simply removes the token from client storage.

Always use HTTPS in production for better security.