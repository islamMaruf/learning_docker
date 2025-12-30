# Chapter 08: Docker Compose - Orchestrating Multi-Container Applications

## Prerequisites

Before diving into Docker Compose, ensure you have:

- **Completed Chapters 6-7**: Understanding of Docker networking and volumes
- **Experience with Multi-Container Applications**: Knowledge of running multiple containers manually
- **Understanding of YAML**: Basic familiarity with YAML syntax (key-value pairs)
- **Docker Installation**: Docker Engine 20.x or higher, or Docker Desktop
- **Command Line Experience**: Comfortable using terminal and Docker commands
- **Manual Container Management Experience**: Frustration with running multiple `docker run` commands manually

### Quick Prerequisites Check

Run these commands to verify your setup:
```bash
docker --version                 # Should show Docker 20.x or higher
docker compose version           # Should show Docker Compose v2.x
docker network ls                # Should list existing networks
docker volume ls                 # Should list existing volumes
```

---

## Introduction

### The Multi-Container Problem

Imagine you're managing a web application with three containers:
1. A MySQL database container
2. A Flask backend application container
3. An Nginx reverse proxy container

Every time you need to start your application, you type commands like this:

```bash
# Create network
docker network create my-app-network

# Create volumes
docker volume create mysql-data

# Run MySQL
docker run -d \
  --name mysql-db \
  --network my-app-network \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=myapp \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  -p 3306:3306 \
  mysql:8.0

# Wait for MySQL to be ready...
sleep 30

# Run Flask backend
docker run -d \
  --name flask-backend \
  --network my-app-network \
  -e DATABASE_HOST=mysql-db \
  -e DATABASE_USER=user \
  -e DATABASE_PASSWORD=password \
  -e DATABASE_NAME=myapp \
  -p 5000:5000 \
  my-flask-app:latest

# Run Nginx
docker run -d \
  --name nginx-proxy \
  --network my-app-network \
  -v ./nginx.conf:/etc/nginx/nginx.conf \
  -p 80:80 \
  nginx:latest
```

That's **a lot of typing**! And if you make a single mistake, you have to start over. Every time you want to stop and remove everything:

```bash
docker stop mysql-db flask-backend nginx-proxy
docker rm mysql-db flask-backend nginx-proxy
docker network rm my-app-network
docker volume rm mysql-data
```

This is tedious, error-prone, and frustrating. **Docker Compose** solves this problem completely.

### What Is Docker Compose?

Docker Compose is a tool for defining and running multi-container Docker applications. With Docker Compose, you define your entire application stack—containers, networks, volumes—in a single YAML file called `docker-compose.yml`.

Then, with **one simple command**, you can:
- Start all containers: `docker compose up`
- Stop all containers: `docker compose down`
- Rebuild everything: `docker compose up --build`
- View logs: `docker compose logs`

### The Beauty of Automation

With Docker Compose, those 30+ lines of Docker commands become a single YAML file and one command:

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: myapp
    networks:
      - my-network
    volumes:
      - mysql-data:/var/lib/mysql

  flask:
    build: .
    ports:
      - "5000:5000"
    environment:
      DATABASE_HOST: mysql
    networks:
      - my-network
    depends_on:
      - mysql

networks:
  my-network:

volumes:
  mysql-data:
```

**Run it:**
```bash
docker compose up
```

Done. All containers running, networked, with volumes—in one command!

---

## Concept Overview

### Docker Compose Architecture

Docker Compose works with three main concepts:

#### 1. **Services**
- A "service" is a container in Docker Compose terminology
- Each service can be built from a Dockerfile or use an existing image
- Services can have environment variables, ports, volumes, and networks

#### 2. **Networks**
- Docker Compose automatically creates networks for your services
- All services in the same compose file can communicate by service name
- You can define custom networks for isolation

#### 3. **Volumes**
- Named volumes for persistent data
- Bind mounts for development
- Volumes are automatically created when referenced

### How Docker Compose Replaces Manual Commands

| Manual Docker Command | Docker Compose Equivalent |
|----------------------|---------------------------|
| `docker build -t app .` | `build: .` in service definition |
| `docker run -d --name app` | Service name in YAML |
| `-p 8080:80` | `ports: - "8080:80"` |
| `-e KEY=VALUE` | `environment: KEY: VALUE` |
| `-v volume:/path` | `volumes: - volume:/path` |
| `--network my-net` | `networks: - my-net` |
| `--restart always` | `restart: always` |

---

## Core Theory

### The docker-compose.yml File Structure

The Docker Compose file follows this structure:

```yaml
version: '3.8'  # Compose file format version

services:       # Define your containers here
  service1:
    # Service 1 configuration
  service2:
    # Service 2 configuration

networks:       # Define custom networks
  network1:
  network2:

volumes:        # Define named volumes
  volume1:
  volume2:
```

### Version Numbers

The `version` field specifies the Compose file format:
- **3.8**: Latest stable version (recommended)
- **3.x**: Docker Compose v2 (current standard)
- **2.x**: Legacy (deprecated)

Always use `version: '3.8'` for new projects.

### Service Configuration Options

Each service can have many configuration options:

#### Basic Options

```yaml
services:
  myapp:
    image: nginx:latest           # Use existing image
    # OR
    build: .                      # Build from Dockerfile in current directory
    # OR
    build:
      context: ./app              # Path to Dockerfile
      dockerfile: Dockerfile.prod # Specific Dockerfile name
```

#### Port Mapping

```yaml
services:
  web:
    ports:
      - "8080:80"       # host:container
      - "443:443"
```

#### Environment Variables

**Method 1: Inline**
```yaml
services:
  db:
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: myapp
```

**Method 2: From .env file**
```yaml
services:
  db:
    env_file:
      - .env
```

#### Volumes

**Named volumes:**
```yaml
services:
  db:
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

**Bind mounts:**
```yaml
services:
  web:
    volumes:
      - ./app:/app           # Mount local directory
      - ./config:/etc/config:ro  # Read-only mount
```

#### Networks

```yaml
services:
  web:
    networks:
      - frontend
      - backend

  db:
    networks:
      - backend

networks:
  frontend:
  backend:
```

### Service Dependencies and Startup Order

Use `depends_on` to control startup order:

```yaml
services:
  web:
    depends_on:
      - db
    # Won't start until 'db' starts

  db:
    image: mysql
```

**Important**: `depends_on` only waits for the container to start, **not** for it to be ready. Use healthchecks for true readiness.

### Health Checks

Health checks ensure a service is truly ready before dependent services start:

```yaml
services:
  db:
    image: mysql:8.0
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-ppassword"]
      interval: 10s
      timeout: 5s
      retries: 5

  web:
    depends_on:
      db:
        condition: service_healthy  # Wait for health check to pass
```

### Container Restart Policies

Control what happens when a container stops:

```yaml
services:
  web:
    restart: always         # Always restart
    # OR
    restart: on-failure     # Only restart on error
    # OR
    restart: unless-stopped # Restart unless manually stopped
    # OR
    restart: "no"           # Never restart (default)
```

---

## Step-by-Step Walkthrough

### Creating Your First docker-compose.yml

Let's build a simple two-tier application: Flask + MySQL.

**Step 1: Create project directory**
```bash
mkdir my-flask-app
cd my-flask-app
```

**Step 2: Create docker-compose.yml**
```bash
vim docker-compose.yml
```

**Step 3: Define the compose file**
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: devops
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - app-network
    restart: always

  flask:
    build: .
    container_name: flask-backend
    ports:
      - "5000:5000"
    environment:
      MYSQL_HOST: mysql-db
      MYSQL_USER: root
      MYSQL_PASSWORD: root
      MYSQL_DB: devops
    networks:
      - app-network
    depends_on:
      - mysql

networks:
  app-network:
    driver: bridge

volumes:
  mysql-data:
```

### Running Docker Compose

**Start all services:**
```bash
docker compose up
```

**Output:**
```
[+] Running 3/3
 ✔ Network my-flask-app_app-network    Created
 ✔ Container mysql-db                  Started
 ✔ Container flask-backend             Started
```

**Start in detached mode (background):**
```bash
docker compose up -d
```

**Build and start:**
```bash
docker compose up --build
```

**Force recreate containers:**
```bash
docker compose up --force-recreate
```

### Viewing Logs

**All services:**
```bash
docker compose logs
```

**Specific service:**
```bash
docker compose logs flask
```

**Follow logs (real-time):**
```bash
docker compose logs -f
```

**Last 50 lines:**
```bash
docker compose logs --tail=50
```

### Stopping and Removing

**Stop all services (containers remain):**
```bash
docker compose stop
```

**Stop specific service:**
```bash
docker compose stop flask
```

**Remove stopped containers:**
```bash
docker compose down
```

**Remove everything (containers, networks, volumes):**
```bash
docker compose down -v
```

### Scaling Services

Run multiple instances of a service:

```bash
docker compose up --scale web=3
```

This creates 3 instances of the `web` service.

### Restarting Services

**Restart all:**
```bash
docker compose restart
```

**Restart specific service:**
```bash
docker compose restart flask
```

### Executing Commands in Containers

**Interactive shell:**
```bash
docker compose exec mysql bash
```

**One-time command:**
```bash
docker compose exec mysql mysql -uroot -proot -e "SHOW DATABASES;"
```

### Checking Service Status

```bash
docker compose ps
```

**Output:**
```
NAME              IMAGE            STATUS         PORTS
flask-backend     my-flask-app     Up 5 minutes   0.0.0.0:5000->5000/tcp
mysql-db          mysql:8.0        Up 5 minutes   0.0.0.0:3306->3306/tcp
```

---

## Practical Examples

### Example 1: Simple Web Application with Database

**Directory structure:**
```
my-app/
├── docker-compose.yml
├── Dockerfile
├── app.py
└── requirements.txt
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  db:
    image: postgres:14
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret123
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend

  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      DATABASE_URL: postgresql://admin:secret123@db:5432/myapp
    depends_on:
      - db
    networks:
      - backend
      - frontend
    restart: on-failure

networks:
  frontend:
  backend:

volumes:
  db-data:
```

**Start:**
```bash
docker compose up -d
```

### Example 2: Development Environment with Live Reload

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  web:
    build: .
    volumes:
      - ./app:/app           # Mount source code for live reload
      - /app/node_modules    # Don't mount node_modules
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
    command: npm run dev     # Use dev server with hot reload
```

### Example 3: Three-Tier Application (Frontend, Backend, Database)

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "80:80"
    networks:
      - frontend-network
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      DATABASE_HOST: database
      DATABASE_PORT: 5432
    networks:
      - frontend-network
      - backend-network
    depends_on:
      - database

  database:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secure_password
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - backend-network

networks:
  frontend-network:
  backend-network:

volumes:
  db-data:
```

### Example 4: Complete Application with Health Checks

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  database:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: myapp
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - backend
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: always

  api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      DB_HOST: database
      DB_PORT: 3306
      DB_USER: root
      DB_PASSWORD: root
      DB_NAME: myapp
    networks:
      - backend
      - frontend
    depends_on:
      database:
        condition: service_healthy  # Wait for database health check
    restart: on-failure

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    networks:
      - frontend
    depends_on:
      - api
    restart: always

networks:
  frontend:
  backend:

volumes:
  mysql-data:
```

---

## Deep Dive

### Environment Variables and .env Files

Instead of hardcoding values in `docker-compose.yml`, use environment variables:

**.env file:**
```
MYSQL_ROOT_PASSWORD=super_secret
MYSQL_DATABASE=production_db
APP_PORT=5000
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
  
  web:
    build: .
    ports:
      - "${APP_PORT}:5000"
```

Docker Compose automatically loads `.env` files in the same directory.

### Override Files for Different Environments

Use multiple compose files for different environments:

**Base: docker-compose.yml**
```yaml
version: '3.8'

services:
  web:
    image: myapp:latest
    ports:
      - "8080:8080"
```

**Development: docker-compose.dev.yml**
```yaml
version: '3.8'

services:
  web:
    build: .
    volumes:
      - ./app:/app
    environment:
      DEBUG: "true"
```

**Production: docker-compose.prod.yml**
```yaml
version: '3.8'

services:
  web:
    environment:
      DEBUG: "false"
    restart: always
```

**Use them:**
```bash
# Development
docker compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

### Named vs Anonymous Volumes in Compose

**Named volumes** (recommended):
```yaml
volumes:
  - mysql-data:/var/lib/mysql

volumes:
  mysql-data:  # Define at bottom
```

**Anonymous volumes**:
```yaml
volumes:
  - /var/lib/mysql  # Docker creates random name
```

Always use named volumes for easier management!

### Network Modes

```yaml
services:
  web:
    network_mode: "bridge"  # Default
    # OR
    network_mode: "host"    # Share host's network
    # OR
    network_mode: "none"    # No networking
    # OR
    network_mode: "service:other-service"  # Share another service's network
```

---

## Trade-offs & Pitfalls

### Common Mistakes

#### 1. Not Using Health Checks with depends_on

**❌ Problem:**
```yaml
services:
  web:
    depends_on:
      - db  # Only waits for container start, not readiness
```

**✅ Solution:**
```yaml
services:
  db:
    healthcheck:
      test: ["CMD", "mysqladmin", "ping"]
      interval: 10s
      retries: 5

  web:
    depends_on:
      db:
        condition: service_healthy
```

#### 2. Hardcoding Secrets

**❌ Bad:**
```yaml
environment:
  DATABASE_PASSWORD: super_secret_password
```

**✅ Good:**
```yaml
environment:
  DATABASE_PASSWORD: ${DATABASE_PASSWORD}
```

Then use `.env` file or environment variables.

#### 3. Not Using .dockerignore

Without `.dockerignore`, Docker copies unnecessary files (node_modules, .git, etc.) into the image, making it huge.

**.dockerignore:**
```
node_modules
.git
.env
*.log
```

#### 4. Forgetting to Clean Up Volumes

**Pitfall:**
```bash
docker compose down  # Stops containers but keeps volumes
```

**Solution:**
```bash
docker compose down -v  # Also removes volumes
```

### Performance Considerations

#### Build Context

Minimize build context size by using `.dockerignore`:
- Reduces build time
- Reduces image size
- Avoids copying sensitive files

#### Parallel Builds

Docker Compose builds services in parallel automatically. To force sequential builds:
```bash
docker compose build --no-parallel
```

#### Caching

Docker Compose respects Docker build cache. Optimize by:
- Copying `requirements.txt` before source code
- Using multi-stage builds for smaller images

---

## Mental Models & Analogies

### The Orchestra Analogy

Think of Docker Compose as an **orchestra conductor**:
- **Services** are the musicians (violins, drums, piano)
- **docker-compose.yml** is the musical score
- **`docker compose up`** is the conductor saying "Begin!"
- All musicians (containers) play together in harmony
- The conductor ensures everyone starts at the right time

### The Recipe Analogy

Docker Compose is like a **cooking recipe**:
- **Ingredients** = Docker images
- **Instructions** = Service configurations
- **Kitchen equipment** = Networks and volumes
- **`docker compose up`** = Following the recipe to cook the meal
- End result: A complete dish (application) instead of separate ingredients

### The Building Blueprint Analogy

`docker-compose.yml` is like a **building blueprint**:
- Specifies what rooms (containers) are needed
- Shows how rooms connect (networks)
- Indicates where storage is (volumes)
- One blueprint → entire building constructed
- Tear down and rebuild easily with same blueprint

---

## Troubleshooting Guide

### Issue 1: Port Already in Use

**Symptom:**
```
Error: port is already allocated
```

**Solution:**
```bash
# Find what's using the port
sudo lsof -i :8080

# Or change the port in docker-compose.yml
ports:
  - "8081:8080"  # Use different host port
```

### Issue 2: Service Won't Start

**Symptom:**
```
ERROR: Service 'web' failed to build
```

**Diagnosis:**
```bash
# Check compose file syntax
docker compose config

# View detailed build logs
docker compose build --no-cache web
```

### Issue 3: Cannot Connect Between Services

**Symptom:**
Container A can't reach container B by name.

**Solution:**
Ensure both services are on the same network:
```yaml
services:
  service-a:
    networks:
      - my-network
  service-b:
    networks:
      - my-network

networks:
  my-network:
```

### Issue 4: Database Not Ready

**Symptom:**
Application starts before database is ready.

**Solution:**
Add health checks and wait conditions:
```yaml
services:
  db:
    healthcheck:
      test: ["CMD", "pg_isready"]
      interval: 5s
  
  app:
    depends_on:
      db:
        condition: service_healthy
```

### Issue 5: Volumes Not Persisting Data

**Symptom:**
Data disappears when containers restart.

**Diagnosis:**
Check if volumes are defined:
```bash
docker compose config | grep volumes
```

**Solution:**
Ensure volume is defined and referenced:
```yaml
services:
  db:
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:  # Must be defined here!
```

---

## FAQs

### Q1: What's the difference between `docker-compose` and `docker compose`?

**A:** 
- `docker-compose` (v1): Standalone tool, older syntax
- `docker compose` (v2): Integrated into Docker CLI, current standard

Use `docker compose` (v2) for new projects.

### Q2: Can I use Docker Compose in production?

**A:** Yes, but with limitations:
- **Good for**: Small deployments, single-host applications
- **Not ideal for**: Large-scale, multi-host deployments (use Kubernetes instead)

### Q3: How do I override a value in docker-compose.yml?

**A:**  Use environment variables or override files:
```bash
docker compose -f docker-compose.yml -f docker-compose.override.yml up
```

### Q4: Can I run multiple compose projects on the same host?

**A:** Yes! Docker Compose uses the directory name as the project name. Use different directories or specify project names:
```bash
docker compose -p myproject up
```

### Q5: How do I update a single service?

**A:**
```bash
# Rebuild and restart specific service
docker compose up -d --build web
```

### Q6: Can services share volumes?

**A:** Yes:
```yaml
services:
  service1:
    volumes:
      - shared-data:/data
  service2:
    volumes:
      - shared-data:/data

volumes:
  shared-data:
```

---

## Key Takeaways

### Essential Commands

```bash
# Start services
docker compose up
docker compose up -d  # Detached mode

# Stop services
docker compose stop
docker compose down   # Remove containers
docker compose down -v  # Also remove volumes

# View logs
docker compose logs
docker compose logs -f service-name

# Rebuild
docker compose up --build

# Execute commands
docker compose exec service-name command

# Scale services
docker compose up --scale web=3

# Check status
docker compose ps
```

### Best Practices

1. ✅ **Use health checks** for databases and services
2. ✅ **Use .env files** for secrets and configuration
3. ✅ **Use named volumes** for persistent data
4. ✅ **Define networks explicitly** for better control
5. ✅ **Use restart policies** for production containers
6. ✅ **Use .dockerignore** to minimize build context
7. ❌ **Don't hardcode secrets** in compose files
8. ❌ **Don't use `latest` tag** in production (pin versions)

---

## Practice Exercises

### Exercise 1: Basic Two-Service Application

**Objective**: Create a compose file for nginx + redis.

**Solution:**
```yaml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    networks:
      - app-network

  redis:
    image: redis:alpine
    networks:
      - app-network

networks:
  app-network:
```

Run: `docker compose up -d`

### Exercise 2: Application with Health Checks

**Objective**: Add health checks to ensure proper startup order.

**Solution:**
```yaml
version: '3.8'

services:
  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secret
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      retries: 5

  app:
    image: my-app
    depends_on:
      db:
        condition: service_healthy
```

---

## Summary

Docker Compose transforms multi-container management from a tedious manual process into a simple, declarative configuration. With a single YAML file and one command, you can start, stop, and manage complex applications.

Key principles:
- **One file** defines everything (services, networks, volumes)
- **One command** to control it all (`docker compose up/down`)
- **Declarative** configuration (describe what you want, not how)
- **Reproducible** deployments (same file = same result)

In the next chapter, we'll explore advanced Docker topics like Docker Registry, Multi-stage Builds, and preparing for production deployments!
