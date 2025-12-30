# Chapter 07: Docker Volumes and Storage - Persisting Data Across Containers

## Prerequisites

Before diving into Docker Volumes and Storage, ensure you have:

- **Completed Chapter 06**: Understanding of Docker networking and container communication
- **Running Docker Environment**: Docker installed with multiple containers experience
- **Understanding of Container Lifecycle**: Knowledge that containers are ephemeral (temporary) by nature
- **File System Basics**: Familiarity with directories, paths, and file operations
- **Experience with Data Loss**: Awareness that stopping/removing a container deletes its data
- **Command Line Proficiency**: Comfortable navigating file systems and running Docker commands

### Quick Prerequisites Check

Run these commands to verify your setup:
```bash
docker --version              # Should show Docker 20.x or higher
docker volume ls              # Should list existing volumes
docker ps -a                  # Should show containers
ls -la                        # Verify you can navigate file systems
```

---

## Introduction

### The Data Persistence Problem

Imagine you've built a beautiful web application with a MySQL database running in a Docker container. Your users have added hundreds of records—customer information, orders, transactions. Everything is working perfectly. Then, you accidentally stop the container or restart your server, and **BOOM** 💥—all your data is gone. Every single record, every piece of information—vanished.

This is the fundamental problem that Docker Volumes solve.

### Why Containers Lose Data

By default, Docker containers are **ephemeral** (temporary). When a container is created, it gets its own isolated file system. Any data written inside the container—database files, uploaded images, log files—exists only within that container's filesystem. When you:

- **Stop and remove the container** → Data is deleted
- **Restart the container** → Data might be lost
- **Crash the container** → Data could be lost

This ephemeral nature is actually a **feature**, not a bug! It ensures containers are lightweight, portable, and reproducible. But for stateful applications (databases, file storage, caches), we need a way to persist data.

### What Are Docker Volumes?

Docker Volumes are Docker's solution for persistent data storage. A volume is a **designated storage location** that exists **outside** the container's filesystem. Think of it as:

- An **external hard drive** attached to your container
- A **shared folder** between your host machine and container
- A **persistent storage location** that survives container restarts and removals

### Real-World Analogy

Think of a container as a **hotel room**:
- When you check in (start container), you get a room with furniture (filesystem)
- You can add your belongings (data) to the room
- When you check out (stop/remove container), the room is cleaned and all your belongings are thrown away

Docker Volumes are like a **storage locker** in the hotel:
- You put your valuables in the locker (persistent data in volume)
- Even if you check out of your room (container removed), your stuff stays in the locker
- When you check into a new room (new container), you can access the same locker

---

## Concept Overview

### Types of Data Storage in Docker

Docker provides three main ways to persist data:

#### 1. **Volumes** (Recommended)
- Managed by Docker
- Stored in Docker's storage directory (`/var/lib/docker/volumes/`)
- Best for production use
- Portable across environments

#### 2. **Bind Mounts**
- Mount a host directory directly into the container
- You specify the exact path on the host
- Useful for development and sharing code
- Less portable than volumes

#### 3. **tmpfs Mounts** (Advanced)
- Stored in host memory (RAM), not disk
- Temporary—deleted when container stops
- Used for sensitive data that shouldn't touch disk
- Fast but volatile

### Volume vs Bind Mount: Quick Comparison

| Feature | Volume | Bind Mount |
|---------|--------|------------|
| **Management** | Docker manages | You manage |
| **Path** | Docker chooses | You specify exact path |
| **Portability** | High (works anywhere) | Low (path-dependent) |
| **Best For** | Production, databases | Development, live code |
| **Syntax** | `volume-name:/container/path` | `/host/path:/container/path` |

---

## Core Theory

### How Docker Volumes Work

When you create a volume and attach it to a container, Docker:

1. **Creates a storage area** on the host machine
2. **Mounts** (connects) that storage to a path inside the container
3. **Synchronizes** data between host storage and container path
4. **Persists** data even when the container is removed

### Volume Lifecycle

```
┌─────────────────────────────────────────────────┐
│              Volume Lifecycle                    │
├─────────────────────────────────────────────────┤
│                                                  │
│  1. Create Volume                                │
│     docker volume create my-volume               │
│           ↓                                      │
│  2. Mount to Container                           │
│     docker run -v my-volume:/data container     │
│           ↓                                      │
│  3. Container Writes Data                        │
│     Data saved to /data → persisted in volume   │
│           ↓                                      │
│  4. Remove Container                             │
│     docker rm container (volume survives!)      │
│           ↓                                      │
│  5. Mount to New Container                       │
│     docker run -v my-volume:/data new-container │
│     (Data still there!)                          │
│                                                  │
└─────────────────────────────────────────────────┘
```

### Where Volumes Are Stored

On Linux, Docker volumes are stored at:
```
/var/lib/docker/volumes/
```

Each volume gets its own directory:
```
/var/lib/docker/volumes/my-volume/_data/
```

**Important**: You typically shouldn't access these directories directly. Use Docker commands instead.

### Data Persistence Guarantees

Docker volumes guarantee:
- ✅ **Data survives container stops**
- ✅ **Data survives container removals**
- ✅ **Data survives Docker daemon restarts**
- ✅ **Multiple containers can share a volume** (with caution)
- ❌ **Data does NOT survive if you delete the volume itself**

---

## Step-by-Step Walkthrough

### Creating a Docker Volume

Let's start by creating a named volume.

```bash
docker volume create my-data
```

**Output:**
```
my-data
```

This creates a volume managed by Docker. Verify it was created:

```bash
docker volume ls
```

**Output:**
```
DRIVER    VOLUME NAME
local     my-data
```

### Inspecting a Volume

To see detailed information about a volume:

```bash
docker volume inspect my-data
```

**Output:**
```json
[
    {
        "CreatedAt": "2025-12-30T10:45:30Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/my-data/_data",
        "Name": "my-data",
        "Options": {},
        "Scope": "local"
    }
]
```

**Key Fields:**
- **Mountpoint**: Where the volume is stored on the host
- **Driver**: The storage driver (usually "local")
- **Name**: The volume's name

### Mounting a Volume to a Container

Now let's use this volume with a container:

```bash
docker run -d \
  --name mysql-with-volume \
  -v my-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:latest
```

**What's happening:**
- `-v my-data:/var/lib/mysql`: Mounts volume `my-data` to `/var/lib/mysql` in the container
- MySQL stores its database files in `/var/lib/mysql`
- All database data is now persisted in the volume

### Testing Data Persistence

Let's verify that data persists across container removals.

**Step 1: Create a database**
```bash
# Access MySQL container
docker exec -it mysql-with-volume mysql -uroot -proot

# Inside MySQL, create a database
mysql> CREATE DATABASE test_db;
mysql> SHOW DATABASES;
mysql> exit;
```

**Step 2: Remove the container**
```bash
docker stop mysql-with-volume
docker rm mysql-with-volume
```

**Step 3: Create a new container with the same volume**
```bash
docker run -d \
  --name mysql-new \
  -v my-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:latest
```

**Step 4: Verify data is still there**
```bash
docker exec -it mysql-new mysql -uroot -proot -e "SHOW DATABASES;"
```

**Output:**
```
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| test_db            |  ← Still there!
+--------------------+
```

🎉 **Success!** The database survived the container removal!

### Using Bind Mounts

Bind mounts let you mount a specific directory from your host into the container.

**Step 1: Create a directory on the host**
```bash
mkdir -p ~/docker-data/nginx
```

**Step 2: Run a container with a bind mount**
```bash
docker run -d \
  --name nginx-with-bind \
  -v ~/docker-data/nginx:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

**Step 3: Add a file to the mounted directory**
```bash
echo "<h1>Hello from Bind Mount!</h1>" > ~/docker-data/nginx/index.html
```

**Step 4: Access the web page**
```bash
curl http://localhost:8080
```

**Output:**
```html
<h1>Hello from Bind Mount!</h1>
```

The file you created on the host is immediately visible in the container!

### Removing Volumes

To remove a volume:

```bash
docker volume rm my-data
```

**Important**: You cannot remove a volume that's in use by a container. First remove the container, then remove the volume.

### Cleaning Up Unused Volumes

Over time, volumes accumulate. To remove all unused volumes:

```bash
docker volume prune
```

**Output:**
```
WARNING! This will remove all local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
old-volume
unused-volume

Total reclaimed space: 2.5GB
```

---

## Practical Examples

### Example 1: Persistent MySQL Database

Let's create a complete MySQL setup with persistent storage.

```bash
# Create a volume for MySQL data
docker volume create mysql-data

# Run MySQL with the volume
docker run -d \
  --name mysql-db \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret123 \
  -e MYSQL_DATABASE=myapp \
  -e MYSQL_USER=appuser \
  -e MYSQL_PASSWORD=apppass \
  -p 3306:3306 \
  mysql:8.0

# Wait for MySQL to start (about 30 seconds)
sleep 30

# Create some test data
docker exec -i mysql-db mysql -uroot -psecret123 <<EOF
USE myapp;
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
INSERT INTO users (name, email) VALUES 
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com');
EOF

# Verify data was created
docker exec mysql-db mysql -uroot -psecret123 -e "SELECT * FROM myapp.users;"
```

**Output:**
```
+----+-------+--------------------+
| id | name  | email              |
+----+-------+--------------------+
|  1 | Alice | alice@example.com  |
|  2 | Bob   | bob@example.com    |
+----+-------+--------------------+
```

Now, even if you stop and remove the container, the data remains in the `mysql-data` volume.

### Example 2: Development with Live Code Reload

Use bind mounts for development where you want changes on your host to immediately reflect in the container.

```bash
# Create a simple Node.js app directory
mkdir -p ~/my-node-app
cd ~/my-node-app

# Create a simple server
cat > server.js <<EOF
const http = require('http');
const fs = require('fs');

const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/html'});
  const content = fs.readFileSync('/app/index.html', 'utf8');
  res.end(content);
});

server.listen(3000, () => {
  console.log('Server running on port 3000');
});
EOF

# Create an HTML file
cat > index.html <<EOF
<!DOCTYPE html>
<html>
<head><title>My App</title></head>
<body>
  <h1>Hello from Docker!</h1>
  <p>Edit this file and refresh to see changes instantly.</p>
</body>
</html>
EOF

# Create a Dockerfile
cat > Dockerfile <<EOF
FROM node:18-alpine
WORKDIR /app
CMD ["node", "server.js"]
EOF

# Build the image
docker build -t my-node-app .

# Run with bind mount for live development
docker run -d \
  --name dev-app \
  -v $(pwd):/app \
  -p 3000:3000 \
  my-node-app
```

Now edit `index.html` on your host, and the changes are immediately visible in the container!

### Example 3: Sharing Data Between Containers

Multiple containers can share the same volume.

```bash
# Create a shared volume
docker volume create shared-data

# Container 1: Writes data
docker run -dit \
  --name writer \
  -v shared-data:/data \
  alpine \
  sh -c "while true; do date >> /data/log.txt; sleep 5; done"

# Container 2: Reads data
docker run -dit \
  --name reader \
  -v shared-data:/data \
  alpine \
  sh -c "while true; do tail -n 5 /data/log.txt; sleep 10; done"

# Check writer's output
docker logs writer

# Check reader's output (should see the same data)
docker logs reader
```

Both containers see the same `/data` directory through the shared volume!

### Example 4: Backup and Restore Volumes

Let's backup data from a volume and restore it later.

**Backup:**
```bash
# Create a backup of the mysql-data volume
docker run --rm \
  -v mysql-data:/data \
  -v $(pwd):/backup \
  alpine \
  tar czf /backup/mysql-backup.tar.gz -C /data .
```

This command:
- Runs a temporary container (`--rm`)
- Mounts the `mysql-data` volume to `/data`
- Mounts current directory to `/backup`
- Creates a compressed archive of the volume contents

**Restore:**
```bash
# Create a new volume
docker volume create mysql-data-restored

# Restore the backup to the new volume
docker run --rm \
  -v mysql-data-restored:/data \
  -v $(pwd):/backup \
  alpine \
  tar xzf /backup/mysql-backup.tar.gz -C /data
```

Now `mysql-data-restored` contains the same data as the original volume!

---

## Deep Dive

### Volume Drivers

Docker volumes use **drivers** to manage storage. The default is the `local` driver, but you can use third-party drivers for:

- **Cloud storage**: AWS EBS, Azure Disk, Google Persistent Disk
- **Network storage**: NFS, CIFS, GlusterFS
- **Specialized storage**: Ceph, Portworx, StorageOS

**Example with NFS:**
```bash
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/path/to/share \
  nfs-volume
```

### Volume Mount Options

You can specify additional options when mounting volumes:

#### Read-Only Mounts

Make a volume read-only inside the container:
```bash
docker run -v my-volume:/data:ro nginx
```

The `:ro` flag prevents the container from modifying the volume.

#### Bind Mount with Specific Permissions

```bash
docker run -v $(pwd)/data:/data:rw,z nginx
```

- `:rw` - Read-write (default)
- `:ro` - Read-only
- `:z` - SELinux relabeling for shared volumes
- `:Z` - SELinux relabeling for private volumes

### Volume Naming Conventions

**Named Volumes:**
```bash
docker run -v my-app-data:/data nginx
```

**Anonymous Volumes:**
```bash
docker run -v /data nginx
```

Docker generates a random name like `abc123def456...`

**Best Practice**: Always use named volumes for easier management!

### How Bind Mounts Differ from Volumes

| Aspect | Volume | Bind Mount |
|--------|--------|------------|
| **Creation** | `docker volume create` | Create directory on host |
| **Management** | Docker manages | Manual management |
| **Location** | `/var/lib/docker/volumes/` | Anywhere you specify |
| **Permissions** | Docker handles | Must set manually |
| **Portability** | High (portable across systems) | Low (path-dependent) |
| **Performance** | Optimized by Docker | Direct filesystem access |

---

## Trade-offs & Pitfalls

### Common Mistakes

#### 1. Forgetting to Use Volumes for Databases

**❌ Bad Practice:**
```bash
docker run -d mysql  # Data will be lost!
```

**✅ Best Practice:**
```bash
docker run -d -v mysql-data:/var/lib/mysql mysql
```

#### 2. Using Anonymous Volumes

**❌ Problem:**
```bash
docker run -v /var/lib/mysql mysql  # Creates volume with random name
```

Result: You get volumes named like `a1b2c3d4e5...` that are hard to identify.

**✅ Solution:**
```bash
docker run -v mysql-data:/var/lib/mysql mysql  # Clear, named volume
```

#### 3. Not Backing Up Volumes

**Pitfall**: Volumes persist across containers, but they're not automatically backed up.

**Solution**: Regularly backup important volumes:
```bash
# Backup
docker run --rm -v my-volume:/data -v $(pwd):/backup alpine \
  tar czf /backup/volume-backup.tar.gz -C /data .
```

#### 4. Sharing Volumes Without Understanding Concurrency

**❌ Danger:**
```bash
# Multiple MySQL containers sharing the same volume
docker run -v mysql-data:/var/lib/mysql mysql1
docker run -v mysql-data:/var/lib/mysql mysql2  # Data corruption risk!
```

**Why it's bad**: MySQL is not designed to have multiple instances writing to the same data directory simultaneously. This leads to data corruption.

**✅ Safe Sharing**: Only share volumes when the application is designed for it (e.g., shared static files, read-only data).

#### 5. Incorrect Path in Bind Mounts

**❌ Error:**
```bash
docker run -v ./data:/data nginx  # Relative path won't work reliably
```

**✅ Correct:**
```bash
docker run -v $(pwd)/data:/data nginx  # Absolute path
```

### Performance Considerations

#### Volume Performance

- **Volumes** on Linux have native performance (same as host filesystem)
- **Bind mounts** on Mac/Windows have slower performance due to file sharing overhead
- **tmpfs mounts** are fastest (in-memory) but volatile

#### When Performance Matters

For databases and high I/O applications:
- Use **volumes** (not bind mounts) in production
- Consider **dedicated volume drivers** for cloud deployments
- Monitor disk I/O with `docker stats`

### Security Trade-offs

#### Volume Permissions

Volumes inherit permissions from the container's process:
```bash
docker run -v my-volume:/data -u 1000:1000 alpine
```

The `-u` flag runs the container as user ID 1000, which affects volume permissions.

#### Bind Mount Security Risks

Bind mounts can expose host files to containers:
```bash
# DANGEROUS: Gives container access to entire host filesystem
docker run -v /:/host alpine
```

**Best Practice**: Only mount specific directories you need, never the entire filesystem.

---

## Mental Models & Analogies

### The Hotel Room Analogy (Revisited)

**Container without Volume:**
- Hotel room (container)
- Your belongings (data) stay in the room
- Check out (remove container) → Belongings thrown away

**Container with Volume:**
- Hotel room (container)
- Storage locker (volume) outside the room
- Put valuables in locker (persistent data)
- Check out → Locker remains, data safe
- Check into new room (new container) → Access same locker

### The USB Drive Analogy

Think of volumes as **USB drives**:
- You can **plug them into** different computers (containers)
- The data **stays on the drive**, not the computer
- You can **unplug** (remove container) and the drive keeps the data
- You can **plug it into another computer** (new container) and access the same data

### The Filing Cabinet Analogy

**Bind Mounts** are like a **shared filing cabinet**:
- The cabinet stays in one location (host directory)
- Multiple people (containers) can access it
- Changes by one person are immediately visible to others
- If someone moves the cabinet (changes host path), everyone loses access

---

## Troubleshooting Guide

### Issue 1: Volume Not Mounting

**Symptom:**
```bash
docker run -v my-volume:/data nginx
# Volume appears empty in container
```

**Diagnosis:**
- Volume name typo
- Volume doesn't exist
- Wrong path in container

**Solution:**
```bash
# Check if volume exists
docker volume ls | grep my-volume

# If not, create it
docker volume create my-volume

# Inspect to verify
docker volume inspect my-volume
```

### Issue 2: Permission Denied in Volume

**Symptom:**
```bash
docker run -v my-volume:/data alpine sh -c "echo test > /data/file.txt"
# sh: can't create /data/file.txt: Permission denied
```

**Diagnosis:**
- Container runs as non-root user
- Volume permissions don't match

**Solution:**
```bash
# Run container as root to fix permissions
docker run -v my-volume:/data alpine chown -R 1000:1000 /data

# Or run your app as root (less secure)
docker run -u 0 -v my-volume:/data your-app
```

### Issue 3: Bind Mount Shows Empty Directory

**Symptom:**
```bash
docker run -v $(pwd)/mydata:/data alpine ls /data
# Empty output, but mydata/ has files on host
```

**Diagnosis:**
- Wrong path (relative instead of absolute)
- SELinux blocking access (on RHEL/CentOS)

**Solution:**
```bash
# Use absolute path
docker run -v /full/path/to/mydata:/data alpine ls /data

# On SELinux systems, add :z flag
docker run -v $(pwd)/mydata:/data:z alpine ls /data
```

### Issue 4: Data Still Lost After Using Volume

**Symptom:**
```bash
docker run -v my-volume:/data mysql
# Stop and remove container
docker stop mysql && docker rm mysql
# Start new container
docker run -v my-volume:/data mysql
# Data is gone!
```

**Diagnosis:**
- Wrong volume path (not matching where MySQL stores data)
- Volume was deleted accidentally

**Solution:**
```bash
# MySQL stores data in /var/lib/mysql, not /data
docker run -v my-volume:/var/lib/mysql mysql

# Verify the volume still exists
docker volume ls | grep my-volume
```

### Issue 5: Cannot Remove Volume

**Symptom:**
```bash
docker volume rm my-volume
# Error: volume is in use
```

**Diagnosis:**
- A container is still using the volume (even if stopped)

**Solution:**
```bash
# Find containers using the volume
docker ps -a --filter volume=my-volume

# Remove those containers
docker rm -f container-name

# Now remove the volume
docker volume rm my-volume
```

### Issue 6: Slow Performance on Mac/Windows

**Symptom:**
- Bind mounts are very slow on macOS or Windows
- Applications feel sluggish

**Diagnosis:**
- File sharing overhead between host and VM (Docker Desktop uses a VM)

**Solutions:**
1. **Use named volumes instead of bind mounts:**
```bash
docker run -v my-volume:/data app  # Faster than bind mount
```

2. **Use delegated/cached mode (macOS only):**
```bash
docker run -v $(pwd):/data:delegated app
```

3. **Move heavy I/O operations to volumes:**
```bash
# Use volume for node_modules (heavy I/O)
docker run -v $(pwd):/app -v /app/node_modules app
```

---

## FAQs

### Q1: What's the difference between `-v` and `--mount`?

**A:** Both do the same thing, but syntax differs:

**Using `-v`:**
```bash
docker run -v my-volume:/data nginx
```

**Using `--mount`:**
```bash
docker run --mount source=my-volume,target=/data nginx
```

`--mount` is more explicit and verbose. `-v` is shorter and more common.

### Q2: Can I use volumes with Docker Compose?

**A:** Yes! Docker Compose makes volumes even easier:

```yaml
version: '3.8'
services:
  db:
    image: mysql
    volumes:
      - mysql-data:/var/lib/mysql

volumes:
  mysql-data:
```

### Q3: How do I see what's inside a volume?

**A:** Run a temporary container to explore the volume:

```bash
docker run --rm -it -v my-volume:/data alpine sh
# Inside container:
ls -la /data
```

### Q4: Are volumes backed up automatically?

**A:** No! Docker does not backup volumes automatically. You must:
- Manually backup volumes to cloud storage or external drives
- Use third-party backup tools
- Implement your own backup scripts

### Q5: Can I move a volume to another host?

**A:** Yes, by backing up and restoring:

**On source host:**
```bash
docker run --rm -v my-volume:/data -v $(pwd):/backup alpine \
  tar czf /backup/volume.tar.gz -C /data .
```

**On target host:**
```bash
docker volume create my-volume
docker run --rm -v my-volume:/data -v $(pwd):/backup alpine \
  tar xzf /backup/volume.tar.gz -C /data
```

### Q6: What happens if I specify the same volume in multiple containers?

**A:** All containers will share the same data. This can be:
- **Good**: Sharing static files, configuration files
- **Bad**: Multiple databases writing to the same volume (corruption!)

### Q7: How much disk space do volumes use?

**A:** Check volume size:
```bash
docker system df -v
```

This shows the size of each volume.

### Q8: Can I limit the size of a volume?

**A:** By default, no. But you can:
- Use volume drivers that support size limits
- Set up disk quotas on the host system
- Monitor with `docker system df`

---

## Key Takeaways

### Essential Concepts

1. **Containers are ephemeral** - Data is lost when containers are removed
2. **Volumes persist data** - Survive container restarts and removals
3. **Named volumes are best** - Easy to manage and portable
4. **Bind mounts for development** - Live code reloading
5. **Always volume databases** - Never run databases without volumes

### Critical Commands

```bash
# Create a volume
docker volume create volume-name

# List volumes
docker volume ls

# Inspect volume
docker volume inspect volume-name

# Use volume with container
docker run -v volume-name:/path container

# Use bind mount
docker run -v /host/path:/container/path container

# Remove volume
docker volume rm volume-name

# Clean up unused volumes
docker volume prune

# Backup volume
docker run --rm -v volume:/data -v $(pwd):/backup alpine \
  tar czf /backup/backup.tar.gz -C /data .
```

### Best Practices

1. ✅ **Always use volumes** for databases and persistent data
2. ✅ **Use named volumes** instead of anonymous volumes
3. ✅ **Backup important volumes** regularly
4. ✅ **Use bind mounts** for development, volumes for production
5. ✅ **Document volume requirements** in your project README
6. ❌ **Don't share volumes** between containers unless designed for it
7. ❌ **Don't use bind mounts** for databases in production
8. ❌ **Don't forget** to clean up unused volumes

---

## Practice Exercises

### Exercise 1: Basic Volume Creation and Usage

**Objective**: Create a volume and verify data persists across container removals.

**Tasks**:
1. Create a volume named `test-volume`
2. Run an Alpine container and write data to the volume
3. Remove the container
4. Run a new container with the same volume
5. Verify data is still there

**Solution**:
```bash
# Create volume
docker volume create test-volume

# Write data
docker run --rm -v test-volume:/data alpine \
  sh -c "echo 'Hello Volume!' > /data/test.txt"

# Read data from new container
docker run --rm -v test-volume:/data alpine cat /data/test.txt
# Output: Hello Volume!
```

### Exercise 2: MySQL with Persistent Storage

**Objective**: Set up MySQL with a volume and verify data persistence.

**Tasks**:
1. Create a volume for MySQL
2. Run MySQL with the volume
3. Create a database and table
4. Remove the MySQL container
5. Start a new MySQL container with the same volume
6. Verify the database still exists

**Solution**:
```bash
# Create volume
docker volume create mysql-storage

# Run MySQL
docker run -d --name mysql1 \
  -v mysql-storage:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Wait for MySQL to start
sleep 30

# Create database
docker exec mysql1 mysql -uroot -psecret -e "CREATE DATABASE testdb;"

# Remove container
docker rm -f mysql1

# Start new MySQL container
docker run -d --name mysql2 \
  -v mysql-storage:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Wait and verify
sleep 30
docker exec mysql2 mysql -uroot -psecret -e "SHOW DATABASES;" | grep testdb
```

### Exercise 3: Bind Mount for Live Development

**Objective**: Use bind mount to enable live code editing.

**Tasks**:
1. Create a simple HTML file on host
2. Run nginx with bind mount to serve the file
3. Edit the HTML file on host
4. Verify changes are immediately visible in container

**Solution**:
```bash
# Create directory and HTML file
mkdir -p ~/web-content
echo "<h1>Version 1</h1>" > ~/web-content/index.html

# Run nginx with bind mount
docker run -d --name web \
  -v ~/web-content:/usr/share/nginx/html:ro \
  -p 8080:80 \
  nginx

# Test
curl http://localhost:8080
# Output: <h1>Version 1</h1>

# Edit file
echo "<h1>Version 2 - Updated!</h1>" > ~/web-content/index.html

# Test again (no container restart needed!)
curl http://localhost:8080
# Output: <h1>Version 2 - Updated!</h1>
```

### Exercise 4: Backup and Restore a Volume

**Objective**: Practice backing up and restoring volume data.

**Tasks**:
1. Create a volume with some data
2. Backup the volume to a tar file
3. Create a new volume
4. Restore the backup to the new volume
5. Verify data matches

**Solution**:
```bash
# Create volume and add data
docker volume create original-volume
docker run --rm -v original-volume:/data alpine \
  sh -c "echo 'Important Data' > /data/important.txt"

# Backup
docker run --rm \
  -v original-volume:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .

# Create new volume
docker volume create restored-volume

# Restore
docker run --rm \
  -v restored-volume:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data

# Verify
docker run --rm -v restored-volume:/data alpine cat /data/important.txt
# Output: Important Data
```

### Exercise 5: Sharing Data Between Containers

**Objective**: Create two containers that share data through a volume.

**Tasks**:
1. Create a shared volume
2. Run a "writer" container that continuously writes timestamps
3. Run a "reader" container that reads the data
4. Verify both containers see the same data

**Solution**:
```bash
# Create shared volume
docker volume create shared-logs

# Writer container
docker run -d --name writer \
  -v shared-logs:/logs \
  alpine \
  sh -c "while true; do date >> /logs/timestamps.log; sleep 2; done"

# Reader container
docker run -d --name reader \
  -v shared-logs:/logs \
  alpine \
  sh -c "while true; do echo '=== Latest 3 entries ==='; tail -n 3 /logs/timestamps.log; sleep 5; done"

# Check logs
docker logs -f reader

# Cleanup
docker rm -f writer reader
docker volume rm shared-logs
```

---

## Summary

Docker Volumes are essential for building stateful applications in containers. They provide a robust, portable way to persist data beyond the lifecycle of individual containers.

Key principles:
- **Use volumes for all persistent data**, especially databases
- **Choose named volumes** for easier management
- **Bind mounts for development**, volumes for production
- **Regular backups** are your responsibility
- **Understand concurrency** when sharing volumes

In the next chapter, we'll explore **Docker Compose**, which will make managing multi-container applications with volumes and networks much easier. Docker Compose allows you to define your entire application stack—containers, networks, and volumes—in a single YAML file!
