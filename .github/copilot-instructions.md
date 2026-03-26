# CaruaruShop Workspace Guidelines

A full-stack e-commerce platform built with **Java backend** and webservice APIs for person registration and JSON data exchanges.

## Overview

**CaruaruShop** is a full-stack application featuring:
- Person/user registration system (cadastro de pessoas)
- JSON-based webservice APIs for data exchange
- MariaDB relational database
- Distributed architecture with frontend and backend components

## Architecture

### Backend (Java)
- **Role**: RESTful/SOAP webservices for person registration, data exchange
- **Database**: MariaDB (accessible via MCP: `mariadb-frontend`)
- **Protocols**: JSON request/response over HTTP
- **Key responsibilities**: 
  - Person registration and validation
  - Data persistence
  - JSON serialization/deserialization
  - API endpoint handling

### Frontend
- **Role**: TBD (to be configured)
- **Communication**: JSON webservices with backend

### Database
- **Type**: MariaDB
- **Access**: Configured via MCP server (`mariadb-frontend`)
- **Host**: `10.0.0.90`
- **Port**: `3306`
- **User**: `root`

## Code Style

### Java
- **Version**: TBD (specify in documentation)
- **Format**: Follow standard Java conventions (CamelCase for class/method names)
- **JSON handling**: Use a JSON library (likely Jackson or Gson—clarify in project README)
- **REST API**: Follow REST principles for endpoint design
  - `POST /api/pessoas` — Create person
  - `GET /api/pessoas/{id}` — Retrieve person
  - `PUT /api/pessoas/{id}` — Update person
  - `DELETE /api/pessoas/{id}` — Delete person

### JSON Schema
Key entities should define clear JSON structures. Example for Person:
```json
{
  "id": "uuid or integer",
  "nome": "string",
  "email": "string",
  "telefone": "string",
  "dataCriacao": "ISO 8601 datetime"
}
```

## Build and Test

### Environment Setup
1. Ensure Java is installed (version TBD)
2. Clone or copy project files into workspace
3. Configure database connection details (update `.mcp.json` if needed)

### Build Commands
- **Compile**: `javac` or Maven/Gradle command (to be documented)
- **Run tests**: `mvn test` or `gradle test` (to be documented)
- **Start backend**: TBD (e.g., `mvn spring-boot:run` if using Spring Boot)

### Testing
- **Unit tests**: Test individual Java classes and methods
- **Integration tests**: Test webservice APIs with database
- **Database tests**: Validate MariaDB queries and transactions

## Conventions

### API Design
- All endpoints return JSON responses
- Error responses include status codes and error messages
- Timestamps use ISO 8601 format

### Database Naming
- Table names: Lowercase, snake_case (e.g., `pessoas`, `usuarios`)
- Column names: Lowercase, snake_case
- Foreign keys: Reference related table names

### Error Handling
- HTTP status codes: 200 (success), 400 (bad request), 404 (not found), 500 (server error)
- Error response format: `{ "error": "message", "code": "error_code" }`

### Version Control
- Branch naming: `feature/nome-feature`, `bugfix/nome-bug`, `hotfix/nome-hotfix`
- Commit messages: Use clear, descriptive messages in English or Portuguese as team standard

## Project Structure (To Be Populated)

Once code is added, the expected structure might look like:
```
CaruaruShop/
├── .github/
│   └── copilot-instructions.md (this file)
├── .mcp.json (MCP server configuration)
├── backend/ (Java webservice code)
│   ├── src/
│   ├── pom.xml or build.gradle
│   └── README.md
├── frontend/ (UI code—technology TBD)
├── docs/ (documentation)
└── README.md (project overview)
```

## Development Environment

### MCP Integration
The project uses Model Context Protocol to integrate MariaDB:
- **Server**: `mariadb-frontend`
- **Type**: MySQL via MCP
- **Purpose**: Direct database queries and schema exploration

### Useful Tools
- MCP can help: Query database, test SQL, validate schema changes
- AI agents can: Generate SQL migrations, validate data models, create CRUD endpoints

## Next Steps

1. **Add project code**: Copy Java backend source files to the workspace
2. **Create README.md**: Document project setup, dependencies, how to run locally
3. **Add build configuration**: Include Maven pom.xml or Gradle build.gradle
4. **Document database schema**: Create docs or migrations for MariaDB structure
5. **Define API specification**: Document all webservice endpoints (Swagger/OpenAPI recommended)

---

**Last Updated**: March 26, 2026
**Team Size**: Solo
**Status**: Initial setup phase
