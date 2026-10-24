# Testing & Troubleshooting

This page describes the recommended workflow for verifying Skill Manager and diagnosing common development issues.

## 1. Testing Strategy

Skill Manager contains a Spring Boot backend and an Angular frontend. Both components should be verified independently before validating their integration.

The main verification areas are:

- **Backend:** API behavior, input validation, business rules, and error handling.
- **Frontend:** Application compilation, user interactions, and API communication.
- **Database:** PostgreSQL availability and successful Flyway migrations.
- **Integration:** Communication between the Angular application and the REST API.

Run the relevant checks after making changes to a component.

## 2. Backend Verification

The backend uses Maven.

From the backend service directory, run:

```bash
mvn test
```

This executes the backend tests configured in the Maven project.

To package the application and run the applicable verification steps, use:

```bash
mvn verify
```

The exact checks performed depend on the project's Maven configuration.

### Start the Backend

To start the Spring Boot application during development:

```bash
mvn spring-boot:run
```

Run this command from the backend service directory after configuring the database connection.

Check the application logs for startup errors, database connectivity issues, and Flyway migration failures.

## 3. Frontend Verification

The frontend uses Angular, TypeScript, and npm.

From `frontend/web-app`, install dependencies if needed:

```bash
npm install
```

Run the production build:

```bash
npm run build
```

This checks whether Angular can compile the application using the configured build settings.

To start the development server:

```bash
npm start
```

The development server uses the configured proxy to forward API requests to the backend.

The frontend's `test` script is available through:

```bash
npm test
```

The exact test runner and available test coverage depend on the project's current Angular configuration.

## 4. Database Verification

Start PostgreSQL from the repository root:

```bash
docker compose up -d
```

Check the container status:

```bash
docker compose ps
```

If the backend fails during startup, review the PostgreSQL logs:

```bash
docker compose logs postgres
```

Confirm that the database is accessible and that the backend's database configuration matches the local environment.

Flyway migration errors should be investigated before attempting to start the application repeatedly.

## 5. Integration Verification

After starting PostgreSQL and the backend, start the Angular development server.

Verify the following workflow:

1. The frontend loads successfully in the browser.
2. The skill catalog can be retrieved from the backend.
3. Creating a skill produces the expected result.
4. Search and autocomplete behave as expected.
5. Invalid or duplicate input receives appropriate feedback.
6. Updating and deleting skills behave as expected through the available API and interface.
7. Changes persist after refreshing the application.

The exact interface capabilities should be checked against the current frontend implementation.

## 6. Common Issues

### PostgreSQL is unavailable

**Possible causes:**
- The container is stopped.
- Required environment variables are missing.
- The database port is already in use.

**Recommended checks:**

```bash
docker compose ps
docker compose logs postgres
```

### Backend startup fails

**Possible causes:**
- Database connection settings are incorrect.
- PostgreSQL is not ready.
- A Flyway migration fails.
- The configured server port is already occupied.

Review the application logs to identify the first relevant error.

### Frontend API requests fail

**Possible causes:**
- The backend is not running.
- The proxy configuration is incorrect.
- The requested API path does not match the backend endpoint.
- The backend cannot connect to PostgreSQL.

Check the browser's network panel and the backend logs.

### Frontend build fails

**Recommended checks:**
- Review the first TypeScript or Angular compilation error.
- Verify that dependencies are installed.
- Check whether recent changes introduced compilation or stylesheet budget errors.
- Run `npm run build` to reproduce the problem.

### Maven tests fail

**Recommended checks:**
- Read the first failing test and its underlying exception.
- Confirm that test configuration matches the current application setup.
- Check whether the failure depends on database availability or environment variables.
- Re-run the relevant test after correcting the underlying issue.

## 7. Recommended Development Workflow

For changes that affect multiple components, follow this sequence:

1. Implement the change in the relevant component.
2. Run the backend tests or frontend build as appropriate.
3. Verify database migrations if the schema has changed.
4. Start the required services.
5. Test the affected API endpoints and user interactions.
6. Review logs and browser errors.
7. Commit the changes only after the relevant checks pass.

## Related Pages

- [Home](Home)
- [Architecture](Architecture)
- [API Reference](API-Reference)
- [Database & Migrations](Database-and-Migrations)
- [Configuration & Security](Configuration-and-Security)