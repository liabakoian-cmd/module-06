Task 1 — Dockerized Echo Node Server
Description

Dockerized version of echo-node-server.

The application is a simple HTTP echo server built with Node.js.

Docker Best Practices
Minimal base image: node:22-alpine reduces image size.
Non-root user: the application runs as the unprivileged node user.
Dockerignore: unnecessary files are excluded from the build context.
Environment variables: the application port is configurable through PORT.
Small runtime: no unnecessary npm dependencies are installed.
Explicit working directory: application files are stored in /app.
Exec-form CMD: the application starts using Docker's recommended exec form.
File ownership: application files are copied with ownership assigned to node.
Build the image

Run from the repository root:

powershell
docker build -t echo-node-server:1.0 ./task-1

Run the container
powershell
docker run -d --name echo-node-server -p 8083:8083 echo-node-server:1.0

Test the application
powershell
curl.exe -i http://localhost:8083


Send a POST request:

powershell
curl.exe -X POST http://localhost:8083 -H "Content-Type: application/json" -d '{"message":"Hello Docker!"}'


View application logs:

powershell
docker logs echo-node-server

Security verification
powershell
docker exec echo-node-server whoami
docker exec echo-node-server id


The application runs as user node (UID 1000), not root.

Stop and remove the container
powershell
docker stop echo-node-server
docker rm echo-node-server

Docker Hub

Published image:

https://hub.docker.com/r/li177b/echo-node-server

Image tag: 1.0

Pull image:

powershell
docker pull li177b/echo-node-server:1.0


Run the published image:

powershell
docker run -d --name echo-node-server -p 8083:8083 li177b/echo-node-server:1.0

Image size

The image is published on Docker Hub. Its size can be checked in the repository's Tags section.

Docker Hub: https://hub.docker.com/r/li177b/echo-node-server