# DevOps Final Project — Implementation Report

## Project Overview

This project implements a DevOps lifecycle for a full-stack task management application using GitHub Actions, Docker, PostgreSQL and Render.

## Task 1 — Local Development

- Forked the original project repository.
- Installed dependencies using npm workspaces.
- Configured PostgreSQL using Docker.
- Configured separate backend and frontend environment variables.
- Successfully ran the application locally.
- Verified backend and frontend automated tests.

## Task 2 — Continuous Integration

Implemented a GitHub Actions CI pipeline triggered by pushes and pull requests targeting the main branch.

The pipeline includes dependency installation, backend and frontend linting, automated tests and production builds.

All three existing automated tests passed successfully.

## Task 3 — Security

Implemented CodeQL static analysis, npm dependency auditing and outdated dependency checks.

Dependency updates addressed multiple reported vulnerabilities. One critical transitive dependency vulnerability remained in cross-spawn at the time of testing.

CodeQL identified two missing rate-limiting findings in the authentication and task routes.

Dependency audit findings are reported without blocking the remaining CI checks. These findings are documented as remaining security improvement opportunities.

Production credentials and deployment hooks are managed through environment variables and GitHub repository secrets.

## Task 4 — Docker Containers

Created separate Dockerfiles for the backend and frontend.

Implemented an automated GitHub Actions workflow for building and publishing container images.

The Docker build and publishing workflow completed successfully.

## Task 5 — Deployment and Continuous Deployment

Deployed the application using Render with:

- Managed PostgreSQL database.
- Node.js backend web service.
- Frontend static site.
- Environment-specific configuration.
- Secure JWT configuration.
- Production CORS configuration.

Implemented release-based continuous deployment using GitHub Actions and secure Render deployment hooks. Deployment is triggered by version tags after the CI quality-check job completes successfully.

Release v1.0.0 was used to verify automated deployment.

Both services received automated deployment requests, and production application functionality was successfully tested.

## Task 6 — Monitoring

Backend availability is monitored through the /api/health endpoint. Successful HTTP 200 health check responses were observed in the Render logs.

Render provides service monitoring, deployment events and application logs.

## Project Links

- Repository: https://github.com/kathircoding/task-manage
- GitHub Actions: https://github.com/kathircoding/task-manage/actions
- Code scanning: https://github.com/kathircoding/task-manage/security/code-scanning
- Release tag: https://github.com/kathircoding/task-manage/tree/v1.0.0
- Production frontend: https://kathir-task-manage-frontend.onrender.com
- Production backend: https://kathir-task-manage-backend.onrender.com
- Backend health endpoint: https://kathir-task-manage-backend.onrender.com/api/health

## Conclusion

The project demonstrates local development, automated quality checks, security scanning, containerization, cloud deployment, release-based continuous deployment and application health monitoring.

Challenges involving local database connectivity, production CORS configuration, frontend API configuration and deployment hook configuration were identified and resolved through systematic troubleshooting.

The deployed application supports user registration, login and task management.