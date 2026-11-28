# CivicVote – Tamper-Resistant Digital Election & Vote Auditing System (Frontend)

React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui-style components · Lucide · React Router · Axios · Recharts

The app talks **only to the Spring Cloud API Gateway** (default `:8080`). It never calls Auth, Election, Voting or Result services directly.

## Quick start
```bash
npm install
cp .env.example .env     # set VITE_API_BASE_URL to your gateway
npm run dev              # http://localhost:5173
npm run build            # type-check + production build into dist/
```

## Environment
| Variable | Purpose |
|---|---|
| `VITE_API_BASE_URL` | Public URL of the API Gateway (e.g. `http://localhost:8080`) |

No credentials or secrets live in the frontend. Anything prefixed `VITE_` is public in the browser bundle.

## Backend contract (edit `src/lib/services.ts` to match your controllers)
| Action | Endpoint |
|---|---|
| Register / Login | `POST /api/auth/register`, `POST /api/auth/login` → `{ token, user? }` |
| Elections | `GET/POST /api/elections`, `PUT/DELETE /api/elections/{id}` |
| Candidates | `GET/POST /api/elections/{id}/candidates`, `PUT/DELETE /api/elections/{id}/candidates/{cid}` |
| Vote | `POST /api/votes` body `{ electionId, candidateId }` |
| Voted? | `GET /api/votes/status/{electionId}` → `{ voted: boolean }` |
| Results | `GET /api/results/{electionId}` → `{ totalVotes, results: [{ candidateId, candidateName, votes }] }` |
| Audit logs | `GET /api/audit-logs` → `[{ id, action, actor, electionId, timestamp, detail }]` |
| Voter count (optional) | `GET /api/admin/stats` → `{ totalVoters }` |

The mappers tolerate common alternative field names (`name/title`, `startTime/startDate`, `count/votes`, and so on). The role is read from the JWT (`role`, `roles[0]` or `authorities[0]`; `ADMIN` or `ROLE_ADMIN` gives admin access).

## Security notes
- **Duplicate voting** is enforced by the Voting Service. The UI shows the server's rejection (HTTP 409) and hides the vote form when `/votes/status` says the user voted.
- **Voter identity vs. ballot**: the vote request carries only `electionId` and `candidateId`. The voter comes from the JWT on the server, which should store eligibility and anonymous ballots in separate tables.
- Role checks in the UI are for navigation only. The gateway and services must enforce roles.
- The JWT is kept in `localStorage`. For stricter setups, switch to httpOnly cookies on the backend.
- **No fake data**: the app shows only what the API returns. Failures show an error with a retry button.
- Configure CORS on the gateway to allow your frontend origin.

## Deploy to GitHub and Vercel
```bash
git init && git add . && git commit -m "CivicVote frontend"
git branch -M main
git remote add origin https://github.com/<you>/civicvote-frontend.git
git push -u origin main
```
1. In Vercel choose **Add New → Project** and import the repository.
2. Framework preset: **Vite** (build `npm run build`, output `dist`).
3. Add environment variable `VITE_API_BASE_URL` set to your **HTTPS** gateway URL.
4. Deploy. `vercel.json` rewrites all routes to `index.html` so React Router deep links work.
5. Add the Vercel domain to the gateway's allowed CORS origins.

Your Spring Boot services must be hosted somewhere publicly reachable over HTTPS. `localhost:8080` only works for local development.

## Structure
```
src/
  lib/         api.ts (Axios + JWT), auth.tsx, services.ts, hooks.ts, toast.tsx, utils.ts
  components/  ui.tsx (Button, Card, Modal, …), Shell.tsx (sidebar + route guards)
  pages/       Landing, AuthPages, AdminDashboard, Elections, Candidates,
               VoterDashboard, VotePage, Results, Audit, Profile
```
# Civic-Vote
