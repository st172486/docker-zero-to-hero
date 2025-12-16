# Docker compose

- Docker Compose is a tool that lets you define and run multi-container Docker applications using a single YAML file (docker-compose.yml).

### Think of it as:

- “Instead of running 10 long docker run ... commands manually, I’ll describe my whole app (services, DB, network, volumes) in one file and start everything with one command.”

## 1. Why do we need Docker Compose?

- With plain Docker, for a real app you often need:

- 1 container for backend API (e.g., .NET / Node)

- 1 for frontend (React)

- 1 for database (Postgres / MongoDB)

- Maybe 1 for Redis, 1 for RabbitMQ, etc.

- Without Compose, you’d run all of these with manual commands:

```js
docker run --name my-db -e POSTGRES_PASSWORD=123 -p 5432:5432 -v dbdata:/var/lib/postgresql/data postgres
docker run --name my-api --link my-db:db -p 5000:80 my-api-image
docker run --name my-ui -p 3000:3000 my-ui-image
...
```

- This becomes:

- Hard to repeat on another machine

- Hard to share with team

- Hard to modify (you have to remember all flags)

- Docker Compose solves this by letting you write everything in a YAML file and run:
```js
docker compose up
```

## 2. What is Docker Compose exactly?
### 2.1. The core idea

- You define your app in docker-compose.yml:

- services → containers you want to run

- networks → how they talk to each other

- volumes → how/where data is stored

- build or image → how to create the container

- Then you use commands:

- docker compose up → create and start all containers

- docker compose down → stop and remove them (optionally networks)

- docker compose logs → see logs of all services

- docker compose ps → see running containers for this app

- Internally, Compose is just a client that talks to the same Docker engine you already use. No separate runtime.

## 3. A concrete example (Node + MongoDB)

- Imagine:

- You have a Node.js API that uses MongoDB

- Node app listens on port 3000

- MongoDB default port 27017

- docker-compose.yml

```yml
version: "3.9"

services:
  app:
    build: ./app              # build image from ./app/Dockerfile
    container_name: my-app
    ports:
      - "3000:3000"           # host:container
    environment:
      - MONGO_URL=mongodb://mongo:27017/mydb
    depends_on:
      - mongo

  mongo:
    image: mongo:6
    container_name: my-mongo
    volumes:
      - mongo_data:/data/db
    ports:
      - "27017:27017"

volumes:
  mongo_data:

```
### What this gives you:

- docker compose up

- Builds the app image from ./app

- Pulls mongo:6 image

- Creates a default network

- Starts mongo and then app

- The app container can reach Mongo by hostname mongo (because Compose creates a DNS entry).

- You didn’t type any long docker run command — everything is declared in YAML.


## 4. Key concepts in Docker Compose
### 4.1. Services

- Each service is basically one container definition.

- Common properties:

- image: existing image (e.g., nginx:alpine)

- build: context to build from Dockerfile

- ports: host:container mapping

- environment: env variables

- volumes: mount host paths or named volumes

- depends_on: startup ordering

### 4.2. Networks

- By default, Compose creates a bridge network for your project.

- Services can talk to each other using service names:

- API calls http://mongo:27017

- UI calls http://api:5000

- You can also define custom networks if needed.

### 4.3. Volumes

- Named volumes declared under volumes section.

- Useful for persisting DB data, logs, etc.

```yaml
volumes:
  db_data:

```
- Then use it in services.

## 5. Where is Docker Compose used?

- Best fit:

- Local development

- Simple/medium apps on a single server

- Running integration tests (spin up all dependencies quickly)

- Quick POCs or demo environments

- Not a good fit for:

- Large scale production with:

- multiple servers / nodes

- auto-scaling

- self-healing

- rolling deployments
- → That’s where Kubernetes / Swarm / ECS comes in.

## 6. Disadvantages / “Losses” of using Docker Compose

- You asked “what are losses of using Docker Compose”. Let’s break this into limitations and practical issues.

### 6.1. Not a real orchestrator (single-host only)

- Compose is designed mainly for single-machine setups.

- It cannot:

- Run containers across multiple servers

- Do auto-scaling based on load

- Do health-check based restarts at a higher level (only what Docker itself provides)

- Do rolling updates with zero downtime

- So if you rely too much on Compose, you might:

- Get comfortable with it in dev

- Then face a big migration jump when moving to Kubernetes/production orchestration

- Loss: You can’t grow your architecture easily beyond one host with only Compose.

### 6.2. Hidden complexity / less understanding of raw Docker

- With Compose, you often write:

```yaml
ports:
  - "5000:80"
```

- Instead of:
```yaml
docker run -p 5000:80 ...
```

- This abstraction is convenient, but:

- Developers may not fully learn:

- What -p, -v, --network, --env etc. actually do

- Debugging pure Docker issues on servers (without Compose) can become harder.

- Loss: It can slow down deeper Docker learning and troubleshooting skills.

### 6.3. Not ideal for complex production workloads

- You can use Compose in production, but you lose:

- Built-in:

- auto-scaling

- advanced load balancing

- rolling deployments

- service discovery across nodes

- secrets/Config management at scale

- RBAC, detailed access control

- And you may end up:

- Writing custom scripts around docker compose

- Managing many different Compose files for different environments

- Loss: For big systems, you’ll end up reinventing what Kubernetes / ECS already does.


### 6.4. Environment drift & configuration mess

- Common patterns:

- One docker-compose.yml used for dev, test, sometimes even prod

- People override with .env files, docker-compose.override.yml, etc.

- Over time:

- It becomes unclear:

- Which env uses which override file

- Which variables are required

- Dev and prod may behave differently if:

- Ports, volumes, env vars differ subtly

- Loss: Harder consistency between environments; debugging “works on my machine” issues.

### 6.5. Volumes, networks, and leftover junk

- When experimenting a lot with Compose:

- Each docker compose up / down can leave:

- Named volumes

- Networks

- Old images

- If you forget to use:

- docker compose down -v
- or

- docker system prune

- Your system:

- Can fill disk with old volumes and images

- Network list becomes messy

- Loss: Disk bloat, “mysterious” leftover state causing unexpected behavior.

### 6.6. Limited advanced deployment features

- Compared to real orchestrators:

- No native:

- Blue/green or canary deployments

- Horizontal auto-scaling

- Node-level scheduling (constraints, taints, affinity)

- Built-in centralized monitoring and dashboards

- You can script things around Compose, but now you’re maintaining a fragile home-grown system.

- Loss: You miss enterprise-grade deployment features and reliability.

### 6.7. Security & secrets limitations

- Yes, Compose has some support for secrets, but:

- It’s not as advanced as:

- Kubernetes Secrets

- HashiCorp Vault integrations

- Many teams just put secrets in:

- .env files

- environment: section in YAML (bad if file leaks)

- Loss: Higher risk of secrets mismanagement; weaker built-in security model for bigger teams.

## 7. Summary (for interviews)

- If you have to answer in an interview:

- What is Docker Compose?

- Docker Compose is a tool to define and run multi-container Docker applications using a YAML file. It lets you declare services, networks, and volumes, and start everything with a single command like docker compose up.

- Why do we use it?

- Easy multi-container management

- Reproducible dev environments

- Simple sharing of setup with the team

- Great for local dev, tests, small deployments

- Limitations / disadvantages:

- Mainly single-host; not a full orchestrator

- Not suited for large-scale, highly available production setups

- Can hide underlying Docker complexity, making deep debugging harder

- Config/override/env-file mess can cause environment drift

- Leftover volumes/networks can clutter the system if not cleaned

- Limited advanced deployment, scaling, and security features compared to Kubernetes/ECS