# Veltrixis — Combined Application

An earlier combined implementation of the Veltrixis platform. This repository includes both a React frontend and a nested Spring Boot backend; the repository name does not describe the whole source tree.

## Repository scope

The frontend and backend are also available separately in [vel_frontend](https://github.com/npullugam-arch/vel_frontend) and [vel_backend](https://github.com/npullugam-arch/vel_backend). Those repositories contain later changes. This combined copy is retained as source history while hosting dependencies are reviewed.

## Features represented in the source

- Internship, event, and project listings and management.
- Registration and contact inquiry workflows.
- Admin dashboards, payment details, and QR configuration.
- JWT-based backend authentication.

## Stack and layout

| Location | Technology |
|---|---|
| `src/` | React 18 and React Router frontend |
| `package.json` | Vite 5 frontend commands |
| `veltrixix-backend/` | Java 17, Spring Boot 4.0.3, JPA, Spring Security, and MySQL |

## Run locally

Use Node.js/npm for the frontend, and Java 17/Maven plus a development MySQL database for the backend.

```bash
npm ci
npm run dev
```

In another terminal:

```bash
cd veltrixix-backend
mvn spring-boot:run
```

Review the backend's `src/main/resources/application.properties` and frontend API configuration before startup. Supply your own local credentials through environment overrides or external configuration. Use a development database and backend for write operations.

## Build

Frontend: `npm run build`. Backend: `mvn test` and `mvn package` from `veltrixix-backend/`.

## Related repositories

- [vel_frontend](https://github.com/npullugam-arch/vel_frontend): separate React web application.
- [vel_backend](https://github.com/npullugam-arch/vel_backend): separate Spring Boot API.
- [Veltrixis](https://github.com/npullugam-arch/Veltrixis) and [Veltrixis_backend](https://github.com/npullugam-arch/Veltrixis_backend): earlier combined source trees.
