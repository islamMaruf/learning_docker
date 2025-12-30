# Chapter 13: Production Deployment with Domain Mapping

## Prerequisites

Before deploying to production, ensure you have:

**Required Knowledge:**
- Docker fundamentals (Chapters 1-10)
- Three-tier application architecture (Chapter 12)
- Basic understanding of DNS and domains
- Linux server administration basics

**Tools and Accounts:**
- Cloud server (AWS EC2, DigitalOcean, etc.)
- Domain name from registrar (GoDaddy, Namecheap, etc.)
- SSH access to server
- Basic knowledge of firewall rules

**Completed Setup:**
- Working Docker application locally
- docker-compose.yml file tested
- Application code in Git repository
- Domain name purchased

This chapter guides you through deploying your containerized application to production with a custom domain name and proper configuration.

---

## Introduction

You've built an amazing application that works perfectly on your local machine. Now comes the exciting (and sometimes nerve-wracking) moment: **deploying to production**. This means making your application available to the world through a real domain name like `myapp.yourdomain.com`.

### The Production Reality

Development and production are vastly different environments:

**Development:**
- `localhost` and `127.0.0.1`
- Debugging tools enabled
- Single user (you)
- Frequent restarts acceptable
- Security less critical

**Production:**
- Real domain names
- Debugging disabled
- Multiple concurrent users
- 99.9% uptime expected
- Security is paramount

### What We'll Accomplish

By the end of this chapter, you'll have:

1. **Cloud Server**: Running on AWS EC2 or similar
2. **Docker Deployment**: Application running in containers
3. **Domain Configuration**: Custom domain pointing to your server
4. **Nginx Reverse Proxy**: Handling web traffic professionally
5. **SSL/HTTPS**: (Optional but recommended)
6. **Monitoring**: Basic health checks and logging

### Real-World Deployment Story

In the video tutorial, we witnessed a **real production deployment** with all its challenges:
- Server provisioning and Docker installation
- Application deployment with docker-compose
- DNS configuration with GoDaddy
- Nginx reverse proxy setup
- Troubleshooting connectivity issues
- Final successful deployment at `docker.trainwithshubham.com`

We'll follow this same journey, learning from the mistakes and successes.

---

## Concept Overview

### Production Deployment Architecture

```
Internet
    │
    ▼
┌─────────────────────────────────────────────┐
│         Domain Name (DNS)                    │
│    docker.yourdomain.com                     │
│           ↓                                  │
│    Resolves to: 52.23.45.67 (Server IP)     │
└─────────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────────┐
│    Cloud Server (AWS EC2)                    │
│                                               │
│  ┌─────────────────────────────────────┐    │
│  │   Firewall (Security Group)         │    │
│  │   - Allow: 80 (HTTP)                │    │
│  │   - Allow: 443 (HTTPS)              │    │
│  │   - Allow: 22 (SSH)                 │    │
│  └─────────────────────────────────────┘    │
│                                               │
│  ┌─────────────────────────────────────┐    │
│  │   Docker Containers                 │    │
│  │                                     │    │
│  │   ┌─────────┐    ┌──────────┐     │    │
│  │   │  Nginx  │───▶│  Django  │     │    │
│  │   │  :80    │    │  :8000   │     │    │
│  │   └─────────┘    └────┬─────┘     │    │
│  │                       │            │    │
│  │                       ▼            │    │
│  │                  ┌─────────┐      │    │
│  │                  │  MySQL  │      │    │
│  │                  │  :3306  │      │    │
│  │                  └─────────┘      │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

### Traffic Flow

```
User Types: docker.yourdomain.com
     ↓
DNS Lookup: Returns 52.23.45.67
     ↓
Browser Connects: http://52.23.45.67
     ↓
Server Firewall: Allows port 80
     ↓
Nginx Container: Receives request on port 80
     ↓
Reverse Proxy: Forwards to django:8000
     ↓
Django: Processes request, queries MySQL
     ↓
Response: Flows back through same path
     ↓
User Sees: Web application
```

### DNS Configuration Process

**Domain Name System (DNS)** translates human-readable domain names to IP addresses:

```
Step 1: Purchase Domain
        yourdomain.com from GoDaddy

Step 2: Create Subdomain
        docker.yourdomain.com

Step 3: Add A Record
        docker → 52.23.45.67 (Server IP)

Step 4: DNS Propagation
        Worldwide DNS servers update (5-60 minutes)

Step 5: Access
        Users can reach your app via domain
```

### Nginx as Reverse Proxy

**Why Nginx in Production?**

```
Without Nginx (Direct Access):
User → Django:8000
- Exposes internal port
- No caching
- Limited security
- No SSL termination
- Poor static file serving

With Nginx:
User → Nginx:80 → Django:8000
- Standard HTTP port (80)
- Caching enabled
- SSL termination
- Security headers
- Efficient static files
- Load balancing ready
```

---

## Core Theory

### Cloud Server Fundamentals

**Why Cloud Servers?**
- **Scalability**: Add resources as needed
- **Reliability**: 99.9%+ uptime SLA
- **Global reach**: Data centers worldwide
- **Pay-as-you-go**: No upfront hardware costs
- **Managed services**: Backups, monitoring, etc.

**Popular Cloud Providers:**

| Provider | Service | Best For |
|----------|---------|----------|
| AWS | EC2 | Enterprise, full ecosystem |
| Google Cloud | Compute Engine | Data/ML workloads |
| DigitalOcean | Droplets | Simplicity, developers |
| Azure | Virtual Machines | Microsoft ecosystem |
| Linode | Compute Instances | Cost-effective |

**Server Specifications for Docker:**

**Minimum Requirements:**
- CPU: 1 vCPU
- RAM: 1 GB
- Storage: 20 GB SSD
- Network: 1 TB transfer
- **Cost**: ~$5-10/month

**Recommended for Production:**
- CPU: 2+ vCPUs
- RAM: 4+ GB
- Storage: 40+ GB SSD
- Network: Unlimited transfer
- **Cost**: ~$20-40/month

### DNS Record Types

**A Record (Address Record):**
```
docker.yourdomain.com → 52.23.45.67
```
Maps domain name to IPv4 address. This is what we'll use.

**CNAME Record (Canonical Name):**
```
www.yourdomain.com → yourdomain.com
```
Alias for another domain name.

**MX Record (Mail Exchange):**
```
yourdomain.com → mail.yourdomain.com
```
Specifies mail servers.

**TXT Record:**
```
yourdomain.com → "verification=abc123"
```
Text data for verification, SPF, etc.

**For Our Deployment:**
We'll create an **A Record** pointing our subdomain to the server IP address.

### DNS TTL (Time To Live)

**TTL** determines how long DNS information is cached:

```
TTL = 600 seconds (10 minutes)
- DNS resolvers cache for 10 minutes
- Changes take effect within 10 minutes
- Good for testing/frequent changes

TTL = 3600 seconds (1 hour)
- Standard production setting
- Balance between speed and flexibility

TTL = 86400 seconds (24 hours)
- Very stable, rarely changing
- Slower propagation of changes
```

**Best Practice:**
- Set low TTL (600s) before making changes
- Make DNS changes
- After propagation, increase TTL to 3600s

### Nginx Configuration Anatomy

**Basic Reverse Proxy:**
```nginx
server {
    listen 80;
    server_name docker.yourdomain.com;
    
    location / {
        proxy_pass http://django_app:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Configuration Breakdown:**

**listen 80**: Listen on HTTP port
**server_name**: Domain name to respond to
**location /**: Match all requests
**proxy_pass**: Forward to backend service
**proxy_set_header**: Preserve client information

### Security Groups and Firewalls

**Security Group Rules:**

```
Inbound Rules:
┌──────┬──────┬──────────┬─────────────┐
│ Type │ Port │ Source   │ Description │
├──────┼──────┼──────────┼─────────────┤
│ SSH  │ 22   │ Your IP  │ Admin       │
│ HTTP │ 80   │ 0.0.0.0/0│ Web traffic │
│ HTTPS│ 443  │ 0.0.0.0/0│ Secure web  │
└──────┴──────┴──────────┴─────────────┘

Outbound Rules:
Allow all (for updates, downloads, etc.)
```

**Why Restrict SSH?**
- Limit access to your IP only
- Prevents brute-force attacks
- Essential security practice

### Container vs VM Deployment

**Virtual Machine Approach:**
```
Server
  └── Ubuntu OS
      ├── Python
      ├── MySQL
      ├── Nginx
      └── Your App Code
```
- Heavy resource usage
- Harder to replicate
- Complex dependencies

**Container Approach:**
```
Server
  └── Ubuntu OS
      └── Docker
          ├── Nginx Container
          ├── Django Container
          └── MySQL Container
```
- Lightweight
- Easily replicable
- Isolated dependencies
- Infrastructure as code

---

## Step-by-Step Walkthrough

### Phase 1: Server Provisioning

#### Step 1: Create Cloud Server

**AWS EC2 Example:**

```bash
# Login to AWS Console
# Navigate to EC2 Dashboard

1. Click "Launch Instance"

2. Choose AMI:
   - Ubuntu Server 22.04 LTS
   - Free tier eligible (t2.micro) or t2.small

3. Configure Instance:
   - Instance type: t2.small (1 vCPU, 2GB RAM)
   - Storage: 20 GB gp3 SSD

4. Configure Security Group:
   Name: docker-app-sg
   
   Rules:
   - Type: SSH, Port: 22, Source: My IP
   - Type: HTTP, Port: 80, Source: 0.0.0.0/0
   - Type: HTTPS, Port: 443, Source: 0.0.0.0/0
   - Type: Custom TCP, Port: 8000, Source: 0.0.0.0/0 (for testing)

5. Create Key Pair:
   - Name: docker-app-key
   - Download: docker-app-key.pem
   - Save securely

6. Launch Instance
```

**DigitalOcean Droplet Example:**

```bash
# Login to DigitalOcean Dashboard

1. Create → Droplets

2. Choose Image:
   - Ubuntu 22.04 LTS

3. Choose Plan:
   - Basic: $12/month (2GB RAM, 1 vCPU, 50GB SSD)

4. Choose Datacenter:
   - Select nearest to your users

5. Authentication:
   - Add SSH key (recommended)
   - Or use password (less secure)

6. Create Droplet

7. Note the IP address (e.g., 167.99.123.45)
```

#### Step 2: Connect to Server

**Set key permissions:**
```bash
chmod 400 docker-app-key.pem
```

**SSH into server:**
```bash
# AWS
ssh -i docker-app-key.pem ubuntu@52.23.45.67

# DigitalOcean
ssh root@167.99.123.45
```

**First login commands:**
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Set hostname (optional but helpful)
sudo hostnamectl set-hostname docker-app-server

# Create non-root user (if not exists)
sudo adduser dockeruser
sudo usermod -aG sudo dockeruser

# Switch to new user
su - dockeruser
```

### Phase 2: Install Docker on Server

#### Step 1: Install Docker Engine

```bash
# Install prerequisites
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Add Docker's official GPG key
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Set up stable repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io

# Verify installation
sudo docker --version
# Output: Docker version 24.0.7, build afdd53b
```

#### Step 2: Install Docker Compose

```bash
# Download Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# Make executable
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker-compose --version
# Output: Docker Compose version v2.23.0
```

#### Step 3: Configure Docker Permissions

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply group changes
newgrp docker

# Test without sudo
docker ps
# Should work without permission errors
```

### Phase 3: Deploy Application

#### Step 1: Clone Repository

```bash
# Install git (if not present)
sudo apt install -y git

# Clone your project
git clone https://github.com/yourusername/notes-app.git
cd notes-app

# Verify files
ls -la
# Should see docker-compose.yml, Dockerfile, etc.
```

#### Step 2: Configure Environment Variables

**Create .env file:**
```bash
nano .env
```

**Add production configuration:**
```env
# Database Configuration
DB_HOST=mysql_db
DB_NAME=notesdb
DB_USER=root
DB_PASSWORD=your_secure_password_here

# Django Configuration
DEBUG=False
ALLOWED_HOSTS=docker.yourdomain.com,52.23.45.67
SECRET_KEY=your_secret_key_here

# MySQL Root Password
MYSQL_ROOT_PASSWORD=your_secure_password_here
MYSQL_DATABASE=notesdb
```

**Security Note:** Never commit .env to Git!

#### Step 3: Build and Start Containers

```bash
# Build images
docker-compose build

# Start services in detached mode
docker-compose up -d

# Check status
docker-compose ps
# All services should show "Up"

# View logs
docker-compose logs -f
```

#### Step 4: Verify Local Access

```bash
# Test from server itself
curl http://localhost

# Should see HTML response

# Test specific port
curl http://localhost:8000
# Direct access to Django
```

### Phase 4: Domain Configuration

#### Step 1: Login to Domain Registrar

**Example with GoDaddy:**

```
1. Login to GoDaddy account
2. Navigate to "My Products"
3. Click "DNS" next to your domain
4. You'll see DNS Management page
```

#### Step 2: Create A Record

**Add New Record:**
```
Type: A
Name: docker
Value: 52.23.45.67 (your server IP)
TTL: 600 seconds (10 minutes)
```

**What this does:**
```
docker.yourdomain.com → 52.23.45.67
```

**Alternative: Root Domain**
```
Type: A
Name: @ (represents root)
Value: 52.23.45.67
Result: yourdomain.com → 52.23.45.67
```

**Save Changes**

#### Step 3: Verify DNS Propagation

**Wait for propagation (5-30 minutes):**

```bash
# Check DNS resolution
nslookup docker.yourdomain.com

# Should return:
# Server: 8.8.8.8
# Address: 8.8.8.8#53
# 
# Name: docker.yourdomain.com
# Address: 52.23.45.67

# Alternative check
dig docker.yourdomain.com +short
# Output: 52.23.45.67

# Ping test
ping docker.yourdomain.com
# Should ping your server IP
```

**Online DNS Checker:**
Visit https://www.whatsmydns.net/
- Enter: docker.yourdomain.com
- Select: A record
- Check: Should show your IP globally

### Phase 5: Configure Nginx for Domain

#### Step 1: Update Nginx Configuration

**Edit nginx/default.conf:**
```nginx
upstream django_backend {
    server django_app:8000;
}

server {
    listen 80;
    server_name docker.yourdomain.com;  # Your actual domain
    
    # Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
    
    # Main application
    location / {
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
    
    # Static files
    location /static/ {
        alias /app/static/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
    
    # Media files
    location /media/ {
        alias /app/media/;
        expires 30d;
    }
    
    # Health check endpoint
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }
}
```

#### Step 2: Rebuild and Restart

```bash
# Rebuild nginx container
docker-compose build nginx

# Restart services
docker-compose restart nginx

# Or restart all
docker-compose restart
```

#### Step 3: Test Domain Access

```bash
# From your local machine
curl http://docker.yourdomain.com

# Should return your application HTML

# From browser
open http://docker.yourdomain.com
```

**If it doesn't work:**
```bash
# Check nginx logs
docker-compose logs nginx

# Check Django logs
docker-compose logs django_app

# Verify DNS
nslookup docker.yourdomain.com

# Check firewall
sudo ufw status
```

---

## Practical Examples

### Example 1: Multiple Domains on Same Server

**Host multiple applications:**

```nginx
# app1.yourdomain.com
server {
    listen 80;
    server_name app1.yourdomain.com;
    
    location / {
        proxy_pass http://app1:8000;
    }
}

# app2.yourdomain.com
server {
    listen 80;
    server_name app2.yourdomain.com;
    
    location / {
        proxy_pass http://app2:9000;
    }
}
```

**DNS Configuration:**
```
A Record: app1 → 52.23.45.67
A Record: app2 → 52.23.45.67
```

### Example 2: Adding SSL/HTTPS with Let's Encrypt

**Install Certbot:**
```bash
sudo apt install -y certbot python3-certbot-nginx
```

**Obtain Certificate:**
```bash
# Stop nginx container temporarily
docker-compose stop nginx

# Get certificate
sudo certbot certonly --standalone -d docker.yourdomain.com

# Certificate saved to:
# /etc/letsencrypt/live/docker.yourdomain.com/fullchain.pem
# /etc/letsencrypt/live/docker.yourdomain.com/privkey.pem
```

**Update Nginx Config:**
```nginx
server {
    listen 80;
    server_name docker.yourdomain.com;
    return 301 https://$server_name$request_uri;  # Redirect to HTTPS
}

server {
    listen 443 ssl;
    server_name docker.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/docker.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/docker.yourdomain.com/privkey.pem;
    
    location / {
        proxy_pass http://django_backend;
        # ... other settings
    }
}
```

**Mount certificates in docker-compose:**
```yaml
nginx:
  volumes:
    - /etc/letsencrypt:/etc/letsencrypt:ro
```

**Auto-renewal:**
```bash
# Test renewal
sudo certbot renew --dry-run

# Add cron job
sudo crontab -e

# Add line:
0 0 * * * certbot renew --quiet && docker-compose restart nginx
```

### Example 3: Environment-Based Configuration

**docker-compose.prod.yml:**
```yaml
version: '3.8'

services:
  django_app:
    environment:
      - DEBUG=False
      - ALLOWED_HOSTS=docker.yourdomain.com
    restart: always
  
  mysql_db:
    volumes:
      - /var/lib/mysql-data:/var/lib/mysql  # Host path
    restart: always
  
  nginx:
    ports:
      - "80:80"
      - "443:443"
    restart: always
```

**Deploy:**
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Example 4: Automated Deployment with Git Hooks

**Setup deployment script:**
```bash
# On server, create deploy.sh
cat > ~/deploy.sh << 'EOF'
#!/bin/bash
cd ~/notes-app
git pull origin main
docker-compose build
docker-compose up -d
docker-compose exec django_app python manage.py migrate
docker-compose exec django_app python manage.py collectstatic --noinput
echo "Deployment complete!"
EOF

chmod +x ~/deploy.sh
```

**Run deployment:**
```bash
./deploy.sh
```

**Setup webhook (optional):**
Use services like GitHub Actions or GitLab CI to trigger deployment on push.

### Example 5: Monitoring with Basic Health Checks

**Create health check script:**
```bash
cat > ~/health-check.sh << 'EOF'
#!/bin/bash
URL="http://docker.yourdomain.com/health"
STATUS=$(curl -s -o /dev/null -w "%{http_code}" $URL)

if [ $STATUS -eq 200 ]; then
    echo "✓ Application is healthy"
else
    echo "✗ Application is down! Status: $STATUS"
    # Send alert (email, Slack, etc.)
fi
EOF

chmod +x ~/health-check.sh
```

**Schedule with cron:**
```bash
crontab -e

# Check every 5 minutes
*/5 * * * * /home/ubuntu/health-check.sh >> /var/log/health-check.log 2>&1
```

---

## Deep Dive

### Understanding DNS Propagation

**What Happens During DNS Propagation:**

```
Step 1: You update DNS record
        GoDaddy DNS: docker.yourdomain.com → 52.23.45.67

Step 2: Authoritative nameservers update
        GoDaddy's nameservers sync (instant)

Step 3: ISP DNS resolvers cache old data
        Your ISP: docker.yourdomain.com → (old IP)
        TTL determines cache duration

Step 4: Gradual propagation
        Different locations update at different times
        Old TTL must expire first

Step 5: Full propagation
        All global DNS resolvers have new data
        Can take 5 minutes to 48 hours
```

**Why Propagation Takes Time:**
- DNS is hierarchical and distributed
- Caching at multiple levels (ISP, local, etc.)
- TTL (Time To Live) controls cache duration
- No central control to force updates

**Speed up propagation:**
- Set low TTL before changes (600 seconds)
- Wait for old TTL to expire
- Make DNS changes
- After propagation, increase TTL (3600 seconds)

### Nginx Reverse Proxy Deep Dive

**Why Reverse Proxy?**

```
Direct Access Problems:
http://myapp.com:8000
- Exposes backend port
- Users must remember port
- Multiple apps = multiple ports
- No caching layer
- No SSL termination point

Reverse Proxy Solution:
http://myapp.com → Nginx:80 → Backend:8000
- Standard port (80/443)
- One entry point
- Nginx handles caching
- SSL at proxy level
- Load balancing capable
```

**Proxy Headers Explained:**

```nginx
proxy_set_header Host $host;
# Preserves original host header (docker.yourdomain.com)
# Django needs this for ALLOWED_HOSTS validation

proxy_set_header X-Real-IP $remote_addr;
# Client's real IP address
# Otherwise backend sees proxy IP

proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
# Chain of proxy IPs
# Format: client, proxy1, proxy2

proxy_set_header X-Forwarded-Proto $scheme;
# Original protocol (http or https)
# Important for SSL redirects
```

**Load Balancing with Upstream:**

```nginx
upstream backend {
    least_conn;  # Connection-based balancing
    
    server django_app1:8000 weight=3;  # Weighted distribution
    server django_app2:8000 weight=2;
    server django_app3:8000 weight=1;
    
    # Health checks (nginx plus only)
    # health_check interval=5s fails=3 passes=2;
}
```

### Security Considerations

**1. Server Hardening:**

```bash
# Disable root login
sudo nano /etc/ssh/sshd_config
# Set: PermitRootLogin no

# Restart SSH
sudo systemctl restart sshd

# Enable firewall
sudo ufw enable
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Keep system updated
sudo apt update && sudo apt upgrade -y
```

**2. Docker Security:**

```yaml
# Don't run as root
django_app:
  user: "1000:1000"

# Read-only filesystem
django_app:
  read_only: true
  tmpfs:
    - /tmp

# Drop capabilities
django_app:
  cap_drop:
    - ALL
  cap_add:
    - NET_BIND_SERVICE

# Security options
django_app:
  security_opt:
    - no-new-privileges:true
```

**3. Environment Variables:**

```bash
# Never hardcode secrets
# Bad:
DB_PASSWORD=mypassword123

# Good: Use docker secrets
docker secret create db_password ./db_password.txt

# Or use .env file (not committed to git)
# .gitignore should include:
.env
*.env
```

**4. Nginx Security Headers:**

```nginx
# Security headers
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self'" always;

# Hide Nginx version
server_tokens off;
```

### Monitoring and Logging

**Container Logs:**

```bash
# View all logs
docker-compose logs

# Follow specific service
docker-compose logs -f nginx

# Timestamp and tail
docker-compose logs --timestamps --tail=100 django_app

# Export logs
docker-compose logs --no-color > application.log
```

**System Monitoring:**

```bash
# Container resource usage
docker stats

# Disk usage
docker system df

# Container inspect
docker inspect django_container

# Network inspect
docker network inspect notes-app_network
```

**Log Rotation:**

```bash
# Configure Docker logging
cat > /etc/docker/daemon.json << EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl restart docker
```

---

## Trade-offs & Pitfalls

### Common Deployment Mistakes

**1. Forgetting to Update ALLOWED_HOSTS**

**Symptom:**
```
DisallowedHost at /
Invalid HTTP_HOST header: 'docker.yourdomain.com'
```

**Fix:**
```python
# settings.py
ALLOWED_HOSTS = ['docker.yourdomain.com', 'www.yourdomain.com']
```

**2. Wrong server_name in Nginx**

**Problem:**
```nginx
server_name localhost;  # ❌ Only works locally
```

**Solution:**
```nginx
server_name docker.yourdomain.com;  # ✓ Your actual domain
```

**3. Exposing Database Port**

**Insecure:**
```yaml
mysql_db:
  ports:
    - "3306:3306"  # ❌ Exposed to internet!
```

**Secure:**
```yaml
mysql_db:
  # No ports section
  # Only accessible via Docker network
```

**4. Using Debug Mode in Production**

**Dangerous:**
```python
DEBUG = True  # ❌ Exposes sensitive information
```

**Safe:**
```python
DEBUG = os.environ.get('DEBUG', 'False') == 'True'
```

**5. No SSL/HTTPS**

**Impact:**
- Passwords transmitted in plain text
- Session hijacking possible
- SEO penalty
- Browser warnings

**Solution:**
Always use Let's Encrypt for free SSL certificates.

**6. Single Point of Failure**

**Problem:**
One server hosts everything. If it crashes, entire app is down.

**Solution:**
- Load balancer with multiple servers
- Managed database (RDS, Cloud SQL)
- CDN for static files
- Health checks and auto-recovery

### Performance Optimization

**1. Enable Gzip Compression:**

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 6;
gzip_types text/plain text/css text/xml text/javascript 
           application/json application/javascript application/xml+rss;
```

**2. Browser Caching:**

```nginx
location /static/ {
    expires 365d;
    add_header Cache-Control "public, immutable";
}

location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
    expires 30d;
}
```

**3. Connection Limits:**

```nginx
limit_conn_zone $binary_remote_addr zone=addr:10m;
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;

server {
    limit_conn addr 10;  # Max 10 connections per IP
    limit_req zone=one burst=20;  # Max 10 req/s with burst of 20
}
```

**4. Database Connection Pooling:**

```python
# Django settings.py
DATABASES = {
    'default': {
        # ... other settings
        'CONN_MAX_AGE': 600,  # Persist connections for 10 minutes
    }
}
```

**5. Worker Processes:**

```yaml
django_app:
  command: gunicorn --workers 4 --bind 0.0.0.0:8000 myapp.wsgi:application
```

---

## Mental Models & Analogies

### Domain as Street Address

**Domain Name System = Postal System**

```
You want to visit a friend:
- You know address: "123 Main Street"
- Don't need to memorize coordinates: (40.7128° N, 74.0060° W)

Similarly:
- Domain: docker.yourdomain.com (easy to remember)
- IP Address: 52.23.45.67 (hard to remember)
- DNS translates domain → IP (like address → coordinates)
```

### Nginx as Building Reception

**Reverse Proxy = Receptionist**

```
Visitor arrives at building (server):
1. Reception desk (Nginx) greets them
2. Asks which department? (URL path)
3. Routes to correct department:
   - /api → API Department (Django)
   - /static → File Room (Static files)
4. Department handles request
5. Reception forwards response back
```

**Benefits:**
- Single entry point
- Visitors don't see internal layout
- Can redirect to different departments
- Handles security checks

### TTL as Milk Expiration Date

**DNS TTL = Food Expiration**

```
TTL = 600 seconds (10 minutes):
- Like milk that expires in 10 minutes
- After 10 minutes, must check for fresh data
- Short shelf life, always fresh

TTL = 86400 seconds (24 hours):
- Like canned food that lasts 24 hours
- Can use for full day without checking
- Longer shelf life, less fresh

When changing DNS:
- Set short TTL (like buying fresh milk)
- Make changes
- Propagates quickly
- Then set long TTL (like buying canned goods)
```

### Deployment as Moving Day

**Local to Production = Moving Houses**

```
Local Development (Old House):
- Familiar environment
- Everything works perfectly
- All your stuff organized

Production (New House):
- Different environment
- Need to reconfigure
- Potential issues:
  - Furniture doesn't fit (port conflicts)
  - Wrong address (DNS issues)
  - Keys don't work (permissions)
  - Utilities not set up (environment variables)

Solution:
- Careful planning (docker-compose)
- Label boxes (documentation)
- Check new environment first
- Test everything after move
```

---

## Troubleshooting Guide

### DNS Issues

**Problem: Domain doesn't resolve**

```bash
# Test DNS
nslookup docker.yourdomain.com
# If returns NXDOMAIN: DNS not configured

# Check from multiple locations
# https://www.whatsmydns.net/

# Common fixes:
1. Verify A record created correctly
2. Check TTL hasn't expired on old data
3. Wait 5-30 minutes for propagation
4. Clear local DNS cache:
   - Linux: sudo systemd-resolve --flush-caches
   - Mac: sudo dscacheutil -flushcache
   - Windows: ipconfig /flushdns
```

**Problem: DNS resolves but site doesn't load**

```bash
# Check if server is reachable
ping docker.yourdomain.com

# Check if port 80 is open
telnet docker.yourdomain.com 80

# Check firewall rules
sudo ufw status

# Allow HTTP
sudo ufw allow 80/tcp
```

### Container Issues

**Problem: Containers won't start**

```bash
# Check logs
docker-compose logs

# Common issues:
1. Port already in use
   - Solution: Change port or stop conflicting service
   
2. Volume permission errors
   - Solution: sudo chown -R $USER:$USER ./volumes
   
3. Environment variables missing
   - Solution: Create .env file with required vars

4. Out of memory
   - Solution: Increase server RAM or add swap
```

**Problem: Nginx returns 502 Bad Gateway**

```bash
# Check if backend is running
docker-compose ps django_app

# Check backend logs
docker-compose logs django_app

# Test backend directly
docker exec nginx_container curl http://django_app:8000

# Common causes:
1. Django not started yet
2. Django crashed
3. Wrong upstream name in nginx config
4. Network issue between containers
```

**Problem: Static files not loading**

```bash
# Collect static files
docker-compose exec django_app python manage.py collectstatic --noinput

# Check Nginx config
docker-compose exec nginx cat /etc/nginx/conf.d/default.conf

# Verify static files location
docker-compose exec django_app ls -la /app/static/

# Check Nginx logs
docker-compose logs nginx | grep static
```

### SSL/HTTPS Issues

**Problem: Certificate not trusted**

```bash
# Verify certificate chain
openssl s_client -connect docker.yourdomain.com:443 -showcerts

# Check certificate expiration
echo | openssl s_client -connect docker.yourdomain.com:443 2>/dev/null | openssl x509 -noout -dates

# Renew Let's Encrypt certificate
sudo certbot renew
```

**Problem: Mixed content warnings**

```python
# Django settings.py
SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
```

### Performance Issues

**Problem: Slow response times**

```bash
# Check container resources
docker stats

# Check database connections
docker-compose exec mysql_db mysql -uroot -proot -e "SHOW PROCESSLIST;"

# Enable query logging (temporarily)
# In Django:
LOGGING = {
    'version': 1,
    'handlers': {
        'console': {
            'class': 'logging.StreamHandler',
        },
    },
    'loggers': {
        'django.db.backends': {
            'handlers': ['console'],
            'level': 'DEBUG',
        },
    },
}

# Check Nginx access logs
docker-compose exec nginx tail -f /var/log/nginx/access.log
```

---

## FAQs

**Q: Can I use a subdomain or must I use the root domain?**
A: Both work! Subdomain (docker.yourdomain.com) is often preferred for specific apps, while root domain (yourdomain.com) is for main website.

**Q: How long does DNS propagation take?**
A: Usually 5-30 minutes, but can take up to 48 hours in rare cases. Lower TTL speeds this up.

**Q: Do I need a separate server for each application?**
A: No! You can run multiple applications on one server using different subdomains or paths. Nginx routes traffic accordingly.

**Q: What if I don't have a domain name?**
A: You can access via IP address (http://52.23.45.67), but domains are recommended for:
- Professional appearance
- Easier to remember
- SSL certificates
- Email configuration

**Q: How do I handle server updates?**
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Update Docker
sudo apt install --only-upgrade docker-ce

# Update application
git pull
docker-compose build
docker-compose up -d
```

**Q: What's the difference between docker-compose restart and up?**
- `restart`: Restarts existing containers (quick)
- `down && up`: Removes and recreates containers (for config changes)
- `up -d --force-recreate`: Force rebuild and recreate

**Q: How do I backup my production database?**
```bash
# Manual backup
docker-compose exec mysql_db mysqldump -uroot -proot notesdb > backup_$(date +%Y%m%d).sql

# Automated daily backup
crontab -e
0 2 * * * /path/to/backup.sh
```

**Q: Can I use Docker Swarm or Kubernetes instead?**
A: Yes, for larger deployments:
- **Docker Compose**: 1-2 servers, simple apps
- **Docker Swarm**: 3-10 servers, moderate complexity
- **Kubernetes**: 10+ servers, complex microservices

**Q: How do I monitor server health?**
Use monitoring tools:
- **Uptime monitoring**: UptimeRobot, Pingdom
- **Server monitoring**: Netdata, Prometheus + Grafana
- **Log management**: ELK Stack, Splunk
- **APM**: New Relic, Datadog

**Q: What if my server runs out of disk space?**
```bash
# Check disk usage
df -h

# Clean Docker
docker system prune -a

# Remove old images
docker image prune -a

# Remove old containers
docker container prune

# Remove unused volumes
docker volume prune
```

---

## Key Takeaways

1. **Production deployment requires planning**
   - Server provisioning
   - Security configuration
   - DNS setup
   - Monitoring

2. **DNS translates domains to IP addresses**
   - A records point domain to server IP
   - TTL controls cache duration
   - Propagation takes 5-30 minutes typically

3. **Nginx reverse proxy is essential**
   - Standard HTTP/HTTPS ports
   - SSL termination
   - Load balancing
   - Static file serving

4. **Security is non-negotiable**
   - Firewall configuration
   - SSL certificates
   - Don't expose database ports
   - Regular updates

5. **Environment-specific configuration**
   - DEBUG=False in production
   - Strong passwords
   - Proper ALLOWED_HOSTS
   - Environment variables for secrets

6. **Monitoring prevents surprises**
   - Health checks
   - Log monitoring
   - Resource usage tracking
   - Automated alerts

7. **Troubleshooting is systematic**
   - Check logs first
   - Verify DNS resolution
   - Test each layer independently
   - Document solutions

8. **Backups save the day**
   - Regular database backups
   - Version control for code
   - Snapshot server images
   - Test restore procedures

9. **SSL/HTTPS is standard now**
   - Let's Encrypt provides free certificates
   - Automatic renewal
   - Required for modern browsers
   - Better SEO

10. **Deployment is iterative**
    - Start simple
    - Monitor and improve
    - Scale as needed
    - Learn from issues

---

## Practice Exercises

### Exercise 1: Deploy a Simple Static Website

**Objective:** Deploy an Nginx-only static website with your domain.

**Steps:**
1. Create HTML files
2. Create Nginx Dockerfile
3. Deploy to server
4. Configure DNS
5. Access via domain

### Exercise 2: Add SSL Certificate

**Objective:** Secure your application with HTTPS.

**Steps:**
1. Install Certbot
2. Obtain Let's Encrypt certificate
3. Update Nginx configuration
4. Test HTTPS access
5. Set up auto-renewal

### Exercise 3: Deploy Multiple Applications

**Objective:** Host two different applications on subdomains.

**Requirements:**
- app1.yourdomain.com → Application 1
- app2.yourdomain.com → Application 2
- Both on same server
- Nginx routing

### Exercise 4: Implement Health Checks

**Objective:** Set up automated health monitoring.

**Steps:**
1. Create health endpoint
2. Write check script
3. Configure cron job
4. Set up email alerts
5. Test failure scenarios

### Exercise 5: Blue-Green Deployment

**Objective:** Deploy new version without downtime.

**Strategy:**
1. Deploy new version (green)
2. Keep old version (blue)
3. Test green version
4. Switch Nginx to green
5. Remove blue version

---

## Next Steps

**After successful deployment:**

1. **Implement CI/CD**
   - GitHub Actions
   - GitLab CI
   - Jenkins
   - Automated testing and deployment

2. **Add Monitoring**
   - Prometheus + Grafana
   - ELK Stack (Elasticsearch, Logstash, Kibana)
   - Application Performance Monitoring

3. **Scale Horizontally**
   - Load balancer
   - Multiple application servers
   - Database replication
   - CDN for static files

4. **Improve Security**
   - WAF (Web Application Firewall)
   - DDoS protection
   - Regular security audits
   - Penetration testing

5. **Disaster Recovery**
   - Backup strategy
   - Recovery procedures
   - Failover planning
   - Documentation

**Recommended Next Chapter:**
Chapter 14: Docker Scout and Docker Init - Modern Docker tools for security and automation!

---

**Congratulations!** You've deployed a production application with custom domain mapping. You've experienced real-world deployment challenges and solutions. You're now ready to tackle more advanced deployment strategies and tools!
