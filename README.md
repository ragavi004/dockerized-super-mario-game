# dockerized-super-mario-game
Containerized a TypeScript Super Mario Bros browser game using Docker multi-stage builds, Node.js Alpine, and http-server.

A browser-based Super Mario Bros game built with **TypeScript, HTML5 Canvas, and modern web technologies**, which I containerized and ran using **Docker**.

I built this project to get hands-on experience with Docker containerization, Dockerfile optimization, multi-stage builds, image layers, dependency caching, and running a production-ready frontend inside a container.

The application runs entirely in the browser and includes Mario-style movement, jumping, enemies, coins, platforms, scoring, lives, and sound effects.

---

## What I Built

I started with a TypeScript-based browser game and then containerized the application using Docker.

The main goal of the Docker implementation was to separate the application **build process** from the **runtime environment**.

The final Docker image contains only what is required to serve the production build instead of carrying the complete source code and development dependencies.

### What I implemented

* Built the game using TypeScript and HTML5 Canvas
* Created a Dockerfile using a **multi-stage build**
* Used `node:18-alpine` as the base image
* Used `npm ci` for reproducible dependency installation
* Took advantage of Docker layer caching
* Built the application using `npm run build`
* Copied only the generated `dist` artifact into the final image
* Installed `http-server` to serve the production files
* Exposed port `8080`
* Built the Docker image
* Ran the application as a Docker container
* Verified the application through the browser

---

# Game Features

The original application includes:

* Physics-based Mario movement
* Running and jumping
* Enemy Goombas
* Enemy stomping
* Coin collection
* Platform collision
* Score system
* Three-life system
* Game-over state
* Retro sound effects using Web Audio API
* Responsive canvas rendering

---

# Project Structure

```text
├── src/
│   ├── game/
│   │   ├── entities/
│   │   │   ├── Player.ts
│   │   │   ├── Enemy.ts
│   │   │   ├── Coin.ts
│   │   │   └── Platform.ts
│   │   ├── Game.ts
│   │   ├── GameRenderer.ts
│   │   ├── InputHandler.ts
│   │   ├── SoundManager.ts
│   │   └── CollisionDetector.ts
│   ├── styles/
│   │   └── game.css
│   └── main.ts
├── index.html
├── Dockerfile
├── package.json
└── README.md
```

---

# Docker Containerization

The main part of this hands-on was containerizing the game.

Instead of installing Node.js and the dependencies directly on my machine and manually serving the application, I created a Docker image that contains the application and everything required to run it.

I used a **multi-stage Docker build** so that the environment used to build the application is separated from the environment used to run it.

---

# Dockerfile

```dockerfile
# BUILD STAGE
FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


# DEPLOY STAGE
FROM node:18-alpine

WORKDIR /app

COPY --from=build /app/dist ./dist

RUN npm install -g http-server

EXPOSE 8080

CMD ["http-server", "dist", "-p", "8080", "c-1"]
```

---

# Dockerfile Explanation

## 1. Build Stage

```dockerfile
FROM node:18-alpine AS build
```

I started with the official **Node.js 18 Alpine image**.

I used Alpine because it is a lightweight Linux-based image.

I also gave this stage the name `build`.

```text
node:18-alpine
       │
       └── Build stage
             └── named "build"
```

The `build` alias becomes important later when I copy the production artifact into the final image.

---

## 2. Set the Working Directory

```dockerfile
WORKDIR /app
```

I created `/app` as the working directory inside the container.

After this instruction, commands such as:

```bash
npm ci
npm run build
```

are executed from `/app`.

---

## 3. Copy Dependency Files First

```dockerfile
COPY package*.json ./
```

Instead of immediately copying the entire source code, I first copied only the package files.

This includes files such as:

```text
package.json
package-lock.json
```

This is important because Docker builds images in layers.

I intentionally separated dependency installation from source-code copying so Docker can reuse the dependency layer when my application source changes but the dependencies remain unchanged.

---

## 4. Install Dependencies

```dockerfile
RUN npm ci
```

I used `npm ci` to install the dependencies from the lock file.

The important part here is that the dependency installation happens before copying the source code.

For example:

```text
package.json
package-lock.json
        │
        ▼
     npm ci
        │
        ▼
dependencies layer
```

If I modify only a TypeScript file later, Docker can reuse this layer instead of installing all dependencies again.

This improves build performance through Docker's layer caching.

---

## 5. Copy Application Source

```dockerfile
COPY . .
```

After installing the dependencies, I copied the application source code into the container.

At this point the container has the project files required to build the application.

---

## 6. Build the Application

```dockerfile
RUN npm run build
```

I then ran the application's production build command.

The TypeScript source is compiled/bundled into the production output.

The resulting production artifact is created in:

```text
/app/dist
```

Conceptually:

```text
TypeScript source
       │
       │ npm run build
       ▼
     /dist
       │
       └── production build artifact
```

---

# Deploy Stage

After building the application, I created a second image stage.

```dockerfile
FROM node:18-alpine
```

This starts a fresh image.

The important concept here is that the second stage does **not automatically contain everything from the first stage**.

This allows me to selectively copy only the artifact I need.

---

## 7. Set the Runtime Working Directory

```dockerfile
WORKDIR /app
```

I again use `/app` as the working directory in the runtime container.

---

## 8. Copy Only the Production Artifact

```dockerfile
COPY --from=build /app/dist ./dist
```

This is the key part of the multi-stage build.

I am telling Docker:

> Go to the stage named `build`, take `/app/dist`, and copy it into `/app/dist` in the current stage.

```text
BUILD STAGE

/app
 ├── src
 ├── node_modules
 ├── package.json
 └── dist
       │
       │ COPY --from=build
       ▼
DEPLOY STAGE

/app
 └── dist
```

I don't need the original TypeScript source code in the runtime stage.

I also don't need the build-stage dependencies there.

I only need the generated production artifact.

This is one of the main benefits of multi-stage Docker builds.

---

## 9. Install http-server

```dockerfile
RUN npm install -g http-server
```

The application is a browser-based frontend, so after building it I need a web server to serve the generated static files.

I installed `http-server` globally inside the runtime image.

---

## 10. Expose Port 8080

```dockerfile
EXPOSE 8080
```

I documented port `8080` as the port used by the containerized application.

This does not itself publish the port to my host machine.

The actual host-to-container mapping happens when I run the container:

```bash
docker run -p 8080:8080 ...
```

The mapping is:

```text
My machine
localhost:8080
      │
      │ Docker port mapping
      ▼
Container
:8080
      │
      ▼
http-server
      │
      ▼
/app/dist
```

---

## 11. Start the Application

```dockerfile
CMD ["http-server", "dist", "-p", "8080", "c-1"]
```

This defines the default command that runs when the container starts.

The intention is to start `http-server`, serve the `dist` directory, and listen on port `8080`.

> Note: the final `c-1` argument is part of the Dockerfile I used during the hands-on. If this was not intentional, I would remove it and use `CMD ["http-server", "dist", "-p", "8080"]`.

---

# 🔨 Building the Docker Image

After creating the Dockerfile, I built the Docker image using:

```bash
docker build -t super-mario-game .
```

Here:

```text
docker build
    │
    ├── -t super-mario-game
    │       └── gives the image a name
    │
    └── .
        └── uses the current directory as the build context
```

During the build Docker:

1. Pulled `node:18-alpine` if it was not already available
2. Created the build stage
3. Set `/app` as the working directory
4. Copied the package files
5. Installed dependencies using `npm ci`
6. Copied the application source
7. Ran `npm run build`
8. Created the deploy stage
9. Copied `/app/dist` from the build stage
10. Installed `http-server`
11. Created the final Docker image

---

# Running the Container

After building the image, I ran it using:

```bash
docker run -p 8080:8080 super-mario-game
```

The `-p` option maps:

```text
Host port 8080
      │
      ▼
Container port 8080
```

I could then access the application from my browser at:

```text
http://localhost:8080
```

---

# Verification

After starting the container, I verified that the application was accessible through the browser.

The verification flow was:

```text
Dockerfile
    │
    ▼
docker build
    │
    ▼
Docker Image
    │
    ▼
docker run -p 8080:8080
    │
    ▼
Container
    │
    ▼
http-server
    │
    ▼
dist/
    │
    ▼
Browser
    │
    ▼
Super Mario Game
```

I also verified the Docker build and run process as part of the hands-on exercise.

---

# What I Learned

Through this project, I got hands-on experience with:

### Docker Images

I learned how a Dockerfile is converted into an image through a sequence of layers.

### Docker Build Context

I understood how:

```bash
docker build -t super-mario-game .
```

uses the current directory as the build context.

### Docker Layer Caching

I intentionally placed:

```dockerfile
COPY package*.json ./
RUN npm ci
```

before:

```dockerfile
COPY . .
```

so dependency installation can be cached when only application source code changes.

### Multi-Stage Builds

I learned how to separate:

```text
Build Environment
       ↓
Production Artifact
       ↓
Runtime Environment
```

and copy only the required artifact between stages.

### Container Port Mapping

I understood the difference between:

```dockerfile
EXPOSE 8080
```

and:

```bash
docker run -p 8080:8080
```

`EXPOSE` documents the container port, while `-p` publishes/maps the port to the host.

### Production Build vs Source Code

Instead of running the TypeScript source directly, I built the application first and served the generated `dist` files from the runtime container.


# Technologies Used

* TypeScript
* HTML5 Canvas
* JavaScript
* Node.js 18
* npm
* Docker
* Docker Multi-Stage Builds
* Alpine Linux
* http-server

---

# Key Docker Concepts Demonstrated

```text
                    Docker Build
                         │
                         ▼
                ┌─────────────────┐
                │  Build Stage    │
                │ node:18-alpine  │
                │                 │
                │ npm ci          │
                │ npm run build   │
                └────────┬────────┘
                         │
                    /app/dist
                         │
                         ▼
                ┌─────────────────┐
                │  Deploy Stage   │
                │ node:18-alpine  │
                │                 │
                │ copy dist       │
                │ http-server     │
                └────────┬────────┘
                         │
                         ▼
                   Docker Image
                         │
                         ▼
                   Docker Container
                         │
                         ▼
                  localhost:8080
                         │
                         ▼
                  🎮 Mario Game
```

---

# Possible Improvements

Some improvements I could make in a future iteration:

* Use a dedicated lightweight static web server such as Nginx instead of a Node-based server
* Add a `.dockerignore` file to reduce the Docker build context
* Add Docker image tagging/versioning
* Push the image to Docker Hub
* Automate Docker image builds using CI/CD
* Deploy the container to AWS or Azure
* Add container health checks
* Scan the Docker image for vulnerabilities
* Run the container as a non-root user
* Optimize the runtime image further

---

# Project Purpose

This project was not only about building a browser game.

I used the application as a practical way to learn and demonstrate **Docker containerization concepts**.

The hands-on flow was:

```text
Build Application
      ↓
Create Dockerfile
      ↓
Understand Docker Layers
      ↓
Implement Multi-Stage Build
      ↓
Build Docker Image
      ↓
Run Docker Container
      ↓
Map Container Port
      ↓
Verify Application
```

