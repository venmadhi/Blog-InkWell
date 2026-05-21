# Inkwell — Blog Platform with Comments

A full-stack blogging platform with user authentication, post management, and a commenting system.

## Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Frontend   | React 18, Vite, Vanilla CSS       |
| Backend    | Node.js, Express.js               |
| Database   | MySQL (via Sequelize ORM)         |
| Auth       | JWT + bcryptjs                    |

---

## Prerequisites

- Node.js v18+
- MySQL server running locally

---

## 1. Database Setup

Log into MySQL and create the database:

```sql
CREATE DATABASE blog_platform;
```

---

## 2. Backend Setup

```bash
cd backend
npm install
```

Edit `.env` and set your MySQL credentials:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=blog_platform
JWT_SECRET=change_this_secret
JWT_EXPIRES_IN=7d
PORT=5000
```

Start the backend (tables are auto-created on first run):

```bash
npm run dev
```

The API will be available at `http://localhost:5000`

---

## 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The app will be available at `http://localhost:5173`

---

## API Endpoints

### Auth
| Method | Endpoint             | Access  | Description       |
|--------|----------------------|---------|-------------------|
| POST   | /api/auth/register   | Public  | Register new user |
| POST   | /api/auth/login      | Public  | Login user        |
| GET    | /api/auth/me         | Private | Get current user  |

### Posts
| Method | Endpoint         | Access          | Description         |
|--------|------------------|-----------------|---------------------|
| GET    | /api/posts       | Public          | List all posts      |
| GET    | /api/posts/:id   | Public          | Get single post     |
| POST   | /api/posts       | Private         | Create post         |
| PUT    | /api/posts/:id   | Private (owner) | Update post         |
| DELETE | /api/posts/:id   | Private (owner) | Delete post         |

### Comments
| Method | Endpoint                        | Access          | Description        |
|--------|---------------------------------|-----------------|--------------------|
| POST   | /api/posts/:postId/comments     | Private         | Add comment        |
| DELETE | /api/comments/:id               | Private (owner) | Delete comment     |

---

## Features

- ✅ User registration & login with JWT authentication
- ✅ Create, edit, delete blog posts (author only)
- ✅ Cover images, tags, and excerpts for posts
- ✅ Comment on posts, delete own comments
- ✅ Dark mode premium UI with animations
- ✅ Live post search on the home page
- ✅ Responsive design (mobile-friendly)
- ✅ Protected routes for authenticated users
