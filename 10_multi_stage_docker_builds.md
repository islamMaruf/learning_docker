# Chapter 10: Multi-stage Docker Builds - Optimizing Image Size

## Prerequisites

Before diving into multi-stage Docker builds, ensure you have:

- **Completed Chapter 04**: Understanding of Docker images and layers
- **Completed Chapter 05**: Experience writing Dockerfiles
- **Docker Engine 17.05+**: Multi-stage builds require Docker 17.05 or higher
- **Understanding of Build Process**: Knowledge of compilation, dependencies, and artifacts
- **Large Image Experience**: Having built images >500MB helps appreciate optimization
- **Basic Programming Knowledge**: Examples use Python, Node.js, Java

### Quick Prerequisites Check

```bash
docker --version              # Should show 17.05 or higher
docker images                 # Check your current image sizes
docker history nginx          # See how layers contribute to size
```

Understanding image layers:
```bash
# Build a simple image and check its size
docker build -t test-app .
docker images test-app
```

---

## Introduction

### The Image Size Problem

Imagine you've built a containerized application. When you check the image size:

```bash
docker images my-app
```

**Output:**
```
REPOSITORY    TAG       IMAGE ID       SIZE
my-app        latest    abc123def456   1.2GB
```

**1.2 GB?!** For a simple application? That's like downloading a full HD movie just to run your app!

**Problems with large images:**
- **Slow deployment**: Takes minutes to push/pull from registry
- **Wasted storage**: Each environment (dev, staging, prod) stores the full 1.2GB
- **Security risks**: More code = more vulnerabilities
- **Slow CI/CD**: Build pipelines take longer
- **Higher costs**: Cloud storage and bandwidth fees add up

But why is your image so large?

### What Makes Docker Images Large?

When you write a typical Dockerfile:

```dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt    # Installs build tools, compilers
COPY . .
CMD ["python", "app.py"]
```

**This image contains:**
- ✅ Your application code (maybe 10MB)
- ❌ Build tools (gcc, make) - 200MB
- ❌ Package manager caches - 100MB
- ❌ Development libraries - 300MB
- ❌ Unused dependencies - 150MB
- ❌ Temporary files - 50MB

**Total: 810MB** — but you only need 10MB for production!

### The Solution: Multi-stage Builds

**Multi-stage builds** let you:
1. **Build stage**: Use a full environment with all build tools
2. **Copy only artifacts**: Transfer only the compiled app to a clean image
3. **Runtime stage**: Use a minimal base image with just runtime dependencies

**Result**: Image size reduced from 1.2GB to 50MB (95% reduction!)

### Real-World Analogy

Think of multi-stage builds like **building a house**:

**Single-stage (traditional way)**:
- You bring construction equipment (cement mixers, cranes, tools)
- You build the house
- **You leave all the equipment inside the house!**
- Result: House is cluttered with construction tools

**Multi-stage (optimized way)**:
- **Stage 1 (Build)**: Bring all construction equipment, build the house
- **Stage 2 (Final)**: Take only the finished house, leave equipment behind
- Result: Clean house with only furniture and essentials

In Docker terms:
- **Build stage**: Install compilers, build tools, compile code
- **Final stage**: Copy only the compiled binary/app
- Result: Lean production-ready image

---

## Concept Overview

### How Multi-stage Builds Work

A multi-stage Dockerfile has multiple `FROM` statements, each starting a new stage:

```dockerfile
# Stage 1: Build stage
FROM python:3.9 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt
COPY . .

# Stage 2: Production stage
FROM python:3.9-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY --from=builder /app .
CMD ["python", "app.py"]
```

**Key concepts:**

#### 1. **Multiple FROM Statements**
Each `FROM` creates a new stage, discarding previous layers:
```dockerfile
FROM node:16 AS build     # Stage 1: Build environment
FROM nginx:alpine         # Stage 2: Production (starts fresh)
```

#### 2. **Named Stages**
Use `AS name` to reference stages:
```dockerfile
FROM golang:1.19 AS builder
# ... build code ...

FROM alpine:3.16
COPY --from=builder /app/binary /app/binary
```

#### 3. **COPY --from**
Copy artifacts from one stage to another:
```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

#### 4. **Selective Copying**
Only copy what you need:
```dockerfile
# ❌ Don't copy everything
COPY --from=builder / /

# ✅ Copy only the artifact
COPY --from=builder /app/target/myapp.jar /app/myapp.jar
```

### The Build Process

```
┌─────────────────────────────────────────────────┐
│         Multi-stage Build Process                │
├─────────────────────────────────────────────────┤
│                                                  │
│  Stage 1: Builder (1GB)                         │
│  ┌────────────────────────────────┐             │
│  │ Base: python:3.9               │             │
│  │ + Build tools (gcc, make)      │             │
│  │ + All dependencies             │             │
│  │ + Source code                  │             │
│  │ + Compile/Build                │             │
│  │ = Compiled application         │             │
│  └────────────────────────────────┘             │
│                 │                                │
│                 │ Copy only artifacts            │
│                 ▼                                │
│  Stage 2: Production (50MB)                     │
│  ┌────────────────────────────────┐             │
│  │ Base: python:3.9-slim          │             │
│  │ + Application artifact         │             │
│  │ + Runtime dependencies only    │             │
│  └────────────────────────────────┘             │
│                                                  │
│  Final image = 50MB (not 1GB!)                  │
└─────────────────────────────────────────────────┘
```

### Common Base Image Choices

#### Full Images (Build Stage)
- `python:3.9` - 900MB
- `node:16` - 900MB
- `golang:1.19` - 800MB
- `openjdk:11` - 600MB

#### Slim Images (Production Stage)
- `python:3.9-slim` - 120MB
- `node:16-slim` - 170MB
- `openjdk:11-jre-slim` - 200MB

#### Alpine Images (Minimal)
- `python:3.9-alpine` - 45MB
- `node:16-alpine` - 110MB
- `nginx:alpine` - 23MB
- `alpine:3.16` - 5MB

---

## Core Theory

### Build vs Runtime Dependencies

#### Build Dependencies
Needed to compile/build your application:
- Compilers (gcc, g++, javac, go)
- Build tools (make, cmake, maven, gradle)
- Development headers (python3-dev, node-gyp)
- Package managers with caches

#### Runtime Dependencies
Needed to run your application:
- Runtime libraries (libc, libpython)
- Application code
- Configuration files
- Runtime interpreters (python, node, java)

**Multi-stage builds separate these two!**

### Layer Optimization

Docker images are composed of layers. Each instruction creates a layer:

```dockerfile
FROM ubuntu:20.04           # Layer 1: 72MB
RUN apt-get update          # Layer 2: 50MB
RUN apt-get install -y gcc  # Layer 3: 200MB
COPY app.py .               # Layer 4: 1MB
```

**Total: 323MB**

With multi-stage builds, only the final stage's layers are included:

```dockerfile
# Build stage (discarded)
FROM ubuntu:20.04 AS builder
RUN apt-get update && apt-get install -y gcc
COPY app.c .
RUN gcc app.c -o app

# Final stage (kept)
FROM ubuntu:20.04           # Layer 1: 72MB
COPY --from=builder /app .  # Layer 2: 1MB
```

**Total: 73MB** (saved 250MB!)

### The Builder Pattern (Old Way)

Before multi-stage builds, developers used two Dockerfiles:

**Dockerfile.build**:
```dockerfile
FROM golang:1.19
COPY . .
RUN go build -o myapp
```

**Dockerfile**:
```dockerfile
FROM alpine:3.16
COPY myapp /app/myapp
CMD ["/app/myapp"]
```

**Build script**:
```bash
# Build with full environment
docker build -f Dockerfile.build -t myapp-builder .
docker create --name extract myapp-builder
docker cp extract:/app/myapp ./myapp
docker rm extract

# Build minimal image
docker build -t myapp:prod .
```

**Problems:**
- Two Dockerfiles to maintain
- Complex build scripts
- Error-prone manual steps

**Multi-stage builds solve this!** — One Dockerfile, automatic artifact copying.

---

## Step-by-Step Walkthrough

### Example 1: Python Application

#### Before (Single-stage): 1.2GB

```dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

Build and check size:
```bash
docker build -t python-app:single .
docker images python-app:single
# SIZE: 1.2GB
```

#### After (Multi-stage): 180MB

```dockerfile
# Stage 1: Build dependencies
FROM python:3.9 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2: Production
FROM python:3.9-slim
WORKDIR /app

# Copy only installed packages
COPY --from=builder /root/.local /root/.local

# Copy application code
COPY . .

# Ensure scripts in .local are usable
ENV PATH=/root/.local/bin:$PATH

CMD ["python", "app.py"]
```

Build and check size:
```bash
docker build -t python-app:multi .
docker images python-app:multi
# SIZE: 180MB (85% smaller!)
```

**Size reduction: 1.2GB → 180MB**

### Example 2: Node.js Application

#### Before: 950MB

```dockerfile
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["npm", "start"]
```

#### After: 120MB

```dockerfile
# Stage 1: Build
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Size reduction: 950MB → 120MB**

### Example 3: Go Application (Most Dramatic!)

#### Before: 800MB

```dockerfile
FROM golang:1.19
WORKDIR /app
COPY . .
RUN go build -o myapp
CMD ["./myapp"]
```

#### After: 10MB

```dockerfile
# Stage 1: Build
FROM golang:1.19 AS builder
WORKDIR /app
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o myapp .

# Stage 2: Production (scratch = empty image!)
FROM scratch
COPY --from=builder /app/myapp /myapp
CMD ["/myapp"]
```

**Size reduction: 800MB → 10MB (99% smaller!)**

Go compiles to a static binary, so you can use `FROM scratch` (completely empty image).

### Example 4: Java Application

#### Before: 650MB

```dockerfile
FROM openjdk:11
WORKDIR /app
COPY . .
RUN ./mvnw package
CMD ["java", "-jar", "target/myapp.jar"]
```

#### After: 220MB

```dockerfile
# Stage 1: Build with Maven
FROM maven:3.8-openjdk-11 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package -DskipTests

# Stage 2: Production with JRE only
FROM openjdk:11-jre-slim
WORKDIR /app
COPY --from=builder /app/target/myapp.jar ./myapp.jar
EXPOSE 8080
CMD ["java", "-jar", "myapp.jar"]
```

**Size reduction: 650MB → 220MB**

---

## Practical Examples

### Example 5: React Application with Nginx

A complete real-world example serving a React app with Nginx:

```dockerfile
# Stage 1: Build React app
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**nginx.conf**:
```nginx
server {
    listen 80;
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }
}
```

Build and run:
```bash
docker build -t react-app .
docker run -p 8080:80 react-app
```

**Result**: Production-ready React app in a 25MB image!

### Example 6: Multiple Build Stages

You can have more than two stages:

```dockerfile
# Stage 1: Install dependencies
FROM node:16 AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Stage 2: Run tests
FROM dependencies AS tester
COPY . .
RUN npm test

# Stage 3: Build application
FROM dependencies AS builder
COPY . .
RUN npm run build

# Stage 4: Production
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

Build specific stages:
```bash
# Build and stop at test stage
docker build --target tester -t myapp:test .

# Build production
docker build -t myapp:prod .
```

### Example 7: Using External Images as Sources

You can copy from any image, not just previous stages:

```dockerfile
FROM alpine:3.16
COPY --from=nginx:alpine /usr/share/nginx/html/index.html /html/
COPY --from=busybox:latest /bin/busybox /bin/
CMD ["sh"]
```

---

## Deep Dive

### Build Arguments in Multi-stage

Use build arguments to make builds flexible:

```dockerfile
ARG PYTHON_VERSION=3.9
ARG APP_ENV=production

# Stage 1: Build
FROM python:${PYTHON_VERSION} AS builder
WORKDIR /app
COPY requirements.${APP_ENV}.txt requirements.txt
RUN pip install --user -r requirements.txt

# Stage 2: Production
FROM python:${PYTHON_VERSION}-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
CMD ["python", "app.py"]
```

Build with custom arguments:
```bash
docker build --build-arg PYTHON_VERSION=3.10 --build-arg APP_ENV=dev -t myapp:dev .
```

### Target Stages

Build only up to a specific stage:

```dockerfile
FROM node:16 AS development
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["npm", "run", "dev"]

FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
```

Build for development:
```bash
docker build --target development -t myapp:dev .
```

Build for production:
```bash
docker build --target production -t myapp:prod .
# or just
docker build -t myapp:prod .  # Builds final stage by default
```

### Best Practices for Layer Caching

Optimize build speed with proper layer ordering:

**❌ Bad ordering (slow rebuilds)**:
```dockerfile
FROM node:16 AS builder
WORKDIR /app
COPY . .                          # Copies everything (cache busted often)
RUN npm install                   # Reinstalls on any code change
RUN npm run build
```

**✅ Good ordering (fast rebuilds)**:
```dockerfile
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./             # Copy only dependency files first
RUN npm ci                        # Cache this layer (changes rarely)
COPY . .                          # Copy code (changes often)
RUN npm run build                 # Build (uses cached npm_modules)
```

**Result**: Code changes don't invalidate npm install cache!

---

## Trade-offs & Pitfalls

### Common Mistakes

#### 1. Copying Entire Build Stage

**❌ Problem**:
```dockerfile
FROM golang:1.19 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

FROM alpine:3.16
COPY --from=builder / /           # Copies EVERYTHING including build tools!
```

**✅ Solution**:
```dockerfile
FROM alpine:3.16
COPY --from=builder /app/myapp /app/myapp  # Copy only the binary
```

#### 2. Using Alpine with Compiled Languages

**Issue**: Alpine uses `musl libc` instead of `glibc`. Some binaries compiled on Debian-based images won't work on Alpine.

**❌ Problem**:
```dockerfile
FROM python:3.9 AS builder
RUN pip install numpy              # Compiled against glibc

FROM python:3.9-alpine
COPY --from=builder /usr/local /usr/local
CMD ["python", "-c", "import numpy"]  # Segmentation fault!
```

**✅ Solution 1: Use same base**:
```dockerfile
FROM python:3.9 AS builder
FROM python:3.9-slim               # Both use glibc
```

**✅ Solution 2: Compile on Alpine**:
```dockerfile
FROM python:3.9-alpine AS builder
RUN apk add --no-cache gcc musl-dev  # Build tools for Alpine
RUN pip install numpy                # Compiles against musl

FROM python:3.9-alpine
```

#### 3. Forgetting Runtime Dependencies

**❌ Problem**:
```dockerfile
FROM python:3.9 AS builder
RUN pip install --user pandas      # Pandas needs libgomp at runtime

FROM python:3.9-slim
COPY --from=builder /root/.local /root/.local
CMD ["python", "-c", "import pandas"]  # ImportError: libgomp.so.1
```

**✅ Solution**:
```dockerfile
FROM python:3.9-slim
RUN apt-get update && apt-get install -y libgomp1  # Runtime dependency
COPY --from=builder /root/.local /root/.local
```

#### 4. Not Using .dockerignore

Without `.dockerignore`, COPY includes unnecessary files:

**.dockerignore**:
```
node_modules
.git
*.log
.env
dist
```

This speeds up build and reduces context size.

### Security Considerations

#### Use Specific Base Image Tags

**❌ Bad**:
```dockerfile
FROM python:3.9      # Which exact version? Could change!
```

**✅ Good**:
```dockerfile
FROM python:3.9.15-slim-bullseye   # Specific, reproducible
```

#### Minimal Final Images = Fewer Vulnerabilities

Smaller images have fewer packages:
- Fewer CVEs (security vulnerabilities)
- Smaller attack surface
- Faster security patching

**Example**: `alpine:3.16` has ~30 packages vs `ubuntu:20.04` with ~600 packages

---

## Mental Models & Analogies

### The Restaurant Kitchen Analogy

**Single-stage** = Kitchen + Dining Room Combined:
- Customers eat in the kitchen
- All cooking equipment visible
- Messy, cluttered, unprofessional
- Takes up lots of space

**Multi-stage** = Separate Kitchen and Dining Room:
- **Build stage** = Kitchen (ovens, prep tools, ingredients)
- **Final stage** = Dining room (plates of food only)
- Customers only see the finished meal
- Clean, professional, space-efficient

### The Moving House Analogy

You're moving to a new house:

**Single-stage** = Moving everything:
- Furniture ✅
- Clothes ✅
- Dishes ✅
- But also: old newspapers ❌, broken appliances ❌, paint cans ❌
- Result: New house is cluttered

**Multi-stage** = Selective moving:
- **Stage 1**: Pack everything
- **Stage 2**: Move only what you need
- Result: New house has only essentials

---

## Troubleshooting Guide

### Issue 1: "No such file or directory" in COPY --from

**Symptom**:
```
Step 5/8 : COPY --from=builder /app/myapp /app/
COPY failed: file not found in build context or excluded by .dockerignore
```

**Solutions**:
1. Check file exists in build stage:
```dockerfile
FROM golang:1.19 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp
RUN ls -la /app/        # Debug: List files
```

2. Use correct path from builder
3. Verify build succeeded (check previous layer output)

### Issue 2: Binary doesn't run ("file not found")

**Symptom**:
```
docker: Error response from daemon: failed to create task for container: 
failed to create shim task: OCI runtime create failed: 
runc create failed: unable to start container process: 
exec: "/app/myapp": stat /app/myapp: no such file or directory
```

**Cause**: Static linking issue with Alpine/scratch

**Solution**:
```dockerfile
FROM golang:1.19 AS builder
RUN CGO_ENABLED=0 go build -ldflags="-w -s" -o myapp .  # Static binary

FROM scratch
COPY --from=builder /app/myapp /myapp
```

### Issue 3: Slow builds

**Problem**: Not utilizing layer cache effectively

**Solution**:
```dockerfile
# Copy dependency files first (changes rarely)
COPY package*.json ./
RUN npm install

# Copy source code last (changes often)
COPY . .
RUN npm run build
```

---

## FAQs

### Q1: Can I use multi-stage builds with Docker Compose?

**A:** Yes! Just use a Dockerfile with multi-stage builds:

**docker-compose.yml**:
```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile    # Multi-stage Dockerfile
    ports:
      - "8080:8080"
```

### Q2: How do I debug intermediate stages?

**A:** Build up to a specific stage:

```bash
docker build --target builder -t debug:builder .
docker run -it debug:builder sh
```

### Q3: Can I copy from multiple stages?

**A:** Yes!

```dockerfile
FROM node:16 AS frontend-builder
RUN npm run build

FROM python:3.9 AS backend-builder
RUN pip install -r requirements.txt

FROM nginx:alpine
COPY --from=frontend-builder /app/dist /usr/share/nginx/html
COPY --from=backend-builder /app/api /api
```

### Q4: What's the smallest possible image?

**A:** `FROM scratch` (empty image) if your app is a static binary:

```dockerfile
FROM golang:1.19 AS builder
RUN CGO_ENABLED=0 go build -o app .

FROM scratch
COPY --from=builder /app/app /app
CMD ["/app"]
```

Result: ~5-10MB image!

### Q5: Should I always use Alpine?

**A:** Not always. Alpine pros/cons:

**Pros**:
- Very small (5-45MB)
- Fast downloads
- Security-focused

**Cons**:
- Uses musl libc (compatibility issues)
- Longer build times (compiling dependencies)
- Some packages unavailable

**Use Alpine when**: Size is critical, static binaries
**Use Debian/Ubuntu slim when**: Compatibility needed, pre-compiled binaries

---

## Key Takeaways

### Essential Patterns

#### Basic Multi-stage
```dockerfile
FROM <full-image> AS builder
# ... build steps ...

FROM <slim-image>
COPY --from=builder /path/to/artifact /app/
CMD ["run-app"]
```

#### With Build Args
```dockerfile
ARG NODE_VERSION=16
FROM node:${NODE_VERSION} AS builder

ARG ENV=production
FROM node:${NODE_VERSION}-alpine
COPY --from=builder /app/dist /app
```

#### Target Stages
```bash
docker build --target development -t app:dev .
docker build --target production -t app:prod .
```

### Best Practices

1. ✅ **Use multi-stage for all production images**
2. ✅ **Slim > Full, Alpine > Slim (when compatible)**
3. ✅ **Copy only artifacts, not entire build stage**
4. ✅ **Order Dockerfile for layer cache optimization**
5. ✅ **Use .dockerignore to exclude unnecessary files**
6. ✅ **Pin base image versions for reproducibility**
7. ❌ **Don't copy build tools to production**
8. ❌ **Don't use `latest` tag in production**

### Size Comparison Table

| Language | Single-stage | Multi-stage | Reduction |
|----------|--------------|-------------|-----------|
| Python   | 1.2GB        | 180MB       | 85%       |
| Node.js  | 950MB        | 120MB       | 87%       |
| Go       | 800MB        | 10MB        | 99%       |
| Java     | 650MB        | 220MB       | 66%       |
| React    | 1.1GB        | 25MB        | 98%       |

---

## Practice Exercises

### Exercise 1: Optimize a Python Flask App

**Starting Dockerfile (350MB)**:
```dockerfile
FROM python:3.9
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["flask", "run", "--host=0.0.0.0"]
```

**Your task**: Convert to multi-stage, reduce to < 150MB

**Solution**:
```dockerfile
FROM python:3.9 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.9-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
EXPOSE 5000
CMD ["flask", "run", "--host=0.0.0.0"]
```

### Exercise 2: Optimize a Node.js Express App

**Your task**: Create multi-stage build for Node.js app, use Alpine

**Solution**:
```dockerfile
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/src ./src
COPY package*.json ./
EXPOSE 3000
CMD ["node", "src/index.js"]
```

### Exercise 3: Build a Static Site with Nginx

**Your task**: Create multi-stage build for a React/Vue/Angular app served by Nginx

**Solution**:
```dockerfile
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## Summary

Multi-stage Docker builds are **essential for production-ready containers**. They dramatically reduce image sizes by separating build-time and runtime dependencies.

**Key benefits:**
- **85-99% size reduction** (depending on language)
- **Faster deployments** (smaller push/pull times)
- **Lower costs** (reduced storage and bandwidth)
- **Better security** (fewer packages = fewer vulnerabilities)

**Core pattern:**
1. Build stage with full tooling
2. Production stage with minimal base
3. Copy only artifacts between stages

In the next chapter, we'll explore **Kubernetes Introduction**—how to orchestrate and scale your optimized Docker containers at scale!
