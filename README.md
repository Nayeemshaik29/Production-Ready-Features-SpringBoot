<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Production-Ready Spring Boot: a terminal calls the health endpoint and reads status UP.">
  </picture>
</p>

A Spring Boot service that adds the pieces a demo usually skips: audit fields and revision history, one error format, API documentation, file logging and a typed client for another service.

![Java](https://img.shields.io/badge/Java-22-1D2B3A?logo=openjdk&logoColor=FF8A80)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.1-1D2B3A?logo=springboot&logoColor=FF8A80)
![MySQL](https://img.shields.io/badge/MySQL-1D2B3A?logo=mysql&logoColor=8CE0C8)
![Hibernate Envers](https://img.shields.io/badge/Hibernate-Envers-1D2B3A?logo=hibernate&logoColor=8CE0C8)

## What is in it

| Feature | How it is done |
|---|---|
| Audit fields | `AuditableEntity` adds `createdDate`, `updatedDate`, `createdBy` and `updatedBy`; `AuditorAwareImpl` supplies the user name (a fixed value in this demo) |
| Revision history | Hibernate Envers (`@Audited`) keeps every version of a post; `GET /audit/posts/{postId}` returns them |
| One error format | `GlobalExceptionHandler` turns `ResourceNotFoundException` into an `ApiError`, and `ApiResponse` wraps normal results |
| API docs | springdoc OpenAPI (Swagger UI) |
| Health checks | Spring Boot Actuator (`/actuator/health`) |
| Logging | `logback-spring.xml` writes to the console and to daily rolling files in `logs/` |
| Calling another service | `EmployeeClient` uses a `RestClient` against `employeeService.base.url` |
| DTO mapping | ModelMapper |

## Request flow

```mermaid
flowchart LR
    C["Client"] --> PC["PostController<br/>/posts"]
    C --> AC["AuditController<br/>/audit/posts/{id}"]
    PC --> S["PostService"]
    S --> R["PostRepository<br/>Spring Data JPA"]
    R --- DB[("MySQL<br/>post tables + Envers history")]
    AC -->|AuditReader| DB
    S -.-> EC["EmployeeClient<br/>RestClient"]
    PC -. errors .-> GH["GlobalExceptionHandler"]
```

## Endpoints

| Method | Path |
|---|---|
| GET | `/posts`, `/posts/{postId}` |
| POST | `/posts` |
| PUT | `/posts/{postId}` |
| GET | `/audit/posts/{postId}` |

## Run it

You need JDK 22 and MySQL. The service runs on port 9000.

```bash
mysql -u root -p -e 'CREATE DATABASE prod_ready_features'
# set spring.datasource.username/password in src/main/resources/application.properties
# also add: employeeService.base.url=http://localhost:8080/api/v1   (the URL of an employee service)
./mvnw spring-boot:run
```

The `employeeService.base.url` property is required because `RestClientConfig` reads it with `@Value` and `application.properties` does not define it. The value above is only an example. Swagger UI is served by springdoc, normally at `/swagger-ui/index.html`.

## Things to know

- `application.properties` holds the database password as a literal. Use an environment variable and change it if it is in use anywhere.
- The root log level in `logback-spring.xml` is `debug`.

## Project structure

```
src/main/java/com/codingshuttle/anuj/prod_ready_features/prod_ready_features/
├── controllers/   PostController, AuditController
├── services/      PostService
├── repositories/  PostRepository
├── entities/      PostEntity, AuditableEntity
├── advice/        GlobalExceptionHandler, ApiError, ApiResponse
├── clients/       EmployeeClient and its RestClient implementation
├── config/        AppConfig, RestClientConfig
└── auth/          AuditorAwareImpl
src/main/resources/  application.properties, logback-spring.xml
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
