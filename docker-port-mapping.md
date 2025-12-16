# Docker Port Mapping and IP Address allocation

- ❌ A container does NOT automatically run on a port.
- ✅ Your application inside the container chooses the port.

- Docker only exposes and maps ports — it does not assign them by default.

## 1️⃣ What Actually Runs on a Port?

- Inside the container, you are running an application process, like:

- ASP.NET → listens on 5000 or 8080

- Node.js → listens on 3000

- Nginx → listens on 80

- Redis → listens on 6379

- ✅ This means:

- The application is now listening on port 3000 inside the container only.

- At this point:

- It is NOT accessible from your laptop

- It is only accessible inside the container network

## 2️⃣ What Happens When You Run a Container?

```js
docker run my-image
```

- What happens:

- Docker creates a container

- Your app starts

- The app listens on 3000 (or whatever it is coded for)

- ⚠️ But:

- ❌ You still cannot open it in your browser
- Because no port is mapped to your host yet

## 3️⃣ How Port Mapping Works (-p)
- Now you run:

```js
docker run -p 8080:3000 my-image
```

- This means:
```js
Host Machine Port 8080  --->  Container Port 3000  --->  Your App
```

- So:

- Your browser → http://localhost:8080

- Docker forwards traffic to → container 3000

- Your app receives it ✅

- ✅ This is called PORT PUBLISHING

## 4️⃣ Who Decides the Container Port?

| Who                         | What                                           |
| --------------------------- | ---------------------------------------------- |
| ✅ **Developer**             | Decides internal app port (`app.listen(3000)`) |
| ✅ **Dockerfile (optional)** | Documents it using `EXPOSE 3000`               |
| ✅ **Docker Run**            | Maps host → container using `-p`               |

```js
EXPOSE 3000
```

- ⚠️ Important:

- EXPOSE does NOT open the port
- It just tells Docker:
- “This container usually listens on 3000”

- Real opening happens only via:
```js
docker run -p
```

## 5️⃣ Can Multiple Containers Use the Same Port?

- ✅ YES — inside containers
- ❌ NO — on host machine

- Example:

| Container | Internal Port | Host Port |
| --------- | ------------- | --------- |
| App 1     | 3000          | 8080      |
| App 2     | 3000          | 8081      |
| App 3     | 3000          | 8082      |

- Command:
```js
docker run -p 8080:3000 app1
docker run -p 8081:3000 app2
docker run -p 8082:3000 app3

```
- ✅ Same container port
- ✅ Different host ports
- ✅ All work fine

## 6️⃣ What If You Use -P (Capital P)?
```js
docker run -P my-image
```

- Docker will:

- Look at EXPOSE in Dockerfile

- Automatically assign a random host port

- Check with:

```js
docker ps
```
- You’ll see:

```js
0.0.0.0:49153->3000/tcp
```

- Meaning:

```js
Host 49153  --->  Container 3000
```

## 7️⃣ Deep Internal Flow (Important for Interviews)
- Here is what actually happens internally:

```js
Browser (8080)
   ↓
Host Network Stack
   ↓
Docker NAT (iptables)
   ↓
Bridge Network (docker0)
   ↓
Container Virtual NIC (eth0)
   ↓
Application Process (port 3000)

```

- ✅ Docker uses:

- Linux iptables

- NAT

- Bridge networking

# Now I do not understand one thing, if docker does not uses OS of the host and uses only kerner of the host then how it takes the port assume I have created a node js application and I am exposing it on 3000... so my application will run on 3000 port inside the container we can map it again to 3000 port to access it from the outside. Can you exaplain me how sare port is mapped twice?

## 🔥 The BIG IDEA

- A container does NOT have its own host OS, but it DOES have its own network namespace.

- This means:

- It shares the host kernel

- But it has its own virtual network, including:

- its own IP

- its own port table

- its own routing table

- its own network interface (eth0)

- ✔️ So ports inside the container and ports on the host are completely separate spaces.

## 🌟 Think of it Like This

- Your host has:
```js
Host IP: 192.168.1.10
Host Port Range: 0–65535
```

- Your container has:
```js
Container IP: 172.17.0.2
Container Port Range: 0–65535
```

- Both have the SAME port numbers (0–65535), BUT they are in different network namespaces → so they do NOT conflict.
## 🧠 Why Port 3000 Works Twice?

- Let’s say your Node.js server listens on:
```js
Container Port: 3000
```

- And you map it to:

```js
Host Port: 3000
```

- These two ports are NOT the same physical port.

- They exist in different network worlds:

- One in the container's network namespace

- One in the host’s network namespace

- Just like two houses can have a "Room No 1"

- because every house has its own separate set of rooms.

## 🧩 Now the Magic: How Docker Connects Them (iptables/NAT)

- When you run:
```js
docker run -p 3000:3000 my-app
```
- Docker sets up this rule (internally using iptables):

```js
Host:3000  --->  Container_IP:3000
```
- This is exactly like port forwarding.

- So the real flow is:

```js
Browser → Host Port 3000 → Docker NAT → Container Port 3000 → Node App
```

## 🖼️ Visual Diagram (This Will Make It Crystal Clear)

```js
             ┌──────────────────────────┐
             │        HOST MACHINE      │
             │  OS + Kernel + Network   │
             └──────────────────────────┘
                        │
                        │ (port forwarding by Docker)
                        ▼
           ┌───────────────────────────┐
           │        VIRTUAL NETWORK    │
           │   docker0 bridge (NAT)    │
           └───────────────────────────┘
                        │
                        ▼
      ┌─────────────────────────────────────┐
      │            CONTAINER                │
      │  Own IP: 172.17.0.2                 │
      │  Node JS listening on port 3000     │
      └─────────────────────────────────────┘

```

## 🧨 Why Is This Allowed?

- Because:

- ✔ Ports inside a container

- are bound in container namespace using container IP.

- ✔ Ports on the host

- are bound in host namespace using host IP.

- Since these are different IPs + different network spaces → same port numbers do NOT clash.

## 🚀 Strong Example to Lock the Concept in Your Brain
- Host Machine

```js
Host IP: 192.168.1.10
Port 3000: FREE
```
- Container A
```js
Container IP: 172.17.0.2
Port 3000: Node App 1
```

- Container B
```js
Container IP: 172.17.0.3
Port 3000: Node App 2
```
- Host Port Mappings
```js
Host 3000 → Container A:3000
Host 3001 → Container B:3000
```

- Both containers run on 3000 because they are in separate virtual networks.

## 📝 Final Clear Explanation
- ✔ A container does NOT have its own OS

- but it DOES have its own network namespace.

- ✔ Ports inside a container exist inside that namespace

-  so they don't clash with the host or other containers.

- ✔ Docker does NOT “duplicate” ports

- Instead, Docker uses NAT rules to forward host ports → container ports.

- ✔ That’s why:

- You CAN run many containers all listening on port 3000
- as long as host ports mapped are unique.

# How we decide/assign the ip adderess of the container?

- Short answer first, then deep explanation:

### ✅ By default, Docker automatically assigns an IP address to each container from its own private network pool.
### ✅ You only manually assign IPs when you create custom networks.

## 1️⃣ Who Assigns the Container IP by Default?

- When you run:

```js
docker run nginx
```

- You do NOT choose any IP manually.

- Docker does this internally:

- Creates (or uses) a virtual bridge network called: docker0
- That bridge has a subnet like:
```js
172.17.0.0/16
```

- Docker acts like a mini DHCP server

- It automatically assigns:

```js
172.17.0.2 → first container  
172.17.0.3 → second container  
172.17.0.4 → third container  
```

### ✅ You never see this unless you inspect it.

## 2️⃣ How to See Your Container’s IP

- Run:
```js
docker inspect <container_id>
```
- Look for:
```js
"IPAddress": "172.17.0.2"
```

- Or easier:
```js
docker exec -it <container_id> ip a
```

- You’ll see:
```js
eth0 → 172.17.0.2
```

## 3️⃣ Why This IP Is NOT Publicly Accessible
- This IP:

```js
172.17.x.x
```

- is a private internal Docker network IP.

- That means:

- ❌ You cannot access it directly from your browser

- ✅ Only:

- Other containers

- The host
- can access it

- That’s why we need:

```js
-p 3000:3000
```

- to expose it to the outside.

## 4️⃣ What If You Want to Control the IP? (Manual Assignment)

- You can only assign a fixed IP when using a custom bridge network.

- Step 1: Create your own Docker network

```js
docker network create \
  --subnet 192.168.100.0/24 \
  my-custom-net
```

- This creates a private network:
```js
192.168.100.1 → Bridge
192.168.100.2 → Available
192.168.100.3 → Available
...
```

- Step 2: Run a container with a fixed IP
```js
docker run --net my-custom-net --ip 192.168.100.10 nginx
```

- Now that container will always have:
```js
192.168.100.10
```

### ✅ This is useful for:

- Databases

- Legacy apps

- Fixed internal routing

## 5️⃣ What About Docker Compose?

- In docker-compose.yml:

```js
networks:
  mynet:
    ipam:
      config:
        - subnet: 192.168.50.0/24

services:
  app:
    image: node
    networks:
      mynet:
        ipv4_address: 192.168.50.10

```

- Now your container always uses:
- 192.168.50.10

## 6️⃣ Important Reality Check (Industry Best Practice)

- 🚫 In real production systems:

- We DO NOT rely on container IPs

- We DO NOT hardcode IPs

- ✅ Instead we use:

- Service names

- Docker DNS

- Kubernetes service discovery

- Example:
```js
axios.get("http://user-service:3000");
```
- Not:

```js
axios.get("http://172.17.0.4:3000");
```
- Because:

- Containers can restart

- IPs can change

- Names stay stable

## 7️⃣ How Docker Handles IP Allocation Internally

- Internally Docker uses:

- Network namespaces

- Linux bridge

- IPAM (IP Address Management)

- Flow:

```js
Docker Network Created
        ↓
Subnet Defined
        ↓
Free IP pulled from pool
        ↓
Assigned to container eth0

```

## ✅ Final One-Page Summary

- ✅ By default, Docker automatically assigns IPs

- ✅ It uses the docker0 bridge network

- ✅ IPs look like: 172.17.x.x

- ✅ These IPs are private and internal

- ✅ You can manually assign IPs only using custom networks

- ✅ In real projects, we use container names instead of IPs

- 🎯 Final 1-Line Answer

- You normally don’t decide a container’s IP — Docker automatically assigns it from its private bridge network. You only manually assign IPs when you create a custom network with a defined subnet.