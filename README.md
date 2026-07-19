# 🐳 Docker Learning Lab

> A beginner-friendly, interactive guide to Docker fundamentals — tailored for AI/ML Master's students.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://python.org)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-00C7B7?logo=netlify&logoColor=white)](https://docker-lab.netlify.app/)

🚀 **[Try the Interactive Lab →](https://docker-lab.netlify.app/)**
---

## 📋 Table of Contents

- [What is Docker?](#what-is-docker)
- [Core Concepts](#core-concepts)
- [Essential Commands](#essential-commands)
- [Your First Dockerfile](#your-first-dockerfile)
- [Docker Compose](#docker-compose)
- [Docker for AI/ML](#docker-for-aiml)
- [Hands-On Exercises](#hands-on-exercises)
- [Resources](#resources)

---

## What is Docker?

**Docker** packages your application with everything it needs (code, runtime, libraries, settings) into a single unit called an **image**. When you run that image, you get a **container** — an isolated process that behaves identically on your laptop, a lab server, or a cloud GPU cluster.

### The "It Works on My Machine" Problem — Solved

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   💻 Your   │  →   │   📦 Docker │  →   │   ☁️ Cloud   │
│   Laptop    │      │   Container │      │   Server     │
│  (Host OS)  │      │(App+Deps+OS)│      │  Same env!   │
└─────────────┘      └─────────────┘      └─────────────┘
```

### Key Terms

| Term | Definition | Analogy |
|------|-----------|---------|
| **Image** | A read-only blueprint/template | A recipe |
| **Container** | A running instance of an image | A cooked dish from the recipe |
| **Dockerfile** | A text file with build instructions | The recipe itself |
| **Docker Hub** | Registry to share/download images | A cookbook library |
| **Volume** | Persistent storage outside containers | A shared pantry |

---

## Core Concepts

### 1. Images & Containers

```bash
# Pull an image from Docker Hub
docker pull python:3.11-slim

# Run a container from that image
docker run -it python:3.11-slim python

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a
```

### 2. Dockerfile

A `Dockerfile` defines how to build your image. Each instruction creates a **layer** — Docker caches layers, so only changed layers are rebuilt.

### 3. Ports & Networking

```bash
# Map host port 8080 to container port 80
docker run -p 8080:80 nginx

# The container is isolated — you must explicitly expose ports
```

### 4. Volumes

```bash
# Create a named volume
docker volume create my-data

# Mount it into a container
docker run -v my-data:/app/data my-image

# Or mount a host directory
docker run -v $(pwd)/data:/app/data my-image
```

---

## Essential Commands

### Container Lifecycle

| Command | Description |
|---------|-------------|
| `docker run <image>` | Create and start a new container |
| `docker run -d <image>` | Run in detached (background) mode |
| `docker run -it <image> bash` | Run interactively with a shell |
| `docker start <container>` | Start a stopped container |
| `docker stop <container>` | Stop a running container |
| `docker restart <container>` | Restart a container |
| `docker rm <container>` | Remove a stopped container |
| `docker rm -f <container>` | Force remove (kill + remove) |

### Image Management

| Command | Description |
|---------|-------------|
| `docker images` | List all local images |
| `docker pull <image>` | Download an image from Docker Hub |
| `docker build -t <name> .` | Build an image from Dockerfile |
| `docker rmi <image>` | Remove an image |
| `docker tag <src> <target>` | Tag an image |

### Inspection & Debugging

| Command | Description |
|---------|-------------|
| `docker logs <container>` | View container logs |
| `docker logs -f <container>` | Follow logs in real-time |
| `docker exec -it <container> bash` | Open a shell inside a running container |
| `docker inspect <container>` | Detailed JSON info about a container |
| `docker top <container>` | Show running processes in a container |

### Cleanup

| Command | Description |
|---------|-------------|
| `docker system prune` | Remove all unused containers, networks, images |
| `docker system prune -a` | Also remove unused images |
| `docker volume prune` | Remove unused volumes |

---

## Your First Dockerfile

### Basic Python App

Create a file named `Dockerfile` (no extension):

```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.11-slim

# Set the working directory in the container
WORKDIR /app

# Copy requirements first (better caching!)
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Make port 8000 available
EXPOSE 8000

# Define environment variable
ENV PYTHONUNBUFFERED=1

# Run the application
CMD ["python", "app.py"]
```

Create `requirements.txt`:

```txt
flask==3.0.0
numpy==1.26.0
pandas==2.1.0
```

Build and run:

```bash
# Build the image
docker build -t my-python-app:1.0 .

# Run the container
docker run -p 8000:8000 my-python-app:1.0

# Run in background
docker run -d -p 8000:8000 --name my-app my-python-app:1.0

# Check logs
docker logs -f my-app
```

### Multi-Stage Build (Production-Ready)

Keep your final image small — don't ship build tools:

```dockerfile
# Stage 1: Build environment
FROM python:3.11 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Stage 2: Production runtime (much smaller!)
FROM python:3.11-slim
WORKDIR /app

# Copy only installed packages from builder
COPY --from=builder /root/.local /root/.local
COPY . .

ENV PATH=/root/.local/bin:$PATH

EXPOSE 8000
CMD ["python", "app.py"]
```

---

## Docker Compose

Docker Compose lets you define and run multi-container applications with a single YAML file.

### Example: AI Development Environment

Create `compose.yaml`:

```yaml
services:
  jupyter:
    image: jupyter/tensorflow-notebook:latest
    ports:
      - "8888:8888"
    volumes:
      - ./notebooks:/home/jovyan/work
      - ./data:/home/jovyan/data
    environment:
      - JUPYTER_ENABLE_LAB=yes

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: ml_experiments
    volumes:
      - pg_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

volumes:
  pg_data:
```

### Compose Commands

| Command | Description |
|---------|-------------|
| `docker compose up` | Start all services in foreground |
| `docker compose up -d` | Start all services in background |
| `docker compose down` | Stop and remove all services |
| `docker compose ps` | List running services |
| `docker compose logs` | View logs from all services |
| `docker compose logs -f <service>` | Follow logs for a specific service |
| `docker compose build` | Rebuild all images |
| `docker compose exec <service> bash` | Run command in a service container |

---

## Docker for AI/ML

### 🧪 Reproducible Experiments

```bash
# Tag images with experiment IDs
docker build -t my-experiment:v1-run3 .

# Run with exact environment
docker run --rm -v $(pwd)/results:/results my-experiment:v1-run3 python train.py

# Save environment snapshot
docker commit <container> my-experiment:snapshot
```

### 💻 GPU Training (NVIDIA Container Toolkit)

```bash
# Run PyTorch with GPU access
docker run --gpus all -it pytorch/pytorch:latest python -c "import torch; print(torch.cuda.is_available())"

# Dockerfile for GPU training
FROM pytorch/pytorch:2.1.0-cuda12.1-cudnn8-runtime

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

CMD ["python", "train.py"]
```

### 🚀 Model Serving

```dockerfile
FROM python:3.11-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install fastapi uvicorn transformers torch --no-cache-dir

COPY model/ ./model/
COPY api.py .

EXPOSE 8080
CMD ["uvicorn", "api:app", "--host", "0.0.0.0", "--port", "8080"]
```

```bash
docker build -t my-model-api .
docker run -d -p 8080:8080 --gpus all my-model-api
```

### ⚙️ MLOps / CI-CD Integration

```yaml
# .github/workflows/docker.yml
name: Build and Push Docker Image

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t my-ml-app:${{ github.sha }} .

      - name: Run tests in container
        run: docker run my-ml-app:${{ github.sha }} pytest

      - name: Push to registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
          docker push my-ml-app:${{ github.sha }}
```

---

## Hands-On Exercises

### Exercise 1: Hello Docker
```bash
docker run hello-world
docker ps -a
docker images
```

### Exercise 2: Interactive Python
```bash
docker run -it python:3.11-slim python
>>> import sys
>>> print(sys.version)
>>> exit()
```

### Exercise 3: Run Jupyter Locally
```bash
docker run -p 8888:8888 jupyter/scipy-notebook
# Copy the token from logs and open http://localhost:8888
```

### Exercise 4: Build Your Own Image
1. Create a simple Python script that prints "Hello from Docker!"
2. Write a Dockerfile
3. Build and run it

### Exercise 5: Multi-Container App
1. Create a `compose.yaml` with a web app and a database
2. Run `docker compose up -d`
3. Verify both services are running with `docker compose ps`

---

## 📁 Project Structure Example

```
my-ml-project/
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── .dockerignore
├── src/
│   ├── train.py
│   ├── evaluate.py
│   └── serve.py
├── notebooks/
│   └── exploration.ipynb
├── data/
│   └── raw/
└── models/
    └── best_model.pt
```

### `.dockerignore` (Important!)

```
__pycache__
*.pyc
*.pyo
*.pyd
.git
.env
venv/
.venv/
node_modules/
*.egg-info/
dist/
build/
.ipynb_checkpoints/
data/raw/
models/*.pt
```

---

## Resources

### Official Documentation
- [Docker Docs](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Compose Spec](https://docs.docker.com/compose/compose-file/)

### Free Learning
- [Play with Docker](https://labs.play-with-docker.com/) — Browser-based sandbox
- [Docker Training](https://www.docker.com/resources/trainings/) — Official self-paced courses
- [KodeKloud Docker Tutorial](https://kodekloud.com/blog/docker-tutorial/)

### AI/ML Specific
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
- [PyTorch Docker Images](https://hub.docker.com/r/pytorch/pytorch)
- [TensorFlow Docker Images](https://hub.docker.com/r/tensorflow/tensorflow)
- [Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/)

---

## 🤝 Contributing

Feel free to open issues or submit pull requests if you find improvements or want to add more exercises!

---

## 📄 License

This project is licensed under the MIT License.

---

> 💡 **Tip for Master's students:** Start using Docker from Day 1 of your AI program. Every assignment, every experiment, every model — containerize it. Your future self (and your thesis reviewers) will thank you.

**May Allah bless your learning journey! 🌟**
