# Todo App

A simple, modern todo application built with Node.js/Express backend and React frontend.

![Todo App Demo](./app.png)

> *Screenshot: Todo App Interface with beautiful gradient design and smooth animations*
![Docker Architecture](./docker-compose.png)
## Features

- ✅ Create, read, update, and delete todos
- ✅ Mark todos as complete/incomplete
- ✅ Edit todos inline (double-click to edit)
- ✅ Beautiful, modern UI with smooth animations
- ✅ RESTful API architecture
- ✅ Real-time error handling with user-friendly messages

## Project Structure

```
todo-app/
├── backend/              # Node.js + Express API
│   ├── server.js         # Main server file
│   ├── package.json      # Backend dependencies
│   ├── Dockerfile        # Production Docker image
│   ├── Dockerfile.dev    # Development Docker image
│   └── .dockerignore     # Docker ignore file
├── frontend/             # React application
│   ├── public/           # Static files
│   ├── src/              # React components
│   ├── package.json      # Frontend dependencies
│   ├── nginx.conf        # Nginx configuration
│   ├── Dockerfile        # Production Docker image
│   ├── Dockerfile.dev    # Development Docker image
│   └── .dockerignore     # Docker ignore file
├── docker-compose.yml    # Production Docker setup
├── docker-compose.dev.yml # Development Docker setup
├── .dockerignore         # Root Docker ignore file
├── docs/                 # Documentation and images
│   ├── images/           # Screenshots and diagrams
│   ├── SCREENSHOTS.md    # Guide for adding screenshots
│   └── ARCHITECTURE.md   # Docker architecture details
├── DOCKER_QUICKSTART.md  # Quick Docker reference
└── README.md             # This file
```

## Prerequisites

### For Local Development (Without Docker)
- Node.js (v14 or higher)
- npm (v6 or higher)

### For Docker Deployment
- Docker (v20.10 or higher)
- Docker Compose (v2.0 or higher)

## Installation

You can run this application in two ways:
1. **With Docker (Recommended)** - Easy setup, no need to install Node.js
2. **Without Docker** - Traditional local development

---

## 🐳 Running with Docker (Recommended)

Docker makes it incredibly easy to run the application without installing Node.js or npm on your machine.

![Docker Architecture](./docs/images/docker-architecture.png)

> *Diagram: Docker container architecture with frontend (Nginx), backend (Node.js), and networking*

### Production Mode

1. **Build and start the containers:**
   ```bash
   docker-compose up --build
   ```

   Or run in detached mode (background):
   ```bash
   docker-compose up -d --build
   ```

2. **Access the application:**
   - Frontend: `http://localhost` (port 80)
   - Backend API: `http://localhost:5000`

3. **Stop the containers:**
   ```bash
   docker-compose down
   ```

### Development Mode (With Hot Reload)

For development with live code reloading:

1. **Start the development containers:**
   ```bash
   docker-compose -f docker-compose.dev.yml up --build
   ```

2. **Access the application:**
   - Frontend: `http://localhost:3000`
   - Backend API: `http://localhost:5000`

3. **Stop the containers:**
   ```bash
   docker-compose -f docker-compose.dev.yml down
   ```

### Useful Docker Commands

```bash
# View running containers
docker ps

# View logs
docker-compose logs -f

# View logs for specific service
docker-compose logs -f backend
docker-compose logs -f frontend

# Rebuild containers
docker-compose up --build

# Remove all containers and networks
docker-compose down

# Remove containers, networks, and volumes
docker-compose down -v

# Access backend container shell
docker exec -it todo-backend sh

# Access frontend container shell
docker exec -it todo-frontend sh
```

---

## 💻 Running Without Docker (Local Development)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the backend server:
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

   The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the React development server:
   ```bash
   npm start
   ```

   The frontend will run on `http://localhost:3000`

## Usage

1. **Start both servers** (backend and frontend) as described in the installation section
2. **Open your browser** and go to `http://localhost:3000`
3. **Add todos** by typing in the input field and clicking "Add"
4. **Mark as complete** by clicking the checkbox
5. **Edit todos** by double-clicking on the todo text or clicking the edit button
6. **Delete todos** by clicking the trash icon

## API Endpoints

### Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description | Body |
|--------|----------|-------------|------|
| GET | `/todos` | Get all todos | - |
| GET | `/todos/:id` | Get a single todo | - |
| POST | `/todos` | Create a new todo | `{ "title": "string" }` |
| PUT | `/todos/:id` | Update a todo | `{ "title": "string", "completed": boolean }` |
| DELETE | `/todos/:id` | Delete a todo | - |

### Health Check

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Check server status |

## Troubleshooting

### Docker Issues

#### Docker Containers Won't Start

**Problem:** Containers fail to start or build.

**Solution:**
1. Make sure Docker is running: `docker --version`
2. Check if ports 80 and 5000 are available
3. Try rebuilding without cache: `docker-compose build --no-cache`
4. Check Docker logs: `docker-compose logs`
5. Ensure you have enough disk space and memory allocated to Docker

#### Port Already in Use

**Problem:** Error message about port already in use.

**Solution:**
1. Stop the running containers: `docker-compose down`
2. Check what's using the port: `netstat -ano | findstr :80` (Windows) or `lsof -i :80` (Mac/Linux)
3. Either stop the conflicting service or change the port in `docker-compose.yml`

#### Cannot Connect to Backend from Frontend

**Problem:** Frontend container can't reach backend.

**Solution:**
1. Ensure both containers are in the same network (check `docker-compose.yml`)
2. Use service name `backend` instead of `localhost` in container-to-container communication
3. Restart containers: `docker-compose restart`

#### Changes Not Reflecting in Development Mode

**Problem:** Code changes don't show up when using development Docker setup.

**Solution:**
1. Ensure volumes are mounted correctly in `docker-compose.dev.yml`
2. Restart the containers: `docker-compose -f docker-compose.dev.yml restart`
3. If still not working, rebuild: `docker-compose -f docker-compose.dev.yml up --build`

### Backend Won't Start (Without Docker)

**Problem:** Server fails to start or port is already in use.

**Solution:**
1. Make sure port 5000 is not being used by another application
2. Check if you have all dependencies installed: `npm install`
3. Try changing the port in `backend/server.js` by modifying the `PORT` variable

### Frontend Can't Connect to Backend

**Problem:** Frontend shows "Failed to load todos" error.

**Solution:**
1. Ensure the backend server is running on `http://localhost:5000`
2. Check the browser console for CORS errors
3. Verify the `API_URL` in `frontend/src/App.js` matches your backend URL
4. Make sure both servers are running simultaneously

### Dependencies Installation Fails

**Problem:** `npm install` fails with errors.

**Solution:**
1. Clear npm cache: `npm cache clean --force`
2. Delete `node_modules` folder and `package-lock.json` file
3. Run `npm install` again
4. Ensure you have the correct Node.js version installed

### React App Won't Start

**Problem:** `npm start` fails in the frontend directory.

**Solution:**
1. Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`
2. Clear React cache: `rm -rf node_modules/.cache`
3. Check for port conflicts (default port 3000)

## Technologies Used

### Backend
- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **CORS** - Cross-origin resource sharing
- **Body-parser** - Request body parsing middleware

### Frontend
- **React** - UI library
- **Axios** - HTTP client
- **CSS3** - Styling with animations
- **Nginx** - Web server (in Docker production mode)

### DevOps
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## Future Enhancements

- [ ] Add user authentication
- [ ] Persist todos to a database (MongoDB/PostgreSQL)
- [ ] Add todo categories/tags
- [ ] Add due dates and reminders
- [ ] Add search and filter functionality
- [ ] Add drag-and-drop reordering
- [ ] Deploy to production

## License

This project is open source and available for educational purposes.

