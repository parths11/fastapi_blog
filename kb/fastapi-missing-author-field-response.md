# FastAPI Missing Author Field in POST Response

**Date:** February 10, 2026
**Category:** FastAPI, Pydantic Schemas
**Status:** Resolved

## Problem

When creating a new post via the `/api/posts` endpoint, the response was missing the `author` field even though:
- The `PostResponse` schema includes an `author: UserResponse` field
- The SQLAlchemy `Post` model has an `author` relationship
- Other GET endpoints (like `/api/posts/{post_id}`) correctly return the author field

### Example Request
```bash
curl -X 'POST' \
  'http://127.0.0.1:8000/api/posts' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "title": "My first DB post",
  "content": "This is a sample DB post",
  "user_id": 1
}'
```

### Expected Response
```json
{
  "title": "My first DB post",
  "content": "This is a sample DB post",
  "user_id": 1,
  "id": 1,
  "date_posted": "2026-02-10T...",
  "author": {
    "username": "john_doe",
    "email": "john@example.com",
    "id": 1,
    "image_file": null,
    "image_path": "/static/profile_pics/default.jpg"
  }
}
```

### Actual Response
```json
{
  "title": "My first DB post",
  "content": "This is a sample DB post",
  "user_id": 1
}
```

## Root Cause

The create_post endpoint was using the **wrong response model**:

```python
# ❌ INCORRECT
@app.post(
    "/api/posts",
    response_model=PostCreate,  # This only has title, content, user_id
    status_code=status.HTTP_201_CREATED,
)
def create_post(post: PostCreate, db: Annotated[Session, Depends(get_db)]):
    # ... implementation ...
    return new_post
```

FastAPI uses the `response_model` parameter to determine which fields to include in the JSON response. By specifying `PostCreate` (which is designed for **input validation**, not output serialization), the response was limited to only the fields defined in that schema:
- `title`
- `content`
- `user_id`

The `author` field is defined in `PostResponse`, not `PostCreate`.

## Solution

Change the `response_model` parameter from `PostCreate` to `PostResponse`:

```python
# ✅ CORRECT
@app.post(
    "/api/posts",
    response_model=PostResponse,  # This includes all fields including author
    status_code=status.HTTP_201_CREATED,
)
def create_post(post: PostCreate, db: Annotated[Session, Depends(get_db)]):
    # ... implementation ...
    return new_post
```

### File Location
`main.py:166-170`

## Prevention Tips

1. **Use separate schemas for input and output**:
   - `PostCreate` for request validation (what the client sends)
   - `PostResponse` for response serialization (what the API returns)
   - Never mix them up in the `response_model` parameter

2. **Follow the naming convention**:
   - `*Create` schemas are for POST request bodies
   - `*Update` schemas are for PUT/PATCH request bodies
   - `*Response` schemas are for API responses
   - This makes it clear which schema to use for `response_model`

3. **Test your API responses**: Always verify that all expected fields are present in the response, especially after adding new relationships or computed properties.

4. **Check relationship loading**: If you add the correct response model but still don't see relationship data, you may need to eagerly load relationships using `selectinload()` or `joinedload()` from SQLAlchemy.

## Related Concepts

- **Pydantic Models**: Data validation and serialization
- **FastAPI response_model**: Controls which fields are included in JSON responses
- **SQLAlchemy Relationships**: Lazy vs. eager loading
- **Separation of Concerns**: Input schemas vs. output schemas

## References

- [schemas.py](../schemas.py) - Pydantic schema definitions
- [main.py](../main.py) - FastAPI endpoint implementations
- [models.py](../models.py) - SQLAlchemy model definitions
