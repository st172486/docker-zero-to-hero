# CMD vs Entry Point in Docker

- Think of CMD and ENTRYPOINT as:

- ENTRYPOINT = “Which program must run when this container starts.”

- CMD = “What arguments (or default command) to give that program.”

- They look similar in a Dockerfile, but they behave very differently when you run the container.


## 1. What happens when a container starts?

- When you run:

```js
docker run my-image
```


- Docker does basically:

```js
Start a process inside the container:
  final_command = ENTRYPOINT + CMD
  ```


- If only CMD is defined → Docker runs CMD.

- If ENTRYPOINT is defined, and CMD is defined → Docker runs:
ENTRYPOINT followed by CMD as its arguments.

- If ENTRYPOINT is defined, and you pass args in docker run → those args override CMD but do not override ENTRYPOINT.

## 2. CMD – “Default command or default arguments”
- Syntax forms

- You can write CMD in two main ways:

- Exec form (recommended)

```js
CMD ["nginx", "-g", "daemon off;"]
```


- This runs the binary directly (no shell involved).

- Shell form
```js

CMD nginx -g "daemon off;"
```

- This is like:

```js

/bin/sh -c "nginx -g 'daemon off;'"
```


- A shell (sh) is inserted automatically.

### How CMD behaves
- Case 1: Only CMD, no ENTRYPOINT
```js
FROM alpine
CMD ["echo", "Hello from CMD"]
```


- docker run my-image
- → runs: echo Hello from CMD

- docker run my-image ls -l
- → overrides CMD completely
- → runs: ls -l (CMD is replaced by whatever you type after the image name)

- So with only CMD:

- It is fully replaceable from the command line.

- Good when your image is just a “default command suggestion”.

## 3. ENTRYPOINT – “Main executable that always runs”

- ENTRYPOINT defines what program will always be run when the container starts.

- Syntax forms

- Exec form (recommended)
```js
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]  # optional
```


- Shell form
```js
ENTRYPOINT nginx
```


- This becomes /bin/sh -c "nginx" internally.

- Exec form is strongly preferred (better signal handling, easier to reason about).

- How ENTRYPOINT behaves
### Case 2: ENTRYPOINT only
```js
FROM alpine
ENTRYPOINT ["echo", "Hi,"]
```


- docker run my-image
- → runs: echo Hi,

- docker run my-image Suraj
- → runs: echo Hi, Suraj
- (the extra words after image name become arguments to ENTRYPOINT)

- Notice: when you pass args, they get appended, not replace the entrypoint.

- Overriding ENTRYPOINT

- You can override it only with the CLI flag:
```js

docker run --entrypoint ls my-image /
```


- Now it runs: ls / instead of echo Hi,.

## 4. Using ENTRYPOINT + CMD together (the most useful pattern)

- The most common and powerful way is:

- ENTRYPOINT = fixed program

- CMD = default arguments, which can be overridden.

- Example:
```js

FROM alpine
ENTRYPOINT ["curl"]
CMD ["https://example.com"]
```


- docker run my-curl-image
- → runs: curl https://example.com

- docker run my-curl-image https://google.com
- → runs: curl https://google.com
- (your CLI args replace CMD, but ENTRYPOINT (curl) stays)

- docker run --entrypoint wget my-curl-image https://example.com
- → runs: wget https://example.com
- (ENTRYPOINT overridden, CMD used as args)

- So you can remember:

- final_command = (ENTRYPOINT from image or CLI) + (CMD from image or CLI)

- If you pass extra args (no --entrypoint) → override CMD.

- If you use --entrypoint on CLI → override ENTRYPOINT, CMD still acts as args.

## 5. CMD vs ENTRYPOINT: Behavior comparison
- a) Overriding with docker run

- Let’s compare two Dockerfiles.

- Example A – only CMD
```js
FROM node:20
WORKDIR /app
COPY . .
CMD ["node", "server.js"]
```


- docker run my-node
- → node server.js

- docker run my-node node debug.js
- → CMD is replaced → node debug.js

- Example B – ENTRYPOINT + CMD
```js
FROM node:20
WORKDIR /app
COPY . .
ENTRYPOINT ["node"]
CMD ["server.js"]
```

- docker run my-node
- → node server.js

- docker run my-node debug.js
- → node debug.js (ENTRYPOINT fixed, CMD overridden)

- docker run --entrypoint bash my-node
- → bash server.js
- (ENTRYPOINT overridden, CMD still used as arg)

- b) Tool-style vs App-style images

- Tool-style image (good with ENTRYPOINT):
```js
FROM alpine
RUN apk add --no-cache curl
ENTRYPOINT ["curl"]
CMD ["--help"]
```

- Usage:

- docker run curl-image
- → curl --help

- docker run curl-image https://example.com
- → curl https://example.com

- This feels like curl is the “binary”.

- App-style image (often OK with just CMD):

```js
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

- Here:

- docker run app-image → npm start

- If you want debug or another command, just override CMD from CLI.

## 6. Shell form vs Exec form – subtle but important
Shell form
```js
ENTRYPOINT npm start
# or
CMD npm start
```


- This is actually:
```js
/bin/sh -c "npm start"
```


- Problems with shell form:

- Your app is not PID 1, /bin/sh is.

- Signals (like SIGTERM, SIGINT) may not reach your app properly.

- Graceful shutdown can be tricky.

- Exec form (recommended)
```js
ENTRYPOINT ["npm", "start"]
# or
CMD ["npm", "start"]
```

- Here:

- npm is PID 1, receives signals directly.

- Clean, predictable behavior.

- Rule of thumb:

- Use exec form (["cmd","arg1"]) for both CMD and ENTRYPOINT unless you really need shell features like pipelines, &&, environment variable expansion in the command string, etc.

## 7. How Docker decides what to run (priority)

- Inside the final image config, Docker stores:

- Config.Entrypoint

- Config.Cmd

- When you run: docker run [--entrypoint ...] IMAGE [ARGS...]

- If --entrypoint given → overrides Config.Entrypoint.

- If ARGS... given after image name:

- If there is an ENTRYPOINT → ARGS override Cmd.

- If there is no ENTRYPOINT → ARGS become the full command, replace CMD.

- The final executed command:

- If ENTRYPOINT exists: ENTRYPOINT + ARGS/CMD

- If no ENTRYPOINT: CMD or ARGS

## 8. When should you use which?
- Use only CMD when:

- Your image’s purpose is flexible.

- You want the user to easily replace the whole command.

- Example: language runtimes, base images, general-purpose tools.

```js
CMD ["node"]
# or
CMD ["bash"]
```

- Use ENTRYPOINT + CMD when:

- Your image has one main program that should always run.

- Users may pass extra arguments, but should not change the underlying executable.

- Example: web servers, CLIs packaged as containers.
```js
ENTRYPOINT ["dotnet", "MyApp.dll"]
CMD ["--urls", "http://0.0.0.0:8080"]
```

- Here:

- ENTRYPOINT: always dotnet MyApp.dll.

- CMD: default args for your app, easily overridden.

| Aspect                      | CMD                                    | ENTRYPOINT                                      |
| --------------------------- | -------------------------------------- | ----------------------------------------------- |
| What it defines             | Default **command** or **args**        | The **main executable** that always runs        |
| Overridden by CLI args      | **Yes**, fully (if no ENTRYPOINT)      | No, CLI args become **arguments to ENTRYPOINT** |
| Best use-case               | Default command, easy to change        | Fixed program, with optional default arguments  |
| Combine together?           | Yes → default arguments for ENTRYPOINT | Yes → ENTRYPOINT + CMD                          |
| Exec vs Shell form          | Both, exec form recommended            | Both, exec form recommended                     |
| Override via `--entrypoint` | N/A                                    | Yes, CLI `--entrypoint` replaces it             |
