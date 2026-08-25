# NGINX Page Rotation Application

A simple Docker-based web application that uses **NGINX** to serve multiple HTML pages and automatically rotate them every 5 seconds.

The project demonstrates basic **Docker, Docker Compose, NGINX, Linux, Git, and GitHub** concepts.

## 🚀 Project Overview

This application contains three professional web pages:

* **Page 1** – Cloud Infrastructure Dashboard
* **Page 2** – Application Deployment
* **Page 3** – System Monitoring

NGINX serves the application on port `80`, while a Bash script rotates the active page every 5 seconds.

## 🏗️ Architecture

```text
Developer
    |
    | git push
    v
GitHub Repository
    |
    | git clone / git pull
    v
AWS EC2 / Ubuntu
    |
    | Docker Compose
    v
Docker Container
    |
    +-------------------+
    |       NGINX       |
    |                   |
    |  Port 80          |
    +---------+---------+
              |
              v
       Page Rotation
              |
      +-------+-------+
      |       |       |
      v       v       v
   Page 1   Page 2   Page 3
```

## 📁 Project Structure

```text
nginx-rotate-app/
│
├── Dockerfile
├── docker-compose.yml
├── start.sh
├── README.md
├── .gitignore
│
└── webpages/
    ├── index1.html
    ├── index2.html
    ├── index3.html
    └── rotate_pages.sh
```

## 🛠️ Technologies Used

* Linux
* Bash
* NGINX
* Docker
* Docker Compose
* Git
* GitHub
* AWS EC2
* HTML

## 🔄 Page Rotation

The Bash rotation script changes the `index.html` symbolic link between the three pages:

```text
index1.html
     ↓
5 seconds
     ↓
index2.html
     ↓
5 seconds
     ↓
index3.html
     ↓
5 seconds
     ↓
index1.html
```

The rotation script uses a symbolic link to change the page served by NGINX.

## 🐳 Run Locally

Make sure Docker is installed.

Build and start the application:

```bash
docker compose up -d --build
```

Check the container:

```bash
docker ps
```

Open:

```text
http://localhost
```

The page should rotate every 5 seconds.

## 🔍 Test the Application

Check the application from the local machine:

```bash
curl http://localhost
```

Check the container logs:

```bash
docker compose logs
```

Follow the logs:

```bash
docker compose logs -f
```

Stop the application:

```bash
docker compose down
```

## ☁️ AWS EC2 Deployment

The application can be deployed to an Ubuntu EC2 instance.

### 1. Connect to EC2

```bash
ssh -i "nginx-key.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

### 2. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/nginx-rotate-app.git
```

```bash
cd nginx-rotate-app
```

### 3. Build and start

```bash
docker compose up -d --build
```

### 4. Verify

```bash
docker ps
```

```bash
curl http://localhost
```

Then open the EC2 public IP in a browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

## 🔐 AWS Security Group

For this application, allow:

| Type  | Port | Source   |
| ----- | ---: | -------- |
| SSH   |   22 | Your IP  |
| HTTP  |   80 | Anywhere |
| HTTPS |  443 | Optional |

Port `80` is required because NGINX serves the application on HTTP port 80.

## 🔁 Manual Release Process

The development and deployment workflow is:

```text
Local Development
       |
       v
Test with Docker
       |
       v
git add .
       |
       v
git commit
       |
       v
git push
       |
       v
GitHub
       |
       v
AWS EC2
       |
       v
git pull
       |
       v
docker compose up -d --build
       |
       v
NGINX Application
```

After making changes locally:

```bash
git add .
git commit -m "Update application"
git push
```

On EC2:

```bash
git pull
docker compose up -d --build
```

## 🏷️ Release Versioning

Git tags can be used for releases:

```bash
git tag v1.0
git push origin v1.0
```

For a later release:

```bash
git tag v1.1
git push origin v1.1
```

## 📊 Useful Commands

### Docker

```bash
docker ps
docker ps -a
docker images
docker compose up -d
docker compose down
docker compose build
docker compose up -d --build
docker compose logs
```

### Git

```bash
git status
git add .
git commit -m "Update application"
git push
git pull
git log --oneline
git branch
```

## 🎯 Learning Objectives

This project demonstrates:

* Building a Docker image
* Running NGINX inside a container
* Using Docker Compose
* Serving static HTML pages
* Automating page rotation with Bash
* Using symbolic links in Linux
* Managing source code with Git
* Hosting code on GitHub
* Deploying a containerized application on AWS EC2
* Performing a manual application release

## 👨‍💻 Project

**Project:** NGINX Page Rotation Application

**Focus:** Cloud & DevOps

**Technologies:** Linux | Docker | Docker Compose | NGINX | Git | GitHub | AWS EC2
