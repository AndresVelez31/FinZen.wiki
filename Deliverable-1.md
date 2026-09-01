# Deliverable 1 — Base Architecture & Scope

This document details the architecture, scope, persistence strategy, reusable components, and
functional implementation included in Deliverable 1 of the **FinZen Personal Expense Tracker**.

---

## 1. Domain Model (Entities & Relationships)

The system is modeled around **four core domain entities**:

<img width="542" height="582" alt="Diagrama de Clases (Desarrollo Web) drawio (1)" src="https://github.com/user-attachments/assets/5b0509d0-7cbf-4f0c-9e46-ad683c25c6e8" />

### Entity Contracts

1. **User**: Represents authentication, identity, active state, and role-based permissions
   (`admin` vs `user`).

2. **Account**: Represents financial buckets such as bank accounts, cash wallets, or digital
   wallets. Each account stores a base `balance`, while its current balance is calculated
   dynamically from its associated transactions.

3. **Activity**: Represents a financial category or bucket with color tagging, type
   (`expense` or `savings`), and target budgeting amounts.

4. **Transaction**: Represents an individual financial movement linking an account and an activity.
   Its `type` and `amount` determine whether the movement increases or decreases the available
   balance.

### Main Relationships

```text
User
 ├── owns Accounts
 └── owns Activities

Account
 └── has Transactions

Activity
 └── classifies Transactions
```

The domain model is the reference for Interfaces, DTOs, seeders, Services, and Views.

---

## 2. Application Scope & Pages Catalogue

The application currently defines the following routes:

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

FinZen is built as a **Single Page Application (SPA)** with **Client-Side Rendering (CSR)** and
follows a layered architecture with strict separation of responsibilities:

```text
┌────────────────────────────────────────────────────────┐
│                        VIEW                            │
│  UI composition, local presentation state, templates  │
└──────────────────────────┬─────────────────────────────┘
                           │ calls Service methods
                           ▼
┌────────────────────────────────────────────────────────┐
│                       SERVICE                          │
│ Business logic, validation, calculations, operations  │
└──────────────────────────┬─────────────────────────────┘
                           │ reads / updates
                           ▼
┌────────────────────────────────────────────────────────┐
│                        STORE                           │
│         Pinia reactive application state              │
└──────────────────────────┬─────────────────────────────┘
                           │ persistence synchronization
                           ▼
┌────────────────────────────────────────────────────────┐
│                    LOCALSTORAGE                        │
│            Client-side browser persistence            │
└────────────────────────────────────────────────────────┘
```

### View Responsibilities

Views are responsible for:

- Rendering page content.
- Managing local UI state.
- Reading route parameters.
- Handling user interactions.
- Calling Services.
- Deriving presentation values using Vue reactivity such as `computed`.

Views must not directly manipulate Pinia Stores.

Correct:

```ts
AccountService.getAccounts();
```

Incorrect:

```ts
useAccountStore().accounts;
```

inside a View.

### Service Responsibilities

Services are responsible for:

- Business logic.
- Validation.
- Data sanitization.
- Calculations.
- Coordinating multiple Stores.
- Creating, updating, deleting, and querying domain entities.

Example:

```text
AccountsIndexView
        ↓
AccountService
        ↓
AccountStore + TransactionStore
```

### Store Responsibilities

Stores are responsible for maintaining shared reactive state.

Examples:

```text
UserStore
├── users[]
└── currentUserId

AccountStore
└── accounts[]

TransactionStore
└── transactions[]

ActivityStore
└── activities[]
```

Stores should not contain View-specific presentation logic.

---

### Persistence and Seeders Flow

1. On application startup, `PiniaConfig` checks whether `localStorage` contains previously
   persisted Pinia state.
2. **If empty**, the application initializes the Stores using the configured seeders:
   - `userseeder`
   - `accountseeder`
   - `activityseeder`
   - `transactionseeder`
3. **If persisted state exists**, Pinia is hydrated from `localStorage`.
4. Store mutations are observed and synchronized back to `localStorage`.

```text
Application starts
       ↓
PiniaConfig
       ↓
Does persisted state exist?
     /        \
   No          Yes
   ↓            ↓
Seeders      localStorage
   \            /
    \          /
       ↓
     Stores
       ↓
Reactive state changes
       ↓
localStorage
```

The Store remains useful independently of `localStorage`: Pinia manages reactive shared state,
while `localStorage` adds persistence between browser reloads.

---

## 4. Reusable Components & Route Guards

### Reusable UI Components

Reusable components are located under:

```text
src/components/shared/
```

They contain presentation logic only and must remain independent from domain Services and Stores.

#### `GenericTable.vue`

Generic reusable table supporting:

- Dynamic columns.
- Dynamic rows.
- Typed props.
- Optional loading state.
- Empty state.
- Scoped custom cell slots.
- Optional `#actions` slot.
- Horizontal scrolling on smaller screens.

Conceptually:

```text
View
 │
 ├── columns
 ├── rows
 └── slots
      ↓
GenericTable
```

The component does not know whether its rows represent Users, Transactions, Activities, or another
domain entity.

---

#### `SelectorFilter.vue`

Reusable select/filter component compatible with Vue `v-model`.

Its option contract is:

```ts
interface FilterOption {
  label: string;
  value: string;
}
```

It receives:

```text
modelValue
options
placeholder
label
```

and emits:

```text
update:modelValue
```

Example:

```vue
<SelectorFilter
  v-model="selectedType"
  :options="typeOptions"
/>
```

The parent View remains responsible for the actual filtering logic.

---

#### `ChartGraphic.vue`

Reusable Chart.js wrapper.

It receives already-prepared chart data such as:

```text
type
labels
datasets
options
height
```

It does not access Transactions, Accounts, Services, or Stores directly.

---

#### `StatCard.vue`

Reusable summary metric component.

Its main presentation contract is:

```text
title
value
icon
variant
```

Supported semantic variants include:

```text
default
income
expense
```

It is reused in Dashboard, Reports, and other summary Views.

`StatCard` does not calculate balances, income, expenses, or user statistics. Those values are
prepared by the parent View.

---

### Route Guards

Vue Router applies access control before protected Views are rendered.

#### Authentication Guard

Unauthenticated users attempting to access private routes are redirected to:

```text
/login
```

#### Authenticated Login Redirect

An authenticated user attempting to access:

```text
/login
```

is redirected to:

```text
/
```

#### Role-Based Authorization Guard

Administrative routes use:

```ts
meta: {
  admin: true,
}
```

A non-admin user attempting to access:

```text
/activities
/users
```

is redirected to:

```text
/
```

---

## 5. Authentication & Session Management

Authentication follows the same layered architecture:

```text
LoginView
   ↓
UserService
   ↓
UserStore
```

`LoginView.vue` does not directly access Pinia.

### Login Flow

1. The user enters email and password.
2. `LoginView` calls:

```ts
UserService.login(email, password);
```

3. The Service normalizes and validates the credentials.
4. The Service finds the matching user.
5. The Service verifies that the user is active.
6. The active user's identifier is stored as `currentUserId`.
7. Vue Router navigates to the Dashboard.

```text
Credentials
    ↓
LoginView
    ↓
UserService.login()
    ↓
Validate user
    ↓
Check active state
    ↓
Set currentUserId
    ↓
Dashboard
```

### Session Queries

`UserService` exposes session-related operations such as:

```ts
UserService.getCurrentUser();
UserService.isAuthenticated();
UserService.logout();
```

The Router uses the same Service layer rather than reading the Store or `localStorage` directly.

### Inactive Users

A user with:

```ts
active: false
```

cannot authenticate.

The active property is also used by the administrative Users View.

---

## 6. Dashboard

`DashboardView.vue` provides the financial summary for the authenticated user.

It obtains data through:

```text
AccountService
TransactionService
UserService
```

and never imports financial Stores directly.

### Dashboard Metrics

The Dashboard displays:

- Total balance.
- Income for the current month.
- Expenses for the current month.
- Number of transactions for the current month.

### Total Balance

The total balance is obtained through:

```ts
AccountService.getTotalBalance();
```

The View does not manually reproduce account-balance business logic.

### Current-Month Transactions

Transactions are obtained through:

```ts
TransactionService.getTransactions();
```

The current month is identified using the `YYYY-MM` portion of transaction dates.

Vue `computed` values are then used to derive:

```text
monthly income
monthly expenses
transaction count
```

### Monthly Income

Income transactions are selected with:

```text
type === income
```

and their amounts are added with `reduce()`.

### Monthly Expenses

Expense transactions are selected with:

```text
type === expense
```

and added separately.

A `savings` transaction is not treated as consumption expense.

### Transaction Count

The monthly transaction count includes all transaction types occurring in the current month.

---

### Six-Month Expense Trend

The Dashboard generates the last six calendar months.

Example:

```text
Apr
May
Jun
Jul
Aug
Sep
```

For each month, it:

1. Filters expense transactions.
2. Matches their `YYYY-MM` date.
3. Adds their amounts.
4. Passes the final values to `ChartGraphic.vue`.

```text
TransactionService
        ↓
transactions
        ↓
computed aggregation
        ↓
labels + datasets
        ↓
ChartGraphic
```

---

### Recent Transactions

`TransactionService.getTransactions()` returns the current user's transactions in recent-first
order.

The Dashboard obtains the newest five with:

```ts
transactions.slice(0, 5);
```

They are displayed using:

```text
GenericTable.vue
```

The table includes:

```text
Description
Date
Type
Amount
```

Transaction types are presented as:

```text
income  → Ingreso
expense → Gasto
savings → Ahorro
```

---

### Dashboard Empty State

When the user has no transactions, the Dashboard presents an explanatory empty state instead of an
empty chart area.

---

## 7. Transaction Management

Transaction data is handled through:

```text
TransactionsView
       ↓
TransactionService
       ↓
TransactionStore
```

The View is responsible for displaying and filtering transactions, while transaction retrieval and
domain operations remain in the Service layer.

### Transaction Listing

The transaction list supports reusable filters such as:

```text
Activity
Account
Type
Month
Date range
```

`SelectorFilter.vue` is reused for select-based filters.

### Filtering

Filtering state remains in the View.

Example flow:

```text
User selects account
       ↓
SelectorFilter emits value
       ↓
View filter state changes
       ↓
computed transaction list updates
```

### Recent Data

The same transaction collection is reused by other Views such as Dashboard and Reports through
`TransactionService`.

---

## 8. Account Management

Account management follows:

```text
AccountsIndexView
      ↓
AccountService
      ↓
AccountStore
      +
TransactionStore
```

### Account Listing

Accounts belonging to the authenticated user are obtained through:

```ts
AccountService.getAccounts();
```

The account list displays:

- Account/entity name.
- Account type.
- Calculated current balance.
- Edit action.
- Delete action.

---

### Current Balance

The current account balance is calculated through:

```ts
AccountService.getAccountBalance(id);
```

Conceptually:

```text
Stored base balance
       +
Income transactions
       -
Outgoing transactions
       =
Current balance
```

This is different from the stored `balance` value.

For example:

```text
Base balance:       $5.000.000
Transaction delta: -$1.940.000
                   -----------
Current balance:    $3.060.000
```

The account form edits the stored/base balance, while the account listing displays the calculated
current balance.

---

### Create Account

```text
/accounts/new
     ↓
AccountFormView
     ↓
AccountService.createAccount()
```

The View provides:

```text
name
type
balance
```

The Service generates additional domain values such as:

```text
id
userId
createdAt
updatedAt
```

---

### Edit Account

```text
/accounts/:id/edit
     ↓
route.params.id
     ↓
Number(...)
     ↓
AccountService.getAccountById()
     ↓
AccountService.updateAccount()
```

Route parameters are converted to numbers before being compared with numeric account IDs.

---

### Delete Account

Deletion is performed through:

```ts
AccountService.deleteAccount(id);
```

Before deletion, the View asks for confirmation because deleting an account also removes its
associated transactions.

```text
Delete button
    ↓
Confirmation
    ↓
AccountService.deleteAccount()
    ↓
AccountStore + TransactionStore
```

---

### Empty State

If the authenticated user has no accounts, the View displays an empty state with an action to create
the first account.

---

## 9. Reports

`ReportsView.vue` provides period-based financial analytics.

The page reuses shared presentation components such as:

```text
SelectorFilter
StatCard
ChartGraphic
```

The View prepares report values and passes them to the reusable components.

Examples of report metrics include:

```text
Total income
Total expenses
Net balance
```

The reusable components remain independent from Report-specific business logic.

---

## 10. Administrative User Management

Administrative user management follows:

```text
UsersIndexView
      ↓
UserService
      ↓
UserStore
```

The route is available only to users with:

```text
role = admin
```

### User Information

The user table displays:

- Name.
- Email.
- Role.
- Active state.
- Creation date.

The table is rendered with:

```text
GenericTable.vue
```

---

### Role Filter

Administrators can filter the directory by:

```text
Administrador
Usuario
Todos los roles
```

The role filter uses:

```text
SelectorFilter.vue
```

---

### Role Management

Administrators can change:

```text
user → admin
admin → user
```

through:

```ts
UserService.updateUserRole();
```

The View does not mutate `user.role` directly.

---

### User Activation

Administrators can activate or deactivate users through:

```ts
UserService.toggleUserActive();
```

Conceptually:

```text
true  → false
false → true
```

A deactivated user is subsequently rejected by the login flow.

```text
Admin deactivates user
        ↓
active = false
        ↓
User attempts login
        ↓
UserService.login()
        ↓
Login rejected
```

---

### Current Administrator Protection

The currently authenticated administrator cannot use the user table to:

- Remove their own admin role.
- Deactivate their own account.

This prevents accidental loss of administrative access.

---

## 11. Activity Administration

Activities represent the categories used to classify financial transactions.

Administrative access to:

```text
/activities
```

is protected by the same role-based Router guard used by `/users`.

Activity-related operations must follow:

```text
ActivitiesIndexView
       ↓
ActivityService
       ↓
ActivityStore
```

Views must not directly mutate the Activity Store.

---

## 12. Service Layer Catalogue

FinZen currently separates domain operations into the following Services:

### `UserService`

Responsible for:

```text
Authentication
Session queries
Logout
User listing
Role changes
Active-state changes
```

### `AccountService`

Responsible for:

```text
Account queries
Account creation
Account updates
Account deletion
Account balance calculations
Total balance calculation
```

### `TransactionService`

Responsible for:

```text
Transaction retrieval
Transaction queries
Transaction filtering
Transaction operations
```

### `ActivityService`

Responsible for Activity domain operations.

### `ReportService`

Responsible for reusable financial reporting operations where required by report functionality.

---

## 13. Application Access Matrix

| Page | Anonymous | User | Admin |
|---|---:|---:|---:|
| Login | ✅ | Redirect | Redirect |
| Dashboard | ❌ | ✅ | ✅ |
| Transactions | ❌ | ✅ | ✅ |
| Transaction Form | ❌ | ✅ | ✅ |
| Accounts | ❌ | ✅ | ✅ |
| Account Form | ❌ | ✅ | ✅ |
| Reports | ❌ | ✅ | ✅ |
| Activities | ❌ | ❌ | ✅ |
| Users | ❌ | ❌ | ✅ |

This access control is enforced by Vue Router rather than individually inside each View.

---

## 14. Source-Code Naming Conventions

Source-code identifiers and filenames are written in English.

Examples:

```text
GenericTable.vue
SelectorFilter.vue
ChartGraphic.vue
StatCard.vue

AccountsIndexView.vue
UsersIndexView.vue

AccountService
TransactionService
UserService

currentUser
monthlyExpenses
recentTransactions
```

User-facing interface text may remain in Spanish:

```text
Usuarios
Balance total
Gastos del mes
Sin resultados
Crear cuenta
```

This keeps the source code consistent without changing the application language.

---

## 15. Known Domain Constraints

### Account Number

The canonical Account model currently works with:

```text
id
userId
name
type
balance
createdAt
updatedAt
```

It does not currently define:

```text
bank
accountNumber
initialBalance
```

Therefore, Views must not fabricate these fields.

A value such as:

```text
**** 1234
```

must not be generated from an unrelated field such as the account ID.

If `accountNumber` becomes part of the requirements, the domain change must first be approved and
then propagated through:

```text
domain-model.md
      ↓
AccountInterface
      ↓
DTOs
      ↓
seeders
      ↓
AccountService
      ↓
Views
```

---

### User Active State

The current implementation uses:

```ts
active: boolean;
```

to support:

- Inactive-account login rejection.
- Administrative user activation/deactivation.

The canonical domain documentation and implementation should remain synchronized with this
property.

---

## 16. Separation of Responsibilities Summary

The most important architectural rule of FinZen is:

```text
View → Service → Store
```

### Views

```text
Show information
Handle user interaction
Manage presentation state
Call Services
Use computed values
```

### Services

```text
Apply business rules
Perform validations
Calculate domain values
Coordinate Stores
Create/update/delete/query entities
```

### Stores

```text
Maintain shared reactive state
```

### localStorage

```text
Persist Store state between browser reloads
```

### Shared Components

```text
Render reusable UI
Receive props
Emit events
Expose slots
Contain no domain business logic
```

---

## 17. Technology Stack

FinZen Deliverable 1 uses:

```text
Vue 3
TypeScript
Vite
Vue Router
Pinia
Chart.js
Lucide Vue
localStorage
```

Vue is responsible for the reactive user interface, Vue Router provides SPA navigation and guards,
Pinia manages application state, and Services enforce the layer between Views and Stores.

---

## 18. Quality & Validation

Before merging a feature branch, the frontend should be reviewed with the project's available
quality commands:

```bash
npm run lint
npm run type-check
npm run build
```

Formatting should also follow the repository configuration.

Manual validation should cover the functionality affected by each issue, including:

```text
Authentication
Route guards
Role authorization
Create / Edit / Delete flows
Active / inactive users
Calculated balances
Dashboard calculations
Filters
Responsive layouts
Empty states
Reusable component behavior
```

Changes should remain focused on the corresponding issue and avoid unrelated refactoring.

---

## 19. Deliverable 1 Result

Deliverable 1 establishes both the architectural foundation and the main functional frontend flows
for FinZen.

The application now follows:

```text
                         FINZEN
                            |
          +-----------------+-----------------+
          |                                   |
          v                                   v
       Router                              Views
          |                                   |
   Auth / Role Guards                         |
                                              v
                                           Services
                                              |
                  +---------------------------+---------------------------+
                  |                           |                           |
                  v                           v                           v
               Stores                    Domain Logic               Calculations
                  |
                  v
             localStorage
```

The main implemented areas include:

```text
Authentication & session management
Role-based authorization
Financial Dashboard
Transaction filtering
Account management
Financial reports
Activity administration
User administration
Reusable filters
Reusable tables
Reusable charts
Reusable metric cards
Pinia persistence
```

The implementation keeps presentation, business logic, and shared state separated through the
project's core architectural rule:

```text
View → Service → Store
```

This structure provides a consistent base for future FinZen deliverables and further application
growth.