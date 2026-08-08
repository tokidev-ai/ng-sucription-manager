# Subscription Manager — Task Breakdown

**Companion to:** [PRODUCT_SPEC.md](PRODUCT_SPEC.md)
**Date:** 2026-08-08
**Total:** 46 tasks · ~7.5 working days

Task IDs are stable — reference them in branches (`feat/T-14-login-form`) and commits. `Depends on` is a hard blocker; anything without a dependency in the same phase can be worked in parallel.

**Legend:** ⬜ todo · 🟨 in progress · ✅ done · ⛔ blocked

---

## Phase 0 — Foundation (1 day)

Nothing is user-visible in this phase. Goal: an app that boots, styles, and talks to Firebase.

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-01 | Create the Angular workspace (standalone, routing, SCSS off — plain CSS + Tailwind) | — | 0.5 h | ⬜ |
| T-02 | Install and configure Tailwind (`tailwind.config`, `styles.css` directives, content globs) | T-01 | 0.5 h | ⬜ |
| T-03 | Define design tokens in `tailwind.config`: `primary`, `surface`, `background`, `danger`, `success` + dark variants | T-02 | 1 h | ⬜ |
| T-04 | Create the Firebase project; enable Auth (email/password), Firestore, Storage, Hosting | — | 0.5 h | ⬜ |
| T-05 | Add `environment.ts` / `environment.prod.ts` with the Firebase config; gitignore any secrets | T-04 | 0.5 h | ⬜ |
| T-06 | Wire `@angular/fire` in `app.config.ts`: `provideFirebaseApp`, `provideAuth`, `provideFirestore`, `provideStorage` | T-05 | 1 h | ⬜ |
| T-07 | Enable Firestore offline persistence | T-06 | 0.5 h | ⬜ |
| T-08 | Set up the Firebase emulator suite for local dev (auth, firestore, storage) | T-06 | 1 h | ⬜ |
| T-09 | Create the folder structure from spec §4.2 (`core/`, `features/`, `shared/`) with index barrels | T-01 | 0.5 h | ⬜ |
| T-10 | Build the shared UI primitives: `Button`, `Input`, `Select`, `Card`, `Spinner`, `EmptyState` | T-03 | 3 h | ⬜ |
| T-11 | Build the `Toast` service + component (success / error / info, auto-dismiss) | T-10 | 1.5 h | ⬜ |
| T-12 | Define the models: `UserProfile`, `Service`, `ServiceDraft`, `PaymentMethod` (spec §3.2) | T-09 | 0.5 h | ⬜ |

**Phase 0 done when:** `ng serve` renders a Tailwind-styled shell, the Firebase SDK initializes without console errors, and the emulators start.

---

## Phase 1 — UC-01 Register + UC-02 Login (2 days)

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-13 | `AuthService`: `user` signal, `register()`, `login()`, `logout()`, `sendPasswordReset()`, `authReady` signal | T-06, T-12 | 3 h | ⬜ |
| T-14 | Map Firebase Auth error codes → user-facing messages (one function, covers every case in spec UC-01/UC-02 tables) | T-13 | 1 h | ⬜ |
| T-15 | Set `browserLocalPersistence` and gate the app render on `authReady` (full-screen spinner, no login flash) | T-13 | 1.5 h | ⬜ |
| T-16 | `authGuard` — redirect to `/login?returnUrl=…` | T-13 | 1 h | ⬜ |
| T-17 | `guestGuard` — redirect authenticated users to `/dashboard` | T-13 | 0.5 h | ⬜ |
| T-18 | `app.routes.ts` with lazy-loaded auth + services areas and the `**` fallback (spec §4.3) | T-16, T-17 | 1 h | ⬜ |
| T-19 | Auth layout shell: centered `max-w-md` card, logo, full-width on mobile | T-10 | 1 h | ⬜ |
| T-20 | **Register form** — typed reactive form: displayName, email, password, confirmPassword + validators from spec UC-01 | T-19 | 2.5 h | ⬜ |
| T-21 | Register submit: `createUserWithEmailAndPassword` → set `displayName` → create `users/{uid}` doc → redirect | T-20, T-13 | 2 h | ⬜ |
| T-22 | Register error handling: inline field errors for email-in-use / weak-password / invalid-email; keep form values on failure | T-21, T-14 | 1.5 h | ⬜ |
| T-23 | Lazy profile creation on dashboard load when the Firestore write failed after Auth succeeded | T-21 | 1 h | ⬜ |
| T-24 | **Login form** — typed reactive form: email, password | T-19 | 1.5 h | ⬜ |
| T-25 | Login submit + `returnUrl` redirect | T-24, T-13 | 1.5 h | ⬜ |
| T-26 | Login error handling: single generic "Email or password is incorrect", plus rate-limit and disabled-account messages | T-25, T-14 | 1 h | ⬜ |
| T-27 | **Forgot password** page: email field → `sendPasswordResetEmail` → identical confirmation regardless of whether the email exists | T-19, T-13 | 1.5 h | ⬜ |
| T-28 | Shared form UX: submit disabled while invalid or in-flight, spinner in the button, errors on blur not on keystroke | T-20, T-24 | 1.5 h | ⬜ |
| T-29 | Top bar with user avatar + logout action | T-13 | 1 h | ⬜ |

**Phase 1 done when:** every UC-01 and UC-02 acceptance criterion in the spec passes, the session survives a browser restart, and `/dashboard` is unreachable while logged out.

---

## Phase 2 — UC-03 Create service + list (2 days)

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-30 | `ServiceStore`: real-time subscription to `users/{uid}/services` ordered by `nextPaymentDate` asc, exposed as a signal | T-13, T-12 | 2.5 h | ⬜ |
| T-31 | `ServiceStore.create(draft)` — write the Firestore doc with `billingCycle: 'monthly'`, currency from profile, timestamps | T-30 | 2 h | ⬜ |
| T-32 | **Service form** — the 6 fields: name, url, price, paymentMethod, date, image (spec UC-03 field table) | T-10 | 3 h | ⬜ |
| T-33 | Field validators + URL normalization (prepend `https://` when the scheme is missing) | T-32 | 2 h | ⬜ |
| T-34 | Price input: 2-decimal cap, `> 0`, currency prefix from the user profile | T-32 | 1 h | ⬜ |
| T-35 | Payment method `<select>` with the 6 enum options and readable labels | T-32 | 0.5 h | ⬜ |
| T-36 | Date picker for `nextPaymentDate`; past dates allowed | T-32 | 1 h | ⬜ |
| T-37 | Unsaved-changes guard: "Discard this service?" on cancel | T-32 | 1 h | ⬜ |
| T-38 | **Service card** — logo, name, price, payment-method badge, absolute + relative date, amber ring when due within 3 days | T-10, T-12 | 2.5 h | ⬜ |
| T-39 | **Dashboard** — responsive grid `1 / md:2 / lg:3`, header action on desktop, FAB on mobile | T-30, T-38 | 2 h | ⬜ |
| T-40 | Stats row: monthly total, service count, next payment | T-30 | 1.5 h | ⬜ |
| T-41 | Empty state: illustration + "Add your first service" CTA | T-10, T-39 | 1 h | ⬜ |

**Phase 2 done when:** a user can create a service without an image, it appears in the list without a refresh, and the monthly total updates immediately.

---

## Phase 3 — Image upload (1 day)

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-42 | `StorageService.uploadServiceLogo()` → `users/{uid}/services/{serviceId}/logo.{ext}`, returns URL + path | T-06 | 1.5 h | ⬜ |
| T-43 | Client-side resize/compress to ≤ 1024 px on the long edge before upload | T-42 | 2 h | ⬜ |
| T-44 | Image drop-zone with local preview and a remove button | T-32 | 2 h | ⬜ |
| T-45 | Image validation: ≤ 2 MB, JPG/PNG/WebP/SVG, inline errors that don't block the rest of the form | T-44 | 1 h | ⬜ |
| T-46 | Graceful degradation: upload failure still saves the service, with the toast "Service saved, but the image could not be uploaded." | T-42, T-31 | 1 h | ⬜ |
| T-47 | Letter-tile fallback (first letter, deterministic color from the name) when `imageUrl` is null | T-38 | 1 h | ⬜ |

**Phase 3 done when:** every image path in spec UC-03 works — preview, remove, oversize rejection, upload failure, and no-image fallback.

---

## Phase 4 — Polish (1 day)

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-48 | Responsive pass at 375 / 768 / 1440 px; service form becomes a modal above `lg` | T-39, T-32 | 2 h | ⬜ |
| T-49 | Dark mode: `prefers-color-scheme` default + manual toggle persisted in `localStorage` | T-03 | 2 h | ⬜ |
| T-50 | Accessibility pass: labels, `aria-describedby` on errors, `role="alert"`, focus rings, modal focus trap + `Escape` | T-48 | 2.5 h | ⬜ |
| T-51 | Contrast audit ≥ 4.5:1 in both themes | T-49 | 1 h | ⬜ |
| T-52 | Offline behavior: "pending sync" badge on queued writes | T-07, T-30 | 1.5 h | ⬜ |
| T-53 | Extract all copy into a strings file (English, structured for a later Spanish pass) | — | 1.5 h | ⬜ |

---

## Phase 5 — Security & deploy (0.5 day)

| ID | Task | Depends on | Est. | Status |
|----|------|-----------|------|--------|
| T-54 | Write and deploy `firestore.rules` (spec §4.5) | T-31 | 1 h | ⬜ |
| T-55 | Write and deploy `storage.rules` (spec §4.5) | T-42 | 0.5 h | ⬜ |
| T-56 | Verify cross-user isolation: sign in as user B, confirm A's docs and files are unreachable | T-54, T-55 | 1 h | ⬜ |
| T-57 | Production build + Firebase Hosting deploy with the SPA rewrite to `index.html` | T-01 | 1 h | ⬜ |
| T-58 | Bundle-size check: initial JS < 300 KB gzipped; confirm routes are actually lazy | T-57 | 0.5 h | ⬜ |

---

## Cross-cutting checks (run per phase, not once at the end)

| ID | Check | When |
|----|-------|------|
| X-01 | No `console.log` left in touched code | Every PR |
| X-02 | No `any` types in touched code | Every PR |
| X-03 | Every error flow from the spec's tables is visible in the UI, not just the console | End of each phase |
| X-04 | Keyboard-only walkthrough of the phase's screens | End of each phase |
| X-05 | Works in light and dark mode | End of each phase (from Phase 4 on) |

---

## Critical path

```
T-01 → T-06 → T-13 → T-18 → T-30 → T-31 → T-39 → T-54 → T-57
```

Everything else can slot in around it. The three things most likely to slip:

1. **T-13 `AuthService`** — every guard, route and store depends on its `user` signal. Get the shape right before building on it.
2. **T-30 `ServiceStore`** — the dashboard, stats and creation flow all read from it.
3. **T-43 client-side resize** — the fiddliest task in the plan (canvas, EXIF orientation, SVG bypass). Time-boxed at 2 h; if it overruns, ship uploads unresized and revisit, since T-45 already caps file size at 2 MB.

---

## Suggested order for a solo developer

Phases are already sequential, but within them:

- **Day 1:** T-01 → T-12 (foundation, no feature work — resist starting the login screen early).
- **Day 2:** T-13 → T-19 (all the auth plumbing before any auth UI).
- **Day 3:** T-20 → T-29 (both forms; they share T-28).
- **Day 4:** T-30 → T-37 (store + form, still no image).
- **Day 5:** T-38 → T-41 (make it visible — first day the app feels real).
- **Day 6:** T-42 → T-47 (images).
- **Day 7:** T-48 → T-53 (polish).
- **Day 7.5:** T-54 → T-58 (rules + deploy).
