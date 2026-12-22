# Task Manager – Full-Stack Kanban Application

A modern full-stack task management application built with Vue.js and Symfony. The application allows users to organize their work using boards, task lists, and tasks in a Kanban-style interface, similar to Trello.

## Features

- User registration and authentication
- Create, edit, and delete boards
- Manage board members
- Create, edit, and delete tasks
- Organize tasks into Kanban columns
- Drag and drop tasks between columns
- Edit personal profile information
- Responsive and modern dark UI

## Tech Stack

### Frontend
- Vue 3
- JavaScript
- Vue Router
- Axios
- Tailwind CSS 4
- Vite

### Backend
- Symfony
- PHP 8.4
- Doctrine ORM
- REST API
- JWT Authentication

### Database & Infrastructure
- MySQL 8.0
- Docker
- Docker Compose

## Project Structure

```
task-manager/
│
├── backend/
│   ├── docker-compose.yml
│   ├── Dockerfile
│   ├── src/
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
└── README.md
```


## Installation

### 1. Clone the repository

```bash
git clone https://github.com/AndreiButalov/task-manager.git
```

Navigate into the project directory:

```bash
cd task-manager
```

### 2. Start the application

Build and start all Docker containers:

```bash
docker compose up -d --build
```

This starts the following services:

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 |
| MySQL | localhost:3306 |

### 3. Run database migrations

After the containers have started, execute the Doctrine migrations:

```bash
docker compose exec backend php bin/console doctrine:migrations:migrate
```

Confirm the migration when prompted.

### 4. Open the application

Open your browser and navigate to:

**http://localhost:5173**

You can now register a new account and start creating boards and tasks.

## Useful Docker Commands

Start all containers:

```bash
docker compose up -d
```

Stop all containers:

```bash
docker compose down
```

Rebuild containers:

```bash
docker compose up -d --build
```

View running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Clear Symfony cache:

```bash
docker compose exec backend php bin/console cache:clear
```

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register` | Register a new user |
| POST | `/api/login` | Authenticate a user |

### Boards

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/boards` | Get user's boards |
| POST | `/api/boards` | Create a board |
| GET | `/api/boards/{id}` | Get board details |
| PUT | `/api/boards/{id}` | Update a board |
| DELETE | `/api/boards/{id}` | Delete a board |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

---

*This project was developed as a full-stack development project to practice modern frontend and backend technologies, REST API development, database management, and Docker-based development workflows.*