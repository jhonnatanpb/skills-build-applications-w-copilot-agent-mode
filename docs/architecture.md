# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Implement React route components in `src/pages` that use the shared API client in `src/api/client.ts`. Render loading, empty, success, and accessible error states for each capability.
- Logic tier decision: Keep Express routes thin and put validation, database queries, and response shaping in explicit service functions under `src/services`.
- Data tier decision: Define Mongoose schemas for users, teams, activities, and workouts in `src/models`; keep required fields and defaults in the schemas. Extend the shared database configuration and idempotent seed script without clearing unrelated records.
- Activity tracking approach: Validate Mongoose ObjectIds, confirm both referenced records exist, reject bad input with 4xx responses, and compute positive points from activity type and minutes.
- Team management approach: Require `name` and `mascot`, default `members` to an empty array, and expose submitted team fields and member IDs through the API.
- Leaderboard approach: Aggregate activity `points` by team, return teams ordered by descending total, and assign a 1-based rank to each entry.
- Workout suggestions approach: Find the user by email, infer a recommendation focus from the user's fitness goal or recent activity, and return matching workouts with a reason that explains the recommendation.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Result: 4 failures and 1 pass.
  - Failure meaning: Mongoose validation and seed behavior are incomplete. The remaining failures identify missing required fields for users, teams, activities, and workouts; the seed test currently passes.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Result: 4 failures.
  - Failure meaning: Activity and team route behavior is not implemented, leaderboard aggregation is missing, and workout suggestions need an explanatory `reason`.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Result: 15 failures.
  - Failure meaning: Presentation pages do not yet consume API responses or consistently show loading, empty, success, and accessible error states.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Result: Passed.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Result: Passed.
- Additional repository validation: `node --test tests/exercise-validation.test.mjs`
  - Result: Failures remain outside the application implementation.
  - Failure meaning: Exercise metadata and workflow content need correction, including a missing step 2 file and README/workflow contracts.
