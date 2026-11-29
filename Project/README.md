# Rove frontend

The React and TypeScript client brings event discovery, suggestions, route planning and profiles onto a Leaflet map. Vite runs the development server and produces the production bundle.

## Development

Complete the [root setup](../README.md#run-locally) first. Run these commands in `Project/` with the API available at `http://localhost:3000`.

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the versions in the frontend lockfile. |
| `npm run dev` | Start Vite at `http://localhost:5173`. |
| `npm run build` | Type-check and build the app into `dist/`. |
| `npm run preview` | Serve the built frontend for a local preview. The API's default CORS origin is the development URL on port 5173. |
| `npx playwright test --list` | List browser tests without starting the application. |
| `npm test` | Run browser tests using the [Playwright configuration](playwright.config.ts). See the [test prerequisites](../README.md#testing). |

## Where to make changes

- [App.tsx](src/App.tsx) coordinates the map and panels. [api.ts](src/api.ts) defines the HTTP client and shared API types.
- [ExplorePanel.tsx](src/ExplorePanel.tsx) and [SuggestionsPanel.tsx](src/SuggestionsPanel.tsx) handle discovery. [PlannerPanel.tsx](src/PlannerPanel.tsx) scores candidates and orders route stops.
- [savedContent.ts](src/savedContent.ts) stores saved plans and routes in the current browser, keyed by user. Profile avatars and event records are stored through the backend.
- [tests](tests) covers user-facing flows including map rendering and login.
