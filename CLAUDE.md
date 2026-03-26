# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**CaruaruShop** is a full-stack e-commerce platform with:
- **Backend**: Java 17 + Spring Boot 3 REST API (Maven)
- **Frontend**: HTML5 + CSS3 + JavaScript (vanilla + Bootstrap 5)
- **Database**: MariaDB at `10.0.0.90:3306`, database `mkt`, user `root`

## Specialized Agents

Use these agents for domain-specific tasks:

| Agent | When to use |
|---|---|
| **`backend-java`** | Spring Boot endpoints, entities, services, repositories |
| **`frontend-developer`** | HTML pages, CSS styles, JS modules, forms consuming the API |
| **`db-seeder`** | Populate MariaDB with realistic test data, generate seed SQL scripts |
| **`java-tester`** | Write/run JUnit 5 tests — unit (Mockito), controller (MockMvc), repository (@DataJpaTest), integration (@SpringBootTest) |

## Backend Commands (Maven)

```bash
# Run development server
mvn spring-boot:run

# Run all tests
mvn test

# Run a single test class
mvn test -Dtest=PessoaServiceTest

# Run a single test method
mvn test -Dtest=PessoaServiceTest#deveCadastrarPessoaComSucesso

# Generate coverage report (JaCoCo) — open target/site/jacoco/index.html
mvn verify

# Build JAR
mvn clean package

# Run built JAR
java -jar target/caruarushop-*.jar
```

Server starts on `http://localhost:8080`.

## Architecture

### Backend layers (`backend/src/main/java/com/caruarushop/`)

```
controller/  →  service/  →  repository/  →  entity/
                                ↓
                            MariaDB (JPA/Hibernate)
```

- **Controller**: HTTP only — delegates everything to Service, never contains business logic
- **Service**: All business logic, `@Transactional`, converts Entity ↔ DTO
- **Repository**: `JpaRepository` interfaces, custom queries via method names or `@Query`
- **Entity**: JPA-mapped table — never returned directly by API endpoints
- **DTO**: `record` types for API input (`*Request`) and output (`*Response`)
- **Exception**: `RecursoNaoEncontradoException` + `GlobalExceptionHandler` for uniform JSON errors

### Frontend modules (`frontend/js/`)

- `api.js` — all `fetch()` calls to backend, one function per endpoint
- `ui.js` — DOM manipulation, `exibirAlerta()` for user feedback
- `validacao.js` — form validation before submitting
- `utils.js` — shared utilities

### API base URL

`http://localhost:8080/api` — configured as `API_BASE` in `frontend/js/api.js`.

## Database Access (MCP)

The `mariadb-frontend` MCP server connects directly to MariaDB. Before creating any entity or form, query the real schema:

```sql
SHOW TABLES;
DESCRIBE nome_da_tabela;
```

## Key Conventions

- DTOs use Java `record` — never expose JPA entities in API responses
- All controllers have `@CrossOrigin(origins = "*")` for frontend access
- HTTP status codes: `201` create, `204` delete, `404` not found, `400` validation errors
- CSS custom properties defined in `:root {}` in `style.css` — use `var(--cor-primaria)` etc.
- JS `fetch()` always with `Content-Type: application/json` and wrapped in `try/catch`
