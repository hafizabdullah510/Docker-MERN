# 🐳 Docker Setup

This project is fully containerized using Docker and Docker Compose. With a single command, you can spin up the Node.js backend, React frontend, and MongoDB database — no local installations required.

---

## 📁 Project Structure

```
jobify/
├── models/
├── routes/
├── controllers/
├── server.js              ← Node.js entry point
├── package.json           ← Backend dependencies
├── Dockerfile             ← Backend container definition
├── docker-compose.yml     ← Orchestrates all 3 containers
└── client/
    ├── src/
    ├── public/
    ├── package.json       ← Frontend dependencies
    └── Dockerfile         ← Frontend container definition
```

---

## 🧠 How It Works

Running this app with Docker spins up **3 containers** that mirror how you'd run it manually:

| Container | What it does | Port |
|-----------|-------------|------|
| `backend` | Runs the Node/Express API | `5000` |
| `frontend` | Runs the React app | `5173` |
| `mongo` | Runs the MongoDB database | `27017` |

### How containers communicate

- Your **browser** talks to containers via `localhost` (e.g. `localhost:5173`)
- Containers talk to **each other** via service names defined in `docker-compose.yml`
- So the backend connects to MongoDB using `mongo:27017`, **not** `localhost:27017`

```
Browser → localhost:5173 → [frontend container]
                                  ↓ API calls
                           localhost:5000 → [backend container]
                                                  ↓ mongoose
                                          [mongo container :27017]
```

> ⚠️ **Important:** `localhost` inside a container refers to that container itself — never another container. Always use the service name (e.g. `mongo`) to reference other containers.

---

## ⚙️ Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- No need to install Node.js, npm, or MongoDB locally

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/jobify.git
cd jobify
```

### 2. Set up environment variables

Create a `.env` file at the root:

```properties
# Use "mongo" as the host — this is the MongoDB container service name
MONGO_URL=mongodb://mongo:27017/jobify
PORT=5000
JWT_SECRET=your_jwt_secret
```

> ⚠️ Never commit your `.env` file. It's already in `.gitignore`.

### 3. Run the app

```bash
docker compose up --build
```

That's it. All three containers will start together.

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000 |
| MongoDB | mongodb://localhost:27017 |

### 4. Stop the app

```bash
docker compose down
```

To also delete the MongoDB data volume:

```bash
docker compose down -v
```

---

## 🐋 Dockerfile Breakdown

### Backend (`./Dockerfile`)

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package.json first to cache the npm install layer
COPY package.json .
RUN npm install

# Copy the rest of the backend source code
COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

### Frontend (`./client/Dockerfile`)

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package.json .
RUN npm install

COPY . .

EXPOSE 5173

# --host flag required so Vite listens on all interfaces, not just localhost
CMD ["npm", "run", "dev", "--", "--host"]
```

---

## 🔧 docker-compose.yml Breakdown

```yaml
services:

  backend:
    build: .                                        # Uses root Dockerfile
    ports:
      - "5000:5000"
    environment:
      - MONGO_URL=mongodb://mongo:27017/jobify      # "mongo" = service name
    depends_on:
      - mongo                                       # Starts after mongo

  frontend:
    build: ./client                                 # Uses client/Dockerfile
    ports:
      - "5173:5173"
    depends_on:
      - backend                                     # Starts after backend

  mongo:
    image: mongo                                    # Official image, no Dockerfile needed
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db                         # Persists data between restarts

volumes:
  mongo-data:
```

---

## 🛠️ Useful Commands

```bash
# Start all containers (with rebuild)
docker compose up --build

# Start in background (detached mode)
docker compose up -d

# View running containers
docker ps

# View logs for a specific service
docker compose logs backend
docker compose logs frontend

# Rebuild a single service
docker compose up --build backend

# Stop all containers
docker compose down

# Stop and remove volumes (clears MongoDB data)
docker compose down -v

# Open a shell inside the backend container
docker exec -it <container_name> sh
```

---

## ❓ Common Issues

**MongoDB connection refused**
Make sure your `MONGO_URL` uses `mongo` as the host (the service name), not `localhost`.
```properties
# ❌ Wrong
MONGO_URL=mongodb://localhost:27017/jobify

# ✅ Correct
MONGO_URL=mongodb://mongo:27017/jobify
```

**Vite not accessible in browser**
Make sure your frontend `CMD` includes the `--host` flag, otherwise Vite only listens inside the container.

**Port already in use**
Stop any locally running instances of Node or MongoDB before running `docker compose up`.

**Changes not reflecting**
Run `docker compose up --build` to force a rebuild of the images.
