# Chapter 06: Docker Networking - Connecting Containers for Communication

## Prerequisites

Before diving into Docker Networking, ensure you have:

- **Completed Previous Chapters**: Understanding of Docker architecture, installation, images, and containers from Chapters 2-5
- **Running Docker Environment**: Docker installed and running (either Docker Desktop locally or Docker Engine on a server)
- **Basic Networking Knowledge**: Familiarity with concepts like IP addresses, ports, and localhost
- **Multiple Containers Running**: Experience creating and running multiple Docker containers simultaneously
- **Command Line Proficiency**: Comfort using terminal commands for Docker operations
- **Understanding of Isolation**: Knowledge that Docker containers run in isolated environments by default

### Quick Prerequisites Check

Run these commands to verify your setup:
```bash
docker --version          # Should show Docker 20.x or higher
docker network ls         # Should list existing networks
docker ps                 # Should show running containers (if any)
```

---

## Introduction

### The Container Communication Challenge

Imagine you're building a modern web application. You have a Flask backend application running in one Docker container and a MySQL database running in another container. Both containers are running perfectly on your computer, doing their jobs independently. But here's the problem: **these containers are isolated islands—they cannot talk to each other by default.**

This is where Docker Networking comes into play. Docker Networking is the bridge that connects these isolated containers, allowing them to communicate, share data, and work together as a cohesive application system.

### Why Docker Networking Matters

In real-world applications, you rarely have just one container. You typically have:
- A **backend application** container (Python, Java, Node.js, etc.)
- A **database** container (MySQL, PostgreSQL, MongoDB, etc.)
- A **frontend** container (React, Angular, Vue.js, etc.)
- **Additional services** (Redis, Nginx, message queues, etc.)

All these containers need to communicate with each other to function as a complete application. Docker Networking provides the infrastructure to make this communication possible, secure, and efficient.

### What You'll Learn

In this comprehensive chapter, you will:
1. Understand the different types of Docker networks
2. Learn how to create, manage, and delete Docker networks
3. Connect containers to networks for communication
4. Build a two-tier application using Docker networking
5. Master network isolation and security concepts
6. Troubleshoot common networking issues

---

## Concept Overview

### Understanding Container Isolation

When you create a Docker container, it runs in complete isolation. This isolation is both a strength and a limitation:

**Strengths:**
- Security: Containers cannot interfere with each other
- Resource isolation: Each container has its own resources
- Predictability: Containers behave consistently

**Limitations:**
- Communication barrier: Containers cannot talk to each other by default
- Data sharing difficulty: Containers cannot easily share information
- Orchestration complexity: Managing multiple containers becomes challenging

### The Network Bridge Concept

Think of Docker networking as building bridges between islands. Each container is an island, and networks are the bridges connecting them. Without these bridges, containers remain isolated and cannot communicate.

```
┌──────────────┐         ┌──────────────┐
│   Flask      │         │   MySQL      │
│  Container   │◄───────►│  Container   │
└──────────────┘  Bridge └──────────────┘
     Island 1    Network     Island 2
```

### Network Drivers in Docker

Docker uses **network drivers** to implement different networking strategies. Each driver serves a specific purpose and use case. Understanding these drivers is crucial for effective container communication.

---

## Core Theory

### The Seven Types of Docker Networks

Docker supports seven different network driver types, though only four are commonly used in most applications:

#### 1. **Bridge Network** (Default)
- **What it is**: The default network driver that creates a private internal network on your host machine
- **How it works**: Creates a virtual bridge that connects containers to each other and to the host
- **When to use**: Most common use case for standalone containers on a single host
- **Key characteristic**: Containers can communicate with each other using IP addresses or container names

#### 2. **Host Network**
- **What it is**: Removes network isolation between container and host
- **How it works**: Container shares the host's network stack directly—no network translation
- **When to use**: When you need maximum network performance
- **Key characteristic**: Container's port 80 = Host's port 80 (no port mapping needed)

#### 3. **None Network**
- **What it is**: Completely disables networking for the container
- **How it works**: Container has no network interface except localhost
- **When to use**: For containers that perform computation without needing network access
- **Key characteristic**: Maximum isolation—no internet, no container communication

#### 4. **Custom Bridge (User-Defined Bridge)**
- **What it is**: A bridge network you create and configure yourself
- **How it works**: Similar to default bridge but with better features
- **When to use**: Production applications, better DNS resolution, network isolation
- **Key characteristic**: Automatic DNS resolution using container names

#### 5. **Overlay Network** (Advanced)
- **What it is**: Spans multiple Docker hosts in a cluster
- **How it works**: Creates a distributed network across multiple machines
- **When to use**: Docker Swarm or multi-host deployments
- **Not commonly used today**: Kubernetes has replaced Docker Swarm for most use cases

#### 6. **Macvlan Network** (Advanced)
- **What it is**: Assigns MAC addresses to containers
- **How it works**: Containers appear as physical devices on your network
- **When to use**: Legacy applications that expect physical network presence
- **Rarely used**: Specific use cases only

#### 7. **IPvlan Network** (Advanced)
- **What it is**: Similar to Macvlan but uses IP addresses instead of MAC addresses
- **How it works**: Provides IP-level virtualization
- **When to use**: Advanced networking scenarios
- **Rarely used**: Specific use cases only

### Focus on the Essential Four

For most applications, you only need to understand and use:
- **Bridge** (default network)
- **Host** (high performance)
- **None** (complete isolation)
- **Custom Bridge** (user-defined, production-ready)

The last three (Overlay, Macvlan, IPvlan) are for specialized scenarios with Docker Swarm or advanced networking requirements.

### How Docker Networks Enable Communication

When containers are on the same network:
1. They can **resolve each other by name** (automatic DNS)
2. They can **communicate using internal IP addresses**
3. They can **share data through network calls**
4. They remain **isolated from containers on other networks**

---

## Step-by-Step Walkthrough

### Listing Existing Docker Networks

Let's start by examining the networks that already exist in your Docker environment.

```bash
docker network ls
```

**Expected Output:**
```
NETWORK ID     NAME      DRIVER    SCOPE
a1b2c3d4e5f6   bridge    bridge    local
f6e5d4c3b2a1   host      host      local
1a2b3c4d5e6f   none      null      local
```

**What you see:**
- **bridge**: The default bridge network (created automatically)
- **host**: The host network driver
- **none**: The null driver for no networking

These three networks are created by Docker automatically and are always present.

### Creating a Custom Bridge Network

Let's create your own custom network for connecting containers.

```bash
docker network create my-network
```

**Output:**
```
9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f
```

This long string is the network ID. Now verify it was created:

```bash
docker network ls
```

**Output:**
```
NETWORK ID     NAME         DRIVER    SCOPE
a1b2c3d4e5f6   bridge       bridge    local
f6e5d4c3b2a1   host         host      local
9e8d7c6b5a4f   my-network   bridge    local
f6e5d4c3b2a1   none         null      local
```

Notice `my-network` is now listed with the `bridge` driver!

### Creating a Network with a Specific Driver

You can explicitly specify which driver to use:

```bash
docker network create --driver bridge my-custom-bridge
```

or simply:

```bash
docker network create -d bridge my-custom-bridge
```

### Inspecting a Network

To see detailed information about a network:

```bash
docker network inspect my-network
```

**Sample Output:**
```json
[
    {
        "Name": "my-network",
        "Id": "9e8d7c6b5a4f3e2d1c0b9a8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f",
        "Created": "2025-12-30T10:30:45.123456789Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Config": [
                {
                    "Subnet": "172.18.0.0/16",
                    "Gateway": "172.18.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]
```

**Key information:**
- **Subnet**: The IP address range for this network (172.18.0.0/16)
- **Gateway**: The gateway IP address (172.18.0.1)
- **Containers**: List of containers connected to this network (currently empty)

### Running Containers on a Specific Network

When you run a container, you can specify which network it should use:

```bash
docker run -d --name web-app --network my-network nginx
```

This command:
- Runs an nginx container
- Names it `web-app`
- Connects it to `my-network`
- Runs in detached mode (`-d`)

### Connecting an Existing Container to a Network

If you have a running container that you want to add to a network:

```bash
docker network connect my-network existing-container-name
```

### Disconnecting a Container from a Network

To remove a container from a network:

```bash
docker network disconnect my-network container-name
```

### Removing a Network

To delete a network you created:

```bash
docker network rm my-network
```

**Note**: You cannot remove a network if containers are still connected to it. First disconnect or stop the containers, then remove the network.

---

## Practical Examples

### Example 1: Two Containers Communicating on a Custom Network

Let's create two containers and enable them to communicate using a custom network.

**Step 1: Create a custom network**
```bash
docker network create app-network
```

**Step 2: Run a MySQL database container on that network**
```bash
docker run -d \
  --name mysql-db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=root123 \
  -e MYSQL_DATABASE=myapp \
  mysql:latest
```

**Step 3: Run a web application container on the same network**
```bash
docker run -d \
  --name web-app \
  --network app-network \
  -e DATABASE_HOST=mysql-db \
  -e DATABASE_USER=root \
  -e DATABASE_PASSWORD=root123 \
  -p 8080:8080 \
  myapp:latest
```

**What's happening:**
- Both containers are on `app-network`
- The web app can reach the database using the hostname `mysql-db`
- Docker's built-in DNS resolves `mysql-db` to the MySQL container's IP address
- No need for IP addresses—container names work as hostnames!

### Example 2: Accessing a Container from Inside Another Container

Let's verify that containers can communicate on the same network.

**Step 1: Run two Alpine Linux containers on the same network**
```bash
# Create network
docker network create test-network

# Run first container
docker run -dit --name container1 --network test-network alpine

# Run second container  
docker run -dit --name container2 --network test-network alpine
```

**Step 2: Access container1 from container2**
```bash
# Execute a shell in container2
docker exec -it container2 sh

# Inside container2, ping container1 by name
ping container1
```

**Output:**
```
PING container1 (172.18.0.2): 56 data bytes
64 bytes from 172.18.0.2: seq=0 ttl=64 time=0.123 ms
64 bytes from 172.18.0.2: seq=1 ttl=64 time=0.156 ms
```

This confirms that **container2 can reach container1 using its name** as the hostname!

### Example 3: Using the Host Network

When you use the host network, the container shares the host's network interface directly.

```bash
docker run -d --name nginx-host --network host nginx
```

**What happens:**
- Nginx runs on the container
- But it's accessible directly on the **host's port 80**
- No need for `-p` port mapping
- The container sees the same network interfaces as the host

**Access the application:**
```bash
curl http://localhost:80
```

The nginx welcome page appears because the container's port 80 **is** the host's port 80.

### Example 4: Isolated Container with No Network

Sometimes you need a container that has no network access at all.

```bash
docker run -dit --name isolated --network none alpine
```

**Verify isolation:**
```bash
docker exec -it isolated sh
# Inside the container
ping google.com  # Will fail - no network!
```

This is useful for:
- Batch processing jobs
- Containers that only need to process files
- Security-sensitive workloads that shouldn't access the network

---

## Deep Dive

### How Docker DNS Works

When you create a custom bridge network, Docker provides a built-in DNS server. This DNS server:

1. **Maps container names to IP addresses**
   - Each container gets an entry: `container-name` → `172.18.0.x`

2. **Automatically updates when containers start/stop**
   - New containers are registered immediately
   - Stopped containers are removed from DNS

3. **Only works on user-defined networks**
   - The default bridge network does NOT have automatic DNS
   - You must create a custom bridge to get DNS resolution

**Example:**
```bash
# Create custom network with DNS
docker network create my-app-network

# Run MySQL - will be resolvable as "mysql-db"
docker run -d --name mysql-db --network my-app-network mysql

# Run Flask app - can connect to "mysql-db" by name
docker run -d --name flask-app --network my-app-network \
  -e DB_HOST=mysql-db \
  my-flask-app
```

In the Flask application code, you can use `mysql-db` as the hostname:
```python
import mysql.connector

db = mysql.connector.connect(
    host="mysql-db",  # Container name as hostname!
    user="root",
    password="password"
)
```

### Default Bridge vs Custom Bridge

| Feature | Default Bridge | Custom Bridge |
|---------|---------------|---------------|
| **Creation** | Automatic | Manual (`docker network create`) |
| **DNS Resolution** | ❌ No (must use IP) | ✅ Yes (use container names) |
| **Isolation** | Limited | Better control |
| **Configuration** | Limited | Highly customizable |
| **Production Use** | Not recommended | ✅ Recommended |

**Always use custom bridge networks for production applications!**

### Network Isolation and Security

Containers on different networks are **isolated** from each other:

```bash
# Create two separate networks
docker network create network-a
docker network create network-b

# Run containers on different networks
docker run -d --name app1 --network network-a nginx
docker run -d --name app2 --network network-b nginx
```

**Result**: `app1` CANNOT communicate with `app2` because they're on different networks. This provides security through network segmentation.

**To allow communication**, connect a container to multiple networks:
```bash
docker network connect network-b app1
```

Now `app1` can communicate with both `network-a` and `network-b` containers.

### Port Publishing and Networks

Port publishing (`-p` flag) is independent of networking:

```bash
docker run -d --name web \
  --network my-network \
  -p 8080:80 \
  nginx
```

- `-p 8080:80`: Makes container port 80 accessible on host port 8080
- `--network my-network`: Connects to internal network
- Other containers on `my-network` can access `web:80` directly
- External clients must use `host-ip:8080`

### IPtables and Docker Networking

Docker uses **iptables** (Linux firewall rules) to manage networking:

- Creates NAT rules for port publishing
- Sets up forwarding rules between containers
- Manages network isolation between networks

You can view these rules:
```bash
sudo iptables -t nat -L -n
```

---

## Trade-offs & Pitfalls

### Common Mistakes

#### 1. Using Container IP Addresses Instead of Names

**❌ Bad Practice:**
```bash
# Hardcoding IP addresses
docker run -e DB_HOST=172.18.0.5 my-app
```

**✅ Best Practice:**
```bash
# Using container names
docker run -e DB_HOST=mysql-db --network my-network my-app
```

**Why?** IP addresses can change when containers restart. Names are stable and work reliably.

#### 2. Forgetting to Use Custom Networks

**❌ Problem:**
```bash
# Using default bridge - no DNS resolution
docker run --name db mysql
docker run --name app my-app  # Cannot reach "db" by name!
```

**✅ Solution:**
```bash
# Create and use custom network
docker network create my-network
docker run --name db --network my-network mysql
docker run --name app --network my-network my-app  # Can reach "db"!
```

#### 3. Not Removing Unused Networks

**Pitfall**: Networks accumulate over time and clutter your system.

**Solution**: Regularly clean up:
```bash
docker network prune  # Remove all unused networks
```

#### 4. Running Everything on the Host Network

**❌ Bad Practice:**
```bash
docker run --network host mysql
docker run --network host nginx
docker run --network host redis
```

**Problems:**
- Port conflicts (all services share host ports)
- No isolation between services
- Security risks

**✅ Better Approach:**
```bash
# Each service on isolated network
docker network create service-network
docker run --network service-network mysql
docker run --network service-network nginx
docker run --network service-network redis
```

### Performance Considerations

#### Bridge Network Performance

- **Bridge networks have slight overhead** due to NAT and virtual interfaces
- For most applications, this overhead is negligible (< 5% latency)
- Only consider alternatives if you have high-performance requirements

#### Host Network Performance

- **Host network has zero networking overhead**
- Use when you need maximum performance
- Trade-off: Loss of isolation and portability

### Security Trade-offs

#### Network Isolation vs Convenience

More networks = Better isolation but more complexity

**Microservices Pattern:**
```bash
# Frontend network
docker network create frontend-network

# Backend network  
docker network create backend-network

# Database network
docker network create database-network

# API gateway connects to both frontend and backend
docker run --name api \
  --network frontend-network \
  --network backend-network \
  api-gateway
```

---

## Mental Models & Analogies

### The Office Building Analogy

Think of Docker networking as an office building:

- **Each container is an office room** (isolated workspace)
- **Networks are the hallways** connecting different rooms
- **The default bridge is the main hallway** (everyone can walk through, but no nameplates)
- **Custom networks are labeled hallways** (rooms have name tags, easy to find)
- **Host network is removing the walls** (your office is the entire building)
- **None network is a sealed room** (no doors, completely isolated)

When you want Office A to collaborate with Office B:
1. Put them both on the same hallway (network)
2. Use the nameplate (container name) to find them
3. They can now communicate through the hallway

### The Island Chain Analogy

Imagine each container as an island:

- **By default, islands are isolated** (no communication)
- **Networks are bridges** connecting islands
- **Custom networks have signposts** (container names)
- **Different networks are different island groups** (isolated from each other)
- **Host network merges your island with the mainland** (shared territory)

### The Phone System Analogy

- **Containers are houses** with phones inside
- **Default bridge network is like old phones** (you need to remember phone numbers/IPs)
- **Custom networks are like modern phones** (you can call by name from contacts)
- **Host network is like using the landlord's phone** (shared line with the host)
- **None network is like no phone service** (completely disconnected)

---

## Troubleshooting Guide

### Issue 1: Containers Cannot Communicate by Name

**Symptom:**
```bash
docker exec app ping database
# ping: bad address 'database'
```

**Diagnosis:**
- Containers are likely on the default bridge network
- Default bridge does not provide DNS resolution

**Solution:**
```bash
# Create custom network
docker network create my-network

# Reconnect containers to custom network
docker network connect my-network app
docker network connect my-network database

# Test again
docker exec app ping database  # Should work now!
```

### Issue 2: Port Already in Use

**Symptom:**
```bash
docker run -p 8080:80 nginx
# Error: port is already allocated
```

**Diagnosis:**
- Another container or process is using port 8080 on the host

**Solution 1:** Find what's using the port
```bash
# On Linux
sudo lsof -i :8080

# On Mac/Linux
sudo netstat -tuln | grep 8080
```

**Solution 2:** Use a different host port
```bash
docker run -p 8081:80 nginx  # Use 8081 instead
```

**Solution 3:** Stop the conflicting container
```bash
docker ps  # Find container using the port
docker stop container-name
```

### Issue 3: Container Can't Reach the Internet

**Symptom:**
```bash
docker exec container ping 8.8.8.8
# Network unreachable
```

**Diagnosis:**
- Container is on the `none` network
- Docker network configuration issue

**Solution:**
```bash
# Check container's network
docker inspect container-name | grep NetworkMode

# If it's "none", reconnect to bridge
docker network connect bridge container-name

# Or restart with proper network
docker rm container-name
docker run --name container-name --network bridge image-name
```

### Issue 4: DNS Resolution Not Working

**Symptom:**
```bash
docker exec app curl http://database:3306
# Could not resolve host: database
```

**Diagnosis Checklist:**
1. Are both containers on the same custom network?
2. Are you using the correct container name?
3. Is the target container running?

**Solution:**
```bash
# Verify both containers are on same network
docker network inspect my-network

# Should show both containers listed
# If not, connect the missing container:
docker network connect my-network database

# Verify container names
docker ps --format "{{.Names}}"
```

### Issue 5: Slow Network Performance

**Symptom:**
- High latency between containers
- Slow database queries

**Diagnosis:**
```bash
# Test network latency
docker exec app ping -c 10 database

# Check for packet loss and high latency
```

**Solutions:**

1. **Use host network for high-performance needs:**
```bash
docker run --network host high-performance-app
```

2. **Ensure containers are on the same host** (for multi-host setups)

3. **Check host system resources:**
```bash
docker stats  # Monitor CPU/memory usage
```

### Issue 6: Network Not Found

**Symptom:**
```bash
docker run --network my-network nginx
# network my-network not found
```

**Solution:**
```bash
# List existing networks
docker network ls

# Create the missing network
docker network create my-network
```

### Issue 7: Cannot Remove Network

**Symptom:**
```bash
docker network rm my-network
# Error: network my-network has active endpoints
```

**Diagnosis:**
- Containers are still connected to the network

**Solution:**
```bash
# Find containers on the network
docker network inspect my-network

# Disconnect each container
docker network disconnect my-network container1
docker network disconnect my-network container2

# Now remove the network
docker network rm my-network
```

---

## FAQs

### Q1: What's the difference between bridge and host networking?

**A:** 
- **Bridge network**: Containers have their own network namespace, isolated from the host. You map ports explicitly (`-p 8080:80`).
- **Host network**: Container shares the host's network namespace. No port mapping needed—container port = host port.

Use bridge for isolation, host for maximum performance.

### Q2: Can containers on different networks communicate?

**A:** No, by default containers on different networks cannot communicate. This provides network isolation for security.

To enable communication, connect one container to both networks:
```bash
docker network connect network-b container-from-network-a
```

### Q3: Do I need to create a new network for every project?

**A:** Yes, it's a best practice to create a dedicated network for each project or set of related containers. This provides:
- Better organization
- Network isolation between projects
- Clear separation of concerns

### Q4: How many networks can a container be on?

**A:** A container can be connected to **multiple networks simultaneously**. This is useful for containers that need to communicate with different groups of services.

### Q5: What happens to container networking when I restart Docker?

**A:** 
- Custom networks persist across Docker daemon restarts
- Container network configurations are restored when containers restart
- IP addresses may change, but DNS names remain consistent on custom networks

### Q6: Can I use Docker networking with Docker Compose?

**A:** Yes! Docker Compose automatically creates a custom network for your services. You can also define custom networks in your `docker-compose.yml`:

```yaml
networks:
  frontend:
  backend:

services:
  web:
    networks:
      - frontend
  api:
    networks:
      - frontend
      - backend
  database:
    networks:
      - backend
```

### Q7: How do I see the IP address of a container?

**A:** 
```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container-name
```

But remember: **use container names, not IP addresses** for communication!

### Q8: What's the subnet of a Docker network?

**A:** Each Docker network gets a subnet from the IP range `172.17.0.0/16` to `172.31.0.0/16`. You can inspect a network to see its subnet:

```bash
docker network inspect my-network | grep Subnet
```

### Q9: Can containers on the same network access each other's ports?

**A:** Yes! Containers on the same network can access each other's **exposed ports** directly without port mapping. For example:
- Container A exposes port 3306 (MySQL)
- Container B on same network can connect to `containerA:3306`
- No `-p` flag needed for inter-container communication

### Q10: Is Docker networking secure?

**A:** Yes, Docker networking provides good isolation:
- Containers on different networks cannot communicate
- Network traffic is isolated within each network
- You can further enhance security with firewalls and network policies

---

## Key Takeaways

### Essential Concepts to Remember

1. **Containers are isolated by default** - They need networks to communicate
2. **Default bridge has no DNS** - Always create custom bridge networks for production
3. **Container names work as hostnames** - On custom networks, use names instead of IPs
4. **Multiple networks provide isolation** - Separate networks for different parts of your application
5. **Host network removes isolation** - Use for performance, lose security
6. **None network provides maximum isolation** - For containers that don't need network access

### Critical Commands

```bash
# List networks
docker network ls

# Create a network
docker network create my-network

# Inspect a network
docker network inspect my-network

# Run container on a network
docker run --network my-network container-name

# Connect existing container to network
docker network connect my-network existing-container

# Remove a network
docker network rm my-network

# Clean up unused networks
docker network prune
```

### Best Practices

1. ✅ **Always use custom bridge networks** for production applications
2. ✅ **Use container names** for inter-container communication
3. ✅ **Create separate networks** for different components (frontend, backend, database)
4. ✅ **Document your network architecture** in your project README
5. ✅ **Clean up unused networks** regularly with `docker network prune`
6. ❌ **Avoid using default bridge** for applications
7. ❌ **Don't hardcode IP addresses** in your application code
8. ❌ **Don't use host network** unless you have a specific performance requirement

### When to Use Each Network Type

| Network Type | Use Case |
|--------------|----------|
| **Custom Bridge** | Default choice for most applications |
| **Host** | High-performance applications, monitoring tools |
| **None** | Batch processing, isolated computation |
| **Overlay** | Multi-host Docker Swarm deployments (rare) |

---

## Practice Exercises

### Exercise 1: Basic Network Creation and Container Communication

**Objective**: Create a network and run two containers that can communicate.

**Tasks**:
1. Create a custom network called `test-network`
2. Run two Alpine containers on this network
3. Verify they can ping each other by name

**Solution**:
```bash
# Step 1: Create network
docker network create test-network

# Step 2: Run first container
docker run -dit --name alpine1 --network test-network alpine

# Step 3: Run second container
docker run -dit --name alpine2 --network test-network alpine

# Step 4: Test communication
docker exec alpine1 ping -c 3 alpine2
```

### Exercise 2: Multi-Container Web Application

**Objective**: Create a network architecture for a web application with database.

**Tasks**:
1. Create a custom network called `webapp-network`
2. Run a MySQL database container
3. Run a web application container that connects to the database
4. Verify the connection works

**Solution**:
```bash
# Create network
docker network create webapp-network

# Run MySQL
docker run -d \
  --name mysql-db \
  --network webapp-network \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=webapp \
  mysql:8.0

# Wait for MySQL to be ready (about 30 seconds)
sleep 30

# Run a simple web app (replace with your image)
docker run -d \
  --name webapp \
  --network webapp-network \
  -e DB_HOST=mysql-db \
  -e DB_USER=root \
  -e DB_PASSWORD=secret \
  -e DB_NAME=webapp \
  -p 8080:8080 \
  your-webapp-image
```

### Exercise 3: Network Isolation

**Objective**: Demonstrate network isolation by creating two separate networks.

**Tasks**:
1. Create two networks: `network-a` and `network-b`
2. Run a container on `network-a` and another on `network-b`
3. Try to ping between them (should fail)
4. Connect one container to both networks
5. Verify communication now works

**Solution**:
```bash
# Create networks
docker network create network-a
docker network create network-b

# Run containers on separate networks
docker run -dit --name container-a --network network-a alpine
docker run -dit --name container-b --network network-b alpine

# Try to ping (will fail)
docker exec container-a ping -c 3 container-b
# Error: bad address 'container-b'

# Connect container-a to network-b
docker network connect network-b container-a

# Now ping works!
docker exec container-a ping -c 3 container-b
```

### Exercise 4: Host vs Bridge Performance Comparison

**Objective**: Compare performance between host and bridge networking.

**Tasks**:
1. Run nginx on bridge network
2. Run nginx on host network
3. Benchmark response times
4. Compare the results

**Solution**:
```bash
# Run nginx on bridge network
docker run -d --name nginx-bridge -p 8080:80 nginx

# Run nginx on host network
docker run -d --name nginx-host --network host nginx

# Benchmark bridge network
ab -n 10000 -c 100 http://localhost:8080/

# Benchmark host network (assumes nginx runs on port 80)
ab -n 10000 -c 100 http://localhost:80/

# Compare results (host should be slightly faster)
```

### Exercise 5: Troubleshooting Network Issues

**Objective**: Practice diagnosing and fixing common network problems.

**Scenario**: You have a Flask app that can't connect to MySQL.

**Tasks**:
1. Identify the problem
2. Fix the network configuration
3. Verify the solution

**Setup (intentionally broken)**:
```bash
# Run MySQL on default bridge
docker run -d --name mysql mysql

# Run Flask app trying to connect to "mysql"
docker run -d --name flask-app -e DB_HOST=mysql your-flask-app
```

**Solution**:
```bash
# Problem: Containers are on default bridge (no DNS)
# Solution: Move to custom network

# Step 1: Create custom network
docker network create app-network

# Step 2: Reconnect MySQL
docker network connect app-network mysql

# Step 3: Reconnect Flask app
docker network connect app-network flask-app

# Step 4: Restart Flask app to reload env variables
docker restart flask-app

# Verify connection works
docker logs flask-app
```

### Exercise 6: Clean Up All Networks

**Objective**: Practice proper network cleanup and management.

**Tasks**:
1. List all networks
2. Identify unused networks
3. Remove them safely

**Solution**:
```bash
# List all networks
docker network ls

# See which networks have no containers
docker network inspect $(docker network ls -q) | grep -A 5 "Containers"

# Remove all unused networks
docker network prune

# Confirm
docker network ls
```

---

## Summary

Docker Networking is the foundation for building multi-container applications. By understanding the different network types—especially custom bridge networks—you can create isolated, secure, and efficient container communication architectures.

The key principles are:
- **Use custom bridge networks** for automatic DNS resolution
- **Connect containers to the same network** to enable communication
- **Use container names** as hostnames for reliable addressing
- **Separate networks** provide security through isolation

In the next chapter, we'll explore Docker Volumes and Storage, which will allow us to persist data across container restarts and share data between containers. Combined with networking, volumes complete the foundation for building production-ready containerized applications.
