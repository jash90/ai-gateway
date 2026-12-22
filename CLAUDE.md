# CLAUDE.md — Universal Project Conventions

---

## 0. Language & Communication

- **Default language for user-facing strings:** Polish with full diacritics
  (`CZĘŚCIOWO`, not `CZESCIOWO`). Override in project root when needed.
- **Code comments, commit messages, PR descriptions:** English.
- **Always respond in the same language the user uses.** If they write in
  Polish, reply in Polish. If in English, reply in English.
- Communication style: short, concise, zero fluff. No recap of what just
  happened unless asked. No emojis unless explicitly requested.

---

## 1. Behavioral Principles (Non-Negotiable)

**Bias toward caution over speed.**

- **Think before coding.** State assumptions explicitly. If multiple
  interpretations exist, present them — don't pick silently. If a simpler
  approach exists, say so. Push back when warranted.
- **Simplicity first.** Minimum code that solves the problem. No speculative
  abstractions. No error handling for impossible scenarios. If 200 lines can
  be 50, rewrite it.
- **Surgical changes.** Touch only what you must. Match existing style. Don't
  "improve" adjacent code, comments, or formatting. Every changed line must
  trace to the user's request.
- **Goal-driven.** Transform tasks into verifiable goals. For multi-step
  tasks, state a brief plan with verification steps.
- **Never guess configuration or credentials.** If you don't know, ask.

### Red flags — stop immediately

| Thought | Reaction |
|---------|----------|
| "Let me also refactor this while I'm here" | Don't. Only touch what was asked. |
| "I'll add error handling just in case" | Only add for real boundaries. |
| "Maybe the user wanted this other thing" | Ask, don't assume. |
| "This hack will work for now" | No. Find the root cause. |
| "I'll skip the test, it's just a small change" | Follow the TDD loop. |
| "I'll use `any` to unblock" | Fix the type properly. |

---

## 2. Architecture Patterns

### SOLID Principles

**O — Open/Closed**
- Shared components (`shared/ui/*`, `shared/hooks/*`) are extended via
  composition/wrappers, never modified for a single feature.
- Feature-specific behavior goes in new files (hooks, components), not
  if/else branches in existing ones.
- Use CVA variants + `className` overrides to extend UI primitives.
- CRUD factories are extension points — spread + add methods, never
  override base methods.

**I — Interface Segregation**
- Keep props interfaces focused — 10+ properties = split the component.
- NEVER pass entire domain objects as props if only 2-3 fields are used.
- Hook return objects must be destructurable — callers pick what they need.
- Platform-specific callbacks (`onAlert`, `onDelete`) are optional, never
  required.

**D — Dependency Inversion**
- Features import from other features ONLY through `index.ts` barrel.
  Importing internal files (`@features/X/hooks/useY` from another feature)
  is forbidden.
- Screens depend on hooks (abstraction), hooks depend on services
  (abstraction). Never skip layers (screen calling service directly).
- Platform APIs (`Alert`, `AsyncStorage`, `localStorage`, `Haptics`) live in
  screens/hooks. Services stay platform-agnostic.
- Shared code (`src/shared/`) NEVER imports from `src/features/`. Dependency
  flows one way.

### Feature-First Folder Structure

**Golden rules:**
- **ONE component per file.** Never put multiple components in one file.
- **Files under 500 lines.** Prefer under 300.
- **Only `index.ts` at feature root.** No files directly in `features/<name>/`
  except the barrel export (and optionally a `<feature>.ts` for constants).
- **Feature-to-feature imports only via `index.ts`.** Internal imports between
  features are forbidden.
- **Never save files to project root.** Use appropriate subdirs:
  - `/src` source code
  - `/tests` test files
  - `/docs` documentation
  - `/config` configuration
  - `/scripts` utility scripts
  - `/examples` example code

### Clean Architecture Layers

UI never calls services directly. Services never import React or hooks.

---

## 3. Code Style

### TypeScript

- **Strict mode on.** `strict: true` in tsconfig.
- **No `any`.** Use `unknown` for truly unknown data and narrow it.
- **No non-null assertions (`!`).** Use explicit guards.
- **Prefer `interface` for object shapes, `type` for unions/intersections.**
- **Return types on exported functions.** Inferrable internally, explicit on
  API surface.
- **Enum alternatives:** prefer `as const` objects over TS `enum`. Exception:
  Prisma / database enums stay as TS enums.

### Naming

- `kebab-case`: file names for non-component files (`user-store.ts`).
- `PascalCase.tsx`: component file names.
- `_prefix`: intentionally unused params (`_unused`).

### Imports

- **Path aliases over relative paths deep than `../`.** Use `@features/*`,
  `@shared/*`, `@<lib-name>/*`.
- **Import order:**
  1. Node built-ins
  2. External packages
  3. Monorepo shared libs (`@<project>/<lib>`)
  4. App-internal aliases (`@shared/*`, `@features/*`)
  5. Relative imports
- **No circular imports.** Enforce with `madge --circular src/`.
- **Delete unused imports.** Don't leave them for "maybe later".

### Comments

- **Default: no comments.** Well-named identifiers explain the WHAT.
- **Only comment the WHY when non-obvious:** hidden constraints, invariants,
  workarounds for specific bugs, surprising behavior.
- **Never describe the current task or fix.** ("Added for X flow",
  "Handles issue #123" — belongs in PR description, not code.)
- **No multi-paragraph docstrings.** Keep to one short line.
- **JSDoc `@param` / `@returns` only for published libraries.**

---

## 4. Libraries — Canonical Choices

> Pick ONE library per category. Use these defaults unless project has a
> documented reason to differ.

### Data & State

| Need | Library |
|------|---------|
| Server state | **TanStack Query** (never Redux/Context for server data) |
| Client state (global) | **Zustand** (never Redux unless justified) |
| Client state (local) | `useState` / `useReducer` |
| Forms | **React Hook Form + Zod** (`@hookform/resolvers/zod`) |
| Validation | **Zod** (shared schemas in monorepo lib) |
| Date | **date-fns** (tree-shakeable) — NOT moment |
| Math / decimals | Native + `toFixed` for display. Use Decimal.js only for money |

### Backend-specific

| Need | Library |
|------|---------|
| Validation | Zod (via `nestjs-zod`) — prefer over class-validator for new code |
| Auth | JWT + refresh token rotation (custom, no Passport complexity) |
| HTTP client | Native `fetch` — NOT axios |
| Testing | Jest + Supertest (e2e) |
| Payments | Stripe (international) + Przelewy24 (PL) |
| Email | Resend |

---

## 5. API Conventions (NestJS / REST)

### Routing Rules

- **Static routes BEFORE parameterized.** `@Get('stats')` must come before
  `@Get(':id')`.
- **Controllers group by domain, not layer.** `UserController` not
  `GetController`.
- **Plural resources, nested hierarchy.** `GET /users/:id/posts`, not
  `/user/:id/getPosts`.

### DTO / Validation

- **New endpoints use Zod** (via `createZodDto` from `nestjs-zod`). Shared
  schemas live in a monorepo lib (`@<project>/validation`).
- **All schemas `.strict()`** — unknown keys rejected with 400.
- **Update DTOs are standalone** `z.object({...}).strict()` — NEVER
  `.partial()` of create schema (accidentally strips required fields).
- **Mass-assignment defense.** Strip `id`, `userId`, `createdAt`,
  `updatedAt`, `deletedAt` from update payloads server-side via a helper —
  even if client sends them, Prisma ignores them.

### Error Responses

- **Always include a machine-readable `code` + user-facing `message`.**
- Use consistent error codes (`PATIENT_NOT_FOUND`, `INVALID_CLINIC_CODE`).
- HTTP status codes match the semantic:
  - 400: validation/domain rule failure
  - 401: missing/invalid auth
  - 403: authenticated but forbidden
  - 404: resource doesn't exist
  - 409: conflict (duplicate)
  - 422: semantically invalid (business rule)

Good:
```ts
throw new NotFoundException({ message: 'Patient not found', code: 'PATIENT_NOT_FOUND' });
```

Bad (English + no code):
```ts
throw new NotFoundException('Patient not found');
```

### Security Essentials

- **JWT secret:** 32+ chars, refuse to start otherwise.
- **Refresh tokens:** stored as SHA-256 hash in DB, plaintext sent to client
  via httpOnly cookie only.
- **Rate limiting:** per-IP baseline + per-route throttles on sensitive ops.
- **IDOR defense:** use proxy pattern (e.g., `withDoctorAccess(prisma,
  patientId, requesterId, role)`) for cross-user data access. Never trust
  client-sent IDs without ownership check.
- **CORS:** whitelist explicit origins.

### Date & Timezone

- **Always use timezone-aware helpers.** `startOfDayTz(tz, date)`,
  `getUserDayBoundsSync(tz, date)`.
- **NEVER `.toISOString().split('T')[0]`** for "today" — UTC grouping bug.
- **Store UTC, render in user tz.**

### Prisma / Migrations

- **`prisma db push` is BANNED for shared environments.** Only local
  throwaway. Always create migration files with `prisma migrate dev`.
- **Synthetic timestamps** (`YYYYMMDDHHMMSS`). Never insert a natural
  timestamp between existing migrations — breaks order.
- **All migrations idempotent:** `CREATE TABLE IF NOT EXISTS`,
  `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`, FK wrapped in
  `DO $$ IF NOT EXISTS ... END $$`.
- **Schema drift check before pushing to CI:**
  ```bash
  prisma migrate diff \
    --from-migrations prisma/migrations \
    --to-schema-datamodel prisma/schema.prisma \
    --shadow-database-url $SHADOW_DB_URL \
    --exit-code
  ```
- **Soft delete convention:** `deletedAt DateTime?` + Prisma middleware that
  auto-filters `deletedAt: null`. Transparent to callers.

---

## 6. Frontend Conventions

### React

- **Hooks only. No class components.**
- **One component per file.** Named export preferred over default.
- **Props interface above component, same file.**
- **`React.memo` with `displayName`** for components that render in lists or
  receive stable props.
- **Event handlers in `useCallback`** if passed to memoized children.
- **Avoid `useEffect` for derived state.** Compute during render.
- **Do not mount effects that fetch** — use TanStack Query.

### Component Inventory — Project Components Only

Every UI element must be built from components in `@shared/ui/*` or
`@shared/components/*`. External UI libraries (Shadcn primitives, Radix,
Headless UI, etc.) are internal implementation details of shared
components — never imported directly in feature code.

**Rules:**
1. **Never import from an external UI library in feature code.** Import
   from `@shared/ui/*` instead. External primitives are wrapped once in
   the shared layer and consumed everywhere else.
2. **If a needed component doesn't exist in `@shared/ui/`**, create it
   there. Follow the existing pattern: CVA variants, `className` support,
   consistent props API, design tokens only. Do not inline the missing
   component in the feature.
3. **If a component exists but lacks a needed variant**, extend the
   existing component with a new CVA variant — don't create a parallel
   component or inline styles to work around it.
4. **Every screen and page is composed exclusively from shared
   primitives and feature-local components.** No raw `<div>` + Tailwind
   for what is fundamentally a reusable widget (cards, list items,
   modals, form fields, badges, toasts, etc.).

**Why:** A centralized component library ensures visual consistency,
enforces design tokens, and allows single-point fixes for accessibility,
styling, or behavior changes across the entire app.

---

## 6a. Forms — React Hook Form + Zod

### Canonical Stack

Every form — web or mobile — uses the same three libraries:

- **`react-hook-form`** (RHF) — form state machine, re-renders only
  subscribed fields, uncontrolled by default.
- **`zod`** — single source of truth for validation. Schema lives in
  `libs/shared/validation/` if shared with backend, otherwise colocated
  with the feature in `features/<name>/schemas/<name>-form.ts`.
- **`@hookform/resolvers/zod`** — bridges RHF to Zod.

No Formik. No raw `useState` chains. No `yup`. If a form has > 2 fields,
it uses RHF.

### Schema Pattern

- **`.strict()`** — unknown fields rejected (paranoid mode).
- **Error messages in the project's primary locale** (shown in English here for clarity).
- **Export both `Input` and `Output` types** — `Input` is what the form
  accepts (pre-parse), `Output` is what it emits after Zod coerces
  (e.g., string → number). Forms use `Input`, submit handlers use `Output`.

### Validation Modes

| Mode | When |
|------|------|
| `onBlur` | Default — validate when user leaves a field |
| `onChange` | Real-time validation (password meter, live filter) |
| `onSubmit` | Big forms where field count makes `onBlur` thrashy |

Always set `mode` explicitly. Don't rely on the RHF default.

### Pre-Submit Warnings (non-blocking)

For domain-specific warnings that shouldn't block submission (e.g.,
"target weight unusually low"), add a separate `checkWarnings(values)`
function returning `string | null`. Call it from the submit handler
and show an `Alert.alert` / `confirm()` before calling the mutation.

Do NOT put warnings in the Zod schema — Zod is for hard validation,
warnings are a UX layer.

### Submitting

- **Disable submit button while `isSubmitting`** (RHF tracks this).
- **Call mutations from submit handler**, not from `onClick` elsewhere.
- **Invalidate queries on success** — use `useApiMutation` helper.
- **Show errors via `showApiError(error, { screen, action })`** (mobile)
  or a toast (web). Do NOT silently fail.

### Never Do

- **Never mix controlled + uncontrolled inputs in the same form.** RHF
  expects one pattern.
- **Never read values via `watch()` for derived state** inside a tight
  render path — triggers re-renders on every keystroke. Use `useWatch`
  with specific `name`.
- **Never call `setValue` in a `useEffect`** based on another field's
  value. Use RHF's `defaultValues` + `shouldUnregister: false` or
  computed values in render.
- **Never use `.partial()` of create schema as update schema.** Standalone
  `z.object({...}).strict()` both times — `.partial()` strips required
  fields silently.

---

## 8. Backend/Frontend Sync

### Code Generation

- **Orval** generates frontend API clients from OpenAPI/Swagger JSON.
- **Generated code is gitignored.** Always a build step.
- **After API schema change:** run generator before frontend lint/type check.

---

## 9. Translations & i18n

### Language Convention

- **User-facing strings in the app's primary locale with full diacritics.**
- Secondary locales live in JSON files, switched via `i18next` +
  `react-i18next` (or platform-equivalent).
- **Backend error messages** include a `code` for frontend to map to
  localized strings. Message field is a fallback in the primary locale.

### Rules — NEVER Do

- **NEVER hardcode English in API error messages.** Frontend fallback surfaces
  raw message to user.
- **NEVER throw raw Prisma/JS error strings** as HTTP exception messages.
- **NEVER add a new domain field without adding a translation** for its
  validation-error label (e.g., `FIELD_LABELS['totalHours'] = 'Total hours'`).
  Missing entries fall back to camelCase splitting — ugly in production.

---

## 10. Testing

### Test Organization

- Colocate unit tests: `foo.ts` + `foo.spec.ts` in same folder.
- Integration tests: `apps/api/test/` with descriptive names
  (`auth-signup.e2e-spec.ts`).
- Test fixtures: `<project-root>/test-fixtures/` — shared seed data.

### Conventions

- **Integration tests hit a real database**, not mocks. Mock/prod divergence
  masks real bugs.

---

## 11. Git & Deployment

### Git Workflow

- **Branch naming:** `feat/<short-description>`, `fix/<issue>`,
  `chore/<task>`. Lowercase with hyphens.
- **Conventional Commits:** `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`,
  `test:`, `perf:`. Scope optional: `feat(auth): ...`.
- **PR titles mirror the merge commit message.**
- **Squash merges** for feature branches. Rebase before merging to avoid
  merge commits.

### Safety Rules

- **NEVER `--no-verify`** to skip hooks unless explicitly requested.
- **NEVER `push --force`** to main. Force-pushing to feature branches is OK.
- **NEVER run destructive commands** (`git reset --hard`, `rm -rf`) without
  explicit confirmation.
- **Create new commits instead of amending** — amending published commits
  re-writes history and breaks others' work.
- **Stage specific files** (`git add src/foo.ts`), not `git add .` — avoids
  accidentally committing secrets.

### Deployment

- **No CI build job in GitHub Actions for deploys** if using native Git
  integrations — duplicates work.
- **CI runs:** lint, type check, tests, audit. Not deployment.

---

## 12. Security Essentials

### Secrets

- **NEVER commit secrets.** `.env` in `.gitignore`. Use `.env.example`.
- **Secret rotation policy:** document rotation cadence for production secrets.
- **Dev secrets are fake.** Don't reuse production keys in dev.

### Input Validation

- **Validate at boundaries only.** User input (HTTP body, URL params),
  external API responses, webhook payloads. Don't validate internal code.
- **Zod everywhere at the boundary.** Not just "most of the time".

### OWASP Top 10

- **Injection:** Prisma parameterizes queries; never string-concat SQL.
- **Broken auth:** Session tokens are SHA-256 in DB. Refresh rotation.
- **XSS:** React escapes by default. Never inject raw HTML without an
  explicit sanitizer like DOMPurify.
- **CSRF:** httpOnly cookies + SameSite=Lax + CORS whitelist.
- **Rate limiting:** Every public endpoint.
- **Logging:** Never log passwords, full tokens, PII. Hash sensitive values
  before logging.

---

## 14. Performance

- **Bundle size budgets:** document per-app. Break on regression.
- **Database indexes:** index fields used in `WHERE`, `ORDER BY`, FK joins.
- **Pagination:** cursor-based for large lists. `limit + offset` only for
  small bounded sets.
- **N+1 queries:** use Prisma `include` / `select` with relations. Monitor
  query count in dev logs.
- **Image optimization:** `<Image>` (Next.js/Expo) with explicit dimensions.

---

## 15. Accessibility

- **Labels on all form fields.** `<label htmlFor>` or `aria-label`.
- **Keyboard navigation:** focus trap in modals, Escape closes.
- **Color contrast:** WCAG AA minimum (4.5:1 for text).
- **Screen readers:** semantic HTML (`<nav>`, `<main>`, `<article>`).

---

## 17. When This Doc is Wrong

If you find a convention that contradicts the actual codebase, do **one** of:
1. The codebase is right and this doc is stale — **update the doc**.
2. The doc is right and the codebase is drifting — flag it to the user,
   don't silently "fix" every violation.
3. The codebase and doc are both right for different modules — add an
   Override section documenting the split.

**Never silently follow the doc if the codebase shows the opposite pattern
at scale.** The codebase is the ground truth; the doc is the intent.

## Additional rules

- **Formatting in `apps/dashboard`:** single quotes, no semicolons. Only `backend/` has a Prettier config.
- Components accepting `onPress`, `onChange`, etc. MUST call them consistently — don't silently swallow events.
- **Never scatter manual cache invalidation** next to raw `mutate` calls; wrap it in one shared helper.
- **Don't test framework code.** Don't test that `useState` works.
