# NGINX Docker Assignment

## Project Description
This project runs a simple website using NGINX inside a Docker container based on the Ubuntu latest image.

## Project Files
- Dockerfile
- index.html
- mysite.conf

## Docker Image
ubuntu:latest

## Build Docker Image
```bash
docker build -t nginx-docker-assignment .
```

## Run Docker Container
```bash
docker run -d -p 8080:80 --name nginx-assignment-container nginx-docker-assignment
```

## Verify Container
```bash
docker ps
```

## Website URL
http://localhost:8080

## Result
The website is successfully running using NGINX inside a Docker container.
