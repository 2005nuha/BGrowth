# Android architecture

This document describes the source layout on the Android repository's default branch. It is a code-level overview, not a claim that all backend workflows have been tested end to end.

## Application layers

| Layer | Responsibility |
| --- | --- |
| `ui/` | Feature-specific Compose screens, ViewModels and UI state |
| `data/navigation/` | Navigation graph and route definitions |
| `data/repository/` | Authentication, business, product and sale data access |
| `data/remote/` | Retrofit API contracts and OkHttp client configuration |
| `data/model/` | Request and response data models |
| `data/session/` | Session token persistence and clearing |

```mermaid
flowchart TD
    UI[Compose screens] --> VM[ViewModels]
    VM --> R[Repositories]
    VM -->|StateFlow UI state| UI
    R --> API[Retrofit API interfaces]
    API --> HTTP[OkHttp clients]
    HTTP --> BE[Remote REST backend]
    S[SessionManager] --> HTTP
```

## Authentication and session handling

- Public and authenticated Retrofit clients separate unauthenticated requests from protected requests.
- The authenticated client attaches a bearer access token when available.
- An OkHttp authenticator attempts token refresh on an unauthorized response, persists the returned token pair, and retries the request.
- Failed refresh and repeated unauthorized responses can clear the session.
- SessionManager currently stores tokens in private SharedPreferences.

## API surface

The Android code defines contracts for registration, login, token refresh, logout, user profile, password reset, business retrieval and creation, products, categories, stock adjustment, low/out-of-stock queries, and sales CRUD operations.

An API contract alone does not establish a completed UI workflow. In particular, dashboard metrics are currently local placeholder states, and sales history is not yet connected to a repository in its ViewModel.

## Development considerations

- Connect dashboard and sales history to verified backend responses.
- Review production logging and token storage before distributing the application.
- Move endpoint configuration into an appropriate environment-specific build configuration.
- Add feature-level tests for session refresh, inventory updates, and recording sales.
- Verify build compatibility and end-to-end flows with a test backend.

See the [backend repository](https://github.com/BGrowth-org/Bach-end) for server-side documentation.
