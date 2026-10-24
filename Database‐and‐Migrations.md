# Database & Migrations

This page describes the database technology, persistence layer, and schema migration workflow used by Skill Manager.

## 1. Overview

Skill Manager uses PostgreSQL for persistent data storage.

The backend accesses the database through Spring Data JPA and Hibernate, while Flyway manages database schema changes through versioned migration scripts.

This separation provides a structured approach to data access and helps keep database changes consistent across development environments.

## 2. Technology Stack

- **Database:** PostgreSQL
- **Persistence:** Spring Data JPA
- **ORM:** Hibernate
- **Schema migrations:** Flyway
- **Local database environment:** Docker Compose

## 3. Database Environment

The root `docker-compose.yml` file defines the PostgreSQL service used for local development.

The service configuration includes:

- A PostgreSQL Docker image.
- Database name, username, and password supplied through environment variables.
- A port mapping for local database access.
- A named Docker volume for persistent database storage.

The Compose configuration references the following variables:

- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`

These values must be supplied through the local environment or an appropriate `.env` file.

**Security note:** Never commit real database passwords, production credentials, or other secrets to the repository.

## 4. Starting PostgreSQL

From the repository root, start the database with:

```bash
docker compose up -d
```

Check the service status:

```bash
docker compose ps
```

To inspect the database container logs:

```bash
docker compose logs postgres
```

These commands help verify that the database container has started and assist with diagnosing startup issues.

## 5. Data Persistence

The PostgreSQL service uses a named Docker volume to persist database files beyond the lifetime of an individual container.

Consequently, stopping or recreating the container does not normally remove the persisted database data.

To stop the service without removing the volume:

```bash
docker compose down
```

**Warning:** The command below removes the Compose-managed volumes and can permanently delete the local database data.

```bash
docker compose down -v
```

Use it only when you intentionally want to reset the local database.

## 6. Database Migrations with Flyway

Flyway manages database schema evolution through versioned migration scripts.

When configured for application startup, Flyway checks the available migrations and applies pending changes to the database.

This approach helps ensure that database structure changes are:

- Version-controlled alongside the application code.
- Applied in a predictable order.
- Reproducible across development environments.
- Easier to review during code changes.

### Migration Workflow

When a database schema change is required:

1. Identify the required schema change.
2. Add a new migration script using the naming convention configured by the project.
3. Keep the migration version unique and consistent with existing scripts.
4. Test the migration against a local database.
5. Commit the migration together with the related application changes.

Prefer adding a new migration rather than modifying a migration that has already been applied in a shared environment.

## 7. JPA and Hibernate

Spring Data JPA provides the repository abstraction used by the backend to access persistent entities.

Hibernate implements object-relational mapping between Java objects and relational database records.

The backend configuration determines how Hibernate interacts with the schema managed by Flyway.

Database schema changes should be implemented through migration scripts rather than relying on Hibernate to modify the schema automatically.

## 8. Troubleshooting

### PostgreSQL does not start

Check the container status:

```bash
docker compose ps
```

Review the logs:

```bash
docker compose logs postgres
```

Verify that the required environment variables are configured.

### The backend cannot connect to PostgreSQL

Check that:

- The PostgreSQL container is running.
- The database name, username, and password match the backend configuration.
- The database host and port are correct for the environment where the backend runs.
- The database is ready to accept connections.

### A migration fails

Review the backend startup logs and the migration script involved.

Check for SQL errors, incompatible schema changes, incorrect migration ordering, or configuration issues.

Avoid manually editing Flyway's schema history table unless following a deliberate recovery procedure.

## Related Pages

- [Home](Home)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Configuration & Security](Configuration-and-Security)
- [Testing & Troubleshooting](Testing-and-Troubleshooting)