# Knowledge Base

This folder contains troubleshooting guides, solutions, and documentation for issues encountered during development.

## Purpose

- Document errors and their solutions for future reference
- Help team members quickly resolve common issues
- Build institutional knowledge about the codebase

## Organization

Each article should:
- Have a descriptive filename (e.g., `sqlalchemy-relationship-type-hint-error.md`)
- Include the date the issue was encountered
- Explain the problem, root cause, and solution
- Provide code examples showing incorrect vs. correct approaches
- Include prevention tips when applicable

## Index

### FastAPI & Pydantic

- [Missing Author Field in POST Response](fastapi-missing-author-field-response.md) - Fix for wrong response_model causing missing relationship data
- [Wrong response_model for Paginated Endpoint](fastapi-wrong-response-model-paginated.md) - Fix for ResponseValidationError when response_model doesn't match a paginated return type

- [FastAPI APIRouter Missing Parentheses](fastapi-apirouter-missing-parentheses.md) - Fix for `TypeError: missing 1 required positional argument: 'path'` when `APIRouter` is not instantiated

### Database & ORM

- [SQLAlchemy Relationship Type Hint Error](sqlalchemy-relationship-type-hint-error.md) - Fix for `list(Post)` vs `list["Post"]` syntax error

### Frontend & Templates

- [Bootstrap Modal Silent Error Swallowing](bootstrap-modal-silent-error-swallowing.md) - Fix for errors being silently swallowed inside Bootstrap modal JS handlers

---

**Note:** When adding new articles, update this index to keep the knowledge base organized and searchable.
