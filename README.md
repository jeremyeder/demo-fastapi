# FastAPI Demo - Ambient Code Patterns

A working FastAPI application demonstrating AI-assisted development patterns from the [Ambient Code Reference Repository](https://github.com/jeremyeder/reference).

**Purpose**: This is a toy/demo application showing how Codebase Agent (CBA) patterns work in practice. For pattern documentation and architectural guidance, see the [reference repository](https://github.com/jeremyeder/reference).

## Quick Start

```bash
# Clone and setup
git clone https://github.com/jeremyeder/demo-fastapi.git
cd demo-fastapi
./scripts/setup.sh

# Activate environment and run
source .venv/bin/activate
uvicorn app.main:app --reload

# Visit the API docs
open http://localhost:8000/docs
```

## What This Demonstrates

This FastAPI application showcases:

- ✅ **Layered Architecture** - API, Service, Model, Core separation
- ✅ **CBA Integration** - Ready for Codebase Agent automation (`.claude/`)
- ✅ **Testing Patterns** - Unit, integration, and E2E test structure
- ✅ **Security Patterns** - Input validation, sanitization, secrets management
- ✅ **Container Support** - Podman/Docker ready with `Containerfile`
- ✅ **Health Endpoints** - Kubernetes-ready liveness/readiness checks

## Application Structure

```
demo-fastapi/
├── app/
│   ├── api/              # FastAPI routes
│   │   ├── health.py    # Health check endpoints
│   │   └── v1/          # API v1
│   │       └── items.py # Example CRUD resource
│   ├── core/            # Configuration and utilities
│   │   ├── config.py    # Pydantic settings
│   │   ├── security.py  # Input validation/sanitization
│   │   └── logging.py   # Structured JSON logging
│   ├── models/          # Pydantic data models
│   │   └── item.py      # Item model with validators
│   ├── services/        # Business logic
│   │   └── item_service.py
│   └── main.py          # Application entry point
├── tests/
│   ├── unit/            # Service layer tests
│   ├── integration/     # API endpoint tests
│   └── e2e/             # End-to-end workflow tests
└── Containerfile        # Podman/Docker image
```

## Example Endpoints

### Health Checks
```bash
curl http://localhost:8000/health
curl http://localhost:8000/readiness
curl http://localhost:8000/liveness
```

### Items CRUD
```bash
# Create item
curl -X POST http://localhost:8000/api/v1/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Example Item", "description": "Demo item"}'

# List items
curl http://localhost:8000/api/v1/items

# Get by ID
curl http://localhost:8000/api/v1/items/1

# Get by slug
curl http://localhost:8000/api/v1/items/slug/example-item
```

## Development

```bash
# Run tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Lint code
black app/ tests/
isort app/ tests/
ruff check app/ tests/

# Build container
podman build -t demo-fastapi .

# Run container
podman run -p 8000:8000 demo-fastapi
```

## Codebase Agent (CBA) Integration

This repository is configured for Codebase Agent automation:

- **`.claude/agents/`** - CBA agent definitions
- **`.claude/context/`** - Modular memory system for consistent patterns
- **Issue-to-PR workflows** - Ready for automated PR creation from issues

See the [reference repository](https://github.com/jeremyeder/reference) for complete CBA documentation and patterns.

## Architecture Patterns

This demo implements patterns documented in the reference repository:

- **Layered Architecture** - See [reference/docs/architecture.md](https://github.com/jeremyeder/reference/blob/main/docs/architecture.md)
- **Security Standards** - See [reference/.claude/context/security-standards.md](https://github.com/jeremyeder/reference/blob/main/.claude/context/security-standards.md)
- **Testing Patterns** - See [reference/.claude/context/testing-patterns.md](https://github.com/jeremyeder/reference/blob/main/.claude/context/testing-patterns.md)

## Technology Stack

- **Python 3.11+** (supports 3.11 and 3.12)
- **FastAPI** - Modern async web framework
- **Pydantic** - Data validation and settings
- **pytest** - Testing framework
- **Podman/Docker** - Container runtime

## License

MIT - See [LICENSE](LICENSE) for details

## Links

- **Pattern Documentation**: [Ambient Code Reference Repository](https://github.com/jeremyeder/reference)
- **API Documentation**: http://localhost:8000/docs (when running)
- **Alternative API Docs**: http://localhost:8000/redoc (when running)

---

**Note**: This is a demonstration application. For production use, implement proper authentication, database integration, and additional security measures as documented in the reference repository.
