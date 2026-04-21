# FastAPI ResponseValidationError: Wrong response_model for Paginated Endpoint

**Date:** 2026-04-20
**Category:** FastAPI, Pydantic Schemas, Pagination
**Status:** Resolved

## Problem

`GET /api/users/{user_id}/posts` returned a 500 with `ResponseValidationError` (5 validation errors, all `model_attributes_type`). The endpoint was returning a `PaginatedPostsResponse` object but the route decorator still declared `response_model=list[PostResponse]`.

### Error

```
fastapi.exceptions.ResponseValidationError: 5 validation errors:
  {'type': 'model_attributes_type', 'loc': ('response', 0), 'msg': 'Input should be a valid dictionary or object to extract fields from', 'input': ('posts', [...])}
  {'type': 'model_attributes_type', 'loc': ('response', 1), ..., 'input': ('total', 9)}
  {'type': 'model_attributes_type', 'loc': ('response', 2), ..., 'input': ('skip', 0)}
  {'type': 'model_attributes_type', 'loc': ('response', 3), ..., 'input': ('limit', 10)}
  {'type': 'model_attributes_type', 'loc': ('response', 4), ..., 'input': ('has_more', False)}
```

## Root Cause

The endpoint's return value was updated to `PaginatedPostsResponse` (which wraps `posts`, `total`, `skip`, `limit`, `has_more`) but `response_model` was never updated to match:

```python
# ❌ INCORRECT
@router.get("/{user_id}/posts", response_model=list[PostResponse])
async def get_user_posts(...):
    ...
    return PaginatedPostsResponse(posts=..., total=..., skip=..., limit=..., has_more=...)
```

FastAPI tried to serialize the `PaginatedPostsResponse` as a `list[PostResponse]`, treating each key-value pair of the object as a list item — hence the five `model_attributes_type` errors, one per field.

## Solution

Update `response_model` to match what the function actually returns:

```python
# ✅ CORRECT
@router.get("/{user_id}/posts", response_model=PaginatedPostsResponse)
async def get_user_posts(...):
    ...
    return PaginatedPostsResponse(posts=..., total=..., skip=..., limit=..., has_more=...)
```

### File Location
`routers/users.py:126`

## Prevention Tips

1. **Keep `response_model` in sync with the return type** — when you change what a function returns (e.g., wrapping a list in a paginated schema), update `response_model` at the same time.
2. **`model_attributes_type` errors on `('response', N)`** almost always mean a shape mismatch between the actual return value and `response_model` — the serializer is iterating the wrong structure.
3. **Add Python return type annotations** (`-> PaginatedPostsResponse`) to catch this at a glance without running the server.

## Related Concepts

- **FastAPI `response_model`**: Controls serialization shape; must match the actual return value.
- **Pydantic `ResponseValidationError`**: Raised when the return value can't be coerced into `response_model`.

## References

- [schemas.py](../schemas.py) — `PaginatedPostsResponse` definition
- [routers/users.py](../routers/users.py) — `get_user_posts` endpoint
