## Creating Dockerfiles: Building Custom Images for Java Applications

### Prerequisites
- Understanding of Docker images and containers (Chapter 04)
- Docker installed and running on your system
- Basic familiarity with command line
- Knowledge of at least one programming language (Java examples used here)
- Estimated reading time: 35-40 minutes

### 1. Introduction

#### Why Creating Custom Dockerfiles Matters

While pulling pre-built images from Docker Hub is convenient, real-world applications require custom configurations, specific dependencies, and your own application code. A Dockerfile is your recipe for creating customized Docker images tailored to your exact requirements. This is the bridge between "using Docker" and "mastering Docker" for production environments.

#### What You'll Learn in This Chapter

By the end of this chapter, you will:
- Understand what a Dockerfile is and its purpose
- Learn Dockerfile syntax and instructions (FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT)
- Build a custom Docker image for a Java application from scratch
- Understand image layers and caching mechanisms
- Know the difference between RUN, CMD, and ENTRYPOINT
- Learn how to run containers in detached mode
- Rebuild images when application code changes
- Troubleshoot common Dockerfile issues

#### The Problem Being Solved

**Before Dockerfiles:**
- Manual environment setup on every machine
- "Works on my machine" syndrome
- Inconsistent deployments across teams
- Time-consuming onboarding for new developers
- No reproducible builds

**After Dockerfiles:**
- Infrastructure as code
- Reproducible environments
- Version-controlled configurations
- Automated builds
- Consistent deployments

### 2. Concept Overview

#### What is a Dockerfile?

A Dockerfile is a text file containing a series of instructions that Docker uses to build an image. Think of it as a recipe or blueprint. Each instruction creates a new layer in the image, building upon the previous one.

**The relationship:**
```
Dockerfile → (docker build) → Docker Image → (docker run) → Docker Container
```

**Analogy: Maggi/Instant Noodles Recipe**

Think of a Dockerfile like making instant noodles:

```
Step 1: FROM - Take a pot (base image)
Step 2: WORKDIR - Set up your cooking space
Step 3: COPY - Add water (copy ingredients)
Step 4: RUN - Boil water and add noodles (compile/prepare)
Step 5: CMD - Serve and eat (run the application)
```

Just like you can share this recipe with friends and they'll make the same noodles, you can share your Dockerfile and anyone can build the exact same image.

#### How Dockerfiles Work

**Key Concept: Layers**

Every instruction in a Dockerfile creates a layer. These layers are:
- **Read-only**: Once created, they don't change
- **Cached**: Docker reuses unchanged layers to speed up builds
- **Stacked**: Layers build on top of each other
- **Shared**: Multiple images can share the same base layers

**Example Layer Structure:**
```
Layer 5: CMD ["java", "Main"]          ← Execution instruction
Layer 4: RUN javac Main.java           ← Compile code
Layer 3: COPY src/ /app/               ← Add application code
Layer 2: WORKDIR /app                  ← Set working directory
Layer 1: FROM openjdk:17-alpine        ← Base image
```

#### Public vs Custom Images

**Public Images:**
- Pre-built and available on Docker Hub
- Examples: `nginx`, `mysql`, `ubuntu`, `openjdk`
- Great for standard tools and services
- Use with `docker pull` or `docker run`

**Custom Images:**
- Built from Dockerfiles
- Contain your application code
- Configured for your specific needs
- Can be based on public images

### 3. Core Theory

#### Essential Dockerfile Instructions

##### 1. FROM - The Foundation

**Syntax:**
```dockerfile
FROM <image>:<tag>
```

**Purpose:** Specifies the base image to build upon.

**Examples:**
```dockerfile
FROM openjdk:17-alpine          # Lightweight Java environment
FROM python:3.10-slim           # Python environment
FROM ubuntu:22.04               # Full Ubuntu OS
FROM node:18                    # Node.js environment
```

**Why use base images?**
- Don't reinvent the wheel
- Pre-configured environments
- Smaller final images
- Security updates maintained by image maintainers

**Choosing the right base image:**
```
Full images:         openjdk:17        (~500MB)
Slim images:         openjdk:17-slim   (~200MB)
Alpine images:       openjdk:17-alpine (~150MB) ← Recommended
```

Alpine Linux is a lightweight distribution perfect for containers.

##### 2. WORKDIR - Setting the Working Directory

**Syntax:**
```dockerfile
WORKDIR <path>
```

**Purpose:** Sets the working directory for subsequent instructions and the running container.

**Example:**
```dockerfile
WORKDIR /app
```

**What it does:**
- Creates the directory if it doesn't exist
- All subsequent COPY, RUN, CMD commands execute from this directory
- Similar to running `cd /app` but persistent

**Why it matters:**
```dockerfile
# Without WORKDIR
COPY . /app/myproject/src
RUN cd /app/myproject/src && javac Main.java
CMD ["java", "-cp", "/app/myproject/src", "Main"]

# With WORKDIR
WORKDIR /app
COPY . .
RUN javac Main.java
CMD ["java", "Main"]
```

Much cleaner and maintainable!

##### 3. COPY - Adding Files to the Image

**Syntax:**
```dockerfile
COPY <source> <destination>
```

**Purpose:** Copies files/directories from your host machine into the image.

**Examples:**
```dockerfile
COPY . .                           # Copy everything to current WORKDIR
COPY src/ /app/                    # Copy src folder to /app
COPY package.json /app/            # Copy single file
COPY src/Main.java /app/Main.java # Copy specific file
```

**Understanding source and destination:**
```
Source (on host):                   Destination (in image):
./src/Main.java                  →  /app/Main.java
./requirements.txt               →  /app/requirements.txt
./package.json                   →  /app/package.json
```

**Best Practice:**
Copy only what you need to keep images small:
```dockerfile
# Bad: Copies everything including node_modules, .git, etc.
COPY . .

# Better: Use .dockerignore to exclude unnecessary files
# .dockerignore file:
# node_modules
# .git
# *.log
# .env
```

##### 4. RUN - Executing Commands During Build

**Syntax:**
```dockerfile
RUN <command>
```

**Purpose:** Executes commands during the image build process. Used for installing packages, compiling code, setting up environment.

**Examples:**
```dockerfile
RUN apt-get update && apt-get install -y curl        # Install packages
RUN javac Main.java                                  # Compile Java code
RUN pip install -r requirements.txt                  # Install Python deps
RUN npm install                                      # Install Node.js deps
```

**Important: Each RUN creates a new layer**
```dockerfile
# Bad: Creates 3 layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim

# Good: Creates 1 layer
RUN apt-get update && \
    apt-get install -y curl vim && \
    rm -rf /var/lib/apt/lists/*
```

**RUN happens at build time:**
```
Docker build → RUN executes → Creates layer → Image created
                     ↓
            Output saved in layer
```

##### 5. CMD - Default Command for Container

**Syntax:**
```dockerfile
CMD ["executable", "param1", "param2"]
```

**Purpose:** Provides the default command to run when a container starts.

**Examples:**
```dockerfile
CMD ["java", "Main"]                    # Run Java application
CMD ["python", "app.py"]                # Run Python script
CMD ["node", "server.js"]               # Run Node.js server
CMD ["nginx", "-g", "daemon off;"]      # Run Nginx
```

**Key Characteristics:**
- **Only one CMD per Dockerfile** (last one wins if multiple)
- **Can be overridden** when running container:
  ```bash
  docker run myimage           # Uses CMD from Dockerfile
  docker run myimage ls -la    # Overrides CMD, runs 'ls -la' instead
  ```
- **Executes when container starts**, not during build

**CMD vs RUN:**
```
RUN:  Executes during build → Creates layer → Result stored in image
CMD:  Defines what to execute when container starts → No layer created
```

##### 6. ENTRYPOINT - Fixed Command for Container

**Syntax:**
```dockerfile
ENTRYPOINT ["executable", "param1", "param2"]
```

**Purpose:** Similar to CMD but cannot be easily overridden.

**Example:**
```dockerfile
ENTRYPOINT ["java", "Main"]
```

**ENTRYPOINT vs CMD:**

| Feature | CMD | ENTRYPOINT |
|---------|-----|------------|
| Can be overridden | Yes (easily) | No (needs --entrypoint flag) |
| Purpose | Default command | Fixed executable |
| Use case | Flexible containers | Single-purpose containers |

**Combining ENTRYPOINT and CMD:**
```dockerfile
ENTRYPOINT ["java"]
CMD ["Main"]

# When you run:
docker run myimage          # Executes: java Main
docker run myimage Other    # Executes: java Other
```

ENTRYPOINT is the fixed part, CMD is the default parameter.

#### Understanding Image Layers and Caching

**How Layers Work:**

When you build a Dockerfile:
```dockerfile
FROM openjdk:17-alpine      # Layer 1 (reused if exists)
WORKDIR /app                # Layer 2 (new layer created)
COPY src/ /app/             # Layer 3 (new layer with files)
RUN javac Main.java         # Layer 4 (compiled output)
CMD ["java", "Main"]        # Layer 5 (metadata, no files)
```

**Layer Caching:**

Docker caches layers to speed up builds:

**First build:**
```
Step 1/5: FROM openjdk:17-alpine
 ---> Pulling image...
Step 2/5: WORKDIR /app
 ---> Running in abc123
 ---> Created new layer
Step 3/5: COPY src/ /app/
 ---> Copying files...
 ---> Created new layer
```

**Second build (no changes):**
```
Step 1/5: FROM openjdk:17-alpine
 ---> Using cache
Step 2/5: WORKDIR /app
 ---> Using cache
Step 3/5: COPY src/ /app/
 ---> Using cache
```

⚡ **Much faster!**

**When cache is invalidated:**

If you modify `src/Main.java`:
```
Step 1/5: FROM openjdk:17-alpine
 ---> Using cache          ← Still cached
Step 2/5: WORKDIR /app
 ---> Using cache          ← Still cached
Step 3/5: COPY src/ /app/
 ---> Detected changes     ← Cache broken here!
 ---> Copying files...
Step 4/5: RUN javac Main.java
 ---> Compiling...         ← Must recompile
Step 5/5: CMD ["java", "Main"]
 ---> Adding metadata
```

**Cache optimization strategy:**

```dockerfile
# Bad: Breaks cache on any code change
FROM openjdk:17-alpine
COPY . /app
RUN javac /app/Main.java

# Good: Dependencies cached separately
FROM openjdk:17-alpine
WORKDIR /app
COPY pom.xml .              # Copy dependencies first
RUN mvn dependency:resolve  # Download deps (cached unless pom.xml changes)
COPY src/ .                 # Copy code (only invalidates from here)
RUN javac Main.java
```

### 4. Step-by-Step Walkthrough

#### Building a Java Application with Docker

**Scenario:** You have a simple Java application that prints the current date. Let's containerize it!

**Step 1: Prepare Your Project**

Create a project directory:
```bash
mkdir -p projects/simple-java-docker
cd projects/simple-java-docker
```

**Step 2: Create the Java Application**

Create `src/Main.java`:
```java
import java.util.Date;

public class Main {
    public static void main(String[] args) {
        System.out.println("Hello Docker!");
        System.out.println("Current Date is: " + new Date());
    }
}
```

**Step 3: Write the Dockerfile**

Create `Dockerfile` (no extension needed):
```dockerfile
# Step 1: Use a base image with JDK
FROM openjdk:17-alpine

# Step 2: Create a directory for the application
WORKDIR /app

# Step 3: Copy source code from host to container
COPY src/Main.java /app/Main.java

# Step 4: Compile the Java application
RUN javac Main.java

# Step 5: Define the command to run when container starts
CMD ["java", "Main"]
```

**Let's understand each line:**

```dockerfile
FROM openjdk:17-alpine
```
- Pulls the OpenJDK 17 Alpine base image
- This gives us a Java environment with JDK installed
- Alpine is chosen because it's lightweight (~150MB vs 500MB)

```dockerfile
WORKDIR /app
```
- Creates `/app` directory inside the container
- Sets it as the current directory
- All subsequent commands execute from here

```dockerfile
COPY src/Main.java /app/Main.java
```
- Copies `Main.java` from host machine's `src/` folder
- Places it in container's `/app/` directory
- Now the code is inside the image

```dockerfile
RUN javac Main.java
```
- Compiles the Java file
- Runs at build time (not when container starts)
- Creates `Main.class` file in `/app/`

```dockerfile
CMD ["java", "Main"]
```
- Defines what happens when container starts
- Executes `java Main` to run the application
- Square brackets = exec form (recommended)

**Step 4: Build the Docker Image**

```bash
docker build -t java-app .
```

**Breaking down the command:**
```
docker build      # Build command
-t java-app       # Tag (name) the image as "java-app"
.                 # Context (current directory contains Dockerfile)
```

**Build output:**
```
[+] Building 12.3s (9/9) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 287B
 => [internal] load .dockerignore
 => => transferring context: 2B
 => [internal] load metadata for docker.io/library/openjdk:17-alpine
 => [1/4] FROM docker.io/library/openjdk:17-alpine
 => [internal] load build context
 => => transferring context: 198B
 => [2/4] WORKDIR /app
 => [3/4] COPY src/Main.java /app/Main.java
 => [4/4] RUN javac Main.java
 => exporting to image
 => => exporting layers
 => => writing image sha256:abc123...
 => => naming to docker.io/library/java-app
```

**Each step is a layer!**

**Step 5: Verify the Image**

```bash
docker images
```

**Output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
java-app     latest    abc123def456   30 seconds ago   339MB
```

Your custom image is ready!

**Step 6: Run the Container**

```bash
docker run java-app
```

**Output:**
```
Hello Docker!
Current Date is: Wed Dec 30 10:30:45 UTC 2025
```

🎉 **Success!** Your Java application is running inside a Docker container!

**Step 7: Understanding What Just Happened**

```
You typed: docker run java-app
         ↓
Docker creates container from java-app image
         ↓
Container starts with CMD ["java", "Main"]
         ↓
Java application executes
         ↓
Output printed to terminal
         ↓
Application exits
         ↓
Container stops (status: Exited)
```

**Step 8: Running in Detached Mode**

For long-running applications, use detached mode:

```bash
docker run -d java-app
```

**What `-d` does:**
- **d**etached mode
- Container runs in background
- Terminal is not blocked
- Returns container ID

**To see running containers:**
```bash
docker ps
```

**To see container output:**
```bash
docker logs <container-id>
```

**To stop a container:**
```bash
docker stop <container-id>
```

#### Making Changes and Rebuilding

**Step 1: Modify the Application**

Edit `src/Main.java`:
```java
import java.util.Date;

public class Main {
    public static void main(String[] args) {
        System.out.println("Hello Friends! Subscribe kar lo!");  // Changed
        System.out.println("Current Date is: " + new Date());
    }
}
```

**Step 2: Try Running Without Rebuilding**

```bash
docker run java-app
```

**Output:**
```
Hello Docker!
Current Date is: Wed Dec 30 10:30:45 UTC 2025
```

❌ **Still shows old output!**

**Why?** The image contains the old compiled code. Changes to source files don't automatically update the image.

**Step 3: Rebuild the Image**

```bash
docker build -t java-app .
```

**Build output:**
```
[+] Building 2.1s (9/9) FINISHED
 => [1/4] FROM docker.io/library/openjdk:17-alpine
 => => resolve docker.io/library/openjdk:17-alpine        CACHED
 => [2/4] WORKDIR /app                                     CACHED
 => [3/4] COPY src/Main.java /app/Main.java               CHANGED
 => [4/4] RUN javac Main.java
```

**Notice:**
- Layers 1-2: **CACHED** (base image and WORKDIR unchanged)
- Layer 3: **CHANGED** (source file modified)
- Layer 4: **Rebuilt** (compilation needed due to code change)

⚡ **Build is faster** because unchanged layers are reused!

**Step 4: Run with Updated Image**

```bash
docker run java-app
```

**Output:**
```
Hello Friends! Subscribe kar lo!
Current Date is: Wed Dec 30 10:35:20 UTC 2025
```

✅ **Now it works with the updated code!**

### 5. Practical Examples

#### Example 1: Multi-File Java Project

**Project structure:**
```
simple-java-docker/
├── Dockerfile
└── src/
    ├── Main.java
    ├── Utils.java
    └── Config.java
```

**Dockerfile:**
```dockerfile
FROM openjdk:17-alpine
WORKDIR /app
COPY src/ /app/              # Copy entire src folder
RUN javac *.java             # Compile all .java files
CMD ["java", "Main"]
```

#### Example 2: Python Application

**Dockerfile:**
```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .      # Copy dependencies first (caching!)
RUN pip install -r requirements.txt
COPY app.py .                # Copy code after deps
CMD ["python", "app.py"]
```

#### Example 3: Node.js Application

**Dockerfile:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./        # Copy package files
RUN npm install              # Install dependencies
COPY . .                     # Copy application code
EXPOSE 3000                  # Document port usage
CMD ["npm", "start"]
```

#### Example 4: Running Container with Port Mapping

```bash
# Build the image
docker build -t myapp .

# Run in background with port mapping
docker run -d -p 8080:3000 --name myapp-container myapp

# Access application
curl http://localhost:8080
```

### 6. Deep Dive

#### Advanced Dockerfile Patterns

**Multi-Stage Builds (Preview):**

Build and runtime can be separate:
```dockerfile
# Build stage
FROM maven:3.8-openjdk-17 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:resolve
COPY src ./src
RUN mvn package

# Runtime stage
FROM openjdk:17-alpine
COPY --from=builder /app/target/app.jar /app.jar
CMD ["java", "-jar", "/app.jar"]
```

Benefits: Smaller final image (no build tools included)

**Environment Variables:**

```dockerfile
FROM openjdk:17-alpine
WORKDIR /app
ENV APP_ENV=production
ENV PORT=8080
COPY . .
CMD ["java", "-Dport=$PORT", "Main"]
```

**Exposing Ports:**

```dockerfile
EXPOSE 8080  # Documents which port the app uses
```

Note: EXPOSE is documentation only; use `-p` flag when running to actually map ports.

**Health Checks:**

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1
```

#### Understanding Intermediate Containers

During build, Docker creates temporary containers:

```
Step 3/5: COPY src/ /app/
 ---> Creating intermediate container abc123
 ---> Copying files...
 ---> Removing intermediate container abc123
 ---> Layer created: def456
```

These are ephemeral and automatically cleaned up.

#### Best Practices for Production

**1. Use specific image tags:**
```dockerfile
# Bad
FROM openjdk:latest

# Good
FROM openjdk:17.0.2-alpine
```

**2. Minimize layers:**
```dockerfile
# Bad: 3 layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get clean

# Good: 1 layer
RUN apt-get update && \
    apt-get install -y curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

**3. Order instructions by change frequency:**
```dockerfile
FROM openjdk:17-alpine
WORKDIR /app
COPY pom.xml .              # Changes rarely
RUN mvn dependency:resolve  # Cache dependencies
COPY src/ .                 # Changes often
RUN mvn package
CMD ["java", "-jar", "app.jar"]
```

**4. Use .dockerignore:**
```
.git
node_modules
*.log
.env
target/
*.md
```

### 7. Trade-offs & Pitfalls

#### Common Mistakes

**1. Copying unnecessary files:**
```dockerfile
# Bad: Copies everything including .git, logs, etc.
COPY . .

# Good: Use .dockerignore or be selective
COPY src/ /app/src/
```

**2. Not understanding layer caching:**
```dockerfile
# Bad: Invalidates cache on any change
COPY . .
RUN npm install

# Good: Cache dependencies separately
COPY package.json .
RUN npm install
COPY . .
```

**3. Running as root:**
```dockerfile
# Bad: Container runs as root (security risk)
CMD ["java", "Main"]

# Good: Create non-root user
RUN adduser -D appuser
USER appuser
CMD ["java", "Main"]
```

**4. Large image sizes:**
```
Base image choice matters:
ubuntu:22.04        → 77MB
openjdk:17          → 471MB
openjdk:17-alpine   → 339MB  ← Best choice
```

### 8. Mental Models & Analogies

**Dockerfile as a Recipe:**
- FROM = Choose your base ingredients
- WORKDIR = Set up your kitchen
- COPY = Bring in ingredients
- RUN = Prep work (chop, mix, cook)
- CMD = Serve the dish

**Layers as Stack of Pancakes:**
- Each layer builds on the previous one
- You can't change a layer in the middle without rebuilding everything above it
- Layers are reused when possible (like making multiple batches)

**Image vs Container:**
- **Image** = Recipe book (read-only)
- **Container** = Actual meal you're eating (running instance)
- You can cook multiple meals from one recipe

### 9. Troubleshooting Guide

**Problem: "No such file or directory"**
```
Error: COPY failed: stat src/Main.java: file does not exist
```

**Solution:**
- Check file exists in your project
- Verify you're in correct directory when building
- Check COPY source path is correct

**Problem: "Compilation failed"**
```
Error: javac: file not found: Main.java
```

**Solution:**
- Ensure COPY happened before RUN
- Check WORKDIR is set correctly
- Verify file was copied to right location

**Problem: Container exits immediately**
```
docker ps shows nothing
docker ps -a shows Exited (0)
```

**Solution:**
- Application completed and exited (normal for scripts)
- Use `docker logs <container>` to see output
- For services, ensure they run in foreground

**Problem: Changes not reflected**
```
Modified code but container shows old output
```

**Solution:**
- Rebuild image: `docker build -t myapp .`
- Remove old containers: `docker rm $(docker ps -aq)`
- Run new container from updated image

### 10. Frequently Asked Questions

**Q: Do I need to rebuild the image every time I change code?**
A: Yes, for the changes to be included in the image. For development, consider using volume mounts instead.

**Q: What's the difference between COPY and ADD?**
A: COPY is simpler and preferred. ADD has extra features (auto-extract tar files, download from URLs) but can be confusing.

**Q: Can I have multiple FROM statements?**
A: Yes! This is called multi-stage builds (covered in Chapter 10).

**Q: Why use alpine images?**
A: Smaller size, faster builds, lower attack surface, but may lack some libraries.

**Q: Should I use CMD or ENTRYPOINT?**
A: Use CMD for flexibility, ENTRYPOINT for fixed executables. Often used together.

**Q: How do I debug a failed build?**
A: Run `docker build --progress=plain` for detailed output, or use intermediate images.

### 11. Key Takeaways

- **Dockerfiles are blueprints** for creating custom Docker images
- **Each instruction creates a layer**, enabling caching and efficiency
- **FROM** specifies base image, **WORKDIR** sets working directory
- **COPY** adds files, **RUN** executes build commands
- **CMD** defines container startup command (overrideable)
- **ENTRYPOINT** defines fixed executable
- **Layer caching** speeds up builds—order instructions strategically
- **Rebuild images when code changes** to include updates
- **Use alpine images** for smaller sizes
- **Always use .dockerignore** to exclude unnecessary files

### 12. Practice Exercises

#### Exercise 1: Create a Simple Python Dockerfile
1. Create a Python script that prints "Hello Docker"
2. Write a Dockerfile for it
3. Build and run the image

#### Exercise 2: Java Application with Multiple Files
1. Create a Java project with Main.java and Utils.java
2. Write Dockerfile that compiles both
3. Build and verify it works

#### Exercise 3: Optimize Build Times
1. Create a Node.js app with dependencies
2. Write Dockerfile that caches dependencies
3. Change code and rebuild—observe cache usage

#### Exercise 4: Debug a Failing Build
1. Intentionally create a Dockerfile with errors:
   - Wrong file paths
   - Missing WORKDIR
   - Wrong command syntax
2. Fix each error and understand why it failed

#### Exercise 5: Compare Image Sizes
Build the same app with different base images:
```bash
docker build -f Dockerfile.ubuntu -t myapp:ubuntu .
docker build -f Dockerfile.alpine -t myapp:alpine .
docker images | grep myapp
```

Compare sizes and understand the difference.

---

**Congratulations!** You now understand how to create Dockerfiles and build custom images. You've learned the essential instructions, layer caching, and best practices. This is a crucial skill for any DevOps engineer or developer working with containers.

In the next chapter, we'll explore **Docker Networking**—how containers communicate with each other and the outside world.
