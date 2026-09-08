# Entregable 1 / Deliverable 1 — Arquitectura y alcance actuales

Este documento describe el estado implementado actualmente en el repositorio FinZen.

## 1. Logo del equipo / Team Logo

<p align="center">
  <img
    src="https://raw.githubusercontent.com/wiki/AndresVelez31/FinZen/images/Logo%20FinZen.png"
    alt="FinZen Team Logo"
    width="420"
  />
</p>

El equipo adopta la identidad **FinZen Team** para presentarse con una sola voz en reuniones,
documentación y entregas. El símbolo combina la inicial de FinZen con una línea ascendente, formas
orgánicas y los colores azul y verde: comunica tecnología, crecimiento financiero y bienestar. La
marca permite reconocer de manera consistente tanto al equipo como al proyecto y refuerza una
presencia conjunta, preparada y memorable.

## 2. Modelo verbal definitivo / Final Verbal Model

### Qué es FinZen

FinZen es una aplicación web de finanzas personales construida como una Single Page Application
(SPA). Centraliza cuentas, ingresos, gastos, presupuestos por actividad y metas de ahorro. Toda la
lógica de este entregable se ejecuta en el navegador y los datos se conservan en `localStorage`.

### Problema y objetivo

El proyecto atiende la dificultad de consultar, en un solo lugar, cuánto dinero tiene una persona,
en qué lo gasta y cómo avanza frente a sus presupuestos o metas. Su objetivo es ofrecer una vista
clara y reactiva del estado financiero personal, permitiendo registrar movimientos, organizarlos por
cuenta y actividad, y convertirlos en indicadores y reportes comprensibles.

### Alcance incluido

- Autenticación demostrativa por correo y contraseña, con sesión local y roles `user` y `admin`.
- Separación de la información financiera por usuario autenticado.
- Creación, consulta, edición y eliminación de cuentas y transacciones propias.
- Registro de transacciones de tipo ingreso (`income`) y gasto (`expense`).
- Actividades de gasto con presupuesto mensual y actividades de ahorro con meta acumulada.
- Dashboard con balance, indicadores del mes, gastos agrupados y movimientos recientes.
- Filtros combinables y resúmenes sobre las transacciones.
- Reportes por mes/año, balance acumulado, presupuesto contra gasto real y avance de metas.
- Administración de actividades y usuarios desde rutas exclusivas para administradores.
- Persistencia local de los stores, datos demostrativos iniciales, diseño responsive y tema claro u
  oscuro.

### Alcance excluido

- Backend, API de aplicación, base de datos y procesamiento de negocio en un servidor.
- Registro público, recuperación de contraseña y gestión completa del perfil.
- Autenticación productiva, cifrado o hash de contraseñas y autorización validada por un servidor.
- Sincronización entre dispositivos, respaldo remoto, integraciones bancarias y despliegue de una
  infraestructura dinámica.

Las comprobaciones de propiedad y rol actuales son adecuadas para una demostración frontend, pero
no sustituyen controles de autorización en servidor para un entorno productivo. De igual manera,
los identificadores creados con `Date.now()` son una solución local del alcance actual.

### Actores

| Actor | Interacción disponible |
|---|---|
| Visitante no autenticado | Puede abrir `/login` e iniciar sesión con una cuenta demostrativa; cualquier ruta privada lo redirige al login |
| Usuario autenticado (`user`) | Consulta Dashboard, Cuentas, Transacciones y Reportes; opera únicamente sobre información asociada a sus cuentas |
| Administrador autenticado (`admin`) | Dispone del alcance del usuario y, además, administra actividades y el rol/estado de los usuarios |

### Beneficios esperados

- Reunir el seguimiento financiero personal en una interfaz única y consistente.
- Mostrar el efecto de ingresos y gastos sobre cada cuenta y sobre el balance total.
- Facilitar la detección de concentración de gastos y desviaciones de presupuesto.
- Hacer visible el avance de metas de ahorro con indicadores y gráficos.
- Demostrar una arquitectura frontend tipada, modular y verificable sin depender de infraestructura
  backend para este entregable.

## 3. Diagrama de clases del dominio / Domain Class Diagram

El dominio implementado contiene cuatro interfaces. `TransactionInterface` no posee `userId`: la
propiedad de una transacción se determina a través de la cuenta referenciada por `accountId`.

```mermaid
classDiagram
    class UserInterface {
        <<interface>>
        +number id
        +string name
        +string email
        +string password
        +string role
        +boolean active
        +string createdAt
        +string updatedAt
    }

    class AccountInterface {
        <<interface>>
        +number id
        +number userId
        +string name
        +string type
        +number balance
        +string createdAt
        +string updatedAt
    }

    class ActivityInterface {
        <<interface>>
        +number id
        +number userId
        +string name
        +string color
        +string type
        +number targetAmount
        +string createdAt
        +string updatedAt
    }

    class TransactionInterface {
        <<interface>>
        +number id
        +number accountId
        +number activityId
        +string type
        +number amount
        +string date
        +string description
        +string createdAt
        +string updatedAt
    }

    UserInterface "1" --> "0..*" AccountInterface : owns via userId
    UserInterface "1" --> "0..*" ActivityInterface : defines via userId
    AccountInterface "1" --> "0..*" TransactionInterface : contains via accountId
    ActivityInterface "1" --> "0..*" TransactionInterface : classifies via activityId
```

`UserInterface.password` es opcional en TypeScript. Los valores que las pantallas permiten
actualmente son `admin | user` para el rol, `expense | savings` para el tipo de actividad e
`income | expense` para el tipo de transacción. Las fechas de auditoría son cadenas ISO y
`TransactionInterface.date` usa el formato `YYYY-MM-DD`.

## 4. Diagrama de arquitectura Front-end SPA / Front-end SPA Architecture

```mermaid
flowchart LR
    subgraph StaticServer[Servidor / hosting estático]
        StaticFiles[HTML, CSS, JavaScript y assets compilados]
    end

    subgraph Client[Cliente / navegador]
        Runtime[Vue SPA runtime]
        App[App.vue y AppLayout]
        Router[Vue Router]
        Guards[authGuard y adminGuard]
        Views[Views]
        Shared[Componentes shared]
        Feature[Componentes por feature]
        Auth[AuthService]
        Services[Domain Services]
        Analytics[ReportAnalytics facade]
        AuthStore[auth store]
        UserStore[user store]
        DomainStores[account, activity y transaction stores]
        ThemeStore[theme store]
        PiniaConfig[PiniaConfig]
        LocalStorage[(localStorage)]

        Runtime --> App
        App --> Router
        Router --> Guards
        Router --> Views
        Guards --> Auth
        Views --> Shared
        Views --> Feature
        Views --> Auth
        Views --> Services
        Views --> Analytics
        Feature -. display lookups .-> Services
        Analytics --> Services
        Auth --> AuthStore
        Auth --> UserStore
        Services --> UserStore
        Services --> DomainStores
        App --> ThemeStore
        AuthStore --> PiniaConfig
        UserStore --> PiniaConfig
        DomainStores --> PiniaConfig
        ThemeStore --> PiniaConfig
        PiniaConfig <--> LocalStorage
    end

    Runtime <-->|HTTPS: solicitud y descarga de archivos estáticos| StaticFiles
```

El servidor o proveedor de hosting únicamente entrega por HTTPS los archivos estáticos construidos
por Vite. Después de la descarga, la SPA se ejecuta en el cliente. En este entregable **no existe un
backend, una API de dominio ni una base de datos remota**, por lo que `localStorage` es el límite de
persistencia de la aplicación.

El flujo principal de dominio es `View → Service → Store → localStorage`. La autenticación está
aislada en `src/auth`, mientras que `ReportAnalytics` funciona como una fachada analítica documentada
sobre los Services. Los componentes `shared` son independientes del dominio; dos tablas específicas
de transacciones realizan consultas de presentación a Services, tal como se detalla más adelante.

## 5. Stack tecnológico / Technology Stack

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

## 6. Contratos y semántica del dominio / Domain Contracts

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

## 7. Responsabilidades en tiempo de ejecución / Runtime Responsibilities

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

## 8. Enrutamiento y control de acceso / Routing and Access Control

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

## 9. Páginas y funcionalidades actuales / Current Pages and Features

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

## 10. Catálogo de componentes / Component Catalogue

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

## 11. Persistencia y datos de demostración / Persistence and Demo Data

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

## 12. Estructura del código fuente / Source Structure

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

## 13. Inconsistencia conocida de la implementación / Known Implementation Inconsistency

- The implementation in `ActivityService.delete()` cascades deletion to associated transactions.
  `ActivitiesShowView.vue` currently displays confirmation text saying those transactions will not be
  deleted. The Service behavior documented above is the runtime source of truth; the UI message is a
  known inconsistency in the current repository.

This page documents the current implementation. Normative contribution rules and code conventions
are maintained separately in the Wiki's Programming Rules and Coding Style Guide.
