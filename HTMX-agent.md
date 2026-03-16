# AGENTS.md

## Purpose
This project uses **HTMX** to build interactive web interfaces with server-rendered HTML.

HTMX allows dynamic behavior by extending HTML with attributes that trigger HTTP requests and partial page updates.

Agents should prioritize:

- server-rendered HTML
- minimal JavaScript
- predictable request flows
- maintainable markup
- progressive enhancement

Avoid turning HTMX applications into full client-side SPA frameworks.

---

# Stack

Typical stack:

- HTML
- CSS
- HTMX
- server-rendered backend
- PostgreSQL for relational persistence

Possible backend technologies:

- Go
- Python
- Node
- Rust
- PHP

HTMX should remain the **primary interaction layer**.

---

# Architecture

Typical project structure:

```
templates/
components/
static/
    css/
    js/
routes/
handlers/
db/
```

Common responsibilities:

templates/  
Full pages rendered by the server.

components/  
Reusable HTML fragments returned by HTMX requests.

static/  
CSS and minimal JavaScript.

routes/  
Route definitions.

handlers/  
Server-side logic.

db/  
Database access.

---

# HTMX Philosophy

HTMX applications should favor:

- server-rendered UI
- HTML as the primary data format
- small reusable fragments
- simple request flows

Avoid:

- heavy client-side state
- complex JavaScript frameworks
- duplicating logic between frontend and backend

---

# HTMX Request Patterns

HTMX requests usually update a part of the page using HTML fragments.

Example:

```
<button hx-get="/posts" hx-target="#posts">
Load Posts
</button>
```

Server response should return HTML:

```
<div class="post">Example post</div>
<div class="post">Another post</div>
```

HTMX swaps the result into the target element.

---

# Common HTMX Attributes

### hx-get
Fetch content via GET.

Example:

```
<button hx-get="/api/posts">Load</button>
```

---

### hx-post
Send data to server.

Example:

```
<form hx-post="/api/posts">
```

---

### hx-target
Selects where the response will be inserted.

Example:

```
hx-target="#content"
```

---

### hx-swap
Controls how content is inserted.

Examples:

```
hx-swap="innerHTML"
hx-swap="outerHTML"
hx-swap="beforeend"
```

---

### hx-trigger
Defines what event triggers the request.

Example:

```
hx-trigger="click"
hx-trigger="keyup changed delay:300ms"
```

---

### hx-indicator
Shows loading indicators during requests.

---

# Server Responsibilities

The server should:

- render HTML fragments
- validate all input
- perform business logic
- return meaningful HTML responses

Prefer returning **HTML fragments** rather than JSON when using HTMX.

Example:

```
<li class="todo">Buy milk</li>
```

---

# Frontend Structure

Pages should contain:

- static layout
- HTMX-enabled elements
- containers for dynamic updates

Example:

```
<div id="todo-list"></div>
<button hx-get="/todos" hx-target="#todo-list">
Load Todos
</button>
```

---

# Component Pattern

Prefer reusable HTML fragments.

Example component:

```
components/todo_item.html
```

Example response:

```
<li class="todo">
    <span>{{ title }}</span>
</li>
```

This fragment can be reused across many routes.

---

# State Management

HTMX applications should keep state primarily on the **server**.

Avoid:

- large client-side state
- complex frontend stores
- syncing duplicated state

Prefer:

- server-derived state
- database-backed state
- server-rendered UI updates

---

# Progressive Enhancement

The application should work without HTMX when possible.

Example:

- normal form submissions still work
- links still navigate normally

HTMX should enhance behavior, not replace core functionality.

---

# Security

Always enforce security on the server.

Rules:

- validate all inputs
- enforce authentication
- enforce authorization
- protect against CSRF
- sanitize user-generated content

Do not rely on HTMX attributes for security enforcement.

---

# Performance Guidelines

Prefer:

- small HTML fragments
- targeted DOM updates
- simple server endpoints

Avoid:

- returning entire pages unnecessarily
- deeply nested swaps
- complex client-side rendering

HTMX works best with **small partial responses**.

---

# Avoid

- mixing large JavaScript frameworks with HTMX
- duplicating business logic in the browser
- building SPA-style state systems
- returning JSON when HTML fragments are expected
- overly complex `hx-trigger` chains

---

# Testing

Verify:

- HTMX requests return correct HTML fragments
- targets update correctly
- authentication works with HTMX requests
- validation errors render properly
- forms behave correctly with and without HTMX

---

# Edit Scope

Safe to modify:

- HTML templates
- component fragments
- HTMX attributes
- backend handlers
- CSS styling

Be cautious when modifying:

- authentication logic
- database schema
- shared components
- global layout templates

---

# Output Expectations

When proposing changes:

- preserve server-rendered architecture
- prefer HTML fragments over JSON APIs
- keep HTMX usage simple and readable
- avoid introducing unnecessary JavaScript
- maintain progressive enhancement

---

# Task Patterns

## Add a dynamic component

1. create reusable HTML fragment
2. create server endpoint
3. add HTMX attribute to trigger request
4. target correct container
5. verify swap behavior

---

## Add form submission

1. create form markup
2. add `hx-post`
3. handle request on server
4. return updated fragment
5. update UI via `hx-target`

---

## Add live search

1. create search input
2. use `hx-trigger` with delay
3. create backend search endpoint
4. return HTML results
5. update result container

---

# Examples

## Good Changes

- adding small HTML fragments
- using `hx-get` to load partial content
- returning server-rendered components
- keeping logic on the server
- enhancing existing forms with HTMX

## Bad Changes

- introducing complex frontend state management
- duplicating backend logic in JavaScript
- returning large JSON payloads for HTMX rendering
- creating overly complicated HTMX attribute chains
