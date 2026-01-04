# FastAPI Demo - Agent Configuration

**Version**: 1.0.0
**Last Updated**: 2026-01-04
**Purpose**: Development configuration for FastAPI demo application

---

## Project Overview

This is a **toy/demo application** demonstrating Ambient Code patterns in a working FastAPI context.

**Key Principles**:
- ✅ **Simple demo** - Show patterns, not production features
- ✅ **Working code** - Runnable application, not just documentation
- ✅ **Link to reference** - For pattern details, see [reference repository](https://github.com/jeremyeder/reference)
- ❌ **Not production-ready** - Missing auth, real database, scaling, etc.

---

## Development Standards

### Python Version Support

- Python 3.11 (primary)
- Python 3.12 (tested)

### Virtual Environment (MANDATORY)

**ALWAYS use virtual environments:**

```bash
# Create virtual environment
python3.11 -m venv .venv

# Activate
source .venv/bin/activate

# Verify
echo $VIRTUAL_ENV  # Should show project path
```

### Package Management

**Use `uv` instead of `pip`:**

```bash
# Install dependencies
uv pip install -r requirements-dev.txt
```

---

## Running the Application

### Local Development

```bash
# Start with auto-reload
uvicorn app.main:app --reload

# Visit API docs
open http://localhost:8000/docs
```

### Container

```bash
# Build
podman build -t demo-fastapi .

# Run
podman run -p 8000:8000 demo-fastapi
```

---

## Code Quality

### Pre-Commit Linting (MANDATORY)

**Run before EVERY commit:**

```bash
# Format code
black .

# Sort imports
isort .

# Lint code (ignore line length)
ruff check .

# Run tests
pytest
```

### Standards

- **Black**: No line length enforcement
- **Isort**: Standard import grouping
- **Ruff**: PEP 8 compliance, ignore E501 (line length)
- **Pytest**: All tests must pass before commit

**Error Handling**:
- ❌ **NEVER push** if linters report errors
- ❌ **NEVER push** if tests fail
- ✅ **ALWAYS fix issues** immediately

---

## Testing

### Test Structure

```
tests/
├── unit/            # Service layer tests
├── integration/     # API endpoint tests
└── e2e/             # End-to-end workflow tests
```

### Running Tests

```bash
# All tests
pytest

# With coverage
pytest --cov=app --cov-report=html

# Specific test file
pytest tests/unit/test_item_service.py
```

---

## Git Workflow

### Branch Strategy

**ALWAYS work in feature branches:**

```bash
# Check current branch BEFORE modifications
git branch --show-current

# Create feature branch
git checkout -b feature/descriptive-name
```

### Commit Workflow

**Before committing:**

1. Run linters: `black . && isort . && ruff check .`
2. Run tests: `pytest`
3. Check status: `git status`
4. Review changes: `git diff`

**Commit message style:**

```
Add feature description

- Specific change 1
- Specific change 2
```

Focus on "why" rather than "what".

### Git Safety

**NEVER:**
- Push to main without approval
- Force push to main/master
- Skip hooks (--no-verify)
- Commit secrets (.env files, credentials)

---

## Codebase Agent (CBA) Integration

This repository demonstrates CBA patterns. Configuration in `.claude/`:

- **`.claude/agents/`** - Agent definitions
- **`.claude/context/`** - Modular memory system
- **`.claude/commands/`** - Custom slash commands

For CBA pattern documentation, see [reference repository](https://github.com/jeremyeder/reference).

---

## Project Structure

```
demo-fastapi/
├── app/
│   ├── api/              # FastAPI routes
│   ├── core/             # Configuration and utilities
│   ├── models/           # Pydantic data models
│   ├── services/         # Business logic
│   └── main.py           # Application entry point
├── tests/                # Test suite
├── Containerfile         # Container image
└── scripts/setup.sh      # One-command setup
```

---

## Quick Reference

```bash
# Setup
./scripts/setup.sh

# Run app
source .venv/bin/activate
uvicorn app.main:app --reload

# Run tests
pytest

# Lint
black . && isort . && ruff check .
```

---

## Links

- **Pattern Documentation**: [Ambient Code Reference Repository](https://github.com/jeremyeder/reference)
- **API Docs**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

---

**End of Configuration**
