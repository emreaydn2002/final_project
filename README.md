# Customer, Billing and Payment REST API

An earlier EVAM Java backend project implementing REST endpoints for customer, bill and payment records using a layered Spring Boot architecture.

## Features

- Create, list, update and delete customer, billing and payment records
- Service and repository layers for business logic and persistence
- DTO-based request and response models
- Database schema management with Liquibase

## Technology stack

Java 11 · Spring Boot 2.6.1 · Spring MVC · Spring Data JPA · Liquibase · Maven · PostgreSQL / H2 · ModelMapper

## Architecture

The application follows a layered structure:

```text
Controller -> Service -> Repository -> Database
                 |
             DTO / Model
```

Source code is under [`src/main/java/com/evam/`](src/main/java/com/evam/). The Liquibase changelog is at [`src/main/resources/db/changelog/changelog-master.xml`](src/main/resources/db/changelog/changelog-master.xml).

## API overview

| Method | Route pattern | Operation |
| --- | --- | --- |
| GET | `/{resource}/list` | List records |
| POST | `/{resource}/save` | Create a record |
| PUT | `/{resource}/update/{id}` | Update a record |
| DELETE | `/{resource}/remove/{id}` | Delete a record |

Supported resource names are `customer`, `bill` and `payment`. Routes are relative to the application's configured base path.

## Local development

1. Install JDK 11 and Maven, then clone the repository.
2. Review the datasource and Liquibase settings for your local PostgreSQL instance. Set the `DB_PASSWORD` environment variable before starting Maven or the application. Spring Boot and the Liquibase Maven plugin both read this variable.
3. Build and run with Maven.

```bash
mvn clean package
mvn spring-boot:run
```

This historical project uses Spring Boot 2.6.1. The build and runtime are unverified.

## Author

Emre Aydın · [GitHub profile](https://github.com/emreaydn2002)
