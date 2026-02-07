# Docker

What is a container ?
A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. A Docker container image is a lightweight, standalone, executable package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.

For a one liner 

A container is a bundle of Application, Application libraries required to run your application and the minimum system dependencies.

Container VS Virtual Machine 

VM 
- Has full OS
- Runs on hypervisor
- Is heavier and slow
- Provides complete isolation and is more secure
- More resource intensive as each Vm needs it's OS

Container 
- Shares host OS; only packages the application and dependencies
- Lightweight
- Start time is fast
- Less isolation as shared host OS
- Run on caontianer engines ( Ex : Docker )


Docker is a containerization platform that provides an easy way to containerize applications.

Key capabilities:

Build container images
Run images to create containers
Push containers to registries (DockerHub, Quay.io, etc.)

Important: Containerization is a concept/technology, Docker implements containerization.


Docker Architecture
Docker Daemon (dockerd) = Brain of Docker

If Docker Daemon stops → Docker stops working
Manages all Docker operations


Docker Lifecycle (3 Main Commands)

docker build → Builds Docker images from Dockerfile
docker run → Runs containers from Docker images
docker push → Pushes images to public/private registries


Docker client 
How users communicate with docker -- using docker client 

Docker desktop 
Docker Desktop is an easy-to-install application for your Mac, Windows or Linux environment that enables you to build and share containerized applications and microservices. Docker Desktop includes the Docker daemon (dockerd), the Docker client (docker), Docker Compose, Docker Content Trust, Kubernetes, and Credential Helper. 

Docker registries 
A Docker registry stores Docker images. Docker Hub is a public registry that anyone can use, and Docker is configured to look for images on Docker Hub by default. You can even run your own private registry.

When you use the docker pull or docker run commands, the required images are pulled from your configured registry. When you use the docker push command, your image is pushed to your configured registry. Docker objects

Docker file : created docker images 




  
