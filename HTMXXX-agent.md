# AGENTS.md

## Purpose
This project uses **HTMX** to build interactive web applications with server-rendered HTML.

HTMX enhances traditional web pages by allowing elements to issue HTTP requests and update parts of the page without writing heavy JavaScript.

Agents should prioritize:

- server-rendered HTML
- reusable HTML fragments
- predictable request/response flows
- minimal client-side JavaScript
- progressive enhancement

Avoid turning HTMX applications into full client-side SPA architectures.

---

# Core Philosophy

HTMX applications should favor:

- HTML as the primary interface language
- server-side rendering
- simple HTTP endpoints
- minimal JavaScript
- reusable fragments

The browser should mostly **request HTML and replace parts of the DOM**.

Prefer simple server logic over complex client-side frameworks.

---

# Stack

Typical stack:

- HTML
- CSS
- HTMX
- server-rendered backend
- PostgreSQL for relational persistence

Possible backend languages:

- Go
- Python
- Rust
- Node
- PHP

The backend is responsible for rendering fragments.

---

# Project Structure

Typical layout:

```
templates/
    pages/
    fragments/
components/
static/
    css/
    js/
routes/
handlers/
db/
```

### templates/pages
Full page templates.

### templates/fragments
Partial HTML fragments returned by HTMX requests.

### components
Reusable UI components.

### static
CSS and minimal JavaScript.

### handlers
Server-side request handlers.

### db
Database logic.

---

# HTMX Request Lifecycle

Typical HTMX request flow:

1. user action triggers request
2. HTMX sends HTTP request
3. server processes request
4. server returns HTML fragment
5. HTMX swaps fragment into DOM
6. optional lifecycle events fire

Agents should design endpoints specifically for this flow.

---

# HTMX Lifecycle Events

Important HTMX lifecycle events:

- `htmx:beforeRequest`
- `htmx:afterRequest`
- `htmx:beforeSwap`
- `htmx:afterSwap`
- `htmx:responseError`

These can be used for:

- logging
- loading indicators
- UI state adjustments

Avoid using events for complex application logic.

---

# Fragment Rendering Rules

HTMX endpoints should return **HTML fragments**, not full pages.

Example fragment:

```
<li class="todo">
  <span>Buy milk</span>
</li>
```

Fragments should:

- be small
- be reusable
- represent a single UI unit

Prefer returning **one component or list of components**.

---

# Fragment Composition Pattern

Fragments should be composable.

Example structure:

```
templates/fragments/
    todo_item.html
    todo_list.html
```

Example list fragment:

```
<ul>
  {{ todo_items }}
</ul>
```

Example item fragment:

```
<li class="todo">
  {{ title }}
</li>
```

This allows reuse across many views.

---

# DOM Swap Strategies

HTMX provides multiple swap strategies.

Common options:

- `innerHTML`
- `outerHTML`
- `beforeend`
- `afterbegin`
- `delete`

Example:

```
hx-swap="beforeend"
```

Guidelines:

Use `outerHTML` when replacing entire components.

Use `innerHTML` when updating content.

Use `beforeend` when appending list items.

Avoid replacing large DOM sections unnecessarily.

---

# Targeting Strategy

Every HTMX request should clearly define its update target.

Example:

```
hx-target="#todo-list"
```

Guidelines:

- targets should be stable container elements
- avoid deeply nested fragile targets
- prefer IDs for predictable behavior

---

# Component Design

Components should:

- represent a single UI responsibility
- be reusable
- contain minimal logic

Example component:

```
<div class="card">
  <h3>{{ title }}</h3>
  <p>{{ description }}</p>
</div>
```

Fragments should avoid:

- page-level layout logic
- unrelated UI elements

---

# Zero-JavaScript Preference

HTMX projects should minimize custom JavaScript.

Prefer HTMX attributes over JS where possible.

Examples:

Use:

```
hx-get
hx-post
hx-target
hx-trigger
```

Instead of writing manual fetch code.

JavaScript should only be used when HTMX cannot solve the problem.

---

# Server Endpoint Design

Endpoints should be designed specifically for fragment responses.

Example endpoints:

```
GET  /todos
POST /todos
DELETE /todos/:id
```

Responses should return fragments such as:

```
todo_item.html
todo_list.html
```

Avoid returning JSON unless absolutely required.

---

# State Management

HTMX applications should keep state primarily on the server.

Avoid:

- large client-side state stores
- duplicated frontend state
- complex browser-only logic

Prefer:

- database-backed state
- server-rendered updates
- stateless requests

---

# Progressive Enhancement

The application should function without HTMX when possible.

Examples:

- links should still navigate normally
- forms should still submit without HTMX
- core functionality should work without JavaScript

HTMX should enhance the experience, not replace core behavior.

---

# Security

Always enforce security on the server.

Rules:

- validate all inputs
- enforce authentication
- enforce authorization
- protect against CSRF
- sanitize user-generated content

Never trust client-side behavior for security enforcement.

---

# Performance Guidelines

Prefer:

- small HTML fragments
- targeted updates
- lightweight endpoints

Avoid:

- replacing large DOM sections unnecessarily
- returning full pages when fragments suffice
- excessive nested swaps

HTMX performs best with **small incremental updates**.

---

# Avoid

- turning HTMX apps into SPA frameworks
- duplicating logic between frontend and backend
- complex client-side state
- large JavaScript bundles
- returning JSON for HTMX-driven UI

HTMX works best when the server remains the source of truth.

---

# Testing

Verify:

- HTMX endpoints return valid HTML fragments
- swaps update correct elements
- forms behave correctly
- error responses render properly
- authentication works with HTMX requests

Test flows with and without JavaScript when possible.

---

# Edit Scope

Safe to modify:

- templates
- fragments
- HTMX attributes
- backend handlers
- CSS styling

Be cautious when modifying:

- authentication logic
- database schema
- shared layout templates
- fragment structures used across many pages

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

## Add dynamic content

1. create fragment template
2. add backend endpoint
3. add HTMX trigger
4. set correct target
5. verify swap behavior

---

## Add form submission

1. create form markup
2. add `hx-post`
3. validate input server-side
4. return updated fragment
5. update UI via swap

---

## Add infinite scroll

1. add container element
2. create endpoint returning list fragments
3. use `hx-trigger="revealed"`
4. append results with `hx-swap="beforeend"`

---

## Add inline editing

1. replace text element with form fragment
2. submit form with `hx-post`
3. return updated display fragment
4. swap using `outerHTML`

---

# Examples

## Good Changes

- reusable fragments
- small targeted updates
- simple HTMX attributes
- server-rendered components
- minimal JavaScript

## Bad Changes

- building SPA-like state management
- heavy client-side frameworks
- returning JSON for HTMX rendering
- complex nested HTMX triggers
- replacing entire pages unnecessarily
