## Overview

```
Browser
  └── React SPA (Vite dev server / dist/)
        ├── /api/*       ––proxy––> Spring Boot backend (port 8080)
        └── /images/*    ––proxy––> Backend image storage
```

## Frontend Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 19 |
| Language | TypeScript 5.9 |
| Bundler | Vite 7 |
| Routing | React Router 7 |
| Maps | Leaflet + React-Leaflet |
| Icons | Heroicons |
| Styling | CSS Modules + global CSS design tokens |

## Folder Structure

```
src/
├── pages/           # Route-level page components
├── components/      # Feature-grouped UI components
│   ├── admin/       # Admin panel components
│   ├── home/        # Home page components
│   ├── tour-details/
│   └── ui/          # Generic reusable components
├── services/        # API call functions (fetch wrappers)
├── context/         # Auth context (React Context + hooks)
├── types/           # Shared TypeScript types
└── assets/styles/   # Global CSS design tokens (colors, spacing, typography)
```

## Authentication

JWT-based auth handled by the Spring Boot backend. The frontend stores the token and uses `AuthContext` to gate protected routes via `ProtectedRoute`.