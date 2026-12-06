# Production-Ready Features in Spring Boot 🏭

<p align="center"><img src="docs/banner.svg" width="100%" alt="Production-Ready Spring Boot banner"/></p>

> A hands-on Spring Boot project showing what separates a demo from a **production-ready service**: auditing, global error handling, API docs, monitoring, logging and typed HTTP clients.

![Java](https://img.shields.io/badge/Java-22-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.1-6DB33F?logo=springboot)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

## ✅ Features covered

| Feature | Where |
|---|---|
| **Layered CRUD** (controller, service, repository, DTO via ModelMapper) | `controllers/`, `services/`, `repositories/`, `dto/` |
| **Global exception handling** with a uniform `ApiResponse` / `ApiError` envelope | `advice/` |
| **JPA auditing** (`createdBy`, `createdAt`, ...) through `AuditorAware` | `auth/AuditorAwareImpl`, `entities/AuditableEntity` |
| **Entity history** with Hibernate Envers revisions | `controllers/AuditController` |
| **Actuator** health and metrics endpoints | `spring-boot-starter-actuator` |
| **OpenAPI / Swagger UI** documentation | springdoc-openapi |
| **Structured logging** with Logback profiles | `logback-spring.xml` |
| **Declarative HTTP client** to an external service | `clients/EmployeeClient` |

## 🏗️ Request flow

```mermaid
flowchart LR
    C["Client"] --> CT["PostController"]
    CT --> S["PostService"]
    S --> R["PostRepository<br/>Spring Data JPA"]
    R --- DB[("MySQL<br/>+ Envers audit tables")]
    S --> EC["EmployeeClient<br/>RestClient"]
    CT -. errors .-> GH["GlobalExceptionHandler<br/>ApiResponse / ApiError"]
    A["Actuator + Swagger UI"] -.-> CT
```

## 🚀 Run

```bash
# configure MySQL credentials in src/main/resources/application.properties
./mvnw spring-boot:run
```

Swagger UI: `http://localhost:8080/swagger-ui.html` · Health: `http://localhost:8080/actuator/health`

---

<p align="center">Built by <a href="https://github.com/Nayeemshaik29"><b>Shaik Nayeem Basha</b></a> · <a href="https://nayeem-shaik.vercel.app">Portfolio</a></p>
