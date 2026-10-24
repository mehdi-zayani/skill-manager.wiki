# Skill Manager

**Technical Documentation · Full-Stack Application**

Skill Manager is a full-stack application for managing a catalog of IT skills. It provides a REST API and a web interface for creating, browsing, searching, and organizing skills by category.

The project demonstrates a modern Java and Angular development stack, with PostgreSQL for data persistence and Flyway for database schema migrations.

---

## Overview

### Key Features

- **Skill management** — Create, retrieve, update, and delete skills.
- **Categorization** — Organize skills into predefined categories.
- **Search and filtering** — Find skills using search criteria and category filters.
- **Sorting and pagination** — Navigate and organize skill collections through the REST API.
- **Autocomplete** — Retrieve suggestions while entering a skill name.
- **Data validation** — Apply validation rules and handle errors through the API.

### Technology Stack

**Backend**
- Java 25
- Spring Boot
- Spring Web
- Spring Data JPA and Hibernate
- Jakarta Validation
- Maven

**Database**
- PostgreSQL
- Flyway

**Frontend**
- Angular
- TypeScript
- SCSS
- npm

**Development Environment**
- Docker Compose
- Git and GitHub

---

## Application Architecture

Skill Manager separates the user interface, application logic, and data persistence into distinct components.

```text
┌──────────────────────────────┐
│        Angular Web App       │
│       TypeScript / SCSS      │
└──────────────┬───────────────┘
               │ HTTP / REST
               ▼
┌──────────────────────────────┐
│       Spring Boot API        │
│        Java / Spring         │
└──────────────┬───────────────┘
               │ JPA / Hibernate
               ▼
┌──────────────────────────────┐
│          PostgreSQL          │
│       Persistent Storage     │
└──────────────────────────────┘
```

Flyway manages database schema changes through versioned migrations.

During local development, the Angular development server uses a proxy to forward API requests to the Spring Boot backend.

---

## Documentation

Use the following sections to explore the project in more detail.

- **[Architecture](Architecture)** — Application components, responsibilities, and communication flow.
- **[API Reference](API-Reference)** — REST endpoints, request parameters, validation rules, and response formats.
- **[Database & Migrations](Database-and-Migrations)** — Data persistence, schema management, and Flyway migrations.
- **[Configuration & Security](Configuration-and-Security)** — Environment configuration and secret-management practices.
- **[Testing & Troubleshooting](Testing-and-Troubleshooting)** — Test execution, build verification, and common development issues.

*These pages can be completed progressively as the project documentation evolves.*

---

## Getting Started

Before running the application, make sure the required development tools are installed.

**Prerequisites**
- Java Development Kit (JDK)
- Maven
- Node.js and npm
- Docker and Docker Compose

Follow the component-specific instructions to configure and run the application.

- [[Main Project README](https://github.com/mehdi-zayani/skill-manager)](https://github.com/mehdi-zayani/skill-manager)
- [[Backend README](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)
- [[Frontend README](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)

The README files provide the practical setup instructions. This Wiki focuses on the architecture, implementation details, and development workflow.

---

## Project Scope

Skill Manager is a portfolio project focused on demonstrating full-stack software engineering practices, including:

- REST API design and implementation.
- Separation of frontend and backend responsibilities.
- Relational database persistence and schema versioning.
- Input validation and error handling.
- Search, filtering, sorting, and pagination.
- Maintainable project structure and technical documentation.

The project is intended to evolve incrementally, with an emphasis on clarity, maintainability, and practical engineering decisions.

---

## Project Links

- **Source Code:** [[GitHub Repository](https://github.com/mehdi-zayani/skill-manager)](https://github.com/mehdi-zayani/skill-manager)
- **Backend:** [[Spring Boot Service](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)
- **Frontend:** [[Angular Application](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)

**Documentation status:** Work in progress.