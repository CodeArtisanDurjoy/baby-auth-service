# Project Overview: go-starter Based Application

## 1. High-Level Overview

This project is a RESTful JSON backend service built in Go. It is based on the `go-starter` template by allaboutapps, which emphasizes a production-ready, opinionated setup using Docker and VSCode DevContainers for a consistent development environment.

**Purpose:** To provide a robust starting point for developing RESTful APIs with a focus on best practices, including clear project structure, database management (PostgreSQL), API documentation (Swagger/OpenAPI), configuration management, and a command-line interface for application management.

**Architecture:**
*   **Language:** Go
*   **Framework:** `labstack/echo/v4` for the web server.
*   **CLI:** `spf13/cobra` for command-line utilities.
*   **Database:** PostgreSQL, with migrations managed by `rubenv/sql-migrate` and ORM generation via `volatiletech/sqlboiler`.
*   **API Documentation:** `go-swagger` for generating `swagger.yml` and related validation.
*   **Configuration:** Managed via environment variables, loaded by `spf13/viper`.
*   **Logging:** `rs/zerolog` for structured JSON logging.
*   **Development Environment:** Docker Compose and VSCode DevContainers.
*   **Build Process:** Managed via a `Makefile`, with a custom shell wrapper `rksh` for enhanced output and timing.

## 2. Key Files and Their Roles

*   **`go.mod`**:
    *   **Purpose:** Defines the project's module path and manages its dependencies.
    *   **Module Path:** `allaboutapps.dev/aw/go-starter` (as per the template, likely intended to be replaced by the actual project's module name).
    *   **Key Dependencies:** `echo` (web framework), `cobra` (CLI), `viper` (config), `sqlboiler` (ORM), `sql-migrate` (migrations), `pq` (Postgres driver), `zerolog` (logging), `go-openapi` (Swagger).

*   **`main.go`**:
    *   **Purpose:** The main entry point of the application.
    *   **Functionality:** It's very minimal. It calls `cmd.Execute()`, which delegates all further execution logic (parsing command-line arguments and running the appropriate command) to the `cmd` package.

*   **`README.md`**:
    *   **Purpose:** Intended to be the main README for the specific project built *from* the `go-starter` template.
    *   **Content (Initial):** A placeholder, directing users to `README-go-starter.md`.

*   **`README-go-starter.md`**:
    *   **Purpose:** The detailed documentation for the `go-starter` template itself.
    *   **Content:** Explains features, requirements, quickstart, usage of Docker/VSCode, Makefile targets, and project philosophy.

*   **`rksh`**:
    *   **Purpose:** A bash script that acts as a custom shell wrapper for `make` targets.
    *   **Functionality:**
        *   Provides timing information (start, end, duration) for make targets if `MAKE_TRACE_TIME=true`.
        *   Enhances error reporting with colored output.
        *   Named `rksh` as a workaround for GNU Make's `.ONESHELL` mode to ensure correct special character escaping.
        *   Configured in the `Makefile` via `SHELL = /app/rksh`.

*   **`go.not`**:
    *   **Purpose:** A custom project file listing Go modules that should *never* be embedded in the final application executable.
    *   **Functionality:** Used to exclude testing-only or development-time dependencies (e.g., `testify`, `integresql-client-go`) from production builds, likely by a custom build script.

*   **`api/swagger.yml`** (Presence inferred from `README-go-starter.md` and `go-openapi` dependencies):
    *   **Purpose:** Defines the OpenAPI v2 specification for the project's RESTful API.
    *   **Functionality:** Used by `go-swagger` to generate server/client code, request/response validation logic, and API documentation. It serves as the single source of truth for the API's design.

## 3. Major Directories and Their Roles

*   **`cmd/`**: Contains the command-line interface logic, built using `spf13/cobra`.
    *   **`cmd/root.go`**: Defines the root command (`app`) and initializes subcommands. The `Execute()` function here is called by `main.go`.
    *   **`cmd/server/server.go`**:
        *   Defines the `server` subcommand, which is responsible for starting the main application (the RESTful API server).
        *   Handles server initialization, including:
            *   Optionally running readiness probes.
            *   Optionally applying database migrations (`db.ApplyMigrations`).
            *   Optionally seeding database fixtures (`db.ApplySeedFixtures`).
            *   Initializing the HTTP router (`router.Init(s)`).
            *   Starting the HTTP server (`s.Start()`).
            *   Managing graceful shutdown.
    *   **`cmd/db/`**: (Inferred from `cmd/root.go` and `cmd/server/server.go`) Contains commands related to database operations like migrations and seeding.
    *   **`cmd/probe/`**: (Inferred from `cmd/root.go` and `cmd/server/server.go`) Contains logic for readiness and liveness probes.
    *   **`cmd/env/`**: (Inferred from `cmd/root.go`) Likely contains commands for managing or displaying environment/configuration information.

*   **`internal/`**: Contains the core application logic not meant to be imported by other projects.
    *   **`internal/api/`**: (Inferred from `cmd/server/server.go`) Likely contains the API server setup (`api.Server`), request handlers, and middleware.
        *   **`internal/api/router/router.go`**: (Inferred from `cmd/server/server.go`) Responsible for defining and initializing API routes using the `echo` framework.
    *   **`internal/config/`**: (Inferred from `cmd/root.go` and `cmd/server/server.go`) Manages application configuration, likely loading values from environment variables using Viper.
    *   **`internal/data/`**: (Inferred from `README-go-starter.md`) May contain data models, database interaction logic (possibly generated by SQLBoiler), and fixtures (`fixtures.go`).
    *   **`internal/util/`**: (Inferred from `cmd/server/server.go`) Likely holds utility functions used across the application (e.g., logging setup).

*   **`migrations/`**: (Inferred from `README-go-starter.md` and `sql-migrate` dependency)
    *   **Purpose:** Stores SQL migration files that define database schema changes.
    *   **Functionality:** These are applied by the `sql-migrate` tool, likely invoked via a `make` target or the `app db migrate` command.

*   **`.devcontainer/`**: (Inferred from `README-go-starter.md`)
    *   **Purpose:** Contains configuration files (e.g., `devcontainer.json`, `Dockerfile`) for Visual Studio Code Remote - Containers.
    *   **Functionality:** Defines the development environment, including Docker image, extensions, and settings, ensuring a consistent setup for all developers.

*   **`Makefile`**: (Inferred from `README-go-starter.md` and `rksh`)
    *   **Purpose:** Provides a set of scripts (targets) for common development tasks.
    *   **Functionality:** Likely includes targets for building the application, running tests, linting, managing database migrations, starting/stopping the development environment, etc. Uses `rksh` as its shell.

This structure follows the `golang-standard/project-layout` to a large extent, promoting a clean separation of concerns.
