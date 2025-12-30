## Installing Docker: Complete Setup Guide for Local and Cloud Environments

### Prerequisites
- Basic understanding of Docker architecture (covered in Chapter 02)
- A computer running Windows, macOS, or Linux
- For AWS setup: An AWS account (free tier eligible)
- Basic familiarity with terminal/command-line interfaces
- Administrator/sudo access on your machine
- Estimated time: 30-40 minutes for local setup, 20-30 minutes for AWS

### 1. Introduction

#### Why Proper Docker Installation Matters

Installing Docker is your gateway to the containerization world. Unlike many software installations where you just click "Next" a few times, Docker installation requires understanding what's being installed and why. A proper installation ensures that:

- **Docker Daemon runs efficiently** without permission issues
- **All architectural components** (Docker Engine, containerd, CLI) are properly configured
- **Security boundaries** are correctly established
- **Development and production environments** are consistent
- **You can troubleshoot** installation issues independently

Think of Docker installation like setting up a professional kitchen. You're not just installing a microwave—you're setting up an entire infrastructure with proper plumbing (networking), electrical systems (daemon services), storage (volumes), and work surfaces (containers). Do it right once, and everything else becomes easier.

#### What You'll Learn in This Chapter

By the end of this chapter, you will:
- Install Docker Desktop on your local machine (Windows, macOS, or Linux)
- Create and configure an AWS EC2 instance for Docker
- Install Docker Engine on Ubuntu Linux (applicable to any Linux distribution)
- Understand Docker account creation and authentication
- Configure Docker daemon to start automatically
- Resolve common permission issues with Docker socket
- Verify your installation is working correctly
- Understand the difference between Docker Desktop and Docker Engine
- Set up your environment for the entire tutorial series
- Know how to clean up and remove Docker if needed

#### The Problem Being Solved

Before Docker installation tools became sophisticated, developers faced:

**The "Works on My Machine" Problem:**
- Developer builds on Windows, production runs on Linux
- Dependencies missing or mismatched
- Environment variables configured differently
- Different library versions

**The Installation Complexity Problem:**
- Manual configuration of container runtimes
- Complex dependency management
- Kernel feature verification
- Network and storage setup

Docker's installation process solves these by:
1. **Standardizing the environment** across machines
2. **Automating dependency installation** (containerd, runc, etc.)
3. **Providing consistent tooling** (CLI works the same everywhere)
4. **Simplifying updates** through package managers

### 2. Concept Overview

#### What Problem Does Docker Installation Solve?

Docker installation isn't just about copying files to your hard drive. It's about setting up an entire containerization infrastructure:

**For Local Development (Docker Desktop):**
- Provides a GUI for easy container management
- Includes Docker Engine + CLI + containerd + runc
- Handles host-to-container file sharing
- Manages resource allocation (CPU, memory)
- Includes Kubernetes for orchestration learning
- Provides automatic updates

**For Server/Production (Docker Engine):**
- Lightweight installation without GUI overhead
- Optimized for headless server environments
- Perfect for cloud instances (AWS EC2, Azure VMs, etc.)
- Lower memory footprint
- Suitable for automation and scripting

#### Why Two Installation Methods Exist

**Docker Desktop (for Developers):**
```
Docker Desktop Application
    ├── Graphical User Interface
    ├── Docker Engine
    ├── Docker CLI
    ├── Docker Compose
    ├── Kubernetes (optional)
    ├── File sharing system
    ├── Resource management UI
    └── Automatic updates
```

**Best for:**
- Local development on Windows/macOS/Linux
- Learning and experimentation
- Visual debugging and monitoring
- Quick prototyping

**Docker Engine (for Servers):**
```
Docker Engine Package
    ├── Docker Daemon (dockerd)
    ├── Docker CLI
    ├── containerd
    ├── runc
    └── System services
```

**Best for:**
- Production servers
- Cloud instances (AWS, Azure, GCP)
- CI/CD pipelines
- Headless environments
- Resource-constrained systems

#### How It Fits Into the Bigger Picture

Your Docker installation is the foundation for:

```
Your Application
        ↓
Docker Containers
        ↓
Docker Engine/Desktop (← We're installing this)
        ↓
Operating System
        ↓
Physical/Virtual Hardware
```

Without a proper installation:
- Containers can't run
- Images can't be built
- Networks can't be created
- Volumes can't be managed
- DevOps workflows break

#### Key Terminology Definitions

**Docker Desktop**: A GUI application for Windows and macOS that includes Docker Engine and additional developer tools. On Linux, it's optional since Docker Engine runs natively.

**Docker Engine**: The core Docker runtime including the daemon, CLI, and container runtime. This is what actually runs containers.

**Docker Hub**: Docker's cloud-based registry service where you can store and share container images. You'll need an account for full functionality.

**Package Manager**: A tool for installing software (apt for Ubuntu/Debian, yum for RHEL/CentOS, brew for macOS, Windows Installer for Windows).

**EC2 Instance**: Amazon's virtual server in the cloud. We'll use this for cloud-based Docker installation practice.

**t2.micro vs t2.medium**: AWS instance types. t2.micro has 1 CPU + 1GB RAM (free tier), t2.medium has 2 CPUs + 4GB RAM (paid, better for multiple projects).

**SSH (Secure Shell)**: A protocol for securely connecting to remote servers. We'll use this to access our AWS instance.

**PEM File**: A private key file used for SSH authentication with AWS instances.

**docker.sock**: Unix socket file that the Docker CLI uses to communicate with the Docker Daemon. Permission issues here are the most common installation problem.

### 3. Core Theory

#### Understanding What Gets Installed

When you install Docker, several components are installed and configured:

**1. Docker Daemon (dockerd)**
```
Location (Linux): /usr/bin/dockerd
Purpose: Background service that manages everything
Runs as: root (requires elevated privileges)
Listens on: Unix socket (/var/run/docker.sock) or TCP port
```

**2. Docker CLI**
```
Location (Linux): /usr/bin/docker
Purpose: Command-line tool for interacting with daemon
Runs as: Current user
Communicates via: Docker socket or network
```

**3. Containerd**
```
Location (Linux): /usr/bin/containerd
Purpose: Container runtime
Managed by: Docker daemon
Runs as: System service
```

**4. Runc**
```
Location (Linux): /usr/bin/runc
Purpose: Low-level container runtime
Called by: containerd
Implements: OCI (Open Container Initiative) specification
```

**5. System Services**
```
docker.service: Main Docker daemon service
docker.socket: Socket activation for Docker
containerd.service: Containerd runtime service
```

#### The Installation Process Flow

**For Local Machine (Docker Desktop):**
```
User downloads installer
        ↓
Installer runs with admin privileges
        ↓
Installs Docker Engine + GUI
        ↓
Configures system services
        ↓
Creates Docker Desktop application
        ↓
Sets up file sharing and networking
        ↓
Adds Docker to system PATH
        ↓
Starts Docker daemon
        ↓
User logs into Docker Hub
        ↓
Ready to use
```

**For AWS EC2 (Docker Engine):**
```
Launch EC2 instance with Ubuntu
        ↓
Connect via SSH
        ↓
Update system packages (apt update)
        ↓
Install docker.io package
        ↓
Package manager installs:
    ├── Docker daemon
    ├── Docker CLI
    ├── containerd
    ├── runc
    └── System services
        ↓
Docker service starts automatically
        ↓
Configure user permissions
        ↓
Verify installation
        ↓
Ready to use
```

#### The Permission Model

One of the most common issues after installation is permissions. Understanding this is crucial:

**The Problem:**
```
Docker Daemon runs as root
        ↓
Docker socket (/var/run/docker.sock) owned by root:docker
        ↓
Regular users can't access root-owned resources
        ↓
Result: "Permission denied" error
```

**The Solution:**
```
Create 'docker' group (done during installation)
        ↓
Add user to 'docker' group
        ↓
User inherits group permissions
        ↓
User can now access docker.sock
        ↓
User can run Docker commands without sudo
```

**The Command:**
```bash
sudo usermod -aG docker $USER
# usermod: modify user account
# -aG: append to group (don't remove from other groups)
# docker: the group name
# $USER: current username variable
```

**Why Docker Runs as Root:**
Docker needs root privileges because it:
- Creates network interfaces
- Modifies iptables rules
- Creates mount points
- Manages kernel namespaces and cgroups
- Accesses raw devices

**Security Note:** Adding a user to the docker group effectively gives them root-equivalent access because they can:
```bash
# Mount the host filesystem
docker run -v /:/host -it ubuntu chroot /host

# Now you're root on the host!
```

This is acceptable for development but requires careful consideration in production.

#### What Happens During First Run

When you run your first Docker command:

```bash
docker run hello-world
```

**Behind the scenes:**
1. CLI validates command syntax
2. CLI connects to daemon via socket
3. Daemon checks if 'hello-world' image exists locally
4. Image not found → Daemon contacts Docker Hub
5. Daemon authenticates (if logged in)
6. Daemon downloads image layers
7. Daemon verifies layer checksums
8. Daemon stores image in local cache
9. Daemon creates container from image
10. Containerd starts the container
11. Container runs and outputs message
12. Container exits (hello-world is designed to exit immediately)
13. Daemon reports status back to CLI
14. CLI displays output to user

This is why the first run of any image takes longer—it's downloading the image.

### 4. Step-by-Step Walkthrough

#### Method 1: Installing Docker Desktop Locally

**Step 1: Create a Docker Hub Account**

Before installing, create your Docker Hub account (you'll need this for authentication):

1. Open your browser and search for "Docker Hub" or go to https://hub.docker.com
2. Click "Sign Up"
3. Enter your Docker ID (username), email, and password
4. Verify your email address
5. Log in to Docker Hub

**Why you need this:**
- Docker Desktop requires authentication
- You'll use this to pull public images
- You can push your own images to Docker Hub
- Required for accessing Docker's full features

**Step 2: Download Docker Desktop**

1. Search for "Download Docker Desktop" or go to https://www.docker.com/products/docker-desktop
2. Click the download button for your operating system:
   - **Windows**: Docker Desktop for Windows (requires Windows 10/11 Pro or Enterprise with WSL 2)
   - **macOS**: Docker Desktop for Mac (Intel or Apple Silicon)
   - **Linux**: Docker Desktop for Linux (optional on Linux since Engine runs natively)

**System Requirements:**

*Windows:*
- Windows 10 64-bit: Pro, Enterprise, or Education (Build 19041 or higher)
- OR Windows 11 64-bit: Pro, Enterprise, or Education
- Hyper-V and Containers Windows features must be enabled
- WSL 2 (Windows Subsystem for Linux) recommended

*macOS:*
- macOS 11 or newer
- 4GB RAM minimum (8GB recommended)
- VirtualBox prior to version 4.3.30 must NOT be installed

*Linux:*
- 64-bit Ubuntu, Debian, Fedora, or Arch Linux
- KVM virtualization support
- QEMU version 5.2 or newer
- systemd init system

**Step 3: Install Docker Desktop**

*On Windows:*
```
1. Run the Docker Desktop Installer.exe
2. Follow the installation wizard
3. When prompted, ensure "Use WSL 2 instead of Hyper-V" is selected
4. Complete the installation
5. Restart your computer
6. Start Docker Desktop from Start menu
7. Accept the Terms of Service
```

*On macOS:*
```
1. Open the Docker.dmg file
2. Drag Docker icon to Applications folder
3. Open Docker from Applications
4. Click "Open" if security warning appears
5. Accept Terms of Service
6. Docker icon appears in menu bar (top right)
```

*On Linux:*
```bash
# For Ubuntu/Debian:
sudo apt-get update
sudo apt-get install ./docker-desktop-<version>-<arch>.deb

# For other distros, follow distribution-specific instructions
```

**Step 4: Log Into Docker Desktop**

1. When Docker Desktop starts, you'll see a sign-in prompt
2. Enter your Docker Hub username and password
3. Click "Sign In"
4. Docker Desktop is now authenticated and ready

**Step 5: Verify Installation**

Open a terminal (Command Prompt on Windows, Terminal on macOS/Linux) and run:

```bash
# Check Docker version
docker --version
# Expected: Docker version 24.0.7, build afdd53b

# Check Docker Engine info
docker version
# Shows both client and server information

# Run test container
docker run hello-world
```

**Expected Output:**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

**Step 6: Explore Docker Desktop**

Open Docker Desktop application:
- **Containers/Apps**: See running containers
- **Images**: View downloaded images
- **Volumes**: Manage persistent storage
- **Dev Environments**: Cloud-based development
- **Settings**: Configure resources (CPU, memory, disk)

**Configuration Tips:**
- Go to Settings → Resources
- Allocate at least 2 CPUs and 4GB RAM for comfortable development
- Enable Kubernetes if you want to learn orchestration

#### Method 2: Installing Docker Engine on AWS EC2

This is the setup we'll use for the entire tutorial. Follow along carefully!

**Step 1: Launch an EC2 Instance**

1. Log into AWS Console (https://console.aws.amazon.com)
2. Navigate to EC2 service
3. Click "Launch Instance"

**Step 2: Configure Instance Details**

**Instance Name:**
```
Name: docker-in-one-shot
(or any descriptive name you prefer)
```

**Instance Image (AMI):**
```
Select: Ubuntu Server 22.04 LTS (HVM), SSD Volume Type
Architecture: 64-bit (x86)
```

**Why Ubuntu?**
- Easy to use and well-documented
- Great package manager (apt)
- Widely used in production
- Excellent Docker support
- Free tier eligible

**Instance Type:**
```
For learning/practice:
t2.micro (1 vCPU, 1 GB RAM) - FREE TIER ELIGIBLE
└── Pros: Free for 750 hours/month in first year
└── Cons: Limited resources, can only run 1-2 small projects
└── Best for: Learning commands, testing small applications

For serious practice:
t2.medium (2 vCPUs, 4 GB RAM) - PAID ($0.0464/hour)
└── Pros: More memory, can run multiple projects simultaneously
└── Cons: Costs ~$33/month if left running 24/7
└── Best for: Following this tutorial with both projects
```

**My Recommendation:** Use t2.medium for this tutorial to avoid memory issues. You can always stop the instance when not using it to save costs.

**Cost Calculation:**
```
t2.medium: $0.0464/hour
If used 8 hours/day for 30 days: $0.0464 × 8 × 30 = $11.14/month
If left running 24/7: $0.0464 × 24 × 30 = $33.41/month

Pro Tip: Stop the instance when not using it!
```

**Step 3: Create Key Pair (for SSH Access)**

1. In "Key pair (login)" section, click "Create new key pair"
2. Key pair name: `docker-in-one-shot-key`
3. Key pair type: RSA (more compatible)
4. Private key file format: `.pem` (for OpenSSH, works on Mac/Linux/Windows)
5. Click "Create key pair"
6. File downloads automatically—SAVE IT! You can't download it again.

**Important:** Store this .pem file securely:
```bash
# On Mac/Linux, move to a safe location
mv ~/Downloads/docker-in-one-shot-key.pem ~/.ssh/

# Set proper permissions (required!)
chmod 400 ~/.ssh/docker-in-one-shot-key.pem
```

**Step 4: Configure Network Settings**

In "Network settings":
```
✓ Allow SSH traffic from: My IP (recommended) or Anywhere (less secure)
✓ Allow HTTP traffic from the internet (we'll need this for web apps)
✓ Allow HTTPS traffic from the internet (optional for now)
```

**Security Best Practice:** Select "My IP" for SSH to restrict access to your current IP address.

**Step 5: Configure Storage**

```
Root volume:
    Size: 15 GiB (instead of default 8 GiB)
    Volume type: gp3 (General Purpose SSD)
    Delete on termination: Yes
```

**Why 15 GB?**
- Docker images can be large (100MB - 2GB each)
- Each project needs space for code, dependencies, and logs
- 8GB fills up quickly with Docker
- AWS free tier allows up to 30GB total, so 15GB is safe

**Step 6: Review and Launch**

1. Review all settings in the Summary panel
2. Click "Launch Instance"
3. Wait for instance to start (2-3 minutes)
4. Instance state shows "Running" with green dot

**Step 7: Connect to Your Instance**

1. Select your instance in EC2 dashboard
2. Click "Connect" button at top
3. Go to "SSH client" tab
4. You'll see connection instructions like:

```bash
ssh -i "docker-in-one-shot-key.pem" ubuntu@ec2-XX-XXX-XXX-XX.compute-1.amazonaws.com
```

**Step 8: Open Your Terminal**

*On Mac/Linux:*
```bash
# Open Terminal application
# Navigate to where your .pem file is
cd ~/.ssh

# Verify the file exists
ls -l docker-in-one-shot-key.pem

# Set permissions (if not already done)
chmod 400 docker-in-one-shot-key.pem

# Connect to instance (copy command from AWS console)
ssh -i "docker-in-one-shot-key.pem" ubuntu@ec2-XX-XXX-XXX-XX.compute-1.amazonaws.com
```

*On Windows:*
```powershell
# Option 1: Use PowerShell
cd Downloads
ssh -i "docker-in-one-shot-key.pem" ubuntu@ec2-XX-XXX-XXX-XX.compute-1.amazonaws.com

# Option 2: Use Git Bash (if installed)
# Same commands as Mac/Linux

# Option 3: Use PuTTY (requires converting .pem to .ppk)
# Use PuTTYgen to convert the key file
```

**First Connection:**
```
The authenticity of host 'ec2-XX-XXX-XXX-XX...' can't be established.
ECDSA key fingerprint is SHA256:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.
Are you sure you want to continue connecting (yes/no/[fingerprint])? 

Type: yes
```

**Successfully Connected:**
```
Welcome to Ubuntu 22.04.3 LTS (GNU/Linux 5.15.0-1045-aws x86_64)

ubuntu@ip-172-31-XX-XX:~$
```

You're now inside your EC2 instance!

**Step 9: Update System Packages**

Before installing Docker, update the system:

```bash
sudo apt-get update
```

**What this does:**
- Updates package lists from repositories
- Ensures you get the latest security patches
- Prepares system for new installations
- Takes 30-60 seconds

**Expected Output:**
```
Hit:1 http://us-east-1.ec2.archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://us-east-1.ec2.archive.ubuntu.com/ubuntu jammy-updates InRelease [119 kB]
...
Fetched 15.2 MB in 3s (5,078 kB/s)
Reading package lists... Done
```

**Step 10: Install Docker**

Now install Docker in one command:

```bash
sudo apt-get install docker.io
```

**What is docker.io?**
- It's the Docker Engine package for Ubuntu
- Includes: dockerd, docker CLI, containerd, runc, and all dependencies
- Different from docker-ce (Docker Community Edition) which requires additional setup
- docker.io is simpler for learning purposes

**Installation Process:**
```
Reading package lists... Done
Building dependency tree... Done
The following additional packages will be installed:
  containerd runc bridge-utils
The following NEW packages will be installed:
  containerd docker.io runc
Need to get 75.3 MB of archives.
After this operation, 289 MB of additional disk space will be used.
Do you want to continue? [Y/n] 
```

Type `Y` and press Enter.

**Installation takes 2-5 minutes. You'll see:**
```
Setting up runc (1.1.7-0ubuntu1~22.04.1) ...
Setting up containerd (1.7.2-0ubuntu1~22.04.1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/containerd.service
Setting up docker.io (24.0.5-0ubuntu1~22.04.1) ...
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service
Created symlink /etc/systemd/system/sockets.target.wants/docker.socket
```

**Step 11: Verify Docker Service is Running**

Check if Docker daemon is active:

```bash
sudo systemctl status docker
```

**Expected Output:**
```
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2024-12-30 10:24:35 UTC; 2min ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 12345 (dockerd)
      Tasks: 8
     Memory: 32.5M
        CPU: 245ms
     CGroup: /system.slice/docker.service
             └─12345 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

Dec 30 10:24:35 ip-172-31-XX-XX dockerd[12345]: time="2024-12-30T10:24:35Z" level=info msg="Docker daemon" 
Dec 30 10:24:35 ip-172-31-XX-XX dockerd[12345]: time="2024-12-30T10:24:35Z" level=info msg="Daemon has completed initialization"
Dec 30 10:24:35 ip-172-31-XX-XX systemd[1]: Started Docker Application Container Engine.
```

**Key Things to Notice:**
- **Active: active (running)** ← Docker daemon is running ✓
- **Main PID** ← Process ID of dockerd
- **Docker daemon** ← Confirmation message
- **Daemon has completed initialization** ← Ready to use

Press `q` to exit the status view.

#### Understanding What Just Happened

Look at the output carefully:

```
Docker Application Container Engine
```

This is the **Docker Engine** we discussed in Chapter 02! It's now running on your system.

Behind the scenes, you now have:
- **dockerd** (Docker Daemon) running as a system service
- **containerd** running and ready to create containers
- **docker** CLI installed and ready for commands

Let's verify each component:

```bash
# Check dockerd process
ps aux | grep dockerd
# You'll see: /usr/bin/dockerd running

# Check containerd process
ps aux | grep containerd
# You'll see: /usr/bin/containerd running
```

**Step 12: Test Docker CLI**

Try running a Docker command:

```bash
docker ps
```

**You'll likely see an error:**
```
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: 
Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/containers/json": 
dial unix /var/run/docker.sock: connect: permission denied
```

**This is expected!** Let's understand why.

### 5. Practical Examples

#### Example 1: Understanding the Permission Error

The error message is telling you something important:

```
permission denied while trying to connect to the Docker daemon socket
at unix:///var/run/docker.sock
```

Let's investigate:

```bash
# Check who owns the Docker socket
ls -l /var/run/docker.sock
```

**Output:**
```
srw-rw---- 1 root docker 0 Dec 30 10:24 /var/run/docker.sock
```

**Breakdown:**
- `srw-rw----`: Permissions (socket file, read-write for owner and group)
- `root`: Owner is root user
- `docker`: Group is docker group
- `/var/run/docker.sock`: The socket file Docker CLI uses

**The Problem:**
```
Your current user: ubuntu
Socket owner: root
Socket group: docker
Your groups: ???
```

Check your groups:
```bash
groups
```

**Output:**
```
ubuntu adm dialout cdrom floppy sudo audio dip video plugdev netdev lxd
```

**Notice:** The `docker` group is missing!

This is why you get "permission denied"—you're not in the docker group, so you can't access the socket.

#### Example 2: Fixing the Permission Issue

Add your user to the docker group:

```bash
# Get current username
whoami
# Output: ubuntu

# Add current user to docker group
sudo usermod -aG docker $USER
```

**Breaking down the command:**
```bash
sudo usermod -aG docker $USER
│    │       │   │      │
│    │       │   │      └─ Current username (ubuntu)
│    │       │   └─────── Group name (docker)
│    │       └─────────── Append to group (don't remove from others)
│    └──────────────────── Modify user command
└──────────────────────── Execute with admin privileges
```

**Output:**
```
(No output means success)
```

**Important:** The change doesn't take effect immediately. You need to log out and log back in.

```bash
# Log out from SSH
exit

# Log back in (run the ssh command again from your local terminal)
ssh -i "docker-in-one-shot-key.pem" ubuntu@ec2-XX-XXX-XXX-XX.compute-1.amazonaws.com
```

**Verify you're now in the docker group:**
```bash
groups
```

**Output:**
```
ubuntu adm dialout cdrom floppy sudo audio dip video plugdev netdev lxd docker
                                                                              ^^^^^^
```

Now you should see `docker` in the list!

#### Example 3: Running Your First Docker Command

Now try again:

```bash
docker ps
```

**Expected Output:**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

**Success!** The empty table means no containers are running yet, but the command worked!

Let's run a real container:

```bash
docker run hello-world
```

**What happens:**
```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
c1ec31eb5944: Pull complete 
Digest: sha256:4bd78111b6914a99dbc560e6a20eab57ff6655aea4a80c50b0c5491968cbc2e6
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

**Congratulations! Docker is fully installed and working!**

#### Example 4: Understanding What Just Happened

Let's trace the execution:

```bash
# Check downloaded images
docker images
```

**Output:**
```
REPOSITORY    TAG       IMAGE ID       CREATED        SIZE
hello-world   latest    9c7a54a9a43c   6 months ago   13.3kB
```

**The image is now cached locally!** If you run `docker run hello-world` again, it will be instant because the image is already downloaded.

```bash
# Check if the container is still running
docker ps
```

**Output:**
```
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
(empty)
```

**Why is it empty?** The hello-world container ran, printed its message, and exited immediately. Let's see all containers (including stopped ones):

```bash
docker ps -a
```

**Output:**
```
CONTAINER ID   IMAGE         COMMAND    CREATED         STATUS                     PORTS     NAMES
a1b2c3d4e5f6   hello-world   "/hello"   2 minutes ago   Exited (0) 2 minutes ago             wizardly_tesla
```

**Notice:**
- `STATUS`: Exited (0) ← Successful exit
- `NAMES`: wizardly_tesla ← Docker auto-generated a random name

#### Example 5: Verifying Docker Architecture Components

Remember Docker architecture from Chapter 02? Let's verify all components are working:

```bash
# 1. Check Docker CLI
docker --version
# Output: Docker version 24.0.5, build 24.0.5-0ubuntu1~22.04.1

# 2. Check Docker Daemon
ps aux | grep dockerd | grep -v grep
# Output: root  12345  /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

# 3. Check containerd
ps aux | grep containerd | grep -v grep
# Output: root  12340  /usr/bin/containerd

# 4. Check system services
sudo systemctl status docker
sudo systemctl status containerd

# 5. Verify Docker info
docker info
```

**docker info output shows everything:**
```
Client:
 Context:    default
 Debug Mode: false

Server:
 Containers: 1
  Running: 0
  Paused: 0
  Stopped: 1
 Images: 1
 Server Version: 24.0.5
 Storage Driver: overlay2
 Logging Driver: json-file
 Cgroup Driver: systemd
 Kernel Version: 5.15.0-1045-aws
 Operating System: Ubuntu 22.04.3 LTS
 OSType: linux
 Architecture: x86_64
 CPUs: 2
 Total Memory: 3.824GiB
 Docker Root Dir: /var/lib/docker
 Registry: https://index.docker.io/v1/
```

**Key information:**
- **Server Version**: 24.0.5 (Docker Engine version)
- **Storage Driver**: overlay2 (how images/containers are stored)
- **Kernel Version**: Your Linux kernel
- **CPUs**: 2 (because we chose t2.medium)
- **Total Memory**: ~4GB
- **Docker Root Dir**: Where Docker stores everything

### 6. Deep Dive

#### Advanced Configuration: Docker Daemon Options

The Docker daemon can be configured through `/etc/docker/daemon.json`:

```bash
# View current configuration (if any)
sudo cat /etc/docker/daemon.json
# File might not exist yet - that's okay

# Create custom configuration
sudo nano /etc/docker/daemon.json
```

**Example configuration:**
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ],
  "default-address-pools": [
    {
      "base": "172.17.0.0/16",
      "size": 24
    }
  ]
}
```

After editing, restart Docker:
```bash
sudo systemctl restart docker
```

#### Understanding Docker Storage

Docker stores everything in `/var/lib/docker`:

```bash
# WARNING: Don't modify these directly!
sudo ls -l /var/lib/docker
```

**Output:**
```
drwx------  4 root root  4096 Dec 30 10:24 buildkit
drwx--x--x  4 root root  4096 Dec 30 10:35 containers
drwx------  3 root root  4096 Dec 30 10:24 image
drwxr-x---  3 root root  4096 Dec 30 10:24 network
drwx--x--x  2 root root  4096 Dec 30 10:35 overlay2
drwx------  4 root root  4096 Dec 30 10:24 plugins
drwx------  2 root root  4096 Dec 30 10:35 runtimes
drwx------  2 root root  4096 Dec 30 10:24 swarm
drwx------  2 root root  4096 Dec 30 10:35 tmp
drwx------  2 root root  4096 Dec 30 10:24 trust
drwx-----x  2 root root  4096 Dec 30 10:35 volumes
```

**What each directory contains:**
- **containers**: Container metadata and logs
- **image**: Image layers and metadata
- **overlay2**: Actual filesystem layers (storage driver)
- **volumes**: Persistent volume data
- **networks**: Network configurations
- **plugins**: Docker plugins

#### Enabling Docker to Start on Boot

Docker service should already be enabled, but verify:

```bash
# Check if enabled
sudo systemctl is-enabled docker
# Output: enabled

# If not enabled, enable it
sudo systemctl enable docker

# This creates a symlink:
# /etc/systemd/system/multi-user.target.wants/docker.service
```

**What this means:**
- Docker daemon starts automatically when system boots
- No manual intervention needed after restarts
- Critical for production servers

#### Managing Docker Service

```bash
# Start Docker
sudo systemctl start docker

# Stop Docker (stops all containers!)
sudo systemctl stop docker

# Restart Docker
sudo systemctl restart docker

# Check status
sudo systemctl status docker

# View logs
sudo journalctl -u docker.service -f
# Press Ctrl+C to stop viewing
```

### 7. Trade-offs & Pitfalls

#### Docker Desktop vs Docker Engine: Making the Right Choice

**Docker Desktop Advantages:**
- Graphical interface for beginners
- Integrated Kubernetes
- Easy updates through GUI
- File sharing between host and containers
- Better Windows/Mac integration

**Docker Desktop Disadvantages:**
- Higher resource usage (RAM, CPU)
- Requires GUI environment
- Licensing restrictions for large companies (>250 employees)
- Occasional stability issues with file watching

**Docker Engine Advantages:**
- Lightweight and efficient
- Perfect for servers and CI/CD
- Completely open source and free
- Direct kernel access (on Linux)
- Better performance

**Docker Engine Disadvantages:**
- Command-line only
- Requires manual configuration
- No built-in Kubernetes
- More steps for file sharing

**My Recommendation:**
- **Local development on Windows/Mac**: Docker Desktop
- **Local development on Linux**: Docker Engine (optional Docker Desktop)
- **AWS/Cloud/Servers**: Docker Engine only
- **Learning**: Start with Docker Desktop, graduate to Docker Engine

#### Common Installation Pitfalls

**Pitfall 1: Not Adding User to Docker Group**
```
Symptom: Every docker command requires sudo
Impact: Annoying, time-wasting, easy to forget
Solution: sudo usermod -aG docker $USER && logout
```

**Pitfall 2: Insufficient Instance Resources**
```
Symptom: Containers crash with "Out of memory" errors
Impact: Projects don't work, frustration
Solution: Use t2.medium (4GB RAM) instead of t2.micro (1GB)
Cost: ~$0.05/hour, but worth it for learning
```

**Pitfall 3: Forgetting to Stop EC2 Instance**
```
Symptom: AWS bill is higher than expected
Impact: Wasted money
Solution: Stop instance when not using it
AWS Console → EC2 → Select instance → Instance state → Stop
```

**Pitfall 4: Not Setting Proper Security Groups**
```
Symptom: Can't SSH into instance, or can't access web apps
Impact: Can't use the instance
Solution: Configure security groups to allow:
  - SSH (port 22) from My IP
  - HTTP (port 80) from Anywhere
  - Custom ports as needed
```

**Pitfall 5: Losing the PEM Key File**
```
Symptom: Can't connect to instance anymore
Impact: Instance is unusable (can't SSH in)
Solution: 
  - Back up PEM file in multiple places
  - Store in password manager
  - If lost, you'll need to create a new instance
```

#### Performance Implications

**On t2.micro (1 vCPU, 1GB RAM):**
```
✓ Can run: Docker daemon, 1-2 small containers
✗ Cannot run: Multiple projects simultaneously
Build time: Slower (limited CPU)
Risk: Out of memory errors
```

**On t2.medium (2 vCPUs, 4GB RAM):**
```
✓ Can run: Docker daemon, 5-10 containers comfortably
✓ Multiple projects: Both tutorial projects work
Build time: Faster
Risk: Minimal for learning purposes
```

**Cost Optimization Strategy:**
```bash
# When not using the instance:
# Stop it (doesn't delete data, just stops billing for compute)
AWS Console → Instance state → Stop

# When ready to use again:
AWS Console → Instance state → Start

# Only terminated instances lose data
# Stopped instances preserve everything
```

#### Security Considerations

**Docker Group = Root Access:**
Adding a user to the docker group is convenient but security-sensitive:

```bash
# This is dangerous if untrusted users have access
docker run -v /:/hostfs -it ubuntu bash
# Inside container, you can now access entire host filesystem
cd /hostfs
# You're effectively root!
```

**Better approach for production:**
- Use rootless Docker (experimental)
- Use Podman (daemonless alternative)
- Implement proper access controls
- Use Docker Content Trust for image verification

**For learning:** The docker group approach is fine for personal AWS instances.

### 8. Mental Models & Analogies

#### Installation as Building a Workshop

Think of Docker installation like setting up a professional workshop:

**Docker Daemon = Workshop Foreman**
- Always on duty
- Coordinates all work
- Needs supervisor privileges (runs as root)
- Listens for instructions

**Docker CLI = Your Order Form**
- How you communicate with the foreman
- Translates your requests into work orders
- Quick and easy to use

**Containerd = Workshop Manager**
- Handles the actual manufacturing
- Manages resources
- Coordinates workers (runc)

**Socket File = Intercom System**
- Communication channel between you and foreman
- Needs proper permissions to use
- Located at /var/run/docker.sock

**Docker Group = Workshop Access Badge**
- Gives you permission to use the intercom
- Without it, you can't communicate with foreman
- Adding user to group = issuing access badge

#### Installation Process Mental Model

```
Fresh Machine
    ↓ (apt-get update)
Update Package Lists
    ↓ (apt-get install docker.io)
Download & Install Components:
    ├── Docker Daemon (foreman)
    ├── Docker CLI (communication tool)
    ├── containerd (manager)
    └── runc (worker)
    ↓
Start System Services
    ↓ (usermod -aG docker)
Grant User Access
    ↓ (logout & login)
Activate Permissions
    ↓ (docker run hello-world)
Ready to Build!
```

### 9. Troubleshooting Guide

#### Problem: "Cannot connect to Docker daemon"

**Error:**
```
Cannot connect to the Docker daemon at unix:///var/run/docker.sock. 
Is the docker daemon running?
```

**Diagnosis:**
```bash
# Check if daemon is running
sudo systemctl status docker

# If inactive, you'll see:
# Active: inactive (dead)
```

**Solution:**
```bash
# Start the daemon
sudo systemctl start docker

# Enable it to start on boot
sudo systemctl enable docker

# Verify it's running
sudo systemctl status docker
```

#### Problem: "Permission denied" on docker.sock

**Error:**
```
permission denied while trying to connect to the Docker daemon socket
```

**Diagnosis:**
```bash
# Check your groups
groups

# If 'docker' is not in the list, that's the problem
```

**Solution:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# IMPORTANT: Log out and log back in
exit
# SSH back in

# Verify
groups  # Should now include 'docker'
docker ps  # Should work without sudo
```

#### Problem: "Out of memory" or Container Crashes

**Symptoms:**
```
Container exits immediately
docker logs shows: "Killed" or memory errors
System becomes unresponsive
```

**Diagnosis:**
```bash
# Check system memory
free -h

# Check Docker resource usage
docker stats
```

**Solution:**
```
1. Stop unneeded containers: docker stop $(docker ps -q)
2. Remove stopped containers: docker container prune
3. Remove unused images: docker image prune -a
4. Upgrade to larger instance (t2.medium instead of t2.micro)
```

#### Problem: Can't SSH into EC2 Instance

**Symptoms:**
```
Connection timeout
Connection refused
Permission denied (publickey)
```

**Diagnosis & Solutions:**

**For timeout:**
```
Problem: Security group doesn't allow SSH
Solution:
1. Go to EC2 → Security Groups
2. Find instance's security group
3. Edit inbound rules
4. Add rule: Type=SSH, Port=22, Source=My IP
```

**For permission denied:**
```
Problem: Wrong key file or wrong permissions
Solution:
# Check key file permissions
ls -l docker-in-one-shot-key.pem
# Should be: -r-------- (400)

# If not, fix it:
chmod 400 docker-in-one-shot-key.pem

# Verify you're using correct key
ssh -i "docker-in-one-shot-key.pem" ubuntu@<instance-public-dns>
```

#### Problem: Docker Commands Hang or Are Slow

**Symptoms:**
```
docker pull takes forever
docker build is extremely slow
Commands timeout
```

**Diagnosis:**
```bash
# Check disk space
df -h
# If /var/lib/docker is full, that's the problem

# Check network
ping -c 4 google.com
# If packet loss, network issue
```

**Solution:**
```bash
# Clean up Docker
docker system prune -a --volumes

# This removes:
# - All stopped containers
# - All networks not used by containers
# - All images without containers
# - All build cache
# - All volumes not used by containers

# Check disk space again
df -h
```

### 10. Frequently Asked Questions

**Q: Do I need both Docker Desktop and Docker Engine?**
A: No. Docker Desktop includes Docker Engine. On Linux, you can choose either. On Windows/Mac, Docker Desktop is the standard way to run Docker.

**Q: Why do I need to log out and log back in after adding user to docker group?**
A: Group membership is determined when you log in. Adding to a group doesn't affect your current session. Logging out and back in starts a new session with updated group membership.

**Q: Can I use Docker without root/sudo?**
A: Yes, but you must be in the docker group. The daemon itself runs as root (required for kernel features), but your user can communicate with it via the docker group permission.

**Q: How much does AWS EC2 cost?**
A: t2.micro is free tier eligible (750 hours/month for first 12 months). t2.medium costs ~$0.05/hour. IMPORTANT: Stop the instance when not using it to avoid charges.

**Q: Will I lose my data if I stop the EC2 instance?**
A: No, stopping preserves all data. Only terminating deletes data. Think of it like putting your computer to sleep vs. factory reset.

**Q: Which instance type should I really use?**
A: For following this tutorial: t2.medium. For just learning commands: t2.micro is fine. For production: much larger instances.

**Q: Can I install Docker on Windows without Docker Desktop?**
A: Not easily. Docker Engine requires Linux kernel features. Docker Desktop uses WSL2 (Windows Subsystem for Linux) to provide this. You could manually set up WSL2 and install Docker Engine there, but Docker Desktop is much easier.

**Q: What's the difference between docker.io and docker-ce?**
A: docker.io is Ubuntu's Docker package (slightly older versions). docker-ce is Docker's official Community Edition (latest versions). For learning, docker.io is simpler to install.

**Q: Do I need a Docker Hub account?**
A: For pulling public images: No, but recommended. For pushing images: Yes, required. For Docker Desktop: Yes, required for login.

**Q: Can I use Docker on ARM Mac (M1/M2)?**
A: Yes! Docker Desktop supports both Intel and Apple Silicon Macs. Some images might not be available for ARM architecture, but most popular ones are.

### 11. Key Takeaways

- **Two installation methods exist**: Docker Desktop (GUI + Engine for local dev) and Docker Engine (lightweight for servers)

- **Docker Desktop is perfect for local learning** on Windows/Mac, includes GUI and Kubernetes

- **Docker Engine on EC2 is ideal for cloud practice** and mirrors production environments

- **Installation installs multiple components**: dockerd, docker CLI, containerd, runc, and system services

- **Permission issues are the most common post-installation problem** - solved by adding user to docker group

- **Always use t2.medium (4GB RAM) for this tutorial** to avoid memory issues; t2.micro is too limited

- **Stop EC2 instances when not using them** to avoid unnecessary AWS charges

- **The docker.sock file is the communication channel** between CLI and daemon—permissions matter!

- **System services must be running** for Docker to work: docker.service and containerd.service

- **Installation is one-time setup** that enables the entire Docker ecosystem

- **Verification is important**: Always test with `docker run hello-world` after installation

- **Group membership requires logout/login** to take effect—don't forget this step!

### 12. Practice Exercises

#### Exercise 1: Local Installation (Beginner)
If you haven't already:
1. Install Docker Desktop on your local machine
2. Create a Docker Hub account
3. Log into Docker Desktop
4. Run `docker run hello-world`
5. Explore the Docker Desktop GUI

**Goal:** Get comfortable with the local Docker environment

#### Exercise 2: EC2 Instance Setup (Beginner)
Follow the AWS installation steps:
1. Launch a t2.micro instance (stay in free tier)
2. Install Docker Engine
3. Fix permission issues
4. Run hello-world container
5. Stop the instance when done

**Goal:** Practice cloud installation without spending money

#### Exercise 3: Understanding Components (Intermediate)
On your EC2 instance:
```bash
# Find all Docker-related processes
ps aux | grep docker

# Check system services
sudo systemctl list-units | grep docker

# Examine Docker storage
sudo du -sh /var/lib/docker/*

# View Docker daemon logs
sudo journalctl -u docker.service --since "1 hour ago"
```

**Goal:** Understand what's running under the hood

#### Exercise 4: Permission Experiments (Intermediate)
```bash
# Remove yourself from docker group
sudo gpasswd -d $USER docker

# Log out and back in
exit
# SSH back in

# Try docker command
docker ps
# Should fail with permission error

# Re-add to group
sudo usermod -aG docker $USER

# Log out and in again
exit
# SSH back in

# Verify it works
docker ps
```

**Goal:** Understand why permissions matter

#### Exercise 5: Service Management (Intermediate)
```bash
# Stop Docker daemon
sudo systemctl stop docker

# Try running a container
docker run hello-world
# Should fail

# Check service status
sudo systemctl status docker

# Start daemon
sudo systemctl start docker

# Try again
docker run hello-world
```

**Goal:** Learn service management

#### Exercise 6: Cost Optimization (Practical)
Practice stopping and starting your EC2 instance:
1. Note your instance's public IP
2. Stop the instance from AWS Console
3. Wait 2 minutes
4. Note that the public IP changed (if not elastic)
5. Start the instance
6. Get new public IP
7. SSH back in
8. Verify Docker still works: `docker ps`

**Goal:** Learn to manage AWS costs

#### Exercise 7: Installation on Different OS (Advanced)
If you have access to multiple systems:
- Install Docker Desktop on Windows
- Install Docker Desktop on macOS
- Install Docker Engine on Ubuntu
- Compare the installation experiences
- Document differences

**Goal:** Understand cross-platform Docker

---

**Congratulations!** You now have Docker fully installed and configured on both your local machine and AWS EC2. You understand:
- The components being installed
- Why permissions matter
- How to troubleshoot common issues
- The difference between Docker Desktop and Engine
- How to manage AWS costs

In the next chapter, we'll dive deep into **Docker Images**—what they are, how they work, and how to create and manage them. This is where the real fun begins!

**Before moving on:** Make sure your EC2 instance is stopped if you're not actively using it. You can always start it again when you're ready for the next chapter.

**Quick Check:**
```bash
# These commands should all work without errors:
docker --version
docker ps
docker images
docker run hello-world
```

If any fail, revisit the relevant troubleshooting section above. Happy Dockerizing!
