# Repository Guidelines

## Project Structure & Module Organization

This repository is a monorepo for VaxTrack Pro. `01-backend/` contains the Java 21 Spring Boot API; business code is organized under `src/main/java/.../modules/` with shared code in `common/` and configuration in `config/`. Backend tests mirror these packages under `src/test/java/`. `02-frontend/` contains the React 19 and Vite app: API clients are in `src/api/`, reusable UI in `src/components/`, and feature screens in `src/pages/`. `03-database/` holds SQL scripts and the database Dockerfile. `docs/` stores diagrams and project documents. Root `docker-compose.yml` runs the three services.

## Build, Test, and Development Commands

- `cd 01-backend; .\mvnw.cmd clean verify -Dspring.profiles.active=test` builds the API and runs its JUnit tests (use `./mvnw` on Linux/macOS). CI runs the equivalent Maven verification on Java 21.
- `cd 02-frontend; npm ci` installs the locked frontend dependencies.
- `npm run dev` starts the Vite development server; `npm run build` creates the production bundle; `npm run preview` serves that bundle locally.
- `npm run lint` runs ESLint over the frontend source.
- From the repository root, `docker compose up -d` starts the configured database, backend, and frontend containers.

## Coding Style & Naming Conventions

Follow the surrounding code style. Java packages use lowercase names and classes use `UpperCamelCase`; keep controllers, services, repositories, and DTOs in their relevant business module. Frontend modules use `.js`/`.jsx`, components use `UpperCamelCase`, and hooks use the `use` prefix. Keep API calls in `src/api/` instead of embedding transport logic in screens. Run ESLint before submitting frontend changes.

## Testing Guidelines

Backend tests use JUnit and Spring's test tooling, with test configuration in `application-test.properties`. Name tests `*Test.java` and place them in the matching package under `src/test/java/`. Run `mvnw clean verify -Dspring.profiles.active=test` before submitting backend changes. The frontend currently defines lint and build checks but no test script; use `npm run lint` and `npm run build` to validate frontend changes.

## Commit & Pull Request Guidelines

Recent history includes short imperative messages and Conventional Commit prefixes such as `fix(security): ...`. Use a concise verb-led subject; add a scope when useful. Pull requests should describe the user-visible or API impact, link related issues, list validation commands and results, and include screenshots for UI changes. Call out database or configuration changes explicitly.

## Security & Configuration

Never commit real credentials, tokens, or production data. Use environment variables for secrets and keep local settings out of tracked files. Check database scripts and API permission changes carefully because they affect vaccination and patient records.
