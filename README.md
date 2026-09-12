
# Exam App

An authenticated exam and diploma management application built with Next.js. The product has separate admin and user workspaces for managing learning content, taking exams, and reviewing platform activity.

![Exam App preview](https://github.com/user-attachments/assets/926b9aa2-a676-4cde-8ff5-12b54b3946e0)

## What it includes

- Credential-based authentication with registration, email verification, and password recovery.
- Role-aware dashboards for `ADMIN` and regular users.
- Diploma and exam CRUD workflows, including question management and bulk question flows.
- User exam delivery, timed interactions, submission, and result analytics.
- Profile, email, password, and account management.
- Paginated lists, server-side filtering, sorting, infinite scrolling, and loading skeletons.
- Admin audit logs with search, filtering, detail views, and deletion actions.

## Stack

| Area | Technology |
| --- | --- |
| Application | Next.js 16 App Router, React 19, TypeScript |
| Styling | Tailwind CSS 4, shadcn/ui, Radix UI |
| Data fetching | TanStack Query, Axios, native `fetch` |
| Forms and validation | React Hook Form, Zod, `@hookform/resolvers` |
| Authentication | NextAuth.js 4 with a credentials provider |
| Icons | Lucide React |

## Getting started

### Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- Access to the backend API used by the application

### Install and configure

```bash
npm install
```

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_API_URL=https://your-api.example.com
NEXTAUTH_SECRET=replace-with-a-long-random-secret
NEXTAUTH_URL=http://localhost:3000
```

`NEXT_PUBLIC_API_URL` is the backend base URL. The frontend appends paths such as `/api/auth/login`, `/api/diplomas`, `/api/exams`, and `/api/admin/audit-logs` to it. `NEXTAUTH_SECRET` is used to sign and decode the session token and must be stable in each deployed environment.

### Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The main authentication routes are `/login`, `/signup`, `/forget-password`, and `/reset-password`.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run lint` | Run ESLint |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |

Run the quality checks before opening a pull request:

```bash
npm run lint
npm run build
```

## Project quality snapshot

**Current assessment: strong MVP and portfolio-ready; not production-ready without a hardening pass.**

### What is already strong

- Clear feature-first organization with a dedicated boundary for auth, admin, user, and account workflows.
- Next.js App Router usage is meaningful: server-rendered screens, server actions, route handlers, parallel dashboard slots, and middleware-based access checks.
- The UI accounts for real application states with pagination, infinite scrolling, loading skeletons, filtering, sorting, and form validation.
- Authentication and backend access are centralized around a NextAuth session and bearer-token forwarding model.
- The production build currently completes successfully.

### Highest-priority improvements

1. Add unit and integration tests for authentication, role access, exam timers, submissions, mutations, and API error states. There is currently no test runner or test suite in the repository.
2. Make `zod` a direct dependency because application source files import it directly; do not rely on it arriving transitively through another package.
3. Resolve the existing ESLint error in `src/shared/components/hooks/usetimer-hook.ts` and reduce the current unused-variable and React Hook dependency warnings.
4. Add a CI pipeline that runs lint, type checking, build, and tests on every pull request.
5. Add an explicit API client/error boundary strategy so backend failures, expired sessions, empty data, and malformed responses have consistent user-facing behavior.
6. Review authorization at the backend and route-handler boundaries. Client role selection and middleware redirects improve UX, but they are not a substitute for server-side authorization.
7. Add observability for failed authentication, exam submission errors, and admin actions, while keeping tokens and personal data out of logs.

These changes would move the project from a capable MVP to a more dependable production application. The current architecture is a good foundation; the main gap is verification and operational hardening, not the choice of framework.

## Application architecture

The codebase follows a feature-first structure on top of the Next.js App Router:

```text
src/
├── app/                       # Routes, layouts, route handlers, and parallel slots
│   ├── (auth)/                # Public authentication screens
│   ├── (dashboard)/           # Authenticated shell and role-based slots
│   │   ├── @admin/            # Admin workspace
│   │   └── @user/             # User workspace
│   └── api/                   # Next.js route handlers
├── features/
│   ├── auth/                  # Auth forms, schemas, actions, and hooks
│   ├── dashboard-admin/       # Diplomas, exams, questions, and audit logs
│   ├── dashboard-user/        # Diploma browsing, exams, and submissions
│   └── account-settings/      # Profile and password management
└── shared/                    # UI primitives, providers, types, constants, and utilities
```

### Route model

The authenticated layout loads both dashboard slots and selects the rendered workspace from the session role. The route guard in `src/proxy.ts` redirects unauthenticated users to `/login` and prevents authenticated users from returning to auth screens.

| Surface | Routes |
| --- | --- |
| Auth | `/login`, `/signup`, `/forget-password`, `/reset-password` |
| Shared dashboard | `/`, `/account` |
| Admin | `/add-diploma`, `/exams`, `/logs`, plus diploma, exam, and question detail routes |
| User | Diploma listing and detail routes, exam-taking routes, account settings |
| NextAuth | `/api/auth/[...nextauth]` |

## Data and authentication flow

1. Auth forms validate input with feature-local schemas.
2. NextAuth authenticates credentials against the configured backend API.
3. The backend token is stored in the NextAuth JWT and forwarded as a `Bearer` token for protected requests.
4. Server actions and server-side API functions read the session token from the request before calling the backend.
5. Client screens use TanStack Query hooks for pagination, caching, loading states, and mutations.

Keep backend calls in the owning feature’s `apis/` or action files. Keep reusable request headers, response shapes, pagination defaults, and UI primitives in `src/shared/`.

## Adding a feature

For a new domain area, place its screens, components, hooks, schemas, types, and API actions under `src/features/<feature-name>`. Add the route entry under `src/app`, keep route-specific composition in the route folder, and reuse shared UI primitives instead of coupling a feature to another feature’s screen components.

Before submitting a change:

- Confirm unauthenticated and role-specific access behavior.
- Cover loading, empty, error, and pagination states.
- Validate forms at the boundary with the feature schema.
- Run `npm run lint` and `npm run build`.

## Deployment notes

Deploy the Next.js app with the same `NEXT_PUBLIC_API_URL` and `NEXTAUTH_SECRET` values available at runtime. Configure `NEXTAUTH_URL` to the public application URL, allow the deployed origin in the backend CORS policy, and verify that the backend permits the image host configured in `next.config.ts`.



