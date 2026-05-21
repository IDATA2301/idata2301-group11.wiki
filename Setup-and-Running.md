  ## Prerequisites

  - Node.js 20.19+ (or 22.12+)
  - npm
  - Backend reachable on NTNU campus (`10.212.27.62`) or running locally

  ## Installation

  ```bash
  git clone <this-repo>
  cd idata2301-group11
  npm install
  cp .env.example .env
  ```

  Environment Variables

  ┌────────────────────┬──────────────────────────────────────────────┬─────────────────────┐
  │      Variable      │                   Purpose                    │       Default       │
  ├────────────────────┼──────────────────────────────────────────────┼─────────────────────┤
  │ VITE_API_BASE_URL  │ Path prefix for all API calls                │ /api                │
  ├────────────────────┼──────────────────────────────────────────────┼─────────────────────┤
  │ VITE_API_TARGET    │ Dev proxy target for /api/*                  │ http://10.212.27.62 │
  ├────────────────────┼──────────────────────────────────────────────┼─────────────────────┤
  │ VITE_IMAGES_TARGET │ Dev proxy target for trip/destination images │ http://10.212.27.62 │
  └────────────────────┴──────────────────────────────────────────────┴─────────────────────┘

  Create .env.local for machine-specific overrides (e.g. working from home with a local backend).

  Commands

  ┌─────────────────┬──────────────────────────────────────────────────┐
  │     Command     │                   Description                    │
  ├─────────────────┼──────────────────────────────────────────────────┤
  │ npm run dev     │ Start dev server at localhost:5173 with HMR      │
  ├─────────────────┼──────────────────────────────────────────────────┤
  │ npm run build   │ Type-check and produce production build in dist/ │
  ├─────────────────┼──────────────────────────────────────────────────┤
  │ npm run preview │ Serve the built dist/ locally                    │
  ├─────────────────┼──────────────────────────────────────────────────┤
  │ npm run lint    │ Run ESLint                                       │
  └─────────────────┴──────────────────────────────────────────────────┘
