<p align="center">
  <img
    src="https://raw.githubusercontent.com/wiki/AndresVelez31/FinZen/images/Logo%20FinZen.png"
    alt="FinZen Team Logo"
    width="420"
  />
</p>

# Deliverable 1 — Current Architecture and Scope

This document describes the application that currently exists in the repository. FinZen is a
client-side personal-finance SPA. Deliverable 1 does not include a backend, an external API, or a
database: authentication, domain data, and the active session are demonstrated locally in the
browser.

## 1. Technology Stack

| Area | Current implementation |
|---|---|
| UI framework | Vue `3.5` with Composition API and `<script setup lang="ts">` |
| Language | TypeScript `6`, with strict DOM configuration, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, and `isolatedModules` |
| Build tooling | Vite `8.1` and `@vitejs/plugin-vue` |
| Routing | Vue Router `5.2`, using HTML5 history mode and eager View imports |
| State | Pinia `4`, using setup stores |
| Persistence | Browser `localStorage`, coordinated by `PiniaConfig.ts` |
| Charts | Chart.js `4.4` and ApexCharts through `vue3-apexcharts` |
| UI feedback | SweetAlert2, loaded dynamically by action handlers |
| Icons | Lucide Vue Next |
| Styling | Global design tokens and custom CSS, plus scoped styles in Vue components; light and dark themes are supported |

The Tailwind CSS Vite plugin is configured in `vite.config.ts`, but the current screens are styled
primarily with the project's custom CSS system.

## 2. Domain Model

The application has four domain entities. A transaction deliberately has no `userId`; its owner is
resolved through the account to which it belongs.

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : owns
    USER ||--o{ ACTIVITY : defines
    ACCOUNT ||--o{ TRANSACTION : contains
    ACTIVITY ||--o{ TRANSACTION : classifies

    USER {
        int id PK
        string name
        string email
        string password "optional in interface"
        string role "admin | user"
        boolean active
        string createdAt "ISO timestamp"
        string updatedAt "ISO timestamp"
    }

    ACCOUNT {
        int id PK
        int userId FK
        string name
        string type
        number balance "stored base balance"
        string createdAt "ISO timestamp"
        string updatedAt "ISO timestamp"
    }

    ACTIVITY {
        int id PK
        int userId FK
        string name
        string color
        string type "expense | savings in the UI"
        number targetAmount
        string createdAt "ISO timestamp"
        string updatedAt "ISO timestamp"
    }

    TRANSACTION {
        int id PK
        int accountId FK
        int activityId FK
        string type "income | expense in the UI"
        number amount
        string date "YYYY-MM-DD"
        string description
        string createdAt "ISO timestamp"
        string updatedAt "ISO timestamp"
    }
```

### Entity semantics

- `UserInterface` represents identity, the `admin`/`user` role, active status, and demo login
  credentials.
- `AccountInterface.balance` is the stored starting/base balance. The displayed current balance is
  calculated by `AccountService.getBalance()` as that value plus incomes and minus non-income
  transactions.
- The account form currently offers `Corriente`, `Ahorros`, `Efectivo`, `Digital`, and `Inversión`.
  The TypeScript interface intentionally keeps `type` as `string`.
- An `expense` activity represents a monthly budget; a `savings` activity represents an all-time
  savings goal. Both use `targetAmount`.
- The transaction form currently accepts `income` and `expense`. Every transaction must reference
  an account and an activity available to the active user.

### DTO contracts

Create DTOs are derived from their entity interfaces with `Omit`; generated and ownership fields
are excluded where appropriate:

| DTO | Fields excluded from its entity |
|---|---|
| `CreateAccountDTO` | `id`, `userId`, `createdAt`, `updatedAt` |
| `CreateActivityDTO` | `id`, `userId`, `createdAt`, `updatedAt` |
| `CreateTransactionDTO` | `id`, `createdAt`, `updatedAt` |
| `CreateUserDTO` | `id`, `createdAt`, `updatedAt` |

Each `Update*DTO` is a partial version of its editable entity fields and requires a numeric `id`.
The account and activity Update DTOs also exclude `userId`. Although User DTO contracts exist,
the current administration UI does not create or generically edit users; it only changes role and
active status through dedicated Service methods.

## 3. Runtime Architecture

The principal domain flow is `View → Service → Store → localStorage`. Authentication is isolated
in its own module, while report calculations are exposed through a documented analytics facade.

```mermaid
flowchart TD
    Browser[Browser] --> App[App.vue and AppLayout]
    App --> Router[Vue Router]
    Router --> Guards[authGuard and adminGuard]
    Guards --> AuthService[AuthService]
    Router --> Views[Views]

    Views --> Shared[Shared UI components]
    Views --> FeatureComponents[View-specific components]
    Views --> AuthService
    Views --> DomainServices[Domain Services]
    Views --> Analytics[ReportAnalytics facade]

    FeatureComponents -. display lookups .-> DomainServices
    Analytics --> DomainServices
    AuthService --> AuthStore[auth store]
    AuthService --> UserStore[user store]
    DomainServices --> DomainStores[account, activity, transaction and user stores]

    App --> ThemeStore[theme store]
    AuthStore --> Persistence[PiniaConfig / localStorage]
    UserStore --> Persistence
    DomainStores --> Persistence
    ThemeStore --> Persistence
```

### Views

Views compose pages and own presentation concerns: route navigation, local filter/form state,
loading indicators, SweetAlert dialogs, Chart.js dataset styling, and immediate validation messages
for the user. They delegate domain persistence, authorization-aware lookups, integrity checks,
filtering, balance calculations, and report aggregations.

The three form Views (`AccountFormView`, `ActivityFormView`, and `TransactionFormView`) use reactive
route identifiers (`computed` plus `watch(..., { immediate: true })`). This makes the form reload if
Vue Router reuses the same component instance for another create/edit URL. A missing or inaccessible
record redirects back to its corresponding Show View.

### Authentication module (`src/auth`)

- `authstore.ts` contains only `currentUserId: number | null`.
- `AuthService.ts` owns `login`, `logout`, `getCurrentUser`, `isAuthenticated`, and `isAdmin`.
- `guards.ts` exports independent `authGuard` and `adminGuard` navigation guards.

`AuthService.login()` normalizes the email with `trim().toLowerCase()`, checks the password, rejects
inactive accounts, and stores the authenticated user's ID. This is demo-only client-side
authentication; credentials are not sent to a server and seeded passwords are stored as plain text
in browser state.

### Domain Services (`src/services`)

All domain Services are static classes. They are the boundary for access to domain stores and for
the domain integrity checks currently implemented.

| Service | Current public behavior |
|---|---|
| `AccountService` | `getAll`, `getById`, `create`, `update`, `delete`, `getBalance`, `getTotalBalance` |
| `ActivityService` | `getAll`, `getById`, `create`, `update`, `delete` |
| `TransactionService` | `getAll`, `getById`, `create`, `update`, `delete`, `filterTransactions` |
| `UserService` | `getAll`, `getById`, `updateRole`, `toggleActive` |

Important current rules:

- Account and activity queries and mutations are restricted by their `userId` and the active
  session.
- Transactions are restricted indirectly through ownership of their account. Creation and updates
  also require both the selected account and activity to be accessible to the active user.
- Account/activity names and transaction descriptions are trimmed in their corresponding Service.
  Account balances and transaction amounts are checked, while transaction account/activity
  references are verified. The Activity form validates `targetAmount > 0` for UX, but the current
  `ActivityService` does not repeat that particular check.
- Timestamps and IDs for new accounts, activities, and transactions are created client-side
  (`new Date().toISOString()` and `Date.now()`).
- Transactions are returned newest-first by their `date` field.
- `filterTransactions()` supports optional activity, account, type, month, and inclusive `from`/`to`
  ISO-date criteria.
- Deleting an account removes the transactions associated with that account.
- Deleting an activity removes the transactions associated with that activity.

### `ReportAnalytics` facade (`src/utils/ReportAnalytics.ts`)

`ReportAnalytics` is not a pure formatter and there is no current `ReportService.ts`. It is a
documented analytics facade that imports `TransactionService` and `ActivityService`, receives only
data already scoped to the active user, and centralizes financial calculations used by Dashboard,
Transactions, Activities, and Reports.

Its current responsibilities include:

- period income, expense, and net-balance summaries;
- expense totals grouped by activity;
- monthly income/expense totals and cumulative yearly net balance;
- available transaction years;
- budget-versus-actual calculations for expense activities;
- all-time savings-goal progress;
- activity progress, with expense budgets measured month-to-date and savings measured all-time.

Chart presentation objects remain in the Views; `ReportAnalytics` returns domain-oriented values,
not Chart.js configuration.

The other files under `src/utils` are dependency-free helpers or constants:
`DateRange.ts`, `formatters.ts`, and `constants.ts` (`MONTH_OPTIONS` and `FilterOption`).

### Pinia stores

The domain stores are intentionally thin reactive containers:

| Store ID | State |
|---|---|
| `auth` | `currentUserId` |
| `user` | `users` |
| `account` | `accounts` |
| `activity` | `activities` |
| `transaction` | `transactions` |
| `theme` | `theme` (`light` or `dark`) |

Stores do not implement domain CRUD, report calculations, or authorization rules. `App.vue` and
`AppLayout.vue` access the UI-only theme store directly to apply and toggle the visual theme.

## 4. Routing and Access Control

The router defines exactly **13 routes**. View imports are eager and route names for create/edit
actions use dot notation.

| # | Path | Route name | View | Access | Purpose |
|---:|---|---|---|---|---|
| 1 | `/login` | `login` | `LoginView.vue` | Public | Demo-account login; an authenticated user is redirected to Dashboard |
| 2 | `/` | `dashboard` | `DashboardView.vue` | Authenticated | Current financial overview |
| 3 | `/transactions` | `transactions` | `TransactionsShowView.vue` | Authenticated | Filter, summarize, graph, edit, and delete transactions |
| 4 | `/transactions/new` | `transactions.create` | `TransactionFormView.vue` | Authenticated | Create a transaction |
| 5 | `/transactions/:id/edit` | `transactions.edit` | `TransactionFormView.vue` | Authenticated | Edit an owned transaction |
| 6 | `/accounts` | `accounts` | `AccountsShowView.vue` | Authenticated | List accounts and their calculated balances |
| 7 | `/accounts/new` | `accounts.create` | `AccountFormView.vue` | Authenticated | Create an account |
| 8 | `/accounts/:id/edit` | `accounts.edit` | `AccountFormView.vue` | Authenticated | Edit an owned account |
| 9 | `/reports` | `reports` | `ReportsView.vue` | Authenticated | Financial reports by selected month/year |
| 10 | `/activities` | `activities` | `ActivitiesShowView.vue` | **Admin** | Display and manage activities and their progress |
| 11 | `/activities/new` | `activities.create` | `ActivityFormView.vue` | **Admin** | Create an activity |
| 12 | `/activities/:id/edit` | `activities.edit` | `ActivityFormView.vue` | **Admin** | Edit an owned activity |
| 13 | `/users` | `users` | `UsersShowView.vue` | **Admin** | Filter users and manage role/active status |

Every route declares a document title through `RouteMeta`. `/login` is the only route marked
`public` and uses the blank layout. All remaining routes use `AppLayout`. The router also checks that
edit routes contain an `:id`; absent identifiers fall back to the relevant list route. The form and
Service then perform the record-existence and ownership checks.

The authentication guard redirects unauthenticated visitors to `/login` and authenticated visitors
away from `/login` to the Dashboard. The admin guard redirects a non-admin visitor from routes marked
`meta.admin` to the Dashboard.

## 5. Current Pages and Features

### Login

- Email/password form with validation feedback and password visibility control.
- Buttons that populate either seeded demo account.
- Inactive-account and invalid-credential feedback from `AuthService`.

### Dashboard

- Greeting for the active user.
- Total calculated account balance.
- Current-calendar-month income and expense totals and movement counts.
- Doughnut chart of the current month's expenses by activity.
- Five most recent transactions and links to create/view transactions.

### Transactions

- Table with account, activity, type, date, amount, and edit/delete actions.
- Combined filters by activity, account, type, month, and inclusive date range.
- Income/expense totals for the filtered set and a filtered expense-by-activity bar chart.
- Shared create/edit form for `income` and `expense` transactions.

### Accounts

- Cards for all accounts owned by the active user.
- Calculated balance based on the stored balance and account transactions.
- Create/edit form with the five currently presented account types.
- Confirmed deletion with cascading removal of account transactions.

### Reports

- Month and year selectors.
- Period income, expense, and net-balance KPI cards.
- Cumulative monthly net-balance line chart for the selected year.
- Budget-versus-actual bar chart and summary table for expense activities.
- All-time savings-goal radial progress charts.

### Activities (admin routes)

- Expense-budget and savings-goal cards with target, used/saved amount, and progress.
- Create/edit form for name, type, target amount, and preset/custom color.
- Expense progress uses the current month through today; savings progress uses all history.
- Confirmed deletion, implemented by the Service as a cascading removal of associated transactions.

### Users (admin route)

- Total-user and administrator KPI cards.
- Role filter and typed user table.
- Confirmed role changes and activation/deactivation.
- The active administrator's own role and active-state actions are disabled in the table.

### Layout and responsive behavior

`AppLayout.vue` provides the responsive sidebar, route-aware navigation, current-user card, logout,
mobile overlay/menu, and light/dark theme toggle. Activities and Users navigation entries are only
shown to administrators. Route guards remain the authorization boundary even when navigation links
are hidden.

## 6. Component Catalogue

There is no current `GenericTable.vue`. Concrete, typed table components replaced the former generic
table abstraction.

### Shared components (`src/components/shared`)

| Component | Purpose |
|---|---|
| `ChartGraphic.vue` | Reusable Chart.js canvas lifecycle, responsive rendering, and theme handling |
| `EmptyState.vue` | Icon/title/text empty-state presentation |
| `RadialProgress.vue` | Theme-aware ApexCharts radial gauge |
| `SelectorFilter.vue` | Typed select control with `v-model` support |
| `StatCard.vue` | KPI card with optional icon, trend, and income/expense variant |
| `TableSkeleton.vue` | Configurable loading rows for HTML tables |

These shared components have no domain-store dependencies and receive their data through typed props
and emits.

### View-specific and layout components

| Component | Purpose |
|---|---|
| `layout/AppLayout.vue` | Authenticated shell, navigation, session actions, responsive menu, and theme |
| `dashboard/RecentTransactionsTable.vue` | Compact recent-transactions table; resolves display names through account/activity Services |
| `transactions/TransactionsTable.vue` | Full typed transaction table; emits typed edit/delete events and resolves display names through Services |
| `reports/BudgetSummaryTable.vue` | Typed budget, actual-spend, and difference table |
| `users/UsersTable.vue` | Typed user table with role/status actions and self-action protection |

Direct account/activity display lookups in the two transaction table components are a documented
feature-component trade-off. They live outside `components/shared`; shared components remain
domain-agnostic.

## 7. Persistence and Demo Data

`PiniaConfig.init()` is installed before the router and mounts a deep watcher over the complete Pinia
state. It uses the key `finzenState.v2`.

```mermaid
flowchart LR
    Start[Application starts] --> Read{finzenState.v2 exists?}
    Read -- No --> Seed[Create auth plus seeded domain state]
    Seed --> InitialSave[Save immediately]
    Read -- Yes --> Hydrate[Parse and hydrate Pinia state]
    InitialSave --> Watch[Deep-watch Pinia state]
    Hydrate --> Watch
    Watch --> Save[Persist every state change]
```

On a fresh browser profile, the repository currently seeds:

- 2 users;
- 8 accounts;
- 14 activities;
- 80 transactions covering both demo users;
- an unauthenticated session (`currentUserId: null`).

The theme store defaults to `light` when first created and subsequently participates in the same
global persistence watcher.

Demo credentials:

| Role | Email | Password | Route scope |
|---|---|---|---|
| Administrator | `admin@finzen.app` | `admin123` | All protected pages, including Activities and Users; `/login` redirects to Dashboard while authenticated |
| Regular user | `user@finzen.app` | `user123` | Dashboard, Accounts, Transactions, Reports, and Login redirect behavior |

Because state is browser-local, clearing `finzenState.v2` (or all site storage) and reloading restores
the seeders. There is no cross-device synchronization or server backup in this deliverable.

## 8. Source Structure

```text
frontend/src/
├── auth/          # Auth store, AuthService, and route guards
├── assets/        # Global design system and CSS
├── components/    # Shared, layout, and feature-specific components
├── dtos/          # Create/Update entity DTO contracts
├── interfaces/    # Four domain entity contracts
├── router/        # The 13 routes and route-level metadata checks
├── seeders/       # Initial demo users, accounts, activities, and transactions
├── services/      # Four static domain Services
├── stores/        # Domain and theme Pinia stores
├── utils/         # Formatters, date ranges, constants, and ReportAnalytics
├── views/         # Ten routed page components
├── App.vue        # Blank/authenticated layout selection and theme application
├── PiniaConfig.ts # Pinia initialization, hydration, seeding, and persistence
└── main.ts        # Application bootstrap
```

## 9. Current Scope Boundaries and Known Inconsistency

- This is a frontend demonstration: it has no backend, secure credential storage, server-side
  authorization, database, registration flow, password recovery, or remote synchronization.
- IDs generated with `Date.now()` and client-side ownership checks are appropriate for this demo,
  not a replacement for server-enforced authorization in production.
- The implementation in `ActivityService.delete()` cascades deletion to associated transactions.
  `ActivitiesShowView.vue` currently displays confirmation text saying those transactions will not be
  deleted. The Service behavior documented above is the runtime source of truth; the UI message is a
  known inconsistency in the current repository.

This page documents the current implementation. Normative contribution rules and code conventions
are maintained separately in the Wiki's Programming Rules and Coding Style Guide.
