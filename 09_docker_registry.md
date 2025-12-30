# Chapter 09: Docker Registry - Sharing and Managing Docker Images

## Prerequisites

Before diving into Docker Registry, ensure you have:

- **Completed Chapter 04**: Understanding of Docker images and how they work
- **Docker Hub Account**: Free account at hub.docker.com
- **Built Custom Images**: Experience building images from Dockerfiles
- **Understanding of Tagging**: Knowledge of image tags and versions
- **Internet Connection**: Required for pushing/pulling images from registries
- **Docker Installation**: Docker Engine 20.x or higher with login capabilities

### Quick Prerequisites Check

Run these commands to verify your setup:
```bash
docker --version              # Should show Docker 20.x or higher
docker images                 # Should list your local images
docker login --help           # Should show login command options
```

Create a Docker Hub account if you haven't:
- Visit https://hub.docker.com
- Sign up for a free account
- Verify your email address

---

## Introduction

### The Image Distribution Problem

Imagine you've built an amazing containerized application on your laptop. It works perfectly. Now you need to:
- **Deploy it to production servers**
- **Share it with your team members**
- **Run it on cloud infrastructure**
- **Distribute it to customers**

But there's a problem: Docker images only exist on your local machine. How do you get them to other computers? You could:
- ❌ Copy image files manually (unreliable, slow)
- ❌ Rebuild from Dockerfile everywhere (time-consuming, inconsistent)
- ✅ Use a Docker Registry (fast, reliable, standard approach)

### What Is a Docker Registry?

A **Docker Registry** is a centralized storage and distribution system for Docker images. Think of it as:
- **GitHub for Docker images** (but for containers, not code)
- **An app store** for Docker containers
- **A central repository** where images are stored and versioned

When you run `docker pull nginx`, you're downloading the nginx image from a Docker registry. When you want to share your custom image, you push it to a registry.

### Docker Hub: The Default Public Registry

**Docker Hub** is the default public registry maintained by Docker, Inc. It's like the "npm registry" for JavaScript or "PyPI" for Python, but for Docker images. Features include:
- **Free public repositories** (unlimited)
- **Free private repositories** (limited for free accounts)
- **Official images** (verified, high-quality base images)
- **Automated builds** (build images from GitHub/Bitbucket)
- **Webhooks** (trigger actions on image pushes)

### Real-World Analogy

Think of Docker Registry as a **library system**:
- **Your local images** = Books on your bookshelf at home
- **Docker Registry** = The public library
- **Pushing an image** = Donating a book to the library
- **Pulling an image** = Checking out a book from the library
- **Image tags** = Different editions of the same book (v1.0, v2.0, latest)
- **Private registry** = Your personal library at home
- **Public registry** = The public library everyone can access

---

## Concept Overview

### How Docker Registries Work

The image distribution workflow:

```
┌─────────────────────────────────────────────────────┐
│           Docker Registry Workflow                   │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Developer Machine              Docker Registry      │
│  ┌──────────────┐              ┌──────────────┐    │
│  │              │   Push        │              │    │
│  │ Local Image  │──────────────►│  Remote Image│    │
│  │ my-app:1.0   │               │  my-app:1.0  │    │
│  │              │               │              │    │
│  └──────────────┘               └──────────────┘    │
│                                        │             │
│                                        │ Pull        │
│                                        ▼             │
│                                 ┌──────────────┐    │
│                                 │  Production  │    │
│                                 │   Server     │    │
│                                 │ my-app:1.0   │    │
│                                 └──────────────┘    │
└─────────────────────────────────────────────────────┘
```

### Types of Docker Registries

#### 1. **Public Registries**
- **Docker Hub**: Default, free, public
- **Quay.io**: Red Hat's container registry
- **GitHub Container Registry**: GitHub's integrated registry
- **Google Container Registry (GCR)**: Google Cloud's registry
- **Amazon ECR Public**: AWS's public container registry

#### 2. **Private Registries**
- **Docker Hub Private Repos**: Limited free, paid plans
- **Self-hosted Registry**: Run your own registry server
- **Cloud Provider Registries**: AWS ECR, Azure ACR, Google GCR
- **Enterprise Solutions**: Harbor, Artifactory, Nexus

### Image Naming Convention

Docker images follow a specific naming format:

```
registry.com/username/repository:tag
```

**Breaking it down:**
- **registry.com**: Registry hostname (optional, defaults to docker.io)
- **username**: Your Docker Hub username or organization
- **repository**: Image name
- **tag**: Version/variant (optional, defaults to `latest`)

**Examples:**
```
nginx                           # docker.io/library/nginx:latest
nginx:1.21                      # docker.io/library/nginx:1.21
myusername/myapp                # docker.io/myusername/myapp:latest
myusername/myapp:v1.0           # docker.io/myusername/myapp:v1.0
gcr.io/myproject/myapp:prod     # Google Container Registry
```

---

## Core Theory

### Docker Registry Architecture

A Docker registry consists of:

#### **Repository**
- A collection of related images with the same name but different tags
- Example: `nginx` repository contains `nginx:latest`, `nginx:1.21`, `nginx:alpine`

#### **Image Layers**
- Images are composed of layers (filesystem diffs)
- Layers are deduplicated across images
- Only unique layers are stored/transferred

#### **Manifest**
- JSON document describing the image
- Lists all layers, their digests, and metadata
- Used to verify image integrity

#### **Tags**
- Human-readable labels for image versions
- Mutable (can be reassigned to different images)
- Common patterns:
  - `latest`: Most recent stable version
  - `1.0`, `2.0`: Major versions
  - `1.0.5`: Specific versions
  - `alpine`, `slim`: Image variants

### Authentication and Authorization

#### Public Images
- No authentication required for pulling
- Anyone can download

#### Private Images
- Requires authentication to push/pull
- Access controlled by repository permissions
- Token-based authentication

#### Docker Login
When you run `docker login`, Docker:
1. Prompts for username and password
2. Authenticates with the registry
3. Stores credentials in `~/.docker/config.json`
4. Uses credentials for subsequent push/pull operations

### Content Trust and Image Signing

Docker Content Trust (DCT) ensures:
- **Image authenticity**: Verify the publisher
- **Image integrity**: Ensure no tampering
- **Image freshness**: Check for outdated images

Enable DCT:
```bash
export DOCKER_CONTENT_TRUST=1
```

### Registry API

Docker Registry implements a REST API:
- **GET /v2/**: Check registry version
- **GET /v2/_catalog**: List repositories
- **GET /v2/{name}/tags/list**: List tags for a repository
- **PUT /v2/{name}/manifests/{tag}**: Push image manifest
- **GET /v2/{name}/blobs/{digest}**: Pull image layer

---

## Step-by-Step Walkthrough

### Logging into Docker Hub

**Step 1: Create Docker Hub account**
- Visit https://hub.docker.com
- Click "Sign Up"
- Verify your email

**Step 2: Login from command line**
```bash
docker login
```

**Output:**
```
Username: your-username
Password: 
Login Succeeded
```

**Alternative: Login with token**
```bash
docker login -u your-username -p your-access-token
```

**Verify login:**
```bash
cat ~/.docker/config.json
```

### Tagging Images for Push

Before pushing, you must tag your image with your Docker Hub username.

**Step 1: List your local images**
```bash
docker images
```

**Output:**
```
REPOSITORY          TAG       IMAGE ID       SIZE
my-flask-app        latest    abc123def456   500MB
```

**Step 2: Tag the image**
```bash
docker tag my-flask-app:latest your-username/my-flask-app:latest
```

**Step 3: Verify the tag**
```bash
docker images
```

**Output:**
```
REPOSITORY                    TAG       IMAGE ID       SIZE
my-flask-app                  latest    abc123def456   500MB
your-username/my-flask-app    latest    abc123def456   500MB
```

Notice: Same IMAGE ID! Tags are just pointers to the same image.

### Pushing Images to Docker Hub

**Step 1: Push the image**
```bash
docker push your-username/my-flask-app:latest
```

**Output:**
```
The push refers to repository [docker.io/your-username/my-flask-app]
a1b2c3d4e5f6: Pushed
f6e5d4c3b2a1: Pushed
1a2b3c4d5e6f: Pushed
latest: digest: sha256:abc123... size: 1234
```

**Step 2: Verify on Docker Hub**
- Visit https://hub.docker.com/u/your-username
- Your image should appear in your repositories

### Pulling Images from Docker Hub

**Pull your image on another machine:**
```bash
docker pull your-username/my-flask-app:latest
```

**Pull specific version:**
```bash
docker pull your-username/my-flask-app:v1.0
```

**Pull without specifying tag (defaults to latest):**
```bash
docker pull your-username/my-flask-app
```

### Creating Multiple Tags

Tag the same image with multiple versions:

```bash
# Tag as latest
docker tag my-app:latest your-username/my-app:latest

# Tag as version 1.0
docker tag my-app:latest your-username/my-app:1.0

# Tag as stable
docker tag my-app:latest your-username/my-app:stable

# Push all tags
docker push your-username/my-app:latest
docker push your-username/my-app:1.0
docker push your-username/my-app:stable
```

### Searching Docker Hub

**Search for images:**
```bash
docker search nginx
```

**Output:**
```
NAME                DESCRIPTION                     STARS     OFFICIAL
nginx               Official build of Nginx         15000+    [OK]
jwilder/nginx-pro   Automated Nginx reverse pro...  2000+
```

**Filter by stars:**
```bash
docker search --filter stars=1000 nginx
```

### Removing Images from Docker Hub

You cannot remove images via Docker CLI. Use Docker Hub web interface:
1. Login to hub.docker.com
2. Navigate to your repository
3. Click "Settings"
4. Click "Delete Repository"

---

## Practical Examples

### Example 1: Publishing a Simple Application

**Step 1: Build your application**
```bash
# Create Dockerfile
cat > Dockerfile <<EOF
FROM python:3.9-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
EOF

# Build the image
docker build -t my-python-app .
```

**Step 2: Tag for Docker Hub**
```bash
docker tag my-python-app:latest yourusername/my-python-app:1.0
docker tag my-python-app:latest yourusername/my-python-app:latest
```

**Step 3: Push to Docker Hub**
```bash
docker push yourusername/my-python-app:1.0
docker push yourusername/my-python-app:latest
```

**Step 4: Share with others**
Anyone can now run:
```bash
docker run yourusername/my-python-app:latest
```

### Example 2: Versioning Strategy

**Semantic versioning with Docker tags:**

```bash
# Build new version
docker build -t my-app:2.1.5 .

# Tag with multiple versions
docker tag my-app:2.1.5 yourusername/my-app:2.1.5  # Specific version
docker tag my-app:2.1.5 yourusername/my-app:2.1    # Minor version
docker tag my-app:2.1.5 yourusername/my-app:2      # Major version
docker tag my-app:2.1.5 yourusername/my-app:latest # Latest

# Push all tags
docker push yourusername/my-app:2.1.5
docker push yourusername/my-app:2.1
docker push yourusername/my-app:2
docker push yourusername/my-app:latest
```

Users can choose their stability level:
- `latest`: Most recent (may break)
- `2`: Major version 2 (minor updates only)
- `2.1`: Minor version 2.1 (patch updates only)
- `2.1.5`: Exact version (never changes)

### Example 3: Private Repository

**Step 1: Create private repository on Docker Hub**
- Login to hub.docker.com
- Click "Create Repository"
- Set "Visibility" to "Private"

**Step 2: Push to private repository**
```bash
docker tag my-app:latest yourusername/private-app:latest
docker push yourusername/private-app:latest
```

**Step 3: Pull on another machine**
```bash
# Must login first
docker login

# Then pull
docker pull yourusername/private-app:latest
```

### Example 4: Automated Builds (Docker Hub)

**Connect GitHub repository to Docker Hub:**
1. Login to hub.docker.com
2. Create new repository
3. Click "Builds" tab
4. Connect GitHub account
5. Select repository with Dockerfile
6. Configure build rules

**Result**: Every push to GitHub automatically builds and pushes Docker image!

---

## Deep Dive

### Image Layer Caching in Registry

When you push an image, Docker:
1. Calculates hash (digest) for each layer
2. Checks if layer exists in registry
3. Only uploads new/changed layers
4. References existing layers by digest

**Example:**
```
Image A: Layer 1 + Layer 2 + Layer 3
Image B: Layer 1 + Layer 2 + Layer 4

# When pushing Image B:
# - Layers 1 and 2 already exist (skipped)
# - Only Layer 4 is uploaded
```

This makes pushes and pulls very efficient!

### Content Addressable Storage

Docker uses **content-addressable storage**:
- Each layer identified by SHA256 hash of its contents
- Same content = same hash = stored once
- Guarantees integrity (any change = different hash)

### Registry Configuration

Self-hosted registry configuration (`config.yml`):

```yaml
version: 0.1
storage:
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
auth:
  htpasswd:
    realm: basic-realm
    path: /auth/htpasswd
```

### Pull Rate Limits

Docker Hub enforces rate limits:
- **Anonymous users**: 100 pulls per 6 hours per IP
- **Free accounts**: 200 pulls per 6 hours per account
- **Paid accounts**: Higher limits

**Workaround**: Login before pulling to get account limits:
```bash
docker login
docker pull nginx
```

---

## Trade-offs & Pitfalls

### Common Mistakes

#### 1. Using `latest` Tag in Production

**❌ Problem:**
```bash
docker pull myapp:latest  # Could be different today vs tomorrow!
```

**✅ Solution:**
```bash
docker pull myapp:1.2.3   # Specific, immutable version
```

#### 2. Not Cleaning Up Local Images

**Pitfall**: Local images accumulate, consuming disk space.

**Solution:**
```bash
# Remove unused images
docker image prune

# Remove all unused images (not just dangling)
docker image prune -a
```

#### 3. Pushing Large Images

**Problem**: Large images are slow to push/pull.

**Solution**:
- Use multi-stage builds
- Use alpine-based images
- Minimize layers
- Use .dockerignore

#### 4. Hardcoding Secrets in Images

**❌ Danger:**
```dockerfile
ENV API_KEY=secret123  # Visible to anyone who pulls the image!
```

**✅ Solution:**
- Use environment variables at runtime
- Use Docker secrets (Swarm)
- Use Kubernetes secrets
- Use external secret managers

#### 5. Forgetting to Login

**Symptom:**
```bash
docker push myusername/myapp
# Error: denied: requested access to the resource is denied
```

**Solution:**
```bash
docker login
docker push myusername/myapp
```

### Security Considerations

#### Image Vulnerabilities

Public images may contain vulnerabilities. Always:
- Use official images when possible
- Scan images for vulnerabilities (`docker scan`)
- Keep base images updated
- Review Dockerfile before building

#### Credential Security

Docker stores credentials in `~/.docker/config.json`. Protect this file:
```bash
chmod 600 ~/.docker/config.json
```

Better: Use credential helpers to store tokens securely.

---

## Mental Models & Analogies

### The Git Analogy

Docker Registry is like Git:
- **Local images** = Local Git repository
- **Registry** = Remote Git repository (GitHub)
- **docker push** = git push
- **docker pull** = git pull
- **Image tags** = Git tags
- **Image layers** = Git commits

### The App Store Analogy

Docker Hub is like the App Store:
- **Official images** = Apps from verified publishers
- **User images** = Apps from individual developers
- **Stars/downloads** = App ratings and popularity
- **Pull** = Download and install app
- **Tags** = App versions (1.0, 2.0, etc.)

---

## Troubleshooting Guide

### Issue 1: Login Failed

**Symptom:**
```
Error: unauthorized: incorrect username or password
```

**Solutions:**
1. Verify username and password
2. Check if 2FA is enabled (use access token instead)
3. Try: `docker logout` then `docker login`

### Issue 2: Push Denied

**Symptom:**
```
denied: requested access to the resource is denied
```

**Solutions:**
1. Verify you're logged in: `docker login`
2. Check image name includes your username: `username/image:tag`
3. Ensure you have permissions (for organization repos)

### Issue 3: Image Not Found

**Symptom:**
```
Error: pull access denied, repository does not exist
```

**Solutions:**
1. Check image name spelling
2. Verify the image exists on Docker Hub
3. For private images, ensure you're logged in
4. Check repository visibility (public vs private)

### Issue 4: Slow Push/Pull

**Diagnosis:**
- Large image size
- Slow internet connection
- Many layers changing

**Solutions:**
1. Use multi-stage builds to reduce size
2. Optimize layer caching (put changing files last)
3. Push/pull during off-peak hours
4. Consider local/regional registry mirror

---

## FAQs

### Q1: What's the difference between Docker Hub and Docker Registry?

**A:** 
- **Docker Hub**: Public hosted registry service (like GitHub)
- **Docker Registry**: The software/protocol for storing images (open source)

You can run your own Docker Registry server.

### Q2: Can I use multiple registries?

**A:** Yes! Specify registry in image name:
```bash
docker pull docker.io/nginx          # Docker Hub
docker pull gcr.io/project/myapp     # Google Container Registry
docker pull myregistry.com/myapp     # Private registry
```

### Q3: How do I delete local images after pushing?

**A:**
```bash
docker rmi yourusername/myapp:latest
# Or remove all unused images
docker image prune -a
```

### Q4: Can I rename a repository?

**A:** Not directly. You must:
1. Pull the image
2. Tag with new name
3. Push with new name
4. Delete old repository

### Q5: How do I make a repository private?

**A:** On Docker Hub web interface:
1. Go to repository settings
2. Change "Visibility" to "Private"

Note: Free accounts have limited private repositories.

### Q6: What are official images?

**A:** Official images are:
- Verified by Docker, Inc.
- High quality and secure
- Well-maintained
- Examples: `nginx`, `ubuntu`, `mysql`, `postgres`

### Q7: How do I run my own registry?

**A:**
```bash
docker run -d -p 5000:5000 --name registry registry:2
```

Then push to it:
```bash
docker tag myapp:latest localhost:5000/myapp:latest
docker push localhost:5000/myapp:latest
```

---

## Key Takeaways

### Essential Commands

```bash
# Login
docker login
docker logout

# Tagging
docker tag source-image:tag target-image:tag

# Pushing
docker push username/image:tag

# Pulling
docker pull username/image:tag

# Searching
docker search keyword

# Remove local images
docker rmi image:tag
docker image prune
```

### Best Practices

1. ✅ **Always login** before pushing images
2. ✅ **Use specific tags** in production (not `latest`)
3. ✅ **Tag images with versions** (1.0, 1.1, 2.0)
4. ✅ **Use official images** when possible
5. ✅ **Scan images for vulnerabilities**
6. ✅ **Use .dockerignore** to reduce image size
7. ❌ **Don't commit secrets** to images
8. ❌ **Don't use `latest` tag** in production

### Image Naming Convention

```
[registry/][username/]repository[:tag]

Examples:
nginx                              # Official image
yourusername/myapp                 # Your image
yourusername/myapp:v1.0            # Versioned
gcr.io/project/myapp:prod          # Google registry
```

---

## Practice Exercises

### Exercise 1: Push Your First Image

**Objective**: Build, tag, and push an image to Docker Hub.

**Steps**:
1. Create a simple Dockerfile
2. Build the image
3. Tag it with your username
4. Login to Docker Hub
5. Push the image
6. Verify on hub.docker.com

**Solution**:
```bash
# Create Dockerfile
echo 'FROM alpine
CMD echo "Hello from Docker Hub!"' > Dockerfile

# Build
docker build -t my-first-push .

# Tag
docker tag my-first-push yourusername/my-first-push:v1.0

# Login
docker login

# Push
docker push yourusername/my-first-push:v1.0
```

### Exercise 2: Version Management

**Objective**: Practice semantic versioning with Docker tags.

**Steps**:
1. Build an image
2. Tag it with multiple versions (major, minor, patch, latest)
3. Push all tags
4. Verify all tags appear on Docker Hub

**Solution**:
```bash
docker build -t myapp .
docker tag myapp yourusername/myapp:1.0.0
docker tag myapp yourusername/myapp:1.0
docker tag myapp yourusername/myapp:1
docker tag myapp yourusername/myapp:latest

docker push yourusername/myapp:1.0.0
docker push yourusername/myapp:1.0
docker push yourusername/myapp:1
docker push yourusername/myapp:latest
```

### Exercise 3: Pull and Run Someone Else's Image

**Objective**: Understand the full pull-to-run workflow.

**Steps**:
1. Search for an image on Docker Hub
2. Pull the image
3. Run a container from it
4. Verify it works

**Solution**:
```bash
# Search
docker search hello-world

# Pull
docker pull hello-world

# Run
docker run hello-world
```

---

## Summary

Docker Registry is the cornerstone of Docker's image distribution system. It enables you to:
- **Share images** across teams and machines
- **Version images** systematically
- **Distribute applications** efficiently
- **Collaborate** on containerized projects

Key principles:
- **Docker Hub** is the default public registry
- **Tag images** with your username before pushing
- **Use specific version tags** in production
- **Login required** for pushing (and pulling private images)

In the next chapter, we'll explore **Multi-stage Docker Builds**—a powerful technique to dramatically reduce image sizes and optimize your Docker workflow!
