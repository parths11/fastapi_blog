# Bootstrap Modal Stacking Swallows Errors Silently

**Date:** February 19, 2026
**Category:** Frontend, Bootstrap 5, JavaScript ES Modules
**Status:** Resolved

## Problem

Clicking the "New Post" button on the home page (`http://127.0.0.1:8000/`) opened the Bootstrap modal correctly. The user could fill in the title and content fields. However, clicking the "Post" submit button appeared to do nothing — no success message, no error message, no page reload. The form submission silently failed from the user's perspective.

## Investigation & Diagnosis

### Step 1: Isolate Backend vs Frontend

Tested the API directly with `curl` to determine if the issue was server-side or client-side:

```bash
curl -s -X POST http://127.0.0.1:8000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Post","content":"Test content","user_id":1}'
```

**Result:** `201 Created` with a valid JSON response including the new post and its author. This confirmed the FastAPI backend, SQLAlchemy ORM, Pydantic serialization, and SQLite database were all working correctly. The issue was entirely on the frontend.

### Step 2: Verify Database State

Checked that the hardcoded `user_id = 1` (used in the JavaScript form handler until auth is implemented) actually existed:

```bash
sqlite3 blog.db "SELECT * FROM users;"
# Output: 1|parth shroff|parthshroff@example.com|parth_shroff.jpeg
```

**Result:** User with `id=1` exists. The API correctly accepts this `user_id`.

### Step 3: Verify HTML Rendering

Fetched the rendered home page and inspected the relevant sections:

```bash
# Check the module script is present
curl -s http://127.0.0.1:8000/ | grep -n "script type=\"module\""
# Output: 417:    <script type="module">

# Check the full module script content
curl -s http://127.0.0.1:8000/ | sed -n '415,465p'
```

**Result:** The Jinja2 template rendered correctly. The `<script type="module">` tag, the `import` statement, the form handler, and all three modal HTML blocks (`createPostModal`, `successModal`, `errorModal`) were present in the rendered HTML. No Jinja2 artifacts or rendering errors.

### Step 4: Verify Static File Serving

Checked that the ES module import (`/static/js/utils.js`) could be resolved by the browser:

```bash
# Check HTTP status
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8000/static/js/utils.js
# Output: 200

# Check MIME type (browsers enforce correct MIME for ES modules)
curl -sI http://127.0.0.1:8000/static/js/utils.js | grep content-type
# Output: content-type: text/javascript; charset=utf-8
```

**Result:** The module file was accessible and served with the correct MIME type. Browsers require `text/javascript` or `application/javascript` for ES module imports — an incorrect MIME type (like `text/plain`) would cause the browser to silently refuse to load the module. This was not the issue here.

> **Why MIME type matters for ES modules:** Unlike classic `<script>` tags which are lenient about MIME types, `<script type="module">` and its `import` statements enforce strict MIME type checking as part of the ES module specification. See [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#other_differences_between_modules_and_classic_scripts).

### Step 5: Verify Bootstrap CDN Integrity

The template loads Bootstrap JS from a CDN with a Subresource Integrity (SRI) hash. If the hash doesn't match the downloaded file, the browser silently refuses to execute the script:

```bash
# Verify the integrity hash matches the actual file
curl -s "https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js" \
  | openssl dgst -sha384 -binary | openssl base64 -A
# Output: FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI
```

**Result:** The hash matched the `integrity="sha384-FKyoE..."` attribute in the `<script>` tag. Bootstrap JS was loading correctly — confirmed by the fact that the "New Post" button opened the modal (Bootstrap's `data-bs-toggle="modal"` requires JavaScript).

> **About SRI (Subresource Integrity):** SRI hashes ensure that CDN-served files haven't been tampered with. The browser computes the hash of the downloaded file and compares it to the `integrity` attribute. A mismatch means the file was modified (possibly maliciously) and the browser blocks execution. See [MDN: Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity).

### Step 6: Verify JavaScript Syntax

Validated the inline module script's syntax using Node.js:

```bash
node -e "const code = \`...\`; console.log('JavaScript syntax is valid');"
```

**Result:** No syntax errors. The JavaScript was valid ES2020+.

### Step 7: Simulate Browser-Like Requests

Tested the API with headers that mimic a browser `fetch()` call to rule out header-related issues:

```bash
curl -s -X POST http://127.0.0.1:8000/api/posts \
  -H "Content-Type: application/json" \
  -H "Origin: http://127.0.0.1:8000" \
  -H "Referer: http://127.0.0.1:8000/" \
  -d '{"title":"Browser Test","content":"Test","user_id":1}'
```

**Result:** `201 Created`. The API doesn't differentiate between `curl` and browser requests. No CORS issues (same-origin request — the page and API share `http://127.0.0.1:8000`).

> **Why CORS doesn't apply here:** Cross-Origin Resource Sharing (CORS) only restricts requests between *different* origins. Since the page is served from `http://127.0.0.1:8000` and the `fetch()` targets `/api/posts` (same origin), no CORS preflight or headers are required. See [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy).

### Step 8: Narrow Down with User Feedback

Asked the user what specifically happened when clicking "New Post":

- **"Nothing happens"** → Bootstrap JS not loaded (ruled out in Step 5)
- **"Modal opens but submit fails"** ← User's answer
- **"Error message shown"** → API error (ruled out in Step 1)

This confirmed: Bootstrap JS works, the modal opens, but the form submission handler either wasn't running or was failing silently after `event.preventDefault()`.

### Step 9: Identify the Silent Failure Path

With all infrastructure verified, the focus shifted to the JavaScript error handling code. Two issues were found:

## Root Cause

Two issues in the JavaScript form handler combined to create an invisible failure:

### Issue 1: Missing `hideModal()` in the `catch` block

The original `catch` block tried to show an error modal **without first hiding the create post modal**:

```javascript
// ❌ BEFORE — error modal invisible behind the open create modal
} catch (error) {
    document.getElementById("errorMessage").textContent =
        "Network error. Please check your connection and try again.";
    showModal("errorModal");  // Fails: createPostModal is still open
}
```

**Why this fails:** Bootstrap 5 does not natively support multiple concurrent modals. When `showModal("errorModal")` is called while `createPostModal` is still visible, one of several things happens:
- The error modal renders behind the existing backdrop (invisible)
- The error modal's backdrop conflicts with the existing one
- The error modal is added to the DOM but never becomes visible

The `else` branch (API error responses) correctly called `hideModal("createPostModal")` before `showModal("errorModal")`, but the `catch` block (network/runtime errors) did not. This asymmetry meant only API-level errors were visible to the user; all other errors were swallowed.

> **Bootstrap 5 and stacked modals:** The official Bootstrap documentation states: *"Bootstrap only supports one modal window at a time. Nested modals aren't supported as we believe them to be poor user experiences."* While the DOM allows multiple `.modal` elements, only one should be visible at a time. See [Bootstrap 5 Modal docs](https://getbootstrap.com/docs/5.3/components/modal/#how-it-works).

### Issue 2: Form data processing was outside `try/catch`

```javascript
// ❌ BEFORE — these lines have no error handling
event.preventDefault();  // Default form submit is now blocked

const formData = new FormData(createForm);           // Could throw
const postData = Object.fromEntries(formData.entries()); // Could throw
postData.user_id = 1;

try {
    const response = await fetch("/api/posts", { ... });
    // ... only the fetch and response handling are covered
```

**Why this matters:** If `new FormData()` or `Object.fromEntries()` threw an error (for example, due to browser compatibility or an unexpected DOM state), the error would become an **unhandled promise rejection**. Meanwhile, `event.preventDefault()` had already executed on the line above, so the form's native submit behavior was also blocked. The result:
- No `fetch` request sent (the code never reaches it)
- No error modal shown (the error isn't caught)
- No default form submission (already prevented)
- The modal stays open with no feedback — a complete dead end

> **About `Object.fromEntries()`:** This method was introduced in ES2019 and is supported in Chrome 73+, Firefox 63+, Safari 12.1+, and Edge 79+. While unlikely to fail in modern browsers, placing it inside `try/catch` is defensive coding best practice, especially since `event.preventDefault()` has already committed us to the JavaScript code path. See [MDN: Object.fromEntries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries).

## Solution

### Fix 1: Move form data processing inside `try/catch`

All code after `event.preventDefault()` should be covered by error handling, since we've committed to the JavaScript code path:

```javascript
// ✅ AFTER
createForm.addEventListener("submit", async (event) => {
    event.preventDefault();

    try {
        // Now covered by error handling
        const formData = new FormData(createForm);
        const postData = Object.fromEntries(formData.entries());
        postData.user_id = 1;

        const response = await fetch("/api/posts", { ... });
        // ...
```

### Fix 2: Hide the create modal before showing the error modal

```javascript
// ✅ AFTER
} catch (error) {
    console.error("Post creation failed:", error);
    document.getElementById("errorMessage").textContent =
        error.message || "Network error. Please check your connection and try again.";
    hideModal("createPostModal");  // Must close first modal before showing second
    showModal("errorModal");
}
```

This matches the pattern already used in the `else` branch (API errors) and the success flow.

### Fix 3: Log the actual error and display a useful message

The original catch block showed a hardcoded "Network error" string regardless of what actually went wrong. The fix logs the real error to the console (for developer debugging) and displays `error.message` to the user (with a fallback for errors that don't have a message).

### File Changed

`templates/layout.html` — inline `<script type="module">` block (Create Post Form Handler), lines 289–346

## The General Pattern: Modal Transitions in Bootstrap 5

When switching between Bootstrap modals in JavaScript, always follow this sequence:

```javascript
// ✅ Correct pattern for modal transitions
hideModal("currentlyOpenModal");
showModal("nextModalToShow");
```

This applies to all transitions:
- **Success flow:** hide form modal → show success modal
- **API error flow:** hide form modal → show error modal
- **Network/runtime error flow:** hide form modal → show error modal (the one that was missing)

The `hideModal` function from `static/js/utils.js` is safe to call even if the modal isn't currently shown — it checks `Modal.getInstance()` and only calls `hide()` if an instance exists:

```javascript
export function hideModal(modalId) {
    const modal = bootstrap.Modal.getInstance(document.getElementById(modalId));
    if (modal) modal.hide();  // No-op if modal is null
}
```

## Broader Lessons

### 1. Test the API independently from the UI

Using `curl` or an API client (Postman, httpie) to test endpoints directly is the fastest way to isolate frontend vs backend issues. If the API returns correct responses, the bug is in the client code.

### 2. `event.preventDefault()` is a point of no return

Once you call `event.preventDefault()` in a form submit handler, you've committed to handling the submission entirely in JavaScript. Any uncaught error after this point creates a dead end — the default behavior is blocked, but the JavaScript handling also failed. Wrap everything after `preventDefault()` in `try/catch`.

### 3. Silent failures are the hardest bugs

This bug produced zero visible feedback: no error message, no console output, no network request failure. The combination of an uncaught error path and Bootstrap's inability to stack modals created a situation where the code "ran" but the user saw nothing. Adding `console.error()` and ensuring all code paths show user-facing feedback prevents this class of bug.

### 4. Check all code paths in error handling

The success flow and the `else` (API error) flow both correctly called `hideModal` before `showModal`. Only the `catch` block was missing this step. When writing error handlers, verify that ALL branches follow the same UI patterns.

## References

### Project Files
- [templates/layout.html](../templates/layout.html) — Create Post Form Handler script and modal HTML
- [static/js/utils.js](../static/js/utils.js) — `showModal()`, `hideModal()`, and `getErrorMessage()` utilities
- [routers/posts.py](../routers/posts.py) — `POST /api/posts` endpoint (create post)
- [schemas.py](../schemas.py) — `PostCreate` and `PostResponse` Pydantic schemas
- [models.py](../models.py) — `Post` and `User` SQLAlchemy models

### External Documentation
- [Bootstrap 5 Modal — How it works](https://getbootstrap.com/docs/5.3/components/modal/#how-it-works) — Official docs noting single-modal limitation
- [Bootstrap 5 Modal — Methods](https://getbootstrap.com/docs/5.3/components/modal/#methods) — `show()`, `hide()`, `getInstance()`, `getOrCreateInstance()`
- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) — ES module loading, MIME type requirements, and differences from classic scripts
- [MDN: Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity) — How SRI hashes protect CDN-loaded scripts
- [MDN: Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — Why CORS doesn't apply to same-origin fetch requests
- [MDN: Object.fromEntries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries) — Browser compatibility and usage
- [MDN: FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData) — `FormData.entries()` and form data extraction
- [MDN: Event.preventDefault()](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) — Canceling default form submission behavior
