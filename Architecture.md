<html><head></head><body><h1><span>Architecture</span></h1><p><span>This page describes the architecture of Skill Manager, the responsibilities of its main components, and the communication flow between the frontend, backend, and database.</span></p><h2><span>1. Architectural Overview</span></h2><p><span>Skill Manager follows a client-server architecture with a clear separation between the web interface, REST API, and data persistence.</span></p><p><span>The application consists of three main components:</span></p><ul><li><p><strong><span>Frontend:</span></strong><span> An Angular application responsible for the user interface and interaction with the API.</span></p></li><li><p><strong><span>Backend:</span></strong><span> A Java and Spring Boot application exposing REST endpoints and implementing skill management operations.</span></p></li><li><p><strong><span>Database:</span></strong><span> A PostgreSQL database used to persist skill data.</span></p></li></ul><p><span>Flyway manages database schema changes through versioned migrations.</span></p><h2><span>2. System Architecture</span></h2><pre><code><span>┌──────────────────────────────┐
│          User / Browser      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│        Angular Frontend      │
│       TypeScript / SCSS      │
│          Port 4200           │
└──────────────┬───────────────┘
               │ HTTP requests
               │ /api/v1/skills
               ▼
┌──────────────────────────────┐
│       Spring Boot API        │
│           Java               │
│          Port 8080           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Spring Data JPA        │
│          Hibernate           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          PostgreSQL          │
└──────────────────────────────┘</span></code></pre><p><span>The diagram represents the main request flow. Flyway is responsible for applying database schema migrations as configured by the backend application.</span></p><h2><span>3. Frontend</span></h2><p><span>The frontend is implemented with Angular using standalone components, TypeScript, and SCSS.</span></p><p><span>Its responsibilities include:</span></p><ul><li><p><span>Displaying and managing the skill catalog through the user interface.</span></p></li><li><p><span>Collecting user input and sending API requests.</span></p></li><li><p><span>Presenting search results and autocomplete suggestions.</span></p></li><li><p><span>Displaying loading states, validation feedback, and API errors.</span></p></li><li><p><span>Separating API communication from the presentation layer.</span></p></li></ul><p><span>The frontend communicates with the backend through the relative API path </span><code><span>/api/v1/skills</span></code><span>.</span></p><h3><span>Local Development Proxy</span></h3><p><span>During local development, the Angular development server uses </span><code><span>proxy.conf.json</span></code><span> to forward API requests to the Spring Boot backend at </span><code><span>http://localhost:8080</span></code><span>.</span></p><p><span>This allows the frontend to use a relative API path instead of hardcoding the backend URL throughout the application.</span></p><h2><span>4. Backend</span></h2><p><span>The backend is built with Java and Spring Boot and exposes a REST API for skill management.</span></p><p><span>Its responsibilities include:</span></p><ul><li><p><span>Exposing HTTP endpoints for skill operations.</span></p></li><li><p><span>Validating incoming data.</span></p></li><li><p><span>Applying skill management rules.</span></p></li><li><p><span>Handling errors and returning appropriate HTTP responses.</span></p></li><li><p><span>Accessing persistent data through Spring Data JPA and Hibernate.</span></p></li></ul><p><span>The API base path is:</span></p><p><code><span>/api/v1/skills</span></code></p><p><span>The backend is designed to serve the Angular frontend while keeping API responsibilities separate from user interface concerns.</span></p><h2><span>5. Database and Persistence</span></h2><p><span>PostgreSQL provides persistent storage for the application's data.</span></p><p><span>Spring Data JPA and Hibernate handle object-relational mapping and database access. Flyway manages schema evolution through versioned migration scripts.</span></p><p><span>This approach helps keep database changes explicit and reproducible across development environments.</span></p><p><span>For further details, see </span><a><strong><span>Database &amp; Migrations</span></strong></a><span>.</span></p><h2><span>6. Component Responsibilities</span></h2>
Component | Responsibility
-- | --
Angular frontend | User interface and API interaction
Spring Boot backend | REST endpoints, validation, and application logic
Spring Data JPA / Hibernate | Object-relational mapping and data access
PostgreSQL | Persistent data storage
Flyway | Versioned database schema migrations
Docker Compose | Local PostgreSQL environment

<h2><span>7. Design Principles</span></h2><p><span>The architecture follows several practical engineering principles:</span></p><ul><li><p><strong><span>Separation of concerns:</span></strong><span> Each component has a distinct responsibility.</span></p></li><li><p><strong><span>API-driven communication:</span></strong><span> The frontend interacts with the backend through HTTP endpoints.</span></p></li><li><p><strong><span>Persistence abstraction:</span></strong><span> Database access is handled through Spring Data JPA and Hibernate.</span></p></li><li><p><strong><span>Version-controlled schema:</span></strong><span> Flyway migrations track database changes.</span></p></li><li><p><strong><span>Maintainability:</span></strong><span> Frontend, backend, and database responsibilities remain distinct.</span></p></li></ul><h2><span>Related Pages</span></h2><ul><li><p><a><span>Home</span></a></p></li><li><p><a><span>API Reference</span></a></p></li><li><p><a><span>Database &amp; Migrations</span></a></p></li><li><p><a><span>Configuration &amp; Security</span></a></p></li></ul></body></html>