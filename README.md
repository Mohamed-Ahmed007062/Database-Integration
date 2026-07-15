# Database Integration (User CRUD API)

A robust RESTful API built with **Node.js**, **Express**, and **Prisma ORM** integrated with a **SQLite** database. This project demonstrates persistent data storage, simple database modeling, and duplicate entry prevention.

## 🚀 Key Features

* **Complete CRUD Operations**: Create, Read, Update, and Delete user records.
* **Data Persistence**: Uses SQLite database through Prisma ORM to save data permanently.
* **Duplicate Prevention**: Rejects duplicate registration attempts with the same email on both *create* and *update* actions.
* **Development Reload**: Integrated Node's native `--watch` mode to auto-reload on changes.

---

## 🛠️ Technology Stack

* **Runtime**: [Node.js (v24+)](https://nodejs.org/)
* **Framework**: [Express.js](https://expressjs.com/)
* **ORM**: [Prisma ORM (v5)](https://www.prisma.io/)
* **Database**: [SQLite](https://www.sqlite.org/)

---

## 📋 Database Schema

The database consists of a `User` model defined in Prisma:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

---

## 💻 Installation & Setup

Follow these steps to run the project locally:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Mohamed-Ahmed007062/Database-Integration.git
   cd Database-Integration
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root directory (already included locally):
   ```env
   PORT=3000
   DATABASE_URL="file:./dev.db"
   ```

4. **Initialize/Sync SQLite Database**:
   ```bash
   npm run prisma:push
   ```

5. **Start the server**:
   ```bash
   npm run dev
   ```
   *The API will start listening at `http://localhost:3000`.*

---

## 🔌 API Endpoints Documentation

### 1. Get All Users
* **URL**: `/api/users`
* **Method**: `GET`
* **Success Response (200 OK)**:
  ```json
  [
    {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com",
      "createdAt": "2026-06-25T17:36:14.694Z",
      "updatedAt": "2026-06-25T17:36:14.694Z"
    }
  ]
  ```

### 2. Get User By ID
* **URL**: `/api/users/:id`
* **Method**: `GET`
* **Success Response (200 OK)**:
  ```json
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "createdAt": "2026-06-25T17:36:14.694Z",
    "updatedAt": "2026-06-25T17:36:14.694Z"
  }
  ```
* **Error Response (404 Not Found)**:
  ```json
  { "error": "User not found" }
  ```

### 3. Create User
* **URL**: `/api/users`
* **Method**: `POST`
* **Headers**: `Content-Type: application/json`
* **Request Body**:
  ```json
  {
    "name": "Alice",
    "email": "alice@example.com"
  }
  ```
* **Success Response (201 Created)**: Returns the newly created user object.
* **Error Response (400 Bad Request - Duplicate Email)**:
  ```json
  { "error": "Duplicate entry: A user with this email already exists" }
  ```

### 4. Update User
* **URL**: `/api/users/:id`
* **Method**: `PUT`
* **Headers**: `Content-Type: application/json`
* **Request Body**: (Allows updating name and/or email)
  ```json
  {
    "name": "Alice Smith"
  }
  ```
* **Success Response (200 OK)**: Returns the updated user object.
* **Error Response (400 Bad Request - Duplicate Email)**:
  ```json
  { "error": "Duplicate entry: A user with this email already exists" }
  ```

### 5. Delete User
* **URL**: `/api/users/:id`
* **Method**: `DELETE`
* **Success Response (200 OK)**:
  ```json
  { "message": "User deleted successfully" }
  ```
