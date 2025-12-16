
# 🐳 Docker Image, Container & Registry – Detailed Notes

---

## ✅ What is a Docker Image?

A **Docker Image** is a **read-only blueprint** that contains everything needed to run an application:
- Application code
- Runtime (Node, .NET, Java, etc.)
- Dependencies
- OS base layer

You **cannot run an image directly**. A container is created from an image.

### 🧠 Analogy: Cake Recipe
- Image = Recipe  
- Container = Cake  
- One recipe can produce many cakes

### 💻 Example:
```bash
docker build -t mycompany/job-api:v1 .
```
This creates an **image** called `mycompany/job-api:v1`.

---

## ✅ What is a Docker Container?

A **Docker Container** is a **running instance of a Docker Image**.

It includes:
- App running live
- Isolated file system
- Own networking & processes
- Shares host OS kernel

### 🧠 Analogy: OOP Concept
- Image = Class  
- Container = Object (Instance)

### 💻 Example:
```bash
docker run -d -p 8080:80 mycompany/job-api:v1
```

You can run multiple containers from the same image:
```bash
docker run -d -p 8081:80 mycompany/job-api:v1
docker run -d -p 8082:80 mycompany/job-api:v1
```

---

## ✅ What is a Docker Registry?

A **Docker Registry** is a place where Docker images are:
- Stored
- Pushed (uploaded)
- Pulled (downloaded)

### Popular Registries
- Docker Hub
- AWS ECR
- Azure ACR
- GitHub Container Registry

### 💻 Commands:
```bash
docker push mycompany/job-api:v1
docker pull mycompany/job-api:v1
```

---

## ✅ How They Work Together (Flow)

```
Dockerfile → Image → Container → Registry → Deployment
```

1. Create Dockerfile
2. Build image
3. Run container
4. Push to registry
5. Pull & deploy anywhere

---

## ✅ Real-Life Tiffin Analogy

- **Image** = Meal design + recipe
- **Container** = Actual meal box
- **Registry** = Swiggy/Zomato kitchen storage

---

## ✅ Interview-Ready Definitions

**Docker Image:**  
A Docker image is a read-only template that contains application code and dependencies.

**Docker Container:**  
A Docker container is a running instance of a Docker image.

**Docker Registry:**  
A Docker registry is a centralized image storage & distribution system.

---

✅ Prepared by: Suraj Tripathi  
✅ Topic: Docker Core Concepts  
