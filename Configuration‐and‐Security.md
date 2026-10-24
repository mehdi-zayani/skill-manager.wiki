<html><head></head><body><h1><span>Configuration &amp; Security</span></h1><p><span>This page describes the configuration requirements and security practices relevant to local development and deployment of Skill Manager.</span></p><h2><span>1. Configuration Overview</span></h2><p><span>Skill Manager consists of an Angular frontend, a Spring Boot backend, and a PostgreSQL database.</span></p><p><span>Each component has its own configuration requirements:</span></p><ul><li><p><strong><span>Frontend:</span></strong><span> Angular development server and API proxy.</span></p></li><li><p><strong><span>Backend:</span></strong><span> Spring Boot application settings and database connectivity.</span></p></li><li><p><strong><span>Database:</span></strong><span> PostgreSQL credentials and database initialization.</span></p></li><li><p><strong><span>Local environment:</span></strong><span> Docker Compose and environment variables.</span></p></li></ul><p><span>Configuration values should be managed separately from application source code whenever they vary by environment or contain sensitive information.</span></p><h2><span>2. Environment Variables</span></h2><p><span>The root Docker Compose configuration references the following PostgreSQL variables:</span></p>
Variable | Purpose
-- | --
POSTGRES_DB | PostgreSQL database name
POSTGRES_USER | PostgreSQL database username
POSTGRES_PASSWORD | PostgreSQL database password

<p><span>These variables must be defined in the shell environment or supplied through an appropriate </span><code><span>.env</span></code><span> file before starting the database service.</span></p><p><span>Example local configuration:</span></p><pre><code><span>POSTGRES_DB=skill_manager
POSTGRES_USER=skill_manager_user
POSTGRES_PASSWORD=replace_with_a_local_password</span></code></pre><p><span>This is an illustrative example. Use values consistent with your local backend configuration.</span></p><p><strong><span>Never commit real credentials to Git.</span></strong><span> A local </span><code><span>.env</span></code><span> file containing secrets should be excluded from version control.</span></p><h2><span>3. Backend Configuration</span></h2><p><span>The backend uses Spring Boot configuration to define application behavior and database connectivity.</span></p><p><span>Configuration may include:</span></p><ul><li><p><span>Database connection settings.</span></p></li><li><p><span>Server port.</span></p></li><li><p><span>JPA and Hibernate settings.</span></p></li><li><p><span>Flyway migration settings.</span></p></li><li><p><span>Application-specific properties.</span></p></li></ul><p><span>The effective configuration depends on the project's application configuration files and any environment variables or runtime overrides.</span></p><p><span>Before changing a setting, check the backend configuration and the corresponding Spring Boot property documentation.</span></p><h2><span>4. Frontend Configuration</span></h2><p><span>The Angular application uses a development proxy configured in </span><code><span>frontend/web-app/proxy.conf.json</span></code><span>.</span></p><p><span>During local development, API requests are forwarded to:</span></p><p><code><span>http://localhost:8080</span></code></p><p><span>The frontend calls the API through the relative path:</span></p><p><code><span>/api/v1/skills</span></code></p><p><span>This keeps local API communication centralized in the proxy configuration rather than requiring the backend URL to be repeated throughout the frontend code.</span></p><p><span>The development proxy is intended for local development. Production deployments require an appropriate deployment-specific API routing or URL configuration.</span></p><h2><span>5. Local Development Setup</span></h2><p><span>From the repository root, start PostgreSQL:</span></p><pre><code><span>docker compose up -d</span></code></pre><p><span>Start the backend using the instructions in the backend README.</span></p><p><span>From the frontend directory, install dependencies and start Angular:</span></p><pre><code><span>cd frontend/web-app
npm install
npm start</span></code></pre><p><span>The frontend development server uses the configured proxy to communicate with the backend.</span></p><p><span>For the complete setup procedure, consult the </span><a href="https://github.com/mehdi-zayani/skill-manager"><span>Main Project README</span></a><span>.</span></p><h2><span>6. Security Best Practices</span></h2><h3><span>Protect Credentials</span></h3><ul><li><p><span>Never commit passwords, access tokens, API keys, or production secrets.</span></p></li><li><p><span>Use local environment variables or an appropriate secret-management solution.</span></p></li><li><p><span>Use separate credentials for development, testing, and production.</span></p></li><li><p><span>Rotate credentials if they are accidentally exposed.</span></p></li></ul><h3><span>Database Security</span></h3><ul><li><p><span>Avoid exposing database services publicly unless required.</span></p></li><li><p><span>Use strong passwords and restrict database access to trusted environments.</span></p></li><li><p><span>Back up important data before performing destructive database operations.</span></p></li><li><p><span>Do not use production credentials in local development.</span></p></li></ul><h3><span>Dependency Management</span></h3><ul><li><p><span>Keep project dependencies maintained.</span></p></li><li><p><span>Review dependency updates and security advisories.</span></p></li><li><p><span>Test application behavior after significant dependency upgrades.</span></p></li></ul><h3><span>Production Deployment</span></h3><p><span>The local Docker Compose configuration is intended for development and should not be treated as a complete production deployment configuration.</span></p><p><span>Production environments should use appropriate network restrictions, managed secrets, secure transport, access controls, logging, and database backup procedures.</span></p><h2><span>7. Troubleshooting Configuration</span></h2><h3><span>Missing environment variables</span></h3><p><span>If Docker Compose reports that a variable is missing or resolves to an unexpected value, verify that the variable is defined in the current shell or in the expected </span><code><span>.env</span></code><span> file.</span></p><h3><span>Database authentication failure</span></h3><p><span>Confirm that the PostgreSQL credentials match the effective backend database configuration.</span></p><p><span>Changing PostgreSQL initialization variables does not automatically change the password of an existing database user in a previously initialized data volume.</span></p><h3><span>Frontend API requests fail</span></h3><p><span>Verify that:</span></p><ul><li><p><span>The Spring Boot backend is running on the expected port.</span></p></li><li><p><span>PostgreSQL is available and the backend has started successfully.</span></p></li><li><p><span>The Angular development server is using </span><code><span>proxy.conf.json</span></code><span>.</span></p></li><li><p><span>The requested endpoint uses the correct API path.</span></p></li></ul><h2><span>Related Pages</span></h2><ul><li><p><a><span>Home</span></a></p></li><li><p><a><span>Architecture</span></a></p></li><li><p><a><span>API Reference</span></a></p></li><li><p><a><span>Database &amp; Migrations</span></a></p></li><li><p><a><span>Testing &amp; Troubleshooting</span></a></p></li></ul></body></html># Configuration & Security

This page describes the configuration requirements and security practices relevant to local development and deployment of Skill Manager.

## 1. Configuration Overview

Skill Manager consists of an Angular frontend, a Spring Boot backend, and a PostgreSQL database.

Each component has its own configuration requirements:

- **Frontend:** Angular development server and API proxy.
- **Backend:** Spring Boot application settings and database connectivity.
- **Database:** PostgreSQL credentials and database initialization.
- **Local environment:** Docker Compose and environment variables.

Configuration values should be managed separately from application source code whenever they vary by environment or contain sensitive information.

## 2. Environment Variables

The root Docker Compose configuration references the following PostgreSQL variables:

| Variable | Purpose |
|---|---|
| `POSTGRES_DB` | PostgreSQL database name |
| `POSTGRES_USER` | PostgreSQL database username |
| `POSTGRES_PASSWORD` | PostgreSQL database password |

These variables must be defined in the shell environment or supplied through an appropriate `.env` file before starting the database service.

Example local configuration:

```dotenv
POSTGRES_DB=skill_manager
POSTGRES_USER=skill_manager_user
POSTGRES_PASSWORD=replace_with_a_local_password
```

This is an illustrative example. Use values consistent with your local backend configuration.

**Never commit real credentials to Git.** A local `.env` file containing secrets should be excluded from version control.

## 3. Backend Configuration

The backend uses Spring Boot configuration to define application behavior and database connectivity.

Configuration may include:

- Database connection settings.
- Server port.
- JPA and Hibernate settings.
- Flyway migration settings.
- Application-specific properties.

The effective configuration depends on the project's application configuration files and any environment variables or runtime overrides.

Before changing a setting, check the backend configuration and the corresponding Spring Boot property documentation.

## 4. Frontend Configuration

The Angular application uses a development proxy configured in `frontend/web-app/proxy.conf.json`.

During local development, API requests are forwarded to:

`http://localhost:8080`

The frontend calls the API through the relative path:

`/api/v1/skills`

This keeps local API communication centralized in the proxy configuration rather than requiring the backend URL to be repeated throughout the frontend code.

The development proxy is intended for local development. Production deployments require an appropriate deployment-specific API routing or URL configuration.

## 5. Local Development Setup

From the repository root, start PostgreSQL:

```bash
docker compose up -d
```

Start the backend using the instructions in the backend README.

From the frontend directory, install dependencies and start Angular:

```bash
cd frontend/web-app
npm install
npm start
```

The frontend development server uses the configured proxy to communicate with the backend.

For the complete setup procedure, consult the [[Main Project README](https://github.com/mehdi-zayani/skill-manager)](https://github.com/mehdi-zayani/skill-manager).

## 6. Security Best Practices

### Protect Credentials

- Never commit passwords, access tokens, API keys, or production secrets.
- Use local environment variables or an appropriate secret-management solution.
- Use separate credentials for development, testing, and production.
- Rotate credentials if they are accidentally exposed.

### Database Security

- Avoid exposing database services publicly unless required.
- Use strong passwords and restrict database access to trusted environments.
- Back up important data before performing destructive database operations.
- Do not use production credentials in local development.

### Dependency Management

- Keep project dependencies maintained.
- Review dependency updates and security advisories.
- Test application behavior after significant dependency upgrades.

### Production Deployment

The local Docker Compose configuration is intended for development and should not be treated as a complete production deployment configuration.

Production environments should use appropriate network restrictions, managed secrets, secure transport, access controls, logging, and database backup procedures.

## 7. Troubleshooting Configuration

### Missing environment variables

If Docker Compose reports that a variable is missing or resolves to an unexpected value, verify that the variable is defined in the current shell or in the expected `.env` file.

### Database authentication failure

Confirm that the PostgreSQL credentials match the effective backend database configuration.

Changing PostgreSQL initialization variables does not automatically change the password of an existing database user in a previously initialized data volume.

### Frontend API requests fail

Verify that:

- The Spring Boot backend is running on the expected port.
- PostgreSQL is available and the backend has started successfully.
- The Angular development server is using `proxy.conf.json`.
- The requested endpoint uses the correct API path.

## Related Pages

- [Home](Home)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Database & Migrations](Database-and-Migrations)
- [Testing & Troubleshooting](Testing-and-Troubleshooting)