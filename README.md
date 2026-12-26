# Employee–Project Matching System

REST API for managing employees, projects and their assignments, built with **Java 17** and **Spring Boot 3**. It tracks which employee works on which project and archives working time.

## Tech stack

Java 17 · Spring Boot 3.1 · Spring Data JPA (Hibernate) · PostgreSQL · Maven · Postman for endpoint testing

## Architecture

Layered structure: `controller` → `service` (interface + implementation) → `repository` (JPA), with `entity`, `dto` and a `Mapper` that converts between entities and DTOs.

## Endpoints

Each resource offers CRUD operations under its own path:

| Resource | Path | Operations |
|---|---|---|
| Users | `/user` | `GET /get`, `POST /add`, `PUT /update`, `DELETE /delete` |
| Projects | `/project` | `GET /get`, `POST /add`, `PUT /update`, `DELETE /delete` |
| Project details | `/project_detail` | `GET /get`, `POST /add`, `PUT /update`, `DELETE /delete` |
| Project assignments | `/projectAssignment` | `GET /get`, `POST /add`, `PUT /update`, `DELETE /delete` |
| Work-time archive | `/workTimeArchive` | `GET /get`, `POST /add`, `PUT /update`, `DELETE /delete` |

## How to run

1. Create a PostgreSQL database named `demo` on `localhost:5432`.
2. Provide the database credentials as environment variables:
   ```bash
   export DB_USERNAME=postgres
   export DB_PASSWORD=your_password
   ```
3. Start the application:
   ```bash
   cd employee
   ./mvnw spring-boot:run
   ```

Tables are created automatically (`spring.jpa.hibernate.ddl-auto=update`).
