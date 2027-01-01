# Booking Management System

Java/Spring Boot API for managing patients, accounts, and clinic bookings. The repository contains a PostgreSQL-backed service, a Dockerfile, and a GitHub Actions build/publish workflow.

## Local setup

Requires Java 21 and Docker with Compose.

```bash
cp .env.example .env
# Edit .env with your own database password.
docker compose up --build
```

The API is configured for port **2006**. For local Maven development, run PostgreSQL separately and set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` for your environment.

```bash
./mvnw test
./mvnw package
```

## Repository layout

- `src/main/java/com/BookingManagementSystem/Controller/`: HTTP endpoints
- `Service/`: booking, account, patient, and notification logic
- `Repository/`: persistence interfaces
- `Configuration/`: Spring Security configuration
- `docker-compose.yml`: application and PostgreSQL services

## Deployment and security notes

GitHub Actions builds and pushes the container image using repository secrets. Check the workflow and Docker Hub ownership before enabling publishing on your fork. The local `.env` file must not be committed. Credentials previously stored in committed files should be rotated; deleting a file does not remove it from Git history.

This is a learning project. Before exposing it publicly, review OAuth client credentials in `SecurityConfig.java`, limit Actuator endpoints, and configure production secrets and error handling.
