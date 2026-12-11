# To-Do List REST API

Express + MongoDB (Mongoose) REST API for a collaborative to-do list.

## Project structure
```
server.js                  entry point (loads env, connects DB, starts server)
src/app.js                 Express app, middleware, route mounting
src/config/db.js           MongoDB connection
src/models/Task.js         Mongoose schema
src/routes/taskRoutes.js   route definitions
src/controllers/           request handlers
src/middleware/            ID validation, 404 and global error handler
api.http                   sample requests for all endpoints
```

## Setup

1. Install Node.js 18+ and a MongoDB instance (local **or** Atlas).
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create your env file:
   ```bash
   cp .env.example .env
   ```
4. Set the variables in `.env`:

   | Variable | Description | Example |
   |---|---|---|
   | `PORT` | Server port | `3000` |
   | `MONGODB_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/todo_db` |

### Option A: Local MongoDB
Install MongoDB Community Edition, start `mongod`, and use
`MONGODB_URI=mongodb://127.0.0.1:27017/todo_db`.

### Option B: MongoDB Atlas (cloud)
1. Create a free cluster at https://www.mongodb.com/atlas.
2. Database Access: add a user with a password.
3. Network Access: allow your IP address.
4. Click **Connect > Drivers**, copy the string, and put it in `.env`:
   `MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/todo_db?retryWrites=true&w=majority`

## Run
```bash
npm start      # production
npm run dev    # auto-reload with nodemon
```
Expected console output:
```
Server running on http://localhost:3000
MongoDB connected: 127.0.0.1/todo_db
```
Health check: `GET http://localhost:3000/health`

## Testing the endpoints
Open `api.http` in VS Code (REST Client extension) or import the requests into Postman.

## Endpoints

| Method | Path | Success | Errors |
|---|---|---|---|
| POST | `/api/tasks` | 201 + task | 400 validation |
| GET | `/api/tasks` (`?completed=true\|false`) | 200 + array | 400 bad query |
| GET | `/api/tasks/:id` | 200 + task | 400 bad id, 404 |
| PUT / PATCH | `/api/tasks/:id` | 200 + updated task | 400, 404 |
| DELETE | `/api/tasks/:id` | 200 + message | 400, 404 |

Unexpected/database failures return `500 {"error":"Internal Server Error"}` with no stack trace.

## Task model
`id`, `title` (required, trimmed, max 100), `description`, `isCompleted` (default false), `dueDate`, `createdAt`, `updatedAt`.
"# todo-api" 
