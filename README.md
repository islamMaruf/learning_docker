# 🐳 Complete Docker Learning Guide

A comprehensive, hands-on guide to mastering Docker, from basics to production deployment. This repository contains 14 detailed chapters covering everything you need to know about containerization, Docker, and Kubernetes.

[![Docker](https://img.shields.io/badge/Docker-20.10+-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.24+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

## 📚 Table of Contents

- [About This Repository](#about-this-repository)
- [What You'll Learn](#what-youll-learn)
- [Course Structure](#course-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Projects](#projects)
- [Contributing](#contributing)
- [License](#license)

## 🎯 About This Repository

This repository is a complete Docker learning curriculum designed for developers, DevOps engineers, and anyone interested in containerization. Each chapter builds upon the previous one, combining theory with practical, real-world examples.

### Why This Guide?

- **Comprehensive**: Covers everything from Docker basics to Kubernetes and production deployment
- **Hands-on**: Practical examples and live projects in every chapter
- **Real-world**: Learn by building actual applications, not just theory
- **Troubleshooting**: Includes common mistakes and how to fix them
- **Production-ready**: Goes beyond basics to production deployment strategies

## 🚀 What You'll Learn

By completing this guide, you will be able to:

- ✅ Understand containerization and why it matters
- ✅ Install and configure Docker on any platform
- ✅ Build, run, and manage Docker containers
- ✅ Create optimized Dockerfiles with multi-stage builds
- ✅ Network containers for multi-tier applications
- ✅ Persist data using Docker volumes
- ✅ Orchestrate multi-container apps with Docker Compose
- ✅ Share images via Docker Registry
- ✅ Build production-ready three-tier applications
- ✅ Deploy applications with custom domains
- ✅ Secure containers with Docker Scout
- ✅ Introduction to Kubernetes orchestration

## 📖 Course Structure

### Part 1: Docker Fundamentals

#### [Chapter 1: Introduction to Docker](01_introduction_to_docker.md)
Learn what Docker is, why it exists, and how it solves the "works on my machine" problem. Understand containers vs virtual machines.

**Topics:** Docker basics, Virtualization vs Containerization, Docker benefits

#### [Chapter 2: Docker Architecture](02_docker_architecture.md)
Deep dive into Docker's internal architecture: Docker Engine, Docker Daemon, containerd, and how they work together.

**Topics:** Docker Engine, Docker Daemon, containerd, Docker CLI, Client-Server architecture

#### [Chapter 3: Installing Docker](03_installing_docker.md)
Complete installation guide for Docker Desktop (Windows/macOS/Linux) and Docker Engine (Ubuntu/AWS EC2).

**Topics:** Docker Desktop, Docker Engine, AWS EC2 setup, Installation verification

### Part 2: Working with Containers

#### [Chapter 4: Docker Images](04_docker_images.md)
Understanding Docker images as blueprints for containers. Learn to pull, build, and manage images.

**Topics:** Images vs Containers, Image layers, Docker Hub, Image management commands

#### [Chapter 5: Dockerfile for Java Applications](05_dockerfile_for_java_application.md)
Master Dockerfile creation with practical Java examples. Learn all Dockerfile instructions and best practices.

**Topics:** Dockerfile syntax, FROM, COPY, RUN, CMD, ENTRYPOINT, Image building, Layer caching

#### [Chapter 6: Docker Networking](06_docker_networking.md)
Connect containers for communication. Build multi-tier applications with proper networking.

**Topics:** Bridge networks, Container communication, Network drivers, Port mapping, Two-tier app example

#### [Chapter 7: Docker Volumes and Storage](07_docker_volumes_and_storage.md)
Solve the data persistence problem. Learn volumes, bind mounts, and storage strategies.

**Topics:** Data persistence, Volumes, Bind mounts, Storage drivers, Database persistence

### Part 3: Orchestration and Distribution

#### [Chapter 8: Docker Compose](08_docker_compose.md)
Orchestrate multi-container applications with a single command. Stop writing dozens of docker run commands!

**Topics:** docker-compose.yml, Services, Networks, Volumes, Multi-container orchestration

#### [Chapter 9: Docker Registry](09_docker_registry.md)
Share your images with the world. Push to Docker Hub and create private registries.

**Topics:** Docker Hub, Pushing images, Pulling images, Private registries, Image tagging

#### [Chapter 10: Multi-stage Docker Builds](10_multi_stage_docker_builds.md)
Optimize image sizes from gigabytes to megabytes. Production-ready image optimization techniques.

**Topics:** Multi-stage builds, Image optimization, Size reduction, Build efficiency, Best practices

### Part 4: Advanced Topics

#### [Chapter 11: Kubernetes Introduction](11_kubernetes_introduction.md)
Scale beyond Docker Compose. Introduction to container orchestration with Kubernetes.

**Topics:** Kubernetes basics, Pods, Deployments, Services, Scaling, Auto-healing

#### [Chapter 12: Live Project - Three-Tier Application](12_project_three_tier_application.md)
Build a complete production-ready three-tier application: Frontend (Nginx) + Backend (Django/Flask) + Database (MySQL).

**Topics:** Three-tier architecture, Real-world project, Frontend-backend-database integration, Docker Compose orchestration

#### [Chapter 13: Production Deployment](13_production_deployment.md)
Deploy your application to production with custom domain mapping. Real-world deployment walkthrough.

**Topics:** Cloud deployment, Domain configuration, Nginx reverse proxy, DNS setup, Production best practices

#### [Chapter 14: Modern Docker Tools - Scout & Init](14_bonus_docker_scout_and_init.md)
Discover Docker Scout for security vulnerability scanning and Docker Init for project scaffolding.

**Topics:** Docker Scout, Vulnerability scanning, CVE detection, Docker Init, Project templates

## 🛠️ Prerequisites

### Required Knowledge
- Basic command-line/terminal skills
- Understanding of what applications are
- Basic programming knowledge (any language)
- Familiarity with operating systems

### Hardware Requirements
- Computer with 4GB+ RAM (8GB recommended)
- Internet connection
- Administrator/sudo access
- 20GB+ free disk space

### Software Requirements
- Docker Desktop 20.10+ or Docker Engine 20.10+
- Text editor (VS Code, Vim, etc.)
- Git (for version control)
- Web browser

## 🏁 Getting Started

1. **Clone this repository:**
   ```bash
   git clone https://github.com/yourusername/learning_docker.git
   cd learning_docker
   ```

2. **Start with Chapter 1:**
   ```bash
   # Read the first chapter
   cat 01_introduction_to_docker.md
   ```

3. **Follow along in order:**
   - Each chapter builds on previous concepts
   - Complete hands-on exercises
   - Build the projects

4. **Practice actively:**
   - Type commands yourself
   - Experiment with modifications
   - Break things and learn from errors

## 🎨 Projects

### Project 1: Notes Application (Chapter 12)
Build a complete three-tier application with:
- **Frontend:** Nginx serving HTML
- **Backend:** Django/Flask API
- **Database:** MySQL for data persistence
- **Orchestration:** Docker Compose

### Project 2: Production Deployment (Chapter 13)
Deploy the Notes application to:
- Cloud server (AWS EC2)
- Custom domain name
- Nginx reverse proxy
- Professional production setup

## 🤝 Contributing

Contributions are welcome! If you find errors, have suggestions, or want to add content:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Notes for Learners

- **Take your time:** Don't rush through chapters
- **Practice commands:** Type them yourself rather than copy-pasting
- **Experiment:** Try modifying examples to understand them better
- **Troubleshoot:** Learn from errors—they're your best teachers
- **Build projects:** Theory + Practice = Mastery

## 🎓 Learning Path

```
Beginner (Weeks 1-2)
├── Chapter 1-3: Docker Basics
└── Chapter 4-5: Images & Dockerfiles

Intermediate (Weeks 3-4)
├── Chapter 6-7: Networking & Volumes
└── Chapter 8-9: Compose & Registry

Advanced (Weeks 5-6)
├── Chapter 10: Multi-stage Builds
├── Chapter 11: Kubernetes Intro
└── Chapter 12-14: Production & Tools
```

## 🌟 Key Takeaways

After completing this guide, you'll be able to:
- Containerize any application
- Deploy production-ready systems
- Troubleshoot Docker issues independently
- Optimize containers for size and performance
- Secure container images
- Scale applications with orchestration

## 📞 Support

If you have questions or need help:
- Open an [Issue](https://github.com/yourusername/learning_docker/issues)
- Check existing issues for solutions
- Review the troubleshooting sections in each chapter

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Docker community for excellent documentation
- Contributors and reviewers
- Everyone learning and teaching Docker

---

**Happy Learning! 🚀**

*Start your containerization journey today and master Docker from zero to production.*
