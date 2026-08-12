# 🚀 Docker DevOps Shop

A production-style containerized 3-tier web application deployed on **AWS EC2 Ubuntu** using **Docker, Docker Compose, Nginx, Node.js, MongoDB, GitHub, Docker Hub, and GitHub Actions**.

The project demonstrates containerization, Docker networking, persistent storage, reverse proxy configuration, CI/CD automation, and cloud deployment.

---

## 📌 Project Overview

**Docker DevOps Shop** is a simple web application consisting of:

* Frontend
* Backend REST API
* MongoDB database
* Nginx reverse proxy

All application components are containerized using Docker and managed using Docker Compose.

The project is deployed on an AWS EC2 Ubuntu server.

The CI/CD pipeline uses GitHub Actions to build Docker images and push them to Docker Hub.

---

## 🏗️ Architecture

```text
                         INTERNET
                            |
                            |
                       AWS EC2 Ubuntu
                            |
                         Port 80
                            |
                      +-------------+
                      |    Nginx    |
                      |  Container  |
                      +-------------+
                         /       \
                        /         \
                       v           v
              +-----------+   +-----------+
              | Frontend  |   |  Backend  |
              |  Nginx    |   | Node.js   |
              +-----------+   +-----------+
                                  |
                                  |
                                  v
                            +-----------+
                            | MongoDB   |
                            | Container |
                            +-----------+
                                  |
                                  v
                            Docker Volume
                            Persistent Data
```

---

# 🛠️ Technologies Used

| Technology     | Purpose                    |
| -------------- | -------------------------- |
| AWS EC2        | Cloud server               |
| Ubuntu         | Operating system           |
| Docker         | Containerization           |
| Docker Compose | Multi-container management |
| Nginx          | Reverse proxy              |
| Node.js        | Backend API                |
| Express.js     | REST API framework         |
| MongoDB        | Database                   |
| Git            | Version control            |
| GitHub         | Source code management     |
| Docker Hub     | Container image registry   |
| GitHub Actions | CI/CD automation           |

---

# 📂 Project Structure

```text
docker-devops-project/
│
├── .github/
│   └── workflows/
│       └── docker-ci.yml
│
├── backend/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── Dockerfile
│   └── index.html
│
├── nginx/
│   └── default.conf
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

# ⚙️ Application Components

## 1. Frontend

The frontend provides a simple web interface for displaying products.

Technology:

```text
HTML
CSS
JavaScript
Nginx
Docker
```

---

## 2. Backend

The backend is a Node.js and Express REST API.

It provides:

```text
GET /api/health
GET /api/products
POST /api/products
```

Example health response:

```json
{
  "status": "UP",
  "service": "backend"
}
```

---

## 3. MongoDB

MongoDB is used to store application data.

MongoDB runs inside its own Docker container.

Persistent storage is provided using a Docker volume:

```text
mongo-data
```

This ensures database data remains available even if the MongoDB container is recreated.

---

## 4. Nginx

Nginx acts as the reverse proxy.

Traffic flow:

```text
User
 |
 v
Nginx
 |
 +------> Frontend
 |
 +------> Backend API
```

API requests are routed to:

```text
/backend
```

and application pages are served through the frontend container.

---

# 🐳 Docker Configuration

The project uses multiple Docker containers:

```text
devops-nginx
devops-frontend
devops-backend
devops-mongo
```

Docker Compose is used to manage all services.

Start the complete application with:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

---

# 🔗 Docker Networking

The project uses separate Docker networks:

```text
frontend-network
backend-network
```

The backend communicates with MongoDB using the Docker service name:

```text
mongodb://mongo:27017/devops-shop
```

Docker's internal DNS resolves:

```text
mongo
```

to the MongoDB container.

MongoDB does not need to be exposed publicly.

---

# 💾 Persistent Storage

MongoDB uses a Docker volume:

```yaml
volumes:
  - mongo-data:/data/db
```

This provides persistent database storage.

Without a volume:

```text
Container deleted
      ↓
Data lost
```

With a volume:

```text
Container deleted
      ↓
Volume remains
      ↓
Data remains
```

---

# ☁️ AWS Deployment

The application is deployed on:

```text
AWS EC2
Ubuntu Server
Docker Engine
Docker Compose
```

## EC2 Security Group

Required inbound traffic:

| Protocol | Port | Source    |
| -------- | ---: | --------- |
| SSH      |   22 | My IP     |
| HTTP     |   80 | 0.0.0.0/0 |

MongoDB port `27017` is not exposed to the internet.

---

# 🔧 Docker Installation

Docker Engine and Docker Compose are installed on Ubuntu.

Verify Docker:

```bash
docker --version
```

Verify Docker Compose:

```bash
docker compose version
```

Test Docker:

```bash
docker run hello-world
```

---

# 🚀 Running the Application

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/docker-devops-project.git
```

Move into the project:

```bash
cd docker-devops-project
```

Create your environment file:

```bash
cp .env.example .env
```

Build the Docker images:

```bash
docker compose build
```

Start the application:

```bash
docker compose up -d
```

Check containers:

```bash
docker compose ps
```

---

# 🔍 Application Testing

Check the backend health endpoint:

```bash
curl http://localhost/api/health
```

Expected response:

```json
{
  "status": "UP",
  "service": "backend"
}
```

Check products:

```bash
curl http://localhost/api/products
```

Open the application in a browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

---

# ➕ Adding a Product

Example:

```bash
curl -X POST http://localhost/api/products \
-H "Content-Type: application/json" \
-d '{
  "name": "AWS DevOps Course",
  "price": 999,
  "category": "DevOps"
}'
```

Check the product:

```bash
curl http://localhost/api/products
```

---

# 📊 Docker Monitoring and Troubleshooting

Check containers:

```bash
docker ps
```

Check all containers:

```bash
docker ps -a
```

Check logs:

```bash
docker compose logs
```

Backend logs:

```bash
docker compose logs backend
```

Follow backend logs:

```bash
docker compose logs -f backend
```

Nginx logs:

```bash
docker compose logs nginx
```

Inspect a container:

```bash
docker inspect devops-backend
```

Enter a running container:

```bash
docker exec -it devops-backend sh
```

---

# 🛑 Stopping the Application

Stop containers:

```bash
docker compose stop
```

Stop and remove containers:

```bash
docker compose down
```

Remove containers and volumes:

```bash
docker compose down -v
```

> ⚠️ `docker compose down -v` removes the Docker volume containing MongoDB data. Use it carefully.

---

# 🔄 CI/CD Pipeline

GitHub Actions is used instead of Jenkins.

The CI/CD workflow is:

```text
Developer
    |
    | git push
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    +------ Checkout Code
    |
    +------ Build Docker Images
    |
    +------ Test
    |
    +------ Login to Docker Hub
    |
    +------ Push Docker Images
    |
    v
Docker Hub
    |
    v
AWS EC2
    |
    +------ Pull Latest Images
    |
    +------ Restart Containers
    |
    v
Application
```

---

# 🔐 GitHub Secrets

Sensitive credentials are stored using GitHub Actions Secrets.

Example:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

Secrets are not stored directly in the source code.

The `.gitignore` file prevents sensitive files such as:

```text
.env
*.pem
*.key
```

from being committed.

---

# 🐳 Docker Images

The CI pipeline builds:

```text
docker-devops-backend
docker-devops-frontend
```

Images are pushed to Docker Hub.

Example:

```text
YOUR_USERNAME/docker-devops-backend
YOUR_USERNAME/docker-devops-frontend
```

---

# 📦 Docker Image Versioning

The project can use image tags such as:

```text
latest
```

and Git commit SHA:

```text
a83f42c
```

Example:

```text
YOUR_USERNAME/docker-devops-backend:latest
YOUR_USERNAME/docker-devops-backend:a83f42c
```

Using unique image tags makes it possible to identify and roll back to previous versions.

---

# 🔒 Security Practices

The project follows basic security practices:

* MongoDB is not publicly exposed.
* SSH access should be restricted to the administrator's IP where possible.
* Secrets are stored using GitHub Secrets.
* `.env` files are excluded from Git.
* AWS `.pem` files are excluded from Git.
* Docker containers communicate through private Docker networks.
* Only required AWS ports are exposed.

---

# 🧪 Testing Scenarios

The project can be tested using the following scenarios.

### Test 1 — Application availability

```bash
curl http://localhost/api/health
```

Expected:

```json
{
  "status": "UP",
  "service": "backend"
}
```

### Test 2 — Container status

```bash
docker compose ps
```

All required services should be running.

### Test 3 — Database persistence

Add a product:

```bash
curl -X POST http://localhost/api/products \
-H "Content-Type: application/json" \
-d '{"name":"Docker Course","price":500,"category":"DevOps"}'
```

Stop the application:

```bash
docker compose down
```

Start it again:

```bash
docker compose up -d
```

Check:

```bash
curl http://localhost/api/products
```

The product should still exist because MongoDB uses a persistent Docker volume.

---

# 📈 Future Improvements

The project can be extended with:

* [ ] GitHub Actions automated deployment
* [ ] Docker image versioning
* [ ] Prometheus monitoring
* [ ] Grafana dashboards
* [ ] Node Exporter
* [ ] cAdvisor
* [ ] Application alerts
* [ ] HTTPS with Let's Encrypt
* [ ] AWS Application Load Balancer
* [ ] Terraform infrastructure
* [ ] AWS Systems Manager deployment
* [ ] Kubernetes deployment
* [ ] Amazon ECR
* [ ] Amazon ECS
* [ ] Blue-Green deployment
* [ ] Automated rollback

---

# 🎯 DevOps Skills Demonstrated

This project demonstrates practical experience with:

```text
Linux
Git
GitHub
Docker
Dockerfile
Docker Compose
Docker Networking
Docker Volumes
Docker Hub
Nginx
Node.js
REST APIs
MongoDB
AWS EC2
Ubuntu
GitHub Actions
CI/CD
Environment Variables
Container Logging
Application Health Checks
Cloud Deployment
```

---

# 💼 Resume Project Description

**Dockerized 3-Tier Web Application on AWS EC2**

Designed and deployed a containerized 3-tier web application using Docker and Docker Compose on AWS EC2 Ubuntu. Containerized the frontend, Node.js/Express backend, and MongoDB database, implemented Nginx as a reverse proxy, configured isolated Docker networks and persistent volumes, and integrated GitHub Actions with Docker Hub for automated image building and delivery.

---

# 🎤 Interview Explanation

### How does your project work?

```text
User
 ↓
AWS EC2
 ↓
Nginx
 ↓
Frontend
 ↓
Backend API
 ↓
MongoDB
```

### How did you implement CI/CD?

```text
Developer
 ↓
git push
 ↓
GitHub
 ↓
GitHub Actions
 ↓
Build Docker Images
 ↓
Push Images to Docker Hub
 ↓
Deploy Updated Images to AWS EC2
```

### Why Docker?

Docker packages the application and its dependencies into portable containers, providing consistent environments across development, testing, and deployment.

### Why Docker Compose?

Docker Compose allows multiple application services to be defined and managed together using a single configuration file.

### Why GitHub Actions instead of Jenkins?

GitHub Actions integrates directly with the GitHub repository and provides CI/CD automation without requiring a separate Jenkins server to be maintained.

### Why Nginx?

Nginx acts as a reverse proxy and provides a single entry point for the application while routing frontend and API traffic to the appropriate containers.

### Why Docker Volume?

The Docker volume provides persistent storage for MongoDB so that database data survives container recreation.

---

# 👨‍💻 Author

**Vinod Gorrekanti**

DevOps / AWS Enthusiast

Technologies:

```text
AWS | Docker | Git | GitHub | Linux | CI/CD | DevOps
```

---

⭐ If you found this project useful, consider giving the repository a star.
