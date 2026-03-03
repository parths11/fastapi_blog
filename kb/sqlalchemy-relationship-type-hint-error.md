# FastAPI Blog - Troubleshooting Guide

## Issue: SQLAlchemy Relationship Type Hint Error

**Date:** February 9, 2026
**Status:** ✅ Resolved

### Problem Description

When accessing `http://127.0.0.1:8000`, the FastAPI server returned a **500 Internal Server Error**. The server started successfully, but crashed when processing requests that involved database queries.

### Error Message

```
sqlalchemy.exc.InvalidRequestError: When initializing mapper Mapper[User(users)],
expression 'list(Post)' failed to locate a name ('list(Post)'). If this is a class
name, consider adding this relationship() to the <class 'models.User'> class after
both dependent classes have been defined.
```

### Root Cause

In `models.py` (line 23), the User model had an incorrect type hint for the `posts` relationship:

**Incorrect Code:**
```python
posts: Mapped[list(Post)] = relationship(back_populates="author")
```

The issue: `list(Post)` tries to call `list()` as a function with `Post` as an argument at class definition time, but:
1. `Post` class hasn't been defined yet (forward reference issue)
2. This is not valid Python syntax for generic type hints

### Solution

Changed the type hint to use proper generic type syntax with a string literal for forward reference:

**Corrected Code:**
```python
posts: Mapped[list["Post"]] = relationship(back_populates="author")
```

**File:** [models.py:23](../models.py#L23)

### Why This Works

1. **Square brackets `[]`** - Correct syntax for generic types (not parentheses)
2. **String literal `"Post"`** - Allows forward reference to a class defined later in the file
3. SQLAlchemy can properly resolve the relationship when both classes are fully defined

### How to Diagnose Similar Issues

1. **Start the server and check for errors:**
   ```bash
   uvicorn main:app --reload
   ```

2. **Test the endpoint:**
   ```bash
   curl -v http://127.0.0.1:8000
   ```

3. **Check server logs** for the full traceback - look for:
   - `sqlalchemy.exc.InvalidRequestError`
   - Failed relationship configurations
   - Import errors or naming issues

4. **Review model relationships** in `models.py`:
   - Ensure proper type hint syntax: `Mapped[list["RelatedModel"]]`
   - Verify `back_populates` attributes match on both sides
   - Check for forward reference issues

### Prevention Tips

✅ **Use proper generic type syntax:**
```python
# Correct
posts: Mapped[list["Post"]] = relationship(back_populates="author")
author: Mapped["User"] = relationship(back_populates="posts")

# Incorrect
posts: Mapped[list(Post)] = relationship(back_populates="author")  # ❌
```

✅ **Always use string literals for forward references** when the class is defined later in the same file

✅ **Enable a linter** (like Ruff or Pylance) to catch type hint errors before runtime

✅ **Test endpoints immediately** after making model changes

### Related Files

- [models.py](../models.py) - Database models (User, Post)
- [main.py](../main.py) - FastAPI routes
- [database.py](../database.py) - Database configuration

### References

- [SQLAlchemy 2.0 Relationship Configuration](https://docs.sqlalchemy.org/en/20/orm/relationships.html)
- [Python Type Hints - Forward References](https://peps.python.org/pep-0484/#forward-references)
- [FastAPI SQLAlchemy Integration](https://fastapi.tiangolo.com/tutorial/sql-databases/)
