# To-Do List Application

## Overview
A robust task management application designed for speed, reliability, and ease of use.

## Tech Stack
- *Frontend:* React.js
- *Backend:* Node.js (Express)
- *Database:* PostgreSQL
- *Authentication:* JWT (JSON Web Tokens)

## Features
- User registration and login
- Task CRUD (Create, Read, Update, Delete)
- Organize tasks by lists
- Priority levels (Low, Medium, High)
- Search and filter tasks
- Responsive design

## Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL

### Database Setup
1. Install PostgreSQL and create a database named `todo_app`.
2. Run the schema script:
   ```sql
   -- Copy the contents of database/schema.sql and execute in your PostgreSQL client
   ```

### Backend Setup
1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file with:
   ```
   DATABASE_URL=postgresql://user:pass@localhost:5432/todo_app
   JWT_SECRET=your_secret_key
   ```
4. Start the server:
   ```bash
   npm start
   ```
   Server runs on http://localhost:3000

### Frontend Setup
1. In the root directory, install dependencies:
   ```bash
   npm install
   ```
2. Start the Vite dev server:
   ```bash
   npm run dev
   ```
   App runs on http://localhost:5173

### Usage
- Register a new account or login.
- Add lists and tasks.
- Toggle task completion, search, and filter.

## API Endpoints
See `database/docs/api_endpoints.md` for details.