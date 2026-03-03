# FastAPI APIRouter Missing Parentheses — `TypeError: missing 1 required positional argument: 'path'`

**Date:** February 19, 2026
**Category:** FastAPI, APIRouter
**Status:** Resolved

## Problem

When running `fastapi dev main.py`, the server fails to start with:

```
TypeError: APIRouter.post() missing 1 required positional argument: 'path'
```

The traceback points to the first `@router.post(...)` decorator in the router file, even though the path argument (`""`) is clearly provided.

### Traceback (key lines)

```
/Users/.../routers/users.py:17 in <module>
❱  17 @router.post(
   18 │   │   "",
   19 │   │   response_model=UserResponse,
   20 │   │   status_code=status.HTTP_201_CREATED,
TypeError: APIRouter.post() missing 1 required positional argument: 'path'
```

## Root Cause

The `router` variable was assigned the **class** `APIRouter` instead of an **instance** of it — the parentheses `()` were missing:

```python
# ❌ INCORRECT — assigns the class itself
router = APIRouter

# ✅ CORRECT — creates an instance
router = APIRouter()
```

Without the parentheses, `router` is the `APIRouter` class, not an object. When Python then evaluates `@router.post("", response_model=..., status_code=...)`, it calls the **unbound class method** `APIRouter.post(...)`. That method expects `self` as its first positional argument, so `""` gets consumed as `self`, and the actual `path` parameter is left missing — hence the confusing error message.

## Solution

Add `()` to instantiate the router:

```python
# routers/users.py
router = APIRouter()
```

### File Location

`routers/users.py:13`

## Why the Error Message Is Misleading

The error says `missing 1 required positional argument: 'path'`, which makes it look like you forgot to pass a path string. In reality the path string (`""`) *is* there — it just got silently assigned to `self` because you're calling an unbound method on the class. This is a common Python gotcha: forgetting `()` after a class name gives you a reference to the class, not a new instance.

## Prevention Tips

1. **Always include `()` when assigning routers**: `router = APIRouter()`. The same applies to any class instantiation (`app = FastAPI()`, `templates = Jinja2Templates(...)`, etc.).

2. **Watch for "missing positional argument" errors on decorators**: If a decorator like `@router.get(...)` complains about a missing argument that you clearly provided, check whether the object is actually an instance or just a class reference.

3. **Use a linter or type checker**: Tools like `mypy` or `pyright` would flag `APIRouter.post(...)` as being called on a type rather than an instance.

## Related Concepts

- **Python class instantiation**: `ClassName` vs `ClassName()`
- **Unbound vs bound methods**: How `self` gets passed implicitly on instances
- **FastAPI APIRouter**: Creating modular route groups

## References

- [routers/users.py](../routers/users.py) - Router definitions
- [main.py](../main.py) - Router inclusion with `app.include_router()`
