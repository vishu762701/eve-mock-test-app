# EVE MOCK TEST APP — SOURCE OF TRUTH

> Purpose: stable map of the project (identity, architecture, invariants).
> It contains NO transient status. Never write commit hashes, test counts, or "verified on <date>" here.

## 0. How to use this file
This is the stable product/architecture map. Workflow, scope, authority, evidence and cleanup are defined once in ENGINEERING_STANDARD.md. Inspect live implementation/configuration for current state; report discrepancies rather than silently treating the map as proof. EVE is an exam-preparation product with a planned paid offering; payment activation requires explicit authorization.

## 1. Repository identity
- Remote origin: `git@github.com:vishu762701/eve-mock-test-app.git`
- Canonical branch: `main` (Git workflow is in ENGINEERING_STANDARD.md).
- GitHub Actions workflow: "Build Eve APK".
- Local Termux path (only when working inside Termux): `/data/data/com.termux/files/home/eve-mock-test-app`. This is the single authoritative local copy.

### Termux workspace warning (only applies when working inside Termux home)
| Directory | What it is | Rule |
| :--- | :--- | :--- |
| `~/eve-mock-test-app` | Canonical repository | Do all work here |
| `~/Eve` | Stale clone (old phase) | Do not use |
| `~/EvePlayer`, `~/EveBuild`, `~/EvePlayer_backup_before_v4` | A different product (EvePlayer media player) | Do not touch |
| `~/eve_new`, `~/evefix` | Untracked temp directories | Do not use |

## 2. Architecture and module boundaries

### A. Native Android client (`app/`)
- EVE host/orchestration technology: Kotlin, AndroidX, ViewBinding, MVVM. Existing Kotlin/XML and source-derived adapters describe current implementation, not Telegram acceptance. Existing Telegram-derived components are documented as current implementation, not a mandatory design for future EVE screens. For explicitly scoped source reuse, see docs/telegram-integration-process.md.
- Test engine: `TestActivity.kt`, `CircularTimerView.kt`, `QuestionAdapter.kt` (scrollable question/options content, 2x2 action button grid, question palette, server-evaluated submissions).
- Result and analytics: `ResultActivity.kt`, `ResultDetailActivity.kt` (single-screen summary cards, Statistics, Performance, Analytics, Review tab with isolated scroll, Leaderboard).
- Home and discovery: `MainActivity.kt`, `HomeAppearance.kt` (themed Home canvas, exam discovery/search, category filtering, rotating content banner and drawer navigation; obsolete streak pill and bottom tabs were removed).
- Theme and transitions: `ThemeSwitchAnimator.kt`, `SystemBarHelper.kt`, `ThemeManager.kt` (Telegram-style circular reveal Day/Night animation, status/nav bar icon sync).
- EVE UI Studio was previously retired; that is historical state, NOT a ban on the owner adding or redesigning a studio again. Keep database migrations and production data until safe migration is established.
- Admin Typography Studio editor and draft/publish/write routes were retired, but the owner may safely redesign or restore them. Runtime `TypographyRepository`, fallback fonts and public published config GET may serve installed clients; investigate compatibility before altering. Retain the D1 migration and production records.
- Admin Activity privileged views and data loads must be initialized **after** fresh `AdminAccessGate` authorization. Backend authorization is independently required for mutations.
- Notification inbox merges local reminders/FCM and server broadcasts without discarding either; only the inbox acknowledges unread, never Home.
- Profile: current `ProfileActivity`, `ProfilePullScrollView` and `ProfileHeaderExpansion` contain an EVE-adapted implementation; it is not source-exact. `docs/telegram-profile-fidelity.json` is the acceptance contract and its current targets remain OPEN until the evidence gate passes. User-visible identity uses the editable server username; immutable Firebase/D1 IDs and legacy API fields remain internal compatibility contracts. The registered `eve-mock-test://username/<username>` route opens a username-only card, never authentication or a private profile lookup. Profile/presence requests carry local `ProfileRequestOwner` metadata to bind queued work to their initiating account. `ConfirmedProfileStore` retains only the active identity’s confirmed data and position in process memory, coalesces revalidation/presence reads and clears on account changes. The profile overflow uses the source-derived ActionBar popup renderer with EVE destinations. Category and Daily Practice Reminder share one source-derived section surface.
- Maintenance enforcement is scoped to Home startup/resume/retry, with fresh Worker authorization for admin bypass; active exams and other activities are not server-wide blocked. Admin maintenance writes are partial, and success requires server readback. Unavailable configuration is not a confirmed maintenance-off state.

### B. Cloudflare Worker backend (`backend/`)
- Technology: TypeScript, Hono, Cloudflare Workers.
- API base URL: `https://eve-backend.anyqueairdrop.workers.dev/`
- Database: Cloudflare D1 (incremental migrations in `backend/migrations/`).
- Media storage: Supabase Storage (banner images, exam question media).
- Authentication: Firebase Auth ID token verification via `/api/auth/me`.
- Answer integrity: `hideAnswers` uses the server-verified admin principal, never a client version header. Question-bank reads additionally require fresh `manage_questions` permission to disclose answer keys. Score evaluation, negative marking, attempt deduplication (`clientAttemptId`) and rank calculation happen on the server (`POST /api/attempts/submit`). Administrative endpoints independently enforce authenticated server permissions.
- Exam metadata saves own name, time, category and cutoff settings, verify authenticated API readback, and omit unedited hidden settings. Cutoffs use `exams.cutoffs_json` through the existing exam GET/PUT routes. They feed the existing result presentation without changing server score evaluation. Migration/deployment remains separately controlled.

### C. Firebase and security rules (`firestore.rules`, `functions/`)
- `firestore.rules` enforces admin write authorization through `isAdmin()`.
- Admin authority comes from Worker-verified Firebase identity and D1 `admins` membership. Android has no email allowlist or offline grant. Existing owner protection is server-side and still requires D1 membership; migration 0027 stages existing owner membership. Optional Firebase privileged callables verify identity/rights through the Worker. Legacy Firestore rules remain a separate compatibility surface, never an Android admin authority. Do not copy admin emails into docs.
- Lockfile rule: `functions/package-lock.json` is untracked and ignored. Never stage, commit, overwrite or delete it.

### D. Telegram screen-port boundary and current acceptance

- Existing source-reuse acceptance records describe specific legacy targets; EVE owns product state, authentication, APIs, permissions, persistence, scoring and navigation. See docs/telegram-integration-process.md for evidence and scoped provenance.
- An adapted implementation must not be reported as source-exact. A source import alone does not establish acceptance.
- `docs/port-manifest.json` is the source provenance ledger. `docs/telegram-profile-fidelity.json` is the screenshot/motion/device acceptance contract. Historical reports and green builds do not override these files.
- Current profile/QR status must be described from the current acceptance manifest, not historical DONE labels.

## 3. Safety and functional invariants
- Server authority, data integrity and admin verification are documented in section 2. Preserve the security invariants in ENGINEERING_STANDARD.md.
- Existing UI tokens and tests describe the current implementation, not an immutable design. EVE remains independently branded and may evolve through authorized changes.

## 4. Verification (run for the layer you changed; both if the change spans both)
- `Build Eve APK`: normal main pushes run compile-only FAST (`:app:assembleDebug`). Owner-triggered FULL is separate; consult the actual workflow for coverage, device checks, and gated APK publication.
- Android: `./gradlew testDebugUnitTest` and `./gradlew assembleDebug`.
- Backend (inside `backend/`): `npm test` and `npm run build`.
- Run `git diff --check` when working in a checkout, targeted backend/API tests on server changes, and exact-SHA GitHub Actions after each pushed batch. Production Worker/D1 deployment stays explicitly manual-only.
- Report exact commands and results. Do not copy results into this file.

## 5. Keeping this file accurate
- Update this file only when architecture, module boundaries, or invariants change as part of the task.
- Never add transient status (commit hashes, test counts, dates, "currently working on").
