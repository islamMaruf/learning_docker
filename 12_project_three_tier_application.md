# Chapter 12: Live Project - Building a Three-Tier Application with Docker

## Prerequisites

Before starting this project, ensure you have:

**Required Knowledge:**
- Docker fundamentals (Chapters 1-5)
- Docker Networking (Chapter 6)
- Docker Volumes (Chapter 7)
- Docker Compose (Chapter 8)
- Multi-stage builds (Chapter 10)

**Tools Installed:**
- Docker Engine (20.10+)
- Docker Compose (v2.0+)
- Git
- Text editor (VS Code, Vim, etc.)
- Web browser for testing

**Skills You'll Apply:**
- Building multi-container applications
- Container networking and communication
- Database integration and persistence
- Environment variable configuration
- Real-world troubleshooting

This chapter walks through building a complete three-tier application from scratch, including all the mistakes and troubleshooting you'll encounter in real projects.

---

## Introduction

Theory is great, but nothing beats building a real application. In this chapter, we'll construct a production-ready three-tier web application that includes:

- **Frontend**: Nginx web server serving static files and reverse proxying
- **Backend**: Application server (Django/Flask for Python or Spring Boot for Java)
- **Database**: MySQL for data persistence

### What Makes This a "Three-Tier" Application?

**Three-tier architecture** separates applications into three logical layers:

```
┌─────────────────────────────────────┐
│     Presentation Tier (Frontend)     │
│   - User Interface                   │
│   - Nginx serving static files       │
│   - Handles user interactions        │
└──────────────┬──────────────────────┘
               │ HTTP Requests
               ▼
┌─────────────────────────────────────┐
│    Application Tier (Backend)       │
│   - Business Logic                   │
│   - Django/Spring Boot API           │
│   - Data processing                  │
└──────────────┬──────────────────────┘
               │ Database Queries
               ▼
┌─────────────────────────────────────┐
│      Data Tier (Database)           │
│   - MySQL database                   │
│   - Data storage & retrieval         │
│   - Persistent data                  │
└─────────────────────────────────────┘
```

**Benefits of Three-Tier Architecture:**
- **Separation of Concerns**: Each tier has a specific responsibility
- **Scalability**: Scale tiers independently based on load
- **Maintainability**: Update one tier without affecting others
- **Security**: Database hidden behind application layer
- **Flexibility**: Replace technologies in any tier independently

### The Real-World Learning Experience

This chapter is different from typical tutorials. We'll:
- **Make mistakes** (on purpose) to learn troubleshooting
- **Encounter real errors** you'll face in production
- **Debug systematically** like experienced developers
- **Apply best practices** learned from previous chapters
- **Build incrementally** to understand each component

### Project: Notes Application

We'll build a **Notes Application** where users can:
- Create notes with title and description
- View all notes with timestamps
- Store data persistently in MySQL
- Access through a clean web interface

**Technology Stack:**
- **Frontend**: HTML templates + Nginx
- **Backend**: Django (Python) or Spring Boot (Java)
- **Database**: MySQL 8.0
- **Orchestration**: Docker Compose

---

## Concept Overview

### Application Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Docker Compose                      │
│                                                       │
│  ┌──────────────┐      ┌──────────────┐            │
│  │   nginx      │      │  django_app  │            │
│  │  Container   │◄────▶│  Container   │            │
│  │              │      │              │            │
│  │  Port: 80    │      │  Port: 8000  │            │
│  └──────────────┘      └──────┬───────┘            │
│                               │                      │
│                               │ DB Connection        │
│                               ▼                      │
│                        ┌──────────────┐             │
│                        │  mysql_db    │             │
│                        │  Container   │             │
│                        │              │             │
│                        │  Port: 3306  │             │
│                        └──────────────┘             │
│                                                       │
│  ┌─────────────────────────────────────────────┐   │
│  │         Custom Bridge Network                │   │
│  │         notes_app_network                    │   │
│  └─────────────────────────────────────────────┘   │
│                                                       │
│  ┌─────────────────────────────────────────────┐   │
│  │         Named Volume                         │   │
│  │         mysql_data → /var/lib/mysql          │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### Request Flow

```
1. User → http://localhost
2. Nginx (Port 80) receives request
3. Nginx proxies to Django (Port 8000)
4. Django processes business logic
5. Django queries MySQL (Port 3306)
6. MySQL returns data
7. Django renders HTML template
8. Nginx sends response to user
```

### Container Communication

**Why Containers Need a Custom Network:**
```
Default Bridge Network:
- Containers communicate by IP only
- IPs change when containers restart
- Hard to maintain configurations

Custom Bridge Network:
- Containers use service names (DNS)
- "mysql_db" always resolves correctly
- Automatic service discovery
- Better isolation
```

### Data Persistence Strategy

**Without Volumes:**
```
Container Created → Data Written → Container Deleted → Data Lost ❌
```

**With Volumes:**
```
Container Created → Data Written → Container Deleted → Data Persists ✓
                      ↓
                  Volume (mysql_data)
                      ↓
New Container Created → Data Available ✓
```

---

## Core Theory

### Django Application Structure

**Django** is a Python web framework following the Model-View-Template (MVT) pattern:

```
notes_app/
├── manage.py                 # Command-line utility
├── requirements.txt          # Python dependencies
├── Dockerfile               # Container image definition
├── notes/                   # Project directory
│   ├── __init__.py
│   ├── settings.py          # Configuration
│   ├── urls.py              # URL routing
│   └── wsgi.py              # WSGI application
└── app/                     # Application directory
    ├── models.py            # Database models
    ├── views.py             # Business logic
    ├── urls.py              # App URLs
    └── templates/           # HTML templates
        └── index.html
```

**Key Files:**

**models.py** (Database Schema):
```python
from django.db import models

class Note(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
```

**views.py** (Business Logic):
```python
from django.shortcuts import render, redirect
from .models import Note

def index(request):
    if request.method == 'POST':
        title = request.POST.get('title')
        description = request.POST.get('description')
        Note.objects.create(title=title, description=description)
        return redirect('index')
    
    notes = Note.objects.all()
    return render(request, 'index.html', {'notes': notes})
```

### MySQL Database Configuration

**Connection Parameters:**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.environ.get('DB_NAME', 'notesdb'),
        'USER': os.environ.get('DB_USER', 'root'),
        'PASSWORD': os.environ.get('DB_PASSWORD', 'root'),
        'HOST': os.environ.get('DB_HOST', 'mysql_db'),  # Container name
        'PORT': os.environ.get('DB_PORT', '3306'),
    }
}
```

**Why Environment Variables?**
- **Security**: No hardcoded credentials in code
- **Flexibility**: Different configs for dev/staging/prod
- **Docker-friendly**: Easy to inject via docker-compose

### Docker Compose Service Dependencies

**depends_on** ensures startup order:
```yaml
services:
  mysql_db:
    # Starts first
  
  django_app:
    depends_on:
      - mysql_db  # Waits for mysql_db to start
  
  nginx:
    depends_on:
      - django_app  # Waits for django_app to start
```

**Important**: `depends_on` waits for container to start, **not** for service to be ready. This is why we need healthchecks.

### Health Checks for Service Readiness

```yaml
mysql_db:
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot"]
    interval: 10s
    timeout: 5s
    retries: 5
```

**How it works:**
```
Container Starts
     ↓
Health check runs every 10s
     ↓
If successful → Status: healthy
If fails → Retry (up to 5 times)
     ↓
Other services wait for "healthy" status
```

### Nginx Reverse Proxy Configuration

**default.conf:**
```nginx
upstream django_app {
    server django_app:8000;  # Backend container
}

server {
    listen 80;
    server_name localhost;
    
    location / {
        proxy_pass http://django_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    location /static/ {
        alias /app/static/;
    }
}
```

**Reverse Proxy Benefits:**
- **Load Balancing**: Distribute requests across multiple backends
- **SSL Termination**: Handle HTTPS at proxy level
- **Caching**: Cache responses for better performance
- **Security**: Hide backend server details
- **Static Files**: Serve static content efficiently

---

## Step-by-Step Walkthrough

### Step 1: Project Setup

**Create project structure:**
```bash
mkdir notes-app
cd notes-app
mkdir nginx
```

### Step 2: Build the Django Application

**requirements.txt:**
```txt
Django==4.2.0
mysqlclient==2.1.1
gunicorn==20.1.0
```

**settings.py (Database Configuration):**
```python
import os

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.environ.get('DB_NAME', 'notesdb'),
        'USER': os.environ.get('DB_USER', 'root'),
        'PASSWORD': os.environ.get('DB_PASSWORD', 'root'),
        'HOST': os.environ.get('DB_HOST', 'localhost'),
        'PORT': os.environ.get('DB_PORT', '3306'),
    }
}

ALLOWED_HOSTS = ['*']  # For development; restrict in production
```

**models.py:**
```python
from django.db import models

class Note(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
    
    def __str__(self):
        return self.title
```

**views.py:**
```python
from django.shortcuts import render, redirect
from .models import Note

def index(request):
    if request.method == 'POST':
        title = request.POST.get('title')
        description = request.POST.get('description')
        if title and description:
            Note.objects.create(title=title, description=description)
        return redirect('index')
    
    notes = Note.objects.all()
    return render(request, 'index.html', {'notes': notes})
```

**templates/index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Notes App</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
        }
        .note-form {
            background: #f4f4f4;
            padding: 20px;
            margin-bottom: 20px;
            border-radius: 5px;
        }
        .note {
            background: white;
            padding: 15px;
            margin-bottom: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
        }
        input, textarea {
            width: 100%;
            padding: 10px;
            margin: 5px 0;
        }
        button {
            background: #007bff;
            color: white;
            padding: 10px 20px;
            border: none;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>📝 Notes Application</h1>
    
    <div class="note-form">
        <h2>Create New Note</h2>
        <form method="POST">
            {% csrf_token %}
            <input type="text" name="title" placeholder="Title" required>
            <textarea name="description" placeholder="Description" rows="4" required></textarea>
            <button type="submit">Add Note</button>
        </form>
    </div>
    
    <h2>Your Notes</h2>
    {% for note in notes %}
    <div class="note">
        <h3>{{ note.title }}</h3>
        <p>{{ note.description }}</p>
        <small>{{ note.created_at|date:"F d, Y H:i" }}</small>
    </div>
    {% empty %}
    <p>No notes yet. Create your first note above!</p>
    {% endfor %}
</body>
</html>
```

### Step 3: Create the Dockerfile

**Dockerfile:**
```dockerfile
FROM python:3.9-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1

# Set work directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    default-libmysqlclient-dev \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy project files
COPY . .

# Expose port
EXPOSE 8000

# Run migrations and start server
CMD python manage.py migrate && \
    python manage.py runserver 0.0.0.0:8000
```

### Step 4: Configure Nginx

**nginx/default.conf:**
```nginx
upstream django_backend {
    server django_app:8000;
}

server {
    listen 80;
    server_name localhost;
    
    location / {
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /static/ {
        alias /app/static/;
    }
}
```

**nginx/Dockerfile:**
```dockerfile
FROM nginx:alpine

# Remove default config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom config
COPY default.conf /etc/nginx/conf.d/

# Expose port
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Step 5: Create Docker Compose File

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  # MySQL Database
  mysql_db:
    image: mysql:8.0
    container_name: db_container
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: notesdb
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - notes_app_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # Django Application
  django_app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: django_container
    environment:
      DB_HOST: mysql_db
      DB_NAME: notesdb
      DB_USER: root
      DB_PASSWORD: root
      DB_PORT: 3306
    depends_on:
      mysql_db:
        condition: service_healthy
    networks:
      - notes_app_network
    restart: unless-stopped

  # Nginx Web Server
  nginx:
    build:
      context: ./nginx
      dockerfile: Dockerfile
    container_name: nginx_container
    ports:
      - "80:80"
    depends_on:
      - django_app
    networks:
      - notes_app_network
    restart: unless-stopped

# Networks
networks:
  notes_app_network:
    driver: bridge

# Volumes
volumes:
  mysql_data:
    driver: local
```

### Step 6: Build and Run

```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# Check status
docker-compose ps

# View logs
docker-compose logs -f

# Access application
open http://localhost
```

---

## Practical Examples

### Example 1: Testing Database Connection

```bash
# Execute into Django container
docker exec -it django_container bash

# Inside container, test database connection
python manage.py dbshell

# You should see MySQL prompt
mysql>
```

**If connection fails:**
```bash
# Check environment variables
docker exec django_container env | grep DB

# Test MySQL connectivity
docker exec django_container ping mysql_db

# Check MySQL is running
docker exec db_container mysqladmin -uroot -proot ping
```

### Example 2: Running Database Migrations

```bash
# Create migrations
docker exec django_container python manage.py makemigrations

# Apply migrations
docker exec django_container python manage.py migrate

# Verify tables created
docker exec db_container mysql -uroot -proot notesdb -e "SHOW TABLES;"
```

### Example 3: Creating a Superuser

```bash
# Create Django admin user
docker exec -it django_container python manage.py createsuperuser

# Access admin panel
open http://localhost/admin
```

### Example 4: Viewing Application Logs

```bash
# All services
docker-compose logs

# Specific service
docker-compose logs django_app

# Follow logs (real-time)
docker-compose logs -f django_app

# Last 50 lines
docker-compose logs --tail=50 django_app
```

### Example 5: Scaling the Application

```bash
# Scale Django application to 3 instances
docker-compose up -d --scale django_app=3

# Nginx will load balance between them automatically
docker-compose ps
```

### Example 6: Backup Database

```bash
# Backup database to file
docker exec db_container mysqldump -uroot -proot notesdb > backup.sql

# Restore from backup
docker exec -i db_container mysql -uroot -proot notesdb < backup.sql
```

---

## Deep Dive

### Real-World Troubleshooting Session

Let's walk through a **real troubleshooting session** with actual errors you'll encounter:

#### Problem 1: Django Container Exits Immediately

**Symptoms:**
```bash
docker-compose ps
# django_container   Exit 1
```

**Check logs:**
```bash
docker-compose logs django_app
# django.db.utils.OperationalError: (2002, "Can't connect to MySQL server on 'mysql_db'")
```

**Root Cause:** Django tries to connect to MySQL before MySQL is ready.

**Solution:** Add healthcheck dependency in docker-compose.yml:
```yaml
django_app:
  depends_on:
    mysql_db:
      condition: service_healthy  # Wait for healthy status
```

#### Problem 2: Unknown Server Host 'mysql_db'

**Symptoms:**
```bash
django.db.utils.OperationalError: (2005, "Unknown MySQL server host 'mysql_db'")
```

**Root Cause:** Containers not on the same network, or network misconfigured.

**Debug steps:**
```bash
# Check which network containers are on
docker inspect django_container | grep NetworkMode
docker inspect db_container | grep NetworkMode

# Check if containers can ping each other
docker exec django_container ping mysql_db
# ping: unknown host
```

**Solution:** Ensure all services use the same custom network:
```yaml
services:
  mysql_db:
    networks:
      - notes_app_network
  
  django_app:
    networks:
      - notes_app_network  # Must match!
```

#### Problem 3: MySQL Container Keeps Restarting

**Symptoms:**
```bash
docker-compose ps
# db_container   Restarting
```

**Check logs:**
```bash
docker-compose logs mysql_db
# [ERROR] Can't start server: Bind on TCP/IP port: Address already in use
```

**Root Cause:** Port 3306 already in use on host.

**Debug:**
```bash
# Check what's using port 3306
sudo lsof -i :3306
# or
sudo netstat -tlnp | grep 3306
```

**Solution Options:**

**Option 1:** Stop local MySQL:
```bash
sudo systemctl stop mysql
```

**Option 2:** Change MySQL port in docker-compose:
```yaml
mysql_db:
  ports:
    - "3307:3306"  # Map to different host port
```

**Option 3:** Don't expose MySQL port (recommended for development):
```yaml
mysql_db:
  # Remove ports section entirely
  # Containers can still communicate via network
```

#### Problem 4: Permission Denied on Volume

**Symptoms:**
```bash
docker-compose logs mysql_db
# [ERROR] Can't create/write to file '/var/lib/mysql/...' (Errcode: 13 - Permission denied)
```

**Root Cause:** Volume directory created with wrong permissions.

**Solution:**
```bash
# Remove volume
docker-compose down -v

# Recreate with proper permissions
docker-compose up -d
```

#### Problem 5: Environment Variables Not Working

**Symptoms:**
Django still tries to connect to 'localhost' instead of 'mysql_db'.

**Debug:**
```bash
# Check environment variables in container
docker exec django_container env | grep DB_HOST
# Nothing appears!
```

**Root Cause:** Environment variables not properly passed in docker-compose.

**Solution:** Verify environment section in docker-compose.yml:
```yaml
django_app:
  environment:
    DB_HOST: mysql_db  # Correct
    # Not: DB_HOST=mysql_db (shell syntax)
```

#### Problem 6: Static Files Not Loading

**Symptoms:**
HTML loads but CSS/images return 404.

**Debug:**
```bash
# Check Nginx logs
docker-compose logs nginx
# "GET /static/style.css" 404

# Check if static files exist
docker exec nginx_container ls /app/static/
# ls: cannot access '/app/static/': No such file or directory
```

**Root Cause:** Static files not copied to Nginx container.

**Solution:** Mount static files as volume:
```yaml
nginx:
  volumes:
    - ./static:/app/static:ro  # Read-only mount
```

#### Problem 7: CSRF Token Verification Failed

**Symptoms:**
Submitting form returns 403 Forbidden error.

**Debug:**
Check Django logs:
```bash
docker-compose logs django_app
# Forbidden (CSRF token missing or incorrect)
```

**Root Cause:** Django's CSRF protection requires proper configuration.

**Solution:** Ensure template includes CSRF token:
```html
<form method="POST">
    {% csrf_token %}  <!-- Required! -->
    <!-- form fields -->
</form>
```

And settings.py has correct configuration:
```python
CSRF_TRUSTED_ORIGINS = ['http://localhost', 'http://127.0.0.1']
```

### Database Connection String Anatomy

**MySQL Connection String:**
```
mysql://user:password@host:port/database

Example:
mysql://root:root@mysql_db:3306/notesdb
```

**Django Configuration:**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',  # Database adapter
        'NAME': 'notesdb',      # Database name
        'USER': 'root',         # Username
        'PASSWORD': 'root',     # Password
        'HOST': 'mysql_db',     # Container name (DNS)
        'PORT': '3306',         # MySQL port
    }
}
```

**Common Connection Issues:**

**Wrong Host:**
```python
'HOST': 'localhost'  # ❌ Refers to container's localhost
'HOST': 'mysql_db'   # ✓ Correct service name
```

**Wrong Port:**
```python
'PORT': '3307'  # ❌ Unless you changed it
'PORT': '3306'  # ✓ Default MySQL port
```

### Container Startup Sequence

**Understanding Container Dependencies:**

```
Step 1: MySQL Container Starts
  └─> Initializes database
  └─> Runs healthcheck
  └─> Status: healthy

Step 2: Django Container Starts
  └─> Waits for MySQL to be healthy
  └─> Connects to MySQL
  └─> Runs migrations
  └─> Starts Django server

Step 3: Nginx Container Starts
  └─> Waits for Django to start
  └─> Configures reverse proxy
  └─> Listens on port 80
```

**Why This Order Matters:**
- Django needs MySQL to run migrations
- Nginx needs Django to proxy requests
- Breaking this order causes startup failures

### Volume Data Persistence

**Test Data Persistence:**
```bash
# Create a note via web interface

# Stop containers
docker-compose down

# Start again
docker-compose up -d

# Note still exists! ✓
```

**Where is data stored?**
```bash
# Find volume location
docker volume inspect notes-app_mysql_data

# Output shows:
# "Mountpoint": "/var/lib/docker/volumes/notes-app_mysql_data/_data"
```

**Delete volume (careful!):**
```bash
# This will delete all database data
docker-compose down -v
```

---

## Trade-offs & Pitfalls

### Common Mistakes

**1. Forgetting Network Configuration**

**Wrong:**
```yaml
services:
  mysql_db:
    image: mysql:8.0
  django_app:
    image: my-django-app
    # No network specified
```

**Correct:**
```yaml
services:
  mysql_db:
    networks:
      - app_network
  django_app:
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

**2. Using depends_on Without Health Checks**

**Problematic:**
```yaml
django_app:
  depends_on:
    - mysql_db  # Just waits for container start, not readiness
```

**Better:**
```yaml
django_app:
  depends_on:
    mysql_db:
      condition: service_healthy  # Waits until healthy
```

**3. Hardcoding Credentials**

**Bad:**
```python
DATABASES = {
    'default': {
        'PASSWORD': 'root',  # Hardcoded!
    }
}
```

**Good:**
```python
DATABASES = {
    'default': {
        'PASSWORD': os.environ.get('DB_PASSWORD'),  # From environment
    }
}
```

**4. Not Using .dockerignore**

**Create .dockerignore:**
```
__pycache__/
*.pyc
*.pyo
.git/
.env
venv/
.vscode/
*.sqlite3
```

**Benefits:**
- Faster builds
- Smaller images
- No sensitive files in images

**5. Running as Root**

**Insecure:**
```dockerfile
# Runs as root by default
USER root
```

**Secure:**
```dockerfile
RUN addgroup --system django && adduser --system --group django
USER django
```

### Performance Considerations

**Database Connection Pooling:**

Django default settings create a new database connection for each request, which is inefficient.

**Optimize:**
```python
DATABASES = {
    'default': {
        # ... other settings ...
        'CONN_MAX_AGE': 600,  # Connection pool timeout (seconds)
        'OPTIONS': {
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
        }
    }
}
```

**Container Resource Limits:**

Without limits, one container can starve others:

```yaml
django_app:
  deploy:
    resources:
      limits:
        cpus: '1.0'
        memory: 512M
      reservations:
        cpus: '0.5'
        memory: 256M
```

**Static File Serving:**

Serving static files through Django is slow. Let Nginx handle them:

```nginx
location /static/ {
    alias /app/static/;
    expires 30d;  # Cache for 30 days
}
```

### Security Best Practices

**1. Don't Expose MySQL Port to Host**

**Insecure:**
```yaml
mysql_db:
  ports:
    - "3306:3306"  # Exposed to outside world!
```

**Secure:**
```yaml
mysql_db:
  # No ports section
  # Only accessible via Docker network
```

**2. Use Secrets for Passwords**

**Better approach with Docker Secrets:**
```yaml
services:
  mysql_db:
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

**3. Set Allowed Hosts**

```python
# Django settings.py
ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'yourdomain.com']
# Not: ALLOWED_HOSTS = ['*']  # Dangerous in production!
```

**4. Use Environment-Specific Settings**

```python
import os

DEBUG = os.environ.get('DEBUG', 'False') == 'True'

if DEBUG:
    ALLOWED_HOSTS = ['*']
else:
    ALLOWED_HOSTS = ['yourdomain.com']
```

---

## Mental Models & Analogies

### Three-Tier as a Restaurant

**Presentation Tier (Frontend/Nginx)** = Restaurant Front
- Customer-facing area
- Takes orders (requests)
- Serves food (responses)
- Clean, pleasant interface

**Application Tier (Backend/Django)** = Kitchen
- Hidden from customers
- Processes orders (business logic)
- Prepares food (data processing)
- Communicates with storage

**Data Tier (Database/MySQL)** = Storage Room
- Stores ingredients (data)
- Not customer-accessible
- Organized and persistent
- Accessed only by kitchen staff

### Docker Compose as an Orchestra

**docker-compose.yml** = Musical Score
- Defines all instruments (services)
- Sets timing (depends_on)
- Specifies harmony (networks)

**docker-compose up** = Conductor's Baton
- Starts all musicians simultaneously
- Ensures proper coordination
- Maintains synchronization

### Networks as Neighborhoods

**Default Bridge** = Random streets
- Containers are houses with addresses (IPs)
- Must remember house numbers
- Addresses change when houses rebuilt

**Custom Network** = Named neighborhood
- Houses have street names (service names)
- "Visit mysql_db on Main Street"
- Names stay constant, easy to remember

### Volumes as Safe Deposit Boxes

**Without Volumes:**
- Write notes in notebook (container)
- Lose notebook = lose notes
- Every new notebook starts empty

**With Volumes:**
- Write notes in safe deposit box (volume)
- Lose key (delete container) = notes still safe
- New key (new container) = access same box

---

## Troubleshooting Guide

### Diagnostic Commands

**Check container status:**
```bash
docker-compose ps
# Should show all services as "Up"
```

**View logs for all services:**
```bash
docker-compose logs
```

**View logs for specific service:**
```bash
docker-compose logs django_app
docker-compose logs mysql_db
docker-compose logs nginx
```

**Follow logs in real-time:**
```bash
docker-compose logs -f django_app
```

**Execute commands in container:**
```bash
docker exec -it django_container bash
docker exec -it db_container mysql -uroot -proot
```

**Inspect container details:**
```bash
docker inspect django_container
docker inspect db_container
```

**Check networks:**
```bash
docker network ls
docker network inspect notes-app_notes_app_network
```

**Check volumes:**
```bash
docker volume ls
docker volume inspect notes-app_mysql_data
```

### Error Resolution Matrix

| Error | Symptom | Solution |
|-------|---------|----------|
| **Can't connect to MySQL** | Django crashes on startup | Add healthcheck, use proper host name |
| **Unknown host** | DNS resolution fails | Check network configuration |
| **Port already in use** | Container won't start | Stop conflicting service or change port |
| **Permission denied** | Volume mount fails | Remove volume and recreate |
| **CSRF token missing** | Form submission fails | Add {% csrf_token %} in template |
| **Static files 404** | CSS/JS not loading | Configure Nginx static location |
| **Container exits immediately** | No logs, instant exit | Check CMD in Dockerfile |
| **Database not found** | MySQL error on connect | Ensure MYSQL_DATABASE matches DB_NAME |

### Clean Slate Recovery

When everything is broken:

```bash
# Stop all containers
docker-compose down

# Remove volumes (deletes data!)
docker-compose down -v

# Remove images
docker-compose down --rmi all

# Rebuild from scratch
docker-compose build --no-cache
docker-compose up -d
```

---

## FAQs

**Q: Why use Docker Compose instead of running containers individually?**
A: Docker Compose manages multi-container applications as a single unit. It handles:
- Network creation automatically
- Service dependencies
- Volume management
- Environment variables
- One command to start/stop everything

**Q: Can I use PostgreSQL instead of MySQL?**
A: Yes! Just change:
```yaml
mysql_db:
  image: postgres:14
  environment:
    POSTGRES_PASSWORD: root
    POSTGRES_DB: notesdb
```

And update Django settings:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        # ... rest of config
    }
}
```

**Q: How do I add more backend instances for load balancing?**
```bash
docker-compose up -d --scale django_app=3
```

Nginx will automatically load balance between them.

**Q: Should I commit docker-compose.yml to Git?**
A: Yes, commit docker-compose.yml. Don't commit:
- .env files (secrets)
- Data volumes
- Built images

**Q: How do I run management commands?**
```bash
# Migrations
docker exec django_container python manage.py migrate

# Create superuser
docker exec -it django_container python manage.py createsuperuser

# Collect static files
docker exec django_container python manage.py collectstatic
```

**Q: Why is my database data gone after restart?**
Either:
1. Used `docker-compose down -v` (deletes volumes)
2. Volume not properly configured
3. Wrong volume mount path

**Q: Can I access MySQL from my host machine?**
Yes, expose the port:
```yaml
mysql_db:
  ports:
    - "3306:3306"
```

Then connect: `mysql -h127.0.0.1 -P3306 -uroot -proot`

**Q: How do I backup the database?**
```bash
# Backup
docker exec db_container mysqldump -uroot -proot notesdb > backup.sql

# Restore
docker exec -i db_container mysql -uroot -proot notesdb < backup.sql
```

**Q: What if I want to use a different Python version?**
Change the base image in Dockerfile:
```dockerfile
FROM python:3.10-slim  # or 3.11, 3.12, etc.
```

**Q: Can I run this on Windows/Mac?**
Yes! Docker Compose works identically on Windows, Mac, and Linux.

---

## Key Takeaways

1. **Three-tier architecture separates concerns**
   - Frontend handles presentation
   - Backend handles business logic
   - Database handles data persistence

2. **Docker Compose simplifies multi-container management**
   - Single configuration file
   - Automatic network creation
   - Service dependency management
   - One command deployment

3. **Custom networks enable service discovery**
   - Use service names instead of IPs
   - `mysql_db` resolves to correct container
   - Automatic DNS resolution

4. **Health checks ensure proper startup order**
   - Don't just wait for container start
   - Wait for service to be ready
   - Prevents connection failures

5. **Environment variables provide flexibility**
   - No hardcoded credentials
   - Easy configuration changes
   - Different settings per environment

6. **Volumes persist data across container lifecycles**
   - Database data survives container deletion
   - Named volumes are preferred
   - Data stored outside container

7. **Troubleshooting is a critical skill**
   - Check logs first
   - Verify network connectivity
   - Test database connections
   - Systematic debugging approach

8. **Security matters from the start**
   - Don't expose unnecessary ports
   - Use environment variables for secrets
   - Run as non-root user
   - Restrict allowed hosts

9. **Real projects involve troubleshooting**
   - Errors are learning opportunities
   - Documentation helps but isn't perfect
   - Systematic debugging is key
   - Community support is valuable

10. **This pattern scales to production**
    - Add load balancers
    - Multiple backend instances
    - Read replicas for database
    - Caching layers
    - Monitoring and logging

---

## Practice Exercises

### Exercise 1: Add a Delete Feature

**Task:** Add functionality to delete notes.

**Requirements:**
- Add delete button to each note
- Create Django view to handle deletion
- Use POST request for deletion
- Redirect to index after deletion

**Hint:**
```python
def delete_note(request, note_id):
    note = Note.objects.get(id=note_id)
    note.delete()
    return redirect('index')
```

### Exercise 2: Add User Authentication

**Task:** Implement user registration and login.

**Requirements:**
- Users must log in to create notes
- Each note is associated with a user
- Users only see their own notes

**Hint:** Use Django's built-in authentication:
```python
from django.contrib.auth.decorators import login_required

@login_required
def index(request):
    notes = Note.objects.filter(user=request.user)
    # ...
```

### Exercise 3: Implement Pagination

**Task:** Show 10 notes per page with navigation.

**Requirements:**
- Maximum 10 notes per page
- Previous/Next buttons
- Page numbers

**Hint:**
```python
from django.core.paginator import Paginator

def index(request):
    notes = Note.objects.all()
    paginator = Paginator(notes, 10)
    page = request.GET.get('page')
    notes = paginator.get_page(page)
```

### Exercise 4: Add API Endpoints

**Task:** Create REST API for notes management.

**Requirements:**
- GET /api/notes - List all notes
- POST /api/notes - Create note
- DELETE /api/notes/<id> - Delete note
- Return JSON responses

### Exercise 5: Implement Search

**Task:** Add search functionality to find notes.

**Requirements:**
- Search by title or description
- Real-time search (no page reload)
- Highlight search terms

### Exercise 6: Add Redis Caching

**Task:** Add Redis to cache frequently accessed data.

**Requirements:**
- Add Redis service to docker-compose.yml
- Cache notes list
- Set cache expiration
- Clear cache on new note

**Hint:**
```yaml
redis:
  image: redis:alpine
  networks:
    - notes_app_network
```

### Exercise 7: Multi-Stage Build

**Task:** Optimize Django Dockerfile with multi-stage build.

**Requirements:**
- Build stage: Install dependencies
- Runtime stage: Copy only necessary files
- Reduce final image size by 50%+

### Exercise 8: Add Environment Profiles

**Task:** Support dev/staging/prod environments.

**Requirements:**
- docker-compose.dev.yml for development
- docker-compose.prod.yml for production
- Different settings for each environment

**Usage:**
```bash
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
```

---

## Next Steps

After completing this project, you're ready for:

1. **Production Deployment** (Chapter 13)
   - Deploy to cloud (AWS, GCP, Azure)
   - Configure domain names
   - Set up SSL certificates
   - Implement CI/CD pipelines

2. **Advanced Monitoring**
   - Add Prometheus for metrics
   - Set up Grafana dashboards
   - Implement alerting
   - Log aggregation with ELK stack

3. **Container Orchestration**
   - Deploy to Kubernetes (Chapter 11)
   - Auto-scaling based on metrics
   - Zero-downtime deployments
   - Multi-region deployment

4. **Security Hardening**
   - Implement Docker secrets
   - Scan images for vulnerabilities
   - Set up WAF (Web Application Firewall)
   - Regular security audits

5. **Performance Optimization**
   - Add Redis for session storage
   - Implement CDN for static files
   - Database query optimization
   - Implement caching strategies

---

**Congratulations!** You've built a complete three-tier application with Docker and experienced real-world troubleshooting. You now have the skills to build, deploy, and debug production-ready containerized applications!
