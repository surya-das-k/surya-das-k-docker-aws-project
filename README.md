# 🐳 Dockerized Web App — Nginx + Docker + AWS EC2

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

> A simple but complete DevOps mini project — containerizing a static web app with Docker and deploying it live on AWS EC2.

---

## 📌 Project Overview

This project demonstrates a real-world DevOps workflow:

- Built a static HTML web page
- Containerized it using **Docker** with **Nginx** as the web server
- Pushed the Docker image to **Docker Hub**
- Deployed and ran the container live on an **AWS EC2** instance

---

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| HTML/CSS | Static web page |
| Nginx | Web server inside container |
| Docker | Containerization |
| Docker Hub | Image registry |
| AWS EC2 | Cloud deployment |
| Linux (Ubuntu) | Server OS |

---

## 📁 Project Structure

```
docker-aws-project/
├── index.html       # Static web page
└── Dockerfile       # Docker build instructions
```

---

## 🐳 Dockerfile

```dockerfile
# Use official Nginx image as base
FROM nginx:alpine

# Remove default Nginx page
RUN rm -rf /usr/share/nginx/html/*

# Copy our HTML file into Nginx's serving folder
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80
EXPOSE 80

# Start Nginx
CMD ["nginx", "-g", "daemon off;"]
```

---

## 🚀 How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/docker-aws-project.git
cd docker-aws-project
```

### 2. Build the Docker image
```bash
docker build -t surya-devops-app .
```

### 3. Run the container
```bash
docker run -d -p 8080:80 surya-devops-app
```

### 4. Open in browser
```
http://localhost:8080
```

---

## 📤 Push to Docker Hub

```bash
# Login to Docker Hub
docker login

# Tag the image
docker tag surya-devops-app yourdockerhubusername/surya-devops-app:v1

# Push the image
docker push yourdockerhubusername/surya-devops-app:v1
```

---

## ☁️ Deploy on AWS EC2

### 1. Launch EC2 Instance
- OS: Ubuntu Server 22.04 LTS
- Instance type: t2.micro (Free tier)
- Security Group: Allow port 22 (SSH), 80 (HTTP)

### 2. Connect via SSH
```bash
chmod 400 surya-key.pem
ssh -i surya-key.pem ubuntu@your-ec2-public-ip
```

### 3. Install Docker on EC2
```bash
sudo apt update -y
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
```

### 4. Pull and Run the container
```bash
docker pull yourdockerhubusername/surya-devops-app:v1
docker run -d -p 80:80 yourdockerhubusername/surya-devops-app:v1
```

### 5. Access the live app
```
http://your-ec2-public-ip
```

---

## 📸 Port Mapping Reference

```
Browser → Host Port → Container Port
localhost:8080  →  8080  →  80 (Nginx)
```

```bash
# Run on different ports
docker run -d -p 3000:80 surya-devops-app   # localhost:3000
docker run -d -p 9090:80 surya-devops-app   # localhost:9090
```

---

## ✅ What I Learned

- Writing a production-style `Dockerfile`
- Building and tagging Docker images
- Pushing images to Docker Hub registry
- Launching and configuring AWS EC2 instances
- SSH into remote Linux servers
- Deploying containers on live cloud infrastructure
- Docker port mapping concepts

---

## 👨‍💻 Author

**Suryadas K** — Junior DevOps Engineer

📧 dasksurya65@gmail.com
🔗 [linkedin.com/in/suryadas-k](https://linkedin.com/in/suryadas-k)
🐳 [hub.docker.com/u/suryadask](https://hub.docker.com/u/suryadask)

---

> ⭐ If you found this helpful, give it a star!
