# MERN Backend - Student Management System

A robust Express backend connected to MongoDB Atlas, featuring a Student management system with CRUD operations.

## Features
- **Student Model**: Stores Name, Roll Number, Course, and Grade.
- **CRUD API**:
  - `GET /api/students`: Fetch all students.
  - `POST /api/students`: Add a new student.
  - `DELETE /api/students/:id`: Remove a student.

## Local Setup
1. Clone the repository.
2. Run `npm install`.
3. Create a `.env` file with `PORT=5000` and `MONGO_URI`.
4. Run `npm start`.

## Deployment to Render
1. Push this code to GitHub.
2. Create a new **Web Service** on Render.
3. Connect your GitHub repository.
4. In **Environment Variables**, add `MONGO_URI` with your MongoDB Atlas connection string.
5. Set Build Command: `npm install`
6. Set Start Command: `node server.js`
