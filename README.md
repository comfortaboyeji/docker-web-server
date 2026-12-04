# Docker Web Server Project

## 1. Project Overview

This project demonstrates how to build and deploy a web server using Docker and Nginx.

The application runs inside a Docker container and serves a custom HTML webpage through a web browser.

## 2. Technologies Used

- Docker
- Nginx
- HTML5
- Ubuntu Linux
- WSL2

## 3. Project Structure

docker-web-server/
│
├── Dockerfile
├── index.html
├── .dockerignore
└── README.md

## 4. Build the Docker Image

Run the following command:

docker build -t my-web-server .

## 5. Run the Docker Container

docker run -d -p 8080:80 --name my-web-container my-web-server

## 6. Access the Web Server

Open your browser and visit:

http://localhost:8080

## 7. Monitor the Container

Check running containers:

docker ps

View container logs:

docker logs my-web-container

Monitor resource usage:

docker stats --no-stream my-web-container

## 8. Stop and Restart the Container

Stop:

docker stop my-web-container

Restart:

docker start my-web-container

## 9. Project Outcome

Successfully built a Docker image using Nginx, deployed a custom HTML website inside a Docker container, exposed the application through port 8080, and monitored container performance.

## 10. Conclusion

This project demonstrates practical knowledge of Docker image creation, container deployment, web server configuration, container monitoring, and basic container management.
