# Subscription Manager — Product Specification

**Version:** 1.0 (draft)
**Date:** 2026-08-08
**Stack:** Angular · Firebase · Tailwind CSS

---

## 1. Overview

Subscription Manager is a web application that lets a person keep track of every recurring service they pay for — streaming, SaaS tools, gym, hosting, domains — in one place. Each user registers an account, logs in, and records their services with the amount, the payment method and the billing date, so they always know what is being charged and when.

### 1.1 Problem

Recurring charges are spread across bank statements, email receipts and app stores. People lose track of what they pay for, forget to cancel unused services, and get surprised by renewals.

### 1.2 Goals

| # | Goal | Success signal |
|---|------|----------------|
| G1 | A user can see all of their subscriptions in under 5 seconds after login | Dashboard first paint < 2s, list rendered from a single query |
| G2 | Adding a service takes under 30 seconds | Create form has ≤ 6 fields, only 4 required |
| G3 | A user always knows their monthly spend | Monthly total shown on the dashboard, always visible |
| G4 | Data is private per user | No user can read another user's documents (enforced by security rules) |

### 1.3 Non-goals (v1)

- No bank or card integrations (no automatic import of charges).
- No actual payment processing — the app records, it does not charge.
- No shared/family accounts or team workspaces.
- No mobile native app (responsive web only).
- No automatic cancellation of services.

### 1.4 Target user

An individual adult managing personal or freelance subscriptions, comfortable with a browser, using desktop or mobile web.

---

## 2. Scope — Use Cases

The v1 release covers three use cases:

| ID | Use case | Actor | Priority |
|----|----------|-------|----------|
| UC-01 | Register | Visitor | Must |
| UC-02 | Login | Registered user | Must |
| UC-03 | Create service | Authenticated user | Must |

Supporting behavior that falls out of these (list services, logout, session persistence) is described in section 6.

---

### UC-01 — Register

**Actor:** Visitor (not authenticated)
**Goal:** Create an account to start recording subscriptions.
**Precondition:** The visitor has no session; the email is not already registered.
**Postcondition:** A Firebase Auth user exists, a `users/{uid}` document exists, and the visitor is logged in on the dashboard.

**Main flow**

1. Visitor opens `/register`.
2. Visitor fills in **display name**, **email**, **password**, **confirm password**.
3. Visitor submits the form.
4. System validates the fields client-side (see rules below).
5. System calls Firebase Auth `createUserWithEmailAndPassword`.
6. System sets `displayName` on the Auth profile.
7. System creates `users/{uid}` in Firestore with `{ uid, email, displayName, currency: 'USD', createdAt }`.
8. System redirects to `/dashboard` with a success toast.

**Alternate / error flows**

| Case | Behavior |
|------|----------|
| Email already in use (`auth/email-already-in-use`) | Inline error on the email field: "This email is already registered." with a link to Login |
| Weak password (`auth/weak-password`) | Inline error: "Password must be at least 8 characters." |
| Invalid email (`auth/invalid-email`) | Inline error: "Enter a valid email address." |
| Passwords do not match | Form-level validator, submit stays disabled |
| Network / unknown error | Non-blocking toast: "Could not create the account. Try again." Form values are kept |
| Firestore profile write fails after Auth succeeded | User stays logged in; profile document is created lazily on next dashboard load |

**Validation rules**

| Field | Rules |
|-------|-------|
| Display name | Required, 2–50 chars, trimmed |
| Email | Required, valid email format, lowercased before submit |
| Password | Required, min 8 chars, at least one letter and one number |
| Confirm password | Required, must equal password |

**Acceptance criteria**

- [ ] Submit is disabled while the form is invalid or a request is in flight.
- [ ] A spinner replaces the submit label during the request.
- [ ] After success the user lands on `/dashboard` already authenticated (no second login).
- [ ] Reloading `/register` while logged in redirects to `/dashboard`.

---

### UC-02 — Login

**Actor:** Registered user
**Goal:** Access their subscription list.
**Precondition:** An account exists for the email.
**Postcondition:** An authenticated session exists and persists across reloads.

**Main flow**

1. User opens `/login` (or is redirected there from a protected route).
2. User enters **email** and **password**.
3. User submits.
4. System calls Firebase Auth `signInWithEmailAndPassword` with `browserLocalPersistence`.
5. System redirects to the originally requested route, or `/dashboard` by default.

**Alternate / error flows**

| Case | Behavior |
|------|----------|
| Wrong credentials (`auth/invalid-credential`, `auth/wrong-password`, `auth/user-not-found`) | Form-level error: "Email or password is incorrect." — never reveal which one is wrong |
| Too many attempts (`auth/too-many-requests`) | Error: "Too many attempts. Try again in a few minutes." |
| Disabled account (`auth/user-disabled`) | Error: "This account has been disabled." |
| Network error | Toast: "Connection problem. Check your network." |
| User arrived from a protected route | After login, redirect back to that route (stored `returnUrl` query param) |

**Password reset (included in this use case)**

- "Forgot your password?" link on `/login` opens `/forgot-password`.
- User enters their email → `sendPasswordResetEmail`.
- The confirmation message is always the same regardless of whether the email exists: "If that email is registered, we sent a reset link."

**Acceptance criteria**

- [ ] Session survives a page reload and a browser restart.
- [ ] Visiting `/dashboard` without a session redirects to `/login?returnUrl=/dashboard`.
- [ ] Logout clears the session and returns to `/login`.
- [ ] Auth errors are shown in the UI, never only in the console.

---

### UC-03 — Create service

**Actor:** Authenticated user
**Goal:** Record a subscription they pay for.
**Precondition:** The user is authenticated.
**Postcondition:** A document exists in `users/{uid}/services/{serviceId}` and appears in the dashboard list.

**Fields**

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| **Name** | string | Yes | 2–60 chars, trimmed. e.g. "Netflix" |
| **URL** | string | Yes | Valid URL. `https://` is prepended if the user omits the scheme. Max 2048 chars |
| **Price** | number | Yes | > 0, max 2 decimals, max 999,999. Stored as a number with the user's currency |
| **Payment method** | enum | Yes | One of: `credit_card`, `debit_card`, `paypal`, `bank_transfer`, `cash`, `other` |
| **Date** | date | Yes | The next billing date. Must be a valid date; may be in the past (the user may be recording an existing subscription) |
| **Image** | file | No | Logo of the service. JPG/PNG/WebP/SVG, max 2 MB, max 1024×1024 (resized client-side) |

Two fields are set by the system, not the user: **billing cycle** defaults to `monthly` in v1 (the model already supports `weekly`/`quarterly`/`yearly` for a later release), and **currency** is inherited from the user profile.

**Main flow**

1. User clicks "Add service" on the dashboard → `/services/new` (a full page on mobile, a modal on desktop).
2. User fills the form. If an image is selected, a local preview is shown immediately.
3. User submits.
4. System validates client-side.
5. If an image was selected:
   a. Resize/compress client-side to ≤ 1024 px on the long edge.
   b. Upload to Cloud Storage at `users/{uid}/services/{serviceId}/logo.{ext}`.
   c. Get the download URL.
6. System writes the Firestore document with `{ name, url, price, currency, paymentMethod, nextPaymentDate, imageUrl, billingCycle: 'monthly', createdAt, updatedAt }`.
7. System closes the form, shows a toast "Service added", and the new item appears at the top of the list.

**Alternate / error flows**

| Case | Behavior |
|------|----------|
| Image too large (> 2 MB) | Inline error under the file input; the rest of the form stays usable |
| Unsupported image type | Inline error: "Use JPG, PNG, WebP or SVG." |
| Image upload fails | The service is still created without an image; toast: "Service saved, but the image could not be uploaded." |
| Firestore write fails | Nothing is created; error toast; the form keeps its values so the user can retry |
| Offline | Firestore offline persistence queues the write; the item shows a "pending sync" badge until confirmed |
| User cancels with unsaved changes | Confirmation dialog: "Discard this service?" |

**Acceptance criteria**

- [ ] All six fields render with labels, and required ones are marked.
- [ ] Validation messages appear on blur, not on every keystroke.
- [ ] Submit is disabled while invalid or while a request is in flight; the button shows a spinner.
- [ ] The image preview appears before upload and can be removed.
- [ ] A service created without an image renders a fallback: the first letter of the name on a colored tile.
- [ ] After creation the list updates without a manual page refresh.
- [ ] The dashboard monthly total recalculates immediately.

---

## 3. Data Model

### 3.1 Firestore

```
users/{uid}
  uid: string
  email: string
  displayName: string
  currency: string          // ISO 4217, default 'USD'
  createdAt: Timestamp

users/{uid}/services/{serviceId}
  id: string
  name: string
  url: string
  price: number
  currency: string
  paymentMethod: 'credit_card' | 'debit_card' | 'paypal' | 'bank_transfer' | 'cash' | 'other'
  nextPaymentDate: Timestamp
  billingCycle: 'monthly'   // 'weekly' | 'quarterly' | 'yearly' reserved for v2
  imageUrl: string | null
  imagePath: string | null  // Storage path, kept so the file can be deleted with the doc
  createdAt: Timestamp
  updatedAt: Timestamp
```

Services are stored as a **subcollection under the user**, not a top-level collection with a `userId` field. This makes the security rules trivial and keeps every read naturally scoped to one user.

### 3.2 TypeScript interfaces

```ts
export type PaymentMethod =
  | 'credit_card' | 'debit_card' | 'paypal'
  | 'bank_transfer' | 'cash' | 'other';

export interface UserProfile {
  uid: string;
  email: string;
  displayName: string;
  currency: string;
  createdAt: Date;
}

export interface Service {
  id: string;
  name: string;
  url: string;
  price: number;
  currency: string;
  paymentMethod: PaymentMethod;
  nextPaymentDate: Date;
  billingCycle: 'monthly';
  imageUrl: string | null;
  imagePath: string | null;
  createdAt: Date;
  updatedAt: Date;
}

export type ServiceDraft = Omit<
  Service,
  'id' | 'createdAt' | 'updatedAt' | 'imageUrl' | 'imagePath'
> & { imageFile?: File };
```

### 3.3 Cloud Storage layout

```
users/{uid}/services/{serviceId}/logo.{ext}
```

---

## 4. Architecture

### 4.1 Angular

- Angular (latest stable), **standalone components**, no NgModules.
- **Signals** for component and store state; `toSignal` to bridge Firestore observables.
- **Reactive forms** (typed) for register, login and service creation.
- **Lazy-loaded routes** for the two feature areas (auth, services).
- `@angular/fire` for Auth, Firestore and Storage.

### 4.2 Folder structure

```
src/app/
  core/
    guards/            auth.guard.ts, guest.guard.ts
    services/          auth.service.ts, service-store.service.ts, storage.service.ts
    models/            user.model.ts, service.model.ts
  features/
    auth/
      login/           login.component.ts|html
      register/        register.component.ts|html
      forgot-password/
    services/
      dashboard/       dashboard.component.ts|html
      service-form/    service-form.component.ts|html
      service-card/    service-card.component.ts|html
  shared/
    ui/                button, input, select, card, spinner, toast, empty-state
    pipes/             currency-format.pipe.ts, relative-date.pipe.ts
  app.routes.ts
  app.config.ts
```

### 4.3 Routes

| Path | Component | Guard |
|------|-----------|-------|
| `/login` | LoginComponent | `guestGuard` |
| `/register` | RegisterComponent | `guestGuard` |
| `/forgot-password` | ForgotPasswordComponent | `guestGuard` |
| `/dashboard` | DashboardComponent | `authGuard` |
| `/services/new` | ServiceFormComponent | `authGuard` |
| `**` | redirect to `/dashboard` | — |

`authGuard` redirects to `/login?returnUrl=…`. `guestGuard` redirects an already-authenticated user to `/dashboard`.

### 4.4 Firebase

- **Auth:** email/password provider, `browserLocalPersistence`.
- **Firestore:** native mode, offline persistence enabled.
- **Storage:** logos only.
- **Hosting:** Angular build output, SPA rewrite to `index.html`.
- No Cloud Functions in v1.

### 4.5 Security rules

```js
// firestore.rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;

      match /services/{serviceId} {
        allow read, delete: if request.auth != null && request.auth.uid == uid;
        allow create, update: if request.auth != null
          && request.auth.uid == uid
          && request.resource.data.name is string
          && request.resource.data.name.size() >= 2
          && request.resource.data.name.size() <= 60
          && request.resource.data.price is number
          && request.resource.data.price > 0;
      }
    }
  }
}
```

```js
// storage.rules
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{uid}/services/{serviceId}/{fileName} {
      allow read: if request.auth != null && request.auth.uid == uid;
      allow write: if request.auth != null
        && request.auth.uid == uid
        && request.resource.size < 2 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}
```

---

## 5. UI / Design

### 5.1 Tailwind

Tailwind CSS with a small design-token layer in `tailwind.config`. No component library — the handful of primitives in `shared/ui` are built directly with Tailwind classes.

| Token | Value | Use |
|-------|-------|-----|
| `primary` | indigo-600 | Primary buttons, active states, links |
| `surface` | white / slate-900 | Cards |
| `background` | slate-50 / slate-950 | Page background |
| `danger` | red-600 | Errors, destructive actions |
| `success` | emerald-600 | Confirmations |
| Radius | `rounded-xl` (cards), `rounded-lg` (inputs, buttons) | — |
| Spacing | 4 px scale, `p-4` on mobile, `p-6` on desktop | — |

Dark mode via `dark:` variants driven by `prefers-color-scheme`, with a manual toggle stored in `localStorage`.

### 5.2 Screens

**Login / Register** — centered card, max-width `max-w-md`, logo, form, and a link to the other screen. Full-width on mobile.

**Dashboard** — top bar with the app name, user avatar and logout. Below it a summary row with three stats: **monthly total**, **number of services**, **next payment**. Then the service list: a responsive grid (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`) of cards. A floating "Add service" button on mobile; a header button on desktop.

**Service card** — logo (or letter fallback), name, price with currency, payment-method badge, next payment date rendered as both absolute and relative ("in 12 days"). Cards whose date is within 3 days get a subtle amber ring.

**Service form** — the six fields in one column, image drop-zone at the bottom with a preview thumbnail. Sticky footer with Cancel / Save.

**Empty state** — illustration, "No subscriptions yet", and a primary "Add your first service" button.

### 5.3 Responsive breakpoints

| Breakpoint | Layout |
|------------|--------|
| < 640 px | Single column, full-width cards, bottom FAB, form as a full page |
| 640–1024 px | Two-column grid |
| > 1024 px | Three-column grid, form as a centered modal |

### 5.4 Accessibility

- Every input has a `<label>`; errors are linked via `aria-describedby` and announced with `role="alert"`.
- Keyboard-navigable throughout; visible focus rings (`focus-visible:ring-2`).
- Contrast ≥ 4.5:1 for text in both themes.
- The modal traps focus and closes on `Escape`.

---

## 6. Supporting Behavior

Not separate use cases, but required for the three above to work:

- **List services** — the dashboard subscribes to `users/{uid}/services` ordered by `nextPaymentDate` ascending, and updates in real time.
- **Monthly total** — the sum of `price` across all services (all monthly in v1), formatted in the user's currency.
- **Logout** — signs out and routes to `/login`.
- **Session restore** — the app shows a full-screen spinner until Firebase resolves the initial auth state, so protected routes never flash the login screen.

---

## 7. Non-Functional Requirements

| Area | Requirement |
|------|-------------|
| Performance | LCP < 2.5 s on 4G; initial JS bundle < 300 KB gzipped; routes lazy-loaded |
| Availability | Firebase-managed; no custom backend to operate |
| Security | Rules deny all by default; no user data in URLs; passwords never logged; input trimmed and length-capped before writes |
| Privacy | Only email, display name and the user's own service data are stored. No analytics on personal fields |
| Browsers | Last 2 versions of Chrome, Firefox, Safari, Edge |
| Offline | Reads work offline via Firestore persistence; writes queue and sync on reconnect |
| i18n | Copy centralized in a strings file; English in v1, Spanish structurally ready |

---

## 8. Out of Scope for v1 / Backlog

| Item | Notes |
|------|-------|
| Edit and delete a service | Highest-priority follow-up |
| Billing cycles other than monthly | Model already reserves the field |
| Email/push reminders before a payment | Needs Cloud Functions + FCM |
| Categories and tags | Streaming, work, health… |
| Spending charts | Monthly evolution, breakdown by category |
| CSV / JSON export | — |
| Google and Apple sign-in | — |
| Multi-currency with conversion | — |
| Bank integration | Explicitly not planned |

---

## 9. Delivery Plan

| Phase | Content | Estimate |
|-------|---------|----------|
| 0 | Angular project, Tailwind, Firebase config, environments, base layout | 1 day |
| 1 | UC-01 Register + UC-02 Login, guards, `AuthService`, session restore | 2 days |
| 2 | UC-03 Create service (without image), dashboard list, monthly total | 2 days |
| 3 | Image upload, previews, fallbacks, empty and error states | 1 day |
| 4 | Responsive polish, dark mode, accessibility pass | 1 day |
| 5 | Security rules, deploy to Firebase Hosting | 0.5 day |

**Total: ~7.5 working days.**

---

## 10. Definition of Done

A use case is done when:

- [ ] Every acceptance criterion in its section passes.
- [ ] Every error flow in its table is handled visibly in the UI.
- [ ] It works at 375 px, 768 px and 1440 px.
- [ ] It works in light and dark mode.
- [ ] It is fully operable with the keyboard.
- [ ] Firestore/Storage rules block access from another user's session.
- [ ] There are no `console.log` calls or `any` types left in the touched code.
