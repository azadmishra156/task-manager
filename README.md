# Task Manager — MERN Stack

A full-stack task management app built with MongoDB, Express.js, React and Node.js. Add tasks with a priority and due date, filter them, track your progress, and switch to dark mode.

<!-- Add a screenshot here:
![Task Manager](docs/screenshot.png) -->

## Features

- Add, complete and delete tasks
- Priority levels (High, Medium, Low) with color coding
- Due dates with overdue detection
- Progress bar showing the percentage of completed tasks
- Filters: All, Active, Completed, High priority
- Dark mode toggle
- Tasks are stored in MongoDB Atlas, so they persist between sessions

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas with Mongoose |

## API Endpoints

Base path: `/api/tasks`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/tasks` | List all tasks, newest first |
| POST | `/api/tasks` | Create a task (`title`, `priority`, `dueDate`) |
| PATCH | `/api/tasks/:id` | Toggle a task's completed status |
| DELETE | `/api/tasks/:id` | Delete a task |

The Mongoose `Task` model validates that `title` is required, `priority` is one of `high`, `medium` or `low` (default `medium`), and `dueDate` is a date.

## Getting Started

### Prerequisites

- Node.js 18+
- A free MongoDB Atlas cluster (or a local MongoDB instance)

### 1. Clone the repository

```bash
git clone https://github.com/azadmishra156/task-manager.git
cd task-manager
```

### 2. Start the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

Then run:

```bash
node server.js
```

### 3. Start the frontend

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```
REACT_APP_API_URL=http://localhost:5000
```

Then run:

```bash
npm start
```

The app opens at http://localhost:3000.

## Project Structure

```
task-manager/
├── backend/
│   ├── models/Task.js       Mongoose schema
│   ├── routes/tasks.js      REST routes
│   └── server.js            Express app and MongoDB connection
└── frontend/
    └── src/App.js           React UI (tasks, filters, progress bar, dark mode)
```

## Possible Improvements

- User accounts with JWT authentication, so each person sees only their own tasks
- Editing existing tasks
- Deployment with a live demo link
