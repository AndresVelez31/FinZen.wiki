# Programming Rules & Architecture Standards

This document defines the mandatory programming rules for the current **FinZen** codebase. It reflects the architecture established by the repository and its accepted ADRs. A defect or an accidental inconsistency in the implementation does not become a rule unless an ADR explicitly accepts it.

The main dependency direction is:

```text
Views -> Services -> Stores -> localStorage
Views -> ReportAnalytics -> Domain Services
Feature components -> Services (read-only lookups when needed)
Shared components -> props / emits only
```

---

## 1. Routes and navigation (`src/router/`)

1. Every page route must use a dedicated View component.
2. Page components must end in `View`:
   - `<Entity>ShowView.vue` is the collection screen. FinZen deliberately uses `Show`, not `Index`.
   - `<Entity>FormView.vue` is shared by the create and edit routes.
   - Purpose-specific pages use names such as `DashboardView.vue`, `LoginView.vue`, or `ReportsView.vue`.
3. Use `createWebHistory(import.meta.env.BASE_URL)`.
4. Every route must define a typed `meta.title`.
5. Route names for entity actions use dot notation, such as `accounts.create` and `accounts.edit`; the collection route keeps the entity name, such as `accounts`.
6. Authentication and authorization are enforced by the dedicated `authGuard` and `adminGuard` from `src/auth/guards.ts`.
7. Administrative routes must set `meta.admin: true`. At present, the Activities and Users areas are administrative.
8. Route concerns that are not authentication concerns, such as setting the document title or validating a required `:id`, remain in the router.
9. A form that reads a route parameter must support Vue Router reusing the same component instance. Derive create/edit state from the route and reload the form reactively, following the existing `computed` plus `watch(..., { immediate: true })` pattern.
10. Use `router.push()` or `<RouterLink>` for application navigation. Do not use `window.location.href` for internal routes.

---

## 2. Domain Services (`src/services/`)

1. Domain Services are static classes. The current domain services are `AccountService`, `ActivityService`, `TransactionService`, and `UserService`.
2. CRUD method names do not repeat the entity already named by the class:

   ```typescript
   export declare class AccountService {
     static getAll(): AccountInterface[];
     static getById(id: number): AccountInterface | undefined;
     static create(dto: CreateAccountDTO): AccountInterface;
     static update(dto: UpdateAccountDTO): AccountInterface | undefined;
     static delete(id: number): void;
   }
   ```

3. Use descriptive specialized names when an operation is not generic CRUD, for example `getBalance`, `getTotalBalance`, `filterTransactions`, `updateRole`, and `toggleActive`.
4. Services are the authoritative integrity boundary. They must enforce domain validation, ownership, sanitization, and cross-entity side effects even when a View already validates the same input for immediate feedback.
5. Account, Activity, and Transaction operations must be scoped to the authenticated user. A Transaction is owned indirectly through its Account.
6. Services may read and mutate Pinia Stores. Views must not bypass a Service to read or mutate domain state.
7. Any cascading operation belongs in a Service. Confirmation text in the UI must accurately describe the side effects implemented by that Service.
8. Services must not import Vue components, build presentation objects, render HTML, or control the router.
9. Chart.js/ApexCharts configuration is presentation data and does not belong in a domain Service.

---

## 3. Authentication (`src/auth/`)

1. Session concerns are separate from the User domain service:
   - `authstore.ts` holds only `currentUserId`.
   - `AuthService.ts` owns `login`, `logout`, `getCurrentUser`, `isAuthenticated`, and `isAdmin`.
   - `guards.ts` owns route authentication and administrator checks.
2. Do not move login or session state back into `UserService` or `userstore`.
3. Views and layout components access the current session through `AuthService`, not by reading `authstore` directly.
4. Domain Services may read `useAuthStore().currentUserId` directly when applying ownership rules. This follows the established Service-to-Store dependency and avoids coupling sibling Services.
5. Authentication and administrator authorization are separate guards and must remain independently testable.

---

## 4. Views (`src/views/`)

1. Views are Vue Single File Components using `<script setup lang="ts">`. Do not use the Options API.
2. Views coordinate presentation: local form/filter state, service calls, dialogs, route navigation, and chart-specific configuration.
3. Views must not access domain or authentication Stores directly.

   ```typescript
   // Prohibited: bypasses the domain layer
   const accountStore = useAccountStore();
   accountStore.accounts.push(account);

   // Required
   AccountService.create(dto);
   ```

4. A View may perform lightweight validation for UX, such as showing required-field feedback before submission, and may normalize local input while constructing a DTO. That validation is not authoritative: the receiving Service must independently protect domain integrity and ownership.
5. Business calculations, cross-entity aggregation, ownership decisions, and cascading mutations do not belong in Views. Delegate them to a domain Service or, for the reporting use cases described below, to `ReportAnalytics`.
6. Views may map domain results into presentation-only structures, such as chart labels, datasets, colors, and component row props.
7. Prefer `computed` for derived presentation values instead of copying them into mutable refs.
8. Data screens must represent the states that genuinely apply to their operation:
   - content/success when data is available;
   - empty when a valid result contains no records;
   - error when an operation fails;
   - loading or saving only while real work is pending.

   Do not add artificial lifecycle reads or a loading state solely to force evaluation of synchronous computed values.
9. Views must display actionable failures instead of silently ignoring a failed `create`, `update`, or `delete` operation.

---

## 5. Components (`src/components/`)

Components follow different dependency rules according to their role.

### 5.1 Shared components (`src/components/shared/`)

1. Shared components are domain-agnostic presentation primitives, such as `ChartGraphic`, `EmptyState`, `RadialProgress`, `SelectorFilter`, `StatCard`, and `TableSkeleton`.
2. They receive data through typed props and communicate actions through typed emits.
3. They must not import domain Services or Stores, mutate application state, or contain entity-specific rules.
4. Define props and emits with TypeScript types:

   ```typescript
   interface Props {
     rows: number;
     columns: number;
   }

   const props = defineProps<Props>();
   const emit = defineEmits<{
     select: [id: number];
   }>();
   ```

### 5.2 Feature components (`src/components/<feature>/`)

1. Feature components may be strongly typed for their domain, as are the tables under `dashboard/`, `transactions/`, `users/`, and `reports/`.
2. Actions that require orchestration or mutation should be emitted to the owning View.
3. A feature component may use a Service for a read-only display lookup when the View would otherwise duplicate that lookup. It must not read a Store directly or move business mutations out of the Service layer.
4. New joined/read-model data should preferably be prepared by a Service when that avoids repeated per-row lookups. Do not expand the existing table lookup trade-off without evaluating that option.

### 5.3 Layout components (`src/components/layout/`)

1. Layout components may use `AuthService` for session-aware navigation.
2. `AppLayout` and `App.vue` may access `useThemeStore` directly. Theme is cross-cutting UI state with a trivial mutation and does not require a domain Service.

---

## 6. Stores and persistence

1. Use Pinia Setup Stores exclusively.

   ```typescript
   export const useTransactionStore = defineStore('transaction', () => {
     const transactions = ref<TransactionInterface[]>([]);
     return { transactions };
   });
   ```

2. Domain Stores are lean reactive state containers. They must not contain business calculations, form validation, dialogs, or router redirects.
3. Seed data belongs in `src/seeders/`, not inside Views, Services, or Store definitions.
4. `authstore` lives in `src/auth/` because it is session infrastructure, while `themestore` lives in `src/stores/` because it is global UI state.
5. `PiniaConfig.ts` is responsible for hydrating, seeding, and persisting Pinia state through the versioned storage key. Feature code must not independently duplicate that `localStorage` persistence.
6. A persisted state-shape change must either include a safe migration or intentionally bump the storage key.

---

## 7. Interfaces and DTOs

1. Domain entities have strict interfaces under `src/interfaces/`: `UserInterface`, `AccountInterface`, `ActivityInterface`, and `TransactionInterface`.
2. Interfaces define type contracts only; they contain no executable code.
3. Create and Update DTOs under `src/dtos/` derive their editable fields from the domain interface with `Omit` and `Partial` instead of duplicating those fields manually.
4. Update DTOs require `id` and make the remaining editable fields partial:

   ```typescript
   export type UpdateAccountDTO = Partial<
     Omit<AccountInterface, 'id' | 'userId' | 'createdAt' | 'updatedAt'>
   > & {
     id: number;
   };
   ```

5. UI-only shapes and query criteria are not domain entities. Keep them close to their consumer, as with `FilterOption`, `TransactionFilterCriteria`, and `SummaryRow`.
6. Do not add unused DTOs or speculative types without a real consumer.

---

## 8. Utilities and reporting analytics (`src/utils/`)

1. Utilities are pure and dependency-free by default. `Formatters` and `DateRange` accept values and return results without reading Stores or application state.
2. Constant data and type-only exports, such as `MONTH_OPTIONS` and `FilterOption`, remain plain exports; they do not need an artificial utility class.
3. `ReportAnalytics` is the one documented exception to the pure-utility rule. It is an analytics facade over `TransactionService` and `ActivityService`, not a domain Service tied one-to-one to an entity.
4. `ReportAnalytics` may perform reporting and cross-entity aggregations and may call domain Services. It must not access Stores directly, mutate domain state, use the router, or build framework-specific chart configuration.
5. Views consume the plain data returned by `ReportAnalytics` and build presentation-specific objects from it.
6. Any new exception to the normal utility dependency direction requires an explicit ADR; it must not be inferred from an unrelated implementation defect.

---

## 9. Environment configuration

1. Add an environment variable only when the value genuinely changes by deployment environment. Do not create `.env` files merely to satisfy a checklist.
2. Client-visible custom Vite variables must use the `VITE_` prefix and be read through `import.meta.env`.
3. Never place secrets in frontend environment variables: values bundled by Vite are visible to the browser.
4. If custom environment keys are introduced, commit a `.env.example` containing safe placeholder values and ignore local files that contain real deployment values.
5. Vite's built-in `import.meta.env.BASE_URL` does not by itself require a project `.env` file.

---

## 10. Review and quality policy

1. New work must preserve the dependency boundaries in this document and the latest applicable ADR.
2. Run the repository's type check, build, lint, and formatting checks before merging. Do not describe a check as passing when it still reports errors.
3. Remove dead code, unused imports, obsolete comments, and speculative abstractions.
4. A deliberate architectural trade-off must be recorded in an ADR. A bug, misleading UI message, or pre-existing lint failure is not an architectural exception.
5. When implementation, Wiki, and an accepted ADR conflict, review the dates and scope of the ADRs, correct stale documentation, and open a code fix for genuine defects.
