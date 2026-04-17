# 🐳 Microservice Dockerization Guide

This guide explains how to containerize each Spring Boot microservice using Docker, and then orchestrate them using Docker Compose.

---

## 📌 Overview

We follow a **two-step approach**:

1. **Per-service Dockerization**  
   Each microservice gets its own `Dockerfile` and optional `docker-compose.yml`.

2. **Collective Orchestration**  
   Combine all services into a single `docker-compose.yml` for full system deployment.

Follow the first approach and individually test, debug your applications and then only move to the second "collective" orchestration.

---

## ✅ Prerequisites

Make sure you have:

- Docker installed → https://docs.docker.com/get-docker/
- Docker Compose installed (comes with Docker Desktop)
- Java 21 (for building locally) - ✅ Already follows
- Maven or Gradle - ✅ Already follows

---

## 📁 Recommended Project Structure

```txt
project-root/
│
├── mqtt-service/
│ ├── src/
│ ├── target/
│ │ └── app.jar
│ ├── Dockerfile
│ └── docker-compose.yml (optional - per service)
│
├── another-service/
│ ├── Dockerfile
│ └── ...
│
└── docker-compose.yml (global orchestration)
```
---

## 🧱 Step 1: Dockerize Each Microservice

### 📄 Dockerfile (for every Spring Boot service)

Place this inside each microservice root directory:

```dockerfile
# Use Java runtime
FROM eclipse-temurin:21-jdk-jammy

# Set working directory inside container
WORKDIR /app

# Copy jar file into container
COPY target/*.jar app.jar

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 1.1 ⚙️ Build the JAR

Provide a name for your applications jar file inside `pom.xml`

<img width="466" height="138" alt="image" src="https://github.com/user-attachments/assets/da160b44-8a1a-4cb4-81cb-6854a7fbd267" />

<br><br>

Before building the Docker image, generate the JAR file using Maven.


`mvn package -Dskip Tests`
<br><br>

<img width="596" height="179" alt="image" src="https://github.com/user-attachments/assets/4bced95c-6fb2-4dfe-ad67-085e168f4eed" />
<br><br>


### 1.2 🐳 Build Docker Image

Run the Docker build command inside the microservice folder to create an image for your service.

```bash
docker build -t micro-service .
```

Replace the name 'micro-service' with your prefered named. For clarity purposes use 'serviceName-service'



### 1.3 ▶️ Run Container (Standalone)

You can run the built Docker image as a container and expose the application port to your local machine.

```bash
docker run -p 8080:8080 micro-service
```
---

## 🧪 Step 2: Per-Service Docker Compose (Optional)

Create a docker-compose file inside each service for local testing. This is useful when you want to quickly spin up a single service without the entire system.

```yml
version: "3.8"

services:
  mqtt-service:
    build: .
    ports:
      - "8091:8080"
```

Then use Docker Compose to build and start the service.

`docker compose up --build`

---

## 🧩 Step 3: Collective Docker Compose

Once all services are working individually, create a root-level docker-compose file to orchestrate all services together.

This allows you to manage the entire microservice system with a single command.



### 3.1 📄 Global docker-compose.yml

Define all services including:

- Database service
- Microservices
- Volumes for persistence
- Environment variables for configuration

Make sure each service points to the correct dependencies (e.g., database).

```yml
version: "3.8"

services:

  db:
    image: timescale/timescaledb:latest-pg14
    container_name: master_timescaledb
    environment:
      POSTGRES_DB: mqtt_sensor_data
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - db_data:/var/lib/postgresql/data

  mqtt-service:
    build: ./mqtt-service
    container_name: mqtt-subscriber-service
    ports:
      - "8091:8080"
    depends_on:
      - db
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/mqtt_sensor_data
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres

volumes:
  db_data:
```

- Dont change anything except adding a new container like mqtt-service to this existing file

.
.
.
<br><br>

#### 🚧 🚧 🚧  Important

> **_Please reserve a port number for your own application by mentioning it in the Discussion chat. _**
> **Failure to adhere this principle, will cause confusions in the application, that's very hard to resolve.**

.
.
.
<br><br>

### 3.2 🚀 Run Entire System

From the project root, use Docker Compose to:

- Build all images

```bash
docker compose up --build
```

- Start all containers

```bash
docker compose up
```

- Stop all services when needed

```bash
docker compose down
```
---

## 🔑 Important Notes & Best Practices

### 🔄 Service Communication

- Services communicate using Docker’s internal network.

- Use service names (not localhost) as hostnames when connecting between services.

_Example:_

```
jdbc:postgresql://db:5432/mqtt_sensor_data
```


### 🧠 depends_on Limitation

The `depends_on` directive only controls startup order, not service readiness.

To handle this properly:

- Add retry logic in your application  
- Or use a wait-for mechanism to ensure dependencies are ready.(_Can add this in application.yml_)



---

### 📊 Persistent Data

Use Docker volumes to persist database data so it is not lost when containers are restarted or removed.

```yml
volumes:
  - db_data:/var/lib/postgresql/data
```

---

### 🛠 Debugging

Useful debugging approaches include:

- Viewing container logs
```bash
docker compose logs -f micro-service
```

- Accessing a running container shell
```bash
docker exec -it mqtt-subscriber-service bash
```

---


## 📌 Summary

- Start with individual Dockerfiles  
- Test each service independently  
- Move to a centralized docker-compose setup  
- Use environment variables and volumes for better production readiness  

---

