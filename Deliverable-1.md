# Deliverable — FinZen

This page presents the four main elements required for the project deliverable:

1. Team logo.
2. Final verbal model.
3. Domain class diagram.
4. Front-end SPA architecture diagram.

---

## 1. Team Logo

<p align="center">
  <img
    src="https://raw.githubusercontent.com/wiki/AndresVelez31/FinZen/images/Logo%20FinZen.png"
    alt="FinZen Team Logo"
    width="650"
  />
</p>

### Team Identity

The team adopts the identity **FinZen Team**, maintaining a visual relationship with the project being developed.

The logo combines several concepts:

- **Finance**, represented through the monetary symbol.
- **Financial growth**, represented through the upward trend line.
- **Technology**, represented through circuit-inspired elements.
- **Balance and organization**, represented through the organic shapes surrounding the main symbol.

The identity represents a development team focused on building technological solutions for organizing and analyzing financial information.

---

## 2. Final Verbal Model

### What is FinZen?

**FinZen** is a **Single Page Application (SPA)** designed for personal finance management.

Its purpose is to allow users to register, organize, and analyze their financial movements from a single application, making it easier to track income, expenses, savings, and available balances.

The system allows users to represent different sources of money through accounts, classify financial movements through activities, and register transactions associated with those accounts and activities.

Based on this information, FinZen generates indicators and visualizations that help users better understand their financial situation.

---

### Problem to Solve

Personal finances are often managed across multiple tools, such as:

- Banking applications.
- Spreadsheets.
- Personal notes.
- Digital wallet applications.
- Manual records.

This fragmentation makes it difficult to answer questions such as:

- How much money do I actually have available?
- How much have I spent this month?
- How much income have I received?
- Which activities generate most of my expenses?
- How have my expenses changed over the last few months?
- What is the current balance of each account?

FinZen aims to centralize this information in a single application.

---

### General Objective

Develop a SPA that allows users to manage personal financial information through accounts, activities, and transactions, providing tools for consultation, organization, and analysis of financial movements.

---

### Project Scope

The current FinZen scope includes the following functionality.

#### Authentication

The system allows users to log in using:

- Email.
- Password.

The application distinguishes between two roles:

```text
user
admin
```

Inactive users are not allowed to authenticate.

---

#### Account Management

Each user can manage different financial accounts.

Supported account types include:

```text
Checking account
Savings account
Cash
Digital wallet
Investment
```

Accounts store a base balance, while FinZen dynamically calculates the current balance based on associated transactions.

---

#### Activity Management

Activities represent categories used to classify financial movements.

Examples include:

```text
Food
Transportation
Entertainment
Utilities
Health
Savings
```

Each activity can contain information such as:

- Name.
- Type.
- Color.
- Target amount.

---

#### Transaction Management

A transaction represents a financial movement.

Each transaction is associated with:

```text
one account
+
one activity
```

and contains information such as:

- Type.
- Amount.
- Date.
- Description.

The transaction types used by the system are:

```text
income
expense
savings
```

---

#### Financial Dashboard

The Dashboard provides a summary of the user's financial situation.

It includes:

- Total balance.
- Current-month income.
- Current-month expenses.
- Current-month transaction count.
- Expense trend for the last six months.
- Five most recent transactions.

---

#### Reports

FinZen provides financial analysis through indicators and charts related to:

- Income.
- Expenses.
- Net balance.
- Expenses by activity.
- Financial trends.
- Selected periods.

---

#### User Administration

Users with the:

```text
admin
```

role can manage registered users.

Administrative functionality includes:

- Viewing users.
- Viewing email addresses.
- Viewing roles.
- Viewing active status.
- Changing roles.
- Activating users.
- Deactivating users.

---

### Actors

The system mainly defines two actors.

#### User

The User uses FinZen to manage personal financial information.

A User can:

- Log in.
- View the Dashboard.
- Manage accounts.
- Register transactions.
- View financial movements.
- View reports.
- Analyze financial information.

---

#### Administrator

The Administrator has access to the regular system functionality and additional administrative features.

An Administrator can:

- Manage users.
- Change roles.
- Activate or deactivate users.
- Manage activities.
- Access administrative routes.

---

### Benefits of the Proposal

FinZen aims to provide a centralized view of personal finances.

The information is related as follows:

```text
Accounts
   +
Transactions
   +
Activities
   ↓
Organized financial information
   ↓
Indicators and reports
```

The main benefits are:

- Better financial organization.
- Income and expense tracking.
- Current account balance visualization.
- Financial movement classification.
- Historical analysis through charts.
- Financial information centralization.
- Easier identification of spending patterns.

---

### Technical Scope

FinZen is developed as:

```text
SPA
+
Vue 3
+
TypeScript
+
Vue Router
+
Pinia
```

The current project scope does not include a remote Backend/API.

The application stores its information through:

```text
Pinia
+
localStorage
```

Therefore, persistence currently takes place inside the user's browser.

The following features are outside the current scope:

- Remote Backend.
- Server-side database.
- Cross-device synchronization.
- Automatic banking integration.
- Real banking transfers.
- Payment processing.
- External authentication providers.

---

## 3. Class Diagram

The FinZen domain model is composed of four main entities:

```text
User
Account
Activity
Transaction
```

### Class Diagram

```mermaid
classDiagram

    class User {
        +number id
        +string name
        +string email
        +string password
        +string role
        +boolean active
        +string createdAt
        +string updatedAt
    }

    class Account {
        +number id
        +number userId
        +string name
        +string type
        +number balance
        +string createdAt
        +string updatedAt
    }

    class Activity {
        +number id
        +number userId
        +string name
        +string color
        +string type
        +number targetAmount
        +string createdAt
        +string updatedAt
    }

    class Transaction {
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

    User "1" --> "0..*" Account : owns
    User "1" --> "0..*" Activity : owns
    Account "1" --> "0..*" Transaction : contains
    Activity "1" --> "0..*" Transaction : classifies
```

### Domain Relationships

#### User — Account

```text
User 1 ─────── 0..* Account
```

A User can own multiple Accounts.

Each Account belongs to one User through:

```text
Account.userId
```

---

#### User — Activity

```text
User 1 ─────── 0..* Activity
```

A User can own multiple Activities.

Each Activity belongs to one User through:

```text
Activity.userId
```

---

#### Account — Transaction

```text
Account 1 ─────── 0..* Transaction
```

An Account can contain multiple Transactions.

The relationship is defined through:

```text
Transaction.accountId
```

---

#### Activity — Transaction

```text
Activity 1 ─────── 0..* Transaction
```

An Activity can classify multiple Transactions.

The relationship is defined through:

```text
Transaction.activityId
```

---

### General Domain Representation

```text
                 USER
                /    \
               /      \
              v        v
         ACCOUNT     ACTIVITY
              \        /
               \      /
                v    v
              TRANSACTION
```

`Transaction` is the main financial movement entity and connects an Account with an Activity.

---

## 4. Architecture Diagram

FinZen is developed as a **Single Page Application (SPA)** using Vue 3 and TypeScript.

The Front-end architecture separates the different responsibilities of the application.

<p align="center">
  <img
    src="URL_FINZEN_ARCHITECTURE_DIAGRAM"
    alt="FinZen Front-end Architecture Diagram"
    width="1100"
  />
</p>

---

### Client — Server Relationship

The client can access FinZen from different devices:

```text
Desktop computer
Mobile phone
Tablet
```

through a web browser.

The initial communication follows:

```text
HTTPS Request
      ↓
Server
      ↓
HTTPS Response
```

The server delivers the files required to run the SPA:

```text
HTML
CSS
JavaScript
Assets
```

Once the application is loaded, most of the execution takes place inside the browser.

The current project scope does not include a Backend/API responsible for processing financial data.

---

### Router

SPA navigation is managed by:

```text
src/router/index.ts
```

Vue Router determines which View must be rendered according to the requested URL.

Examples:

```text
/
        → DashboardView.vue

/accounts
        → AccountsIndexView.vue

/transactions
        → TransactionsView.vue

/reports
        → ReportsView.vue

/users
        → UsersIndexView.vue
```

The Router also applies:

```text
Authentication
Role-based authorization
```

---

### View Layer

Views represent the different application pages.

Examples:

```text
LoginView.vue
DashboardView.vue
TransactionsView.vue
AccountsIndexView.vue
ReportsView.vue
ActivitiesIndexView.vue
UsersIndexView.vue
```

Their main responsibilities are:

- Rendering information.
- Handling user interactions.
- Managing local presentation state.
- Using reactive data.
- Calling Service methods.
- Using reusable components.

---

### Shared Components

Reusable components are located under:

```text
src/components/shared/
```

Current reusable components include:

```text
GenericTable.vue
SelectorFilter.vue
StatCard.vue
ChartGraphic.vue
RadialProgress.vue
```

Shared components receive data from Views and are responsible only for presentation.

For example:

```text
GenericTable
      ↓
Renders reusable tables

SelectorFilter
      ↓
Renders reusable filter controls

StatCard
      ↓
Displays metrics

ChartGraphic
      ↓
Renders charts

RadialProgress
      ↓
Renders a gauge-style radial progress chart
```

`RadialProgress.vue` wraps **ApexCharts** (via `vue3-apexcharts`) instead of Chart.js, since it
offers a native radial-bar/gauge chart type that Chart.js does not. It is used for savings-goal
completion in `ReportsView.vue` and takes a `value` (0-100), `label`, `color`, and `height` — it
has no knowledge of Activities or savings targets, the parent View computes the percentage.
This makes ApexCharts the project's second JavaScript visual library, alongside the mandatory
Chart.js.

Shared components must not contain domain-specific business logic.

---

### Interfaces

Interfaces are located under:

```text
src/interfaces/
```

They define the main domain contracts.

Examples:

```text
UserInterface.ts
AccountInterface.ts
ActivityInterface.ts
TransactionInterface.ts
```

---

### DTOs

DTOs are located under:

```text
src/dtos/
```

They define the data required for create and update operations.

Examples:

```text
CreateAccountDTO.ts
UpdateAccountDTO.ts

CreateTransactionDTO.ts
UpdateTransactionDTO.ts
```

---

### Service Layer

Services contain the application's business logic.

FinZen currently uses:

```text
UserService.ts
AccountService.ts
TransactionService.ts
ActivityService.ts
ReportService.ts
```

Their responsibilities include:

- Querying data.
- Validating information.
- Creating entities.
- Updating entities.
- Deleting entities.
- Performing calculations.
- Coordinating multiple Stores.

The main dependency rule is:

```text
View
 ↓
Service
```

Views do not directly access Stores.

---

### Store Layer

Global reactive state is managed using **Pinia**.

The main Stores are:

```text
userstore.ts
accountstore.ts
activitystore.ts
transactionstore.ts
```

Conceptually:

```text
UserStore
├── users[]
└── currentUserId

AccountStore
└── accounts[]

ActivityStore
└── activities[]

TransactionStore
└── transactions[]
```

Services query or modify these Stores depending on the required operation.

---

### localStorage Persistence

Pinia state is synchronized with:

```text
localStorage
```

This allows data to remain available after a browser reload.

The general flow is:

```text
Stores
  ↕
localStorage
```

When the application starts:

```text
Does persisted state exist?
        |
    +---+---+
    |       |
   NO      YES
    |       |
    v       v
Seeders   localStorage
    \       /
     \     /
      v   v
      Stores
```

---

### Layered Architecture

The main FinZen architecture rule is:

```text
View
 ↓
Service
 ↓
Store
 ↓
localStorage
```

Responsibilities are separated as follows:

| Layer | Responsibility |
|---|---|
| View | UI, user interaction, and presentation state |
| Components | Reusable visual elements |
| Interfaces / DTOs | Data contracts |
| Service | Business logic and operations |
| Store | Shared reactive state |
| localStorage | Local persistence |

---

### Example: Get Accounts

```text
User
   ↓
AccountsIndexView
   ↓
AccountService.getAccounts()
   ↓
AccountStore
   ↓
AccountService
   ↓
AccountsIndexView
   ↓
UI
```

---

### Example: Calculate Account Balance

```text
AccountsIndexView
       ↓
AccountService.getAccountBalance(id)
       ↓
AccountStore
       +
TransactionStore
       ↓
Calculated balance
       ↓
AccountsIndexView
```

---

### Example: Create Account

```text
User
   ↓
AccountFormView
   ↓
AccountService.createAccount()
   ↓
AccountStore
   ↓
Pinia
   ↓
localStorage
```

---

### Example: Authentication

```text
User
   ↓
LoginView
   ↓
UserService.login()
   ↓
UserStore
   ↓
currentUserId
   ↓
Vue Router
   ↓
Dashboard
```

---

## Deliverable Summary

| Element | Result |
|---|---|
| **Team Logo** | FinZen Team visual identity |
| **Final Verbal Model** | Project definition, problem, scope, actors, and benefits |
| **Class Diagram** | Domain model containing `User`, `Account`, `Activity`, and `Transaction` |
| **Architecture Diagram** | SPA architecture based on Vue Router, Views, Components, Services, Stores, and local persistence |

FinZen is proposed as a solution for centralizing and simplifying personal finance management through a modular and reactive SPA while maintaining a clear separation between presentation, business logic, and shared application state.
