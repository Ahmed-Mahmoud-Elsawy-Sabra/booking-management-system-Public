# Booking Management System

Java/Spring Boot API for managing patients, accounts, and clinic bookings. The repository contains a PostgreSQL-backed service, a Dockerfile, and a GitHub Actions build/publish workflow.

## Local setup

Requires Java 21 and Docker with Compose.

```bash
cp .env.example .env
# Set your database password and two unique OAuth client secrets in .env.
docker compose up --build
```

The API is configured for port **2006**. For local Maven development, run PostgreSQL separately and set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD` for your environment. Also export distinct, non-empty `BOOKING_OIDC_CLIENT_SECRET` and `BOOKING_POSTMAN_CLIENT_SECRET`.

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

This is a learning project. Before exposing it publicly, review OAuth authorization scopes, redirect URIs, persistence and production key management. The PR verification workflow uses an isolated PostgreSQL service and synthetic test credentials; it never publishes an image.
