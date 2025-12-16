# Docker multi stage 

## ✅ What is a Multi-Stage Build in Docker?

- A multi-stage build means:

- 👉 Using multiple FROM statements inside a single Dockerfile so that:

- One stage is used for building the application

- Another stage is used for running the application

- Only the final optimized output is shipped to production

- Instead of shipping:
- ❌ compilers
- ❌ SDKs
- ❌ build tools
- ✅ you ship only the runtime + compiled app

- ❌ Problem Without Multi-Stage Builds

- Let’s say you build a Node.js / .NET / Java app in one Docker image.

- Typical Old-Style Dockerfile (Bad Practice)

```js
FROM node:18

WORKDIR /app
COPY . .
RUN npm install
RUN npm run build

CMD ["node", "dist/server.js"]
```
- ❌ What’s Wrong Here?
```js
| Problem                | Why It’s Bad                       |
| ---------------------- | ---------------------------------- |
| Node + npm included    | Needed only for build, not runtime |
| All source code copied | Bigger image, security risk        |
| Build cache junk       | Slower deploys                     |
| Final image size       | 800MB–1GB                          |

```

- This violates:

- ❌ “Don’t ship your factory with your product.”

## ✅ Multi-Stage Build (Correct Way)
```js
# ---------- STAGE 1 : BUILD ----------
FROM node:18 AS builder

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build


# ---------- STAGE 2 : RUNTIME ----------
FROM node:18-alpine

WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

CMD ["node", "dist/server.js"]
```

## 🧠 How Multi-Stage Build Works Internally
```js
Your Machine
│
├── Stage 1 (Builder Image)
│   ├── Node.js
│   ├── npm
│   ├── Source Code
│   ├── Build Tools
│   └── ✅ Produces: /app/dist
│
└── Stage 2 (Runtime Image)
    ├── Lightweight OS
    ├── Node Runtime Only
    ├── ✅ dist (copied)
    └── ✅ node_modules (copied)

```

### 🔥 Stage 1 is completely discarded after build.
### 🚀 Only Stage 2 goes to production.

## ✅ Key Benefits of Multi-Stage Builds
```js
| Benefit                     | Why It Matters               |
| --------------------------- | ---------------------------- |
| 🎯 Smaller image size       | Faster pulls, less bandwidth |
| 🔐 Better security          | No build tools in prod       |
| 🚀 Faster CI/CD             | Less upload/download         |
| 📦 Cleaner containers       | Only runtime dependencies    |
| 🛠️ Works with any language | Node, .NET, Java, Go, Python |

```
## ✅ Real Example — .NET Multi-Stage Build
```js
# --------- BUILD STAGE ----------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY *.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /app/publish

# --------- RUNTIME STAGE ----------
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app

COPY --from=build /app/publish .

ENTRYPOINT ["dotnet", "MyApp.dll"]

```

## ✅ Final Image Comparison
```js
| Without Multi-Stage  | With Multi-Stage |
| -------------------- | ---------------- |
| ❌ 1.2 GB             | ✅ 120 MB         |
| ❌ Build tools inside | ✅ Runtime only   |
| ❌ Security risk      | ✅ Safe           |
| ❌ Slow CI/CD         | ✅ Fast pipelines |

```
## ✅ Named Stages (Advanced)
```js
FROM node:18 AS builder
FROM nginx:alpine AS webserver
```

- You can copy between named stages:
```js
COPY --from=builder /app/dist /usr/share/nginx/html
```

## ✅ Multi-Stage with Frontend + Backend (React + .NET Example)
```js
# React Build
FROM node:18 AS frontend-builder
WORKDIR /frontend
COPY frontend/ .
RUN npm install && npm run build

# .NET Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS backend-builder
WORKDIR /backend
COPY backend/ .
RUN dotnet publish -c Release -o /app/publish

# Final Image
FROM nginx:alpine
COPY --from=frontend-builder /frontend/dist /usr/share/nginx/html
COPY --from=backend-builder /app/publish /app/api

```

## ✅ When Should You ALWAYS Use Multi-Stage Builds?

- ✅ Production Docker images
- ✅ CI/CD pipelines
- ✅ Microservices
- ✅ Kubernetes deployments
- ✅ Any compiled app (.NET, Go, Java, React)

## ❗ Common Mistakes

```js
| Mistake                         | Correct                    |
| ------------------------------- | -------------------------- |
| Using same base image for both  | Use Alpine/minimal         |
| Copying source in runtime stage | Copy only `/dist`          |
| Installing npm in runtime       | Only in builder            |
| Forgetting `--from`             | Always use stage reference |

```