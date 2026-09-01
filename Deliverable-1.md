# Deliverable 1 — Base Architecture & Scope

This document details the core foundation for Deliverable 1 of the **FinZen** Personal Expense Tracker.

---

## 1. Domain Model (Entities & Relationships)

The system is modeled around **four core domain entities**:

<img width="542" height="582" alt="Diagrama de Clases (Desarrollo Web) drawio (1)" src="https://github.com/user-attachments/assets/5b0509d0-7cbf-4f0c-9e46-ad683c25c6e8" />


### Entity Contracts

1. **User**: Represents authentication, identity, and role-based permissions (`admin` vs `user`).
2. **Account**: Financial buckets (Bank accounts, Cash wallets, Digital wallets) with an `balance` and dynamically computed current balance.
3. **Activity**: Financial category / bucket with color tagging, type (`expense` or `savings`), and target budgeting amounts.
4. **Transaction**: Individual financial movement linking an account and an activity with a signed amount, date, and description.

---

## 2. Application Scope & Pages Catalogue

| # | Route | View Component | Access Role | Description |
|---|---|---|---|---|
| 1 | `/login` | `LoginView.vue` | Public | Authentication with email and password |
| 2 | `/` | `DashboardView.vue` | User / Admin | Financial overview, KPIs, six-month expense trend, and recent transactions |
| 3 | `/transactions` | `TransactionsView.vue` | User / Admin | Transaction listing with reusable filters |
| 4 | `/transactions/new` | `TransactionFormView.vue` | User / Admin | Create transaction |
| 5 | `/transactions/:id/edit` | `TransactionFormView.vue` | User / Admin | Edit transaction |
| 6 | `/accounts` | `AccountsIndexView.vue` | User / Admin | Account listing with calculated current balances |
| 7 | `/accounts/new` | `AccountFormView.vue` | User / Admin | Create account |
| 8 | `/accounts/:id/edit` | `AccountFormView.vue` | User / Admin | Edit account |
| 9 | `/reports` | `ReportsView.vue` | User / Admin | Financial reports and Chart.js analytics |
| 10 | `/activities` | `ActivitiesIndexView.vue` | Admin Only | Activity/category administration |
| 11 | `/users` | `UsersIndexView.vue` | Admin Only | User administration, roles, and activation |

---

## 3. Layered Architecture (`View → Service → Store`)

FinZen is built as a **Single Page Application (SPA)** with **Client-Side Rendering (CSR)** following strict layer separation:

```
┌────────────────────────────────────────────────────────┐
│                        VIEW                            │
│  (UI composition, local presentation state, templates) │
└──────────────────────────┬─────────────────────────────┘
                           │ calls static methods
                           ▼
┌────────────────────────────────────────────────────────┐
│                       SERVICE                          │
│  (Business logic, domain validations, sanitization)    │
└──────────────────────────┬─────────────────────────────┘
                           │ reads / updates
                           ▼
┌────────────────────────────────────────────────────────┐
│                        STORE                           │
│  (Pinia reactive state, no business logic)             │
└──────────────────────────┬─────────────────────────────┘
                           │ watches & syncs
                           ▼
┌────────────────────────────────────────────────────────┐
│                    LOCALSTORAGE                        │
│  (Client-side browser persistence & seeders bootstrap) │
└────────────────────────────────────────────────────────┘
```

### Persistence and Seeders Flow
1. On application startup, `PiniaConfig` checks if `localStorage` contains state.
2. **If empty**: It loads pre-configured `seeders` (`userseeder`, `accountseeder`, `activityseeder`, `transactionseeder`) with rich mock data.
3. **If populated**: It hydrates stores from `localStorage`.
4. State mutations in stores automatically sync back to `localStorage` via reactive watchers.

---

## 4. Reusable Components & Route Guards

### Reusable UI Components

- `GenericTable.vue`  
  Generic table component supporting dynamic columns, rows, loading state, empty state,
  scoped cell slots, and an optional `#actions` slot.

- `SelectorFilter.vue`  
  Reusable select component implementing Vue `v-model` through `modelValue` and
  `update:modelValue`. Options use the `{ label: string; value: string }` contract.

- `ChartGraphic.vue`  
  Reusable Chart.js wrapper used to render analytical charts without introducing
  financial or domain-specific logic into the component.

- `StatCard.vue`  
  Reusable metric card used by Dashboard, Reports, and other summary views.

### Route Guards
- **Authentication Guard**: Unauthenticated users visiting private routes are intercepted and redirected to `/login`.
- **Role-Based Authorization Guard**: Non-admin users attempting to access `/activities` or `/users` are redirected to `/`.
