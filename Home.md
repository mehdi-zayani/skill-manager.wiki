<html><head></head><body><h1><span>Skill Manager Wiki</span></h1><p><span>Welcome to the technical documentation for </span><strong><span>Skill Manager</span></strong><span>, a full-stack application for managing a catalog of IT skills.</span></p><p><span>The project combines a REST API built with Java and Spring Boot, an Angular web interface, and PostgreSQL for persistent storage.</span></p><h2><span>Project Overview</span></h2><p><span>Skill Manager allows users to manage IT skills through a web interface and a REST API. Skills can be organized by category, searched, filtered, sorted, and paginated. The application also provides autocomplete suggestions to help users discover existing skills.</span></p><h2><span>Technology Stack</span></h2>
Component | Technologies
-- | --
Backend | Java 25, Spring Boot, Spring Data JPA, Hibernate
Database | PostgreSQL, Flyway
Frontend | Angular, TypeScript, SCSS
Validation | Jakarta Validation
Build tools | Maven, npm
Local environment | Docker Compose

<h2><span>Documentation</span></h2><p><span>Use the following pages to explore the implementation and development workflow.</span></p><ul><li><p><strong><span>Architecture</span></strong><span> — Application structure, component responsibilities, and communication flow.</span></p></li><li><p><strong><span>API Reference</span></strong><span> — REST endpoints, request parameters, validation rules, and response examples.</span></p></li><li><p><strong><span>Database &amp; Migrations</span></strong><span> — Data model, database schema, and Flyway migration workflow.</span></p></li><li><p><strong><span>Configuration &amp; Security</span></strong><span> — Environment variables, local configuration, and security best practices.</span></p></li><li><p><strong><span>Testing &amp; Troubleshooting</span></strong><span> — Automated tests, build verification, and common development issues.</span></p></li></ul><p><em><span>Some sections may be added progressively as the documentation is completed.</span></em></p><h2><span>Getting Started</span></h2><p><span>To clone the repository, configure the local environment, start PostgreSQL, and run the backend and frontend, follow the instructions in the project README files:</span></p><ul><li><p><a href="https://github.com/mehdi-zayani/skill-manager"><span>Main README</span></a></p></li><li><p><a href="https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service"><span>Backend README</span></a></p></li><li><p><a href="https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app"><span>Frontend README</span></a></p></li></ul><h2><span>Project Scope</span></h2><p><span>Skill Manager is a portfolio project demonstrating full-stack development with Java, Spring Boot, Angular, and PostgreSQL. This Wiki documents its architecture, API behavior, data persistence, and development practices.</span></p></body></html># Skill Manager Wiki

Welcome to the technical documentation for **Skill Manager**, a full-stack application for managing a catalog of IT skills.

The project combines a REST API built with Java and Spring Boot, an Angular web interface, and PostgreSQL for persistent storage.

## Project Overview

Skill Manager allows users to manage IT skills through a web interface and a REST API. Skills can be organized by category, searched, filtered, sorted, and paginated. The application also provides autocomplete suggestions to help users discover existing skills.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Java 25, Spring Boot, Spring Data JPA, Hibernate |
| Database | PostgreSQL, Flyway |
| Frontend | Angular, TypeScript, SCSS |
| Validation | Jakarta Validation |
| Build tools | Maven, npm |
| Local environment | Docker Compose |

## Documentation

Use the following pages to explore the implementation and development workflow.

- **Architecture** — Application structure, component responsibilities, and communication flow.
- **API Reference** — REST endpoints, request parameters, validation rules, and response examples.
- **Database & Migrations** — Data model, database schema, and Flyway migration workflow.
- **Configuration & Security** — Environment variables, local configuration, and security best practices.
- **Testing & Troubleshooting** — Automated tests, build verification, and common development issues.

*Some sections may be added progressively as the documentation is completed.*

## Getting Started

To clone the repository, configure the local environment, start PostgreSQL, and run the backend and frontend, follow the instructions in the project README files:

- [[Main README](https://github.com/mehdi-zayani/skill-manager)](https://github.com/mehdi-zayani/skill-manager)
- [[Backend README](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)](https://github.com/mehdi-zayani/skill-manager/tree/develop/backend/skill-service)
- [[Frontend README](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)](https://github.com/mehdi-zayani/skill-manager/tree/develop/frontend/web-app)

## Project Scope

Skill Manager is a portfolio project demonstrating full-stack development with Java, Spring Boot, Angular, and PostgreSQL. This Wiki documents its architecture, API behavior, data persistence, and development practices.