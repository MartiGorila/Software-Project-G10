# Rove

<img src="Project/public/rove-logo.png" alt="Rove" width="160">

Rove helps people turn nearby events and places into a plan they can do with friends. The map ties discovery, recommendations and route planning together so a user can answer two questions in one place: what fits my interests, and which stops fit into the same outing?

## From discovery to a saved route

1. Explore the map and open an event to see its details, tags and participants.
2. Use suggestions to find events and plans that fit a radius, interests and budget. Suggestions explain which criteria contributed to their score.
3. Open the planner, set a date range and choose route preferences. The planner proposes an ordered set of stops and can take friends’ activity into account.
4. Sign in to save plans and routes in this browser, subscribe to events, or send a friend request. Creators can limit the audience for an event or plan to friends or themselves.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Browser | React and TypeScript panels share a Leaflet map with CARTO tiles and OpenStreetMap data. A typed API client connects the UI to Express. The planner chooses and orders candidate stops in the browser. Saved routes and bookmarked plans use per-user browser local storage. |
| API | Node.js and Express handle registration and login, profiles, uploads, events, plans, subscriptions, suggestions and friendships. JWT middleware identifies the viewer. The API evaluates visibility before returning protected content. |
| Database | Supabase PostgreSQL stores users, events, plans, tags, participation and social relationships. The suggestions route scores visible candidates by distance, matching tags and budget. |
| Object storage | The authenticated avatar endpoint validates the upload, writes it to the Supabase Storage `avatars` bucket and stores its public URL on the user record. The service key belongs in the backend environment. |

### Repository guide

- [Project/src](Project/src) contains the map, panels, API client and browser persistence. See the [frontend guide](Project/README.md).
- [backend/src](backend/src) contains the server, routes, authentication middleware and visibility helpers. [backend/schema.sql](backend/schema.sql) describes the data model. [backend/migrations](backend/migrations) contains the friend-request and visibility update.
- [backend/tests](backend/tests) contains shell API checks. [Project/tests](Project/tests) contains browser tests. [The CI workflow](.github/workflows/ci.yml) ties them together.
- [Presentation](Presentation) contains the team's presentation and visual assets.

## Run locally

Use Git, Node.js 22 (the version used in CI) and npm. The shell tests and optional demo seed also require Bash, curl and jq. From a terminal:

```bash
git clone https://github.com/MartiGorila/Software-Project-G10.git
cd Software-Project-G10
(cd backend && npm ci)
(cd Project && npm ci)
cp backend/.env.example backend/.env
```

**Database prerequisite.** Use a development Supabase project provisioned with the application's tables. The schema export is a reference snapshot, and the repository does not contain an empty-database bootstrap. For a fresh environment, obtain the baseline setup from the maintainers. On an existing development baseline, check whether the [friend-request and visibility migration](backend/migrations/friend_requests_visibility.sql) has been applied. Configure a publicly readable bucket named `avatars` for profile images.

Edit `backend/.env` on your machine. The example below shows the four variable names and illustrative values. Use your development project's URL and server-only service key, and generate a private signing secret.

```dotenv
SUPABASE_URL=https://your-project-ref.supabase.co
SUPABASE_SERVICE_KEY=replace-with-your-development-service-key
JWT_SECRET=replace-with-a-locally-generated-signing-secret
PORT=3000
```

From the repository root, run `bash start.sh` on macOS/Linux, or `.\start.ps1` from PowerShell on Windows. Alternatively, run `npm run dev` in `backend/` and in `Project/` in separate terminals. Open [the local app](http://localhost:5173). The frontend calls port 3000 and the API allows the frontend origin on port 5173. Check server readiness with `curl -fsS http://localhost:3000/health`; the expected body is `{"ok":true}`.

For a populated demo, run `bash backend/scripts/seed_demo_data.sh` from the root with the API running against a disposable development database. The script creates demo users and social and event data through the API.

## Testing

From the repository root, run the build checks:

```bash
(cd backend && npx tsc --project tsconfig.json --noEmit)
(cd Project && npm run build)
```

With the API pointed at a disposable test database and listening on port 3000:

```bash
bash backend/tests/run_all.sh
(cd Project && npx playwright install && npm test)
```

The API suite creates test records and checks authentication, events, plans, friendships, avatars, tags, suggestions and visibility. Playwright exercises the UI on Chromium, Firefox and WebKit. Its configuration starts or reuses the local servers. On Linux CI, the workflow installs browser system dependencies with `npx playwright install --with-deps`.

GitHub Actions runs on pushes and pull requests. It type-checks the backend, builds the frontend, starts the API with repository secrets, waits for its health endpoint, runs both suites and uploads the Playwright HTML report. [Workflow](.github/workflows/ci.yml)

## Team and attribution

Rove was developed collaboratively by Software Project Group 10. The [project board](https://github.com/users/MartiGorila/projects/1), [pull requests](https://github.com/MartiGorila/Software-Project-G10/pulls?q=is%3Apr) and [contributor history](https://github.com/MartiGorila/Software-Project-G10/graphs/contributors) record responsibilities across product design, implementation, testing and presentation. AI coding assistants were used during development. Map data is credited to [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and map tiles to [CARTO](https://carto.com/attributions).
