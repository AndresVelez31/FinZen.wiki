# Coding Style Guide

This guide records the conventions used by the current FinZen codebase. Run
all commands from `frontend/` unless stated otherwise.

## 1. Naming conventions

| Category | Convention | Current examples |
|---|---|---|
| Classes and Services | PascalCase | `AccountService`, `AuthService`, `ReportAnalytics` |
| Domain interfaces | PascalCase + `Interface` | `AccountInterface`, `TransactionInterface` |
| Mutation DTOs | PascalCase + `DTO` | `CreateAccountDTO`, `UpdateTransactionDTO` |
| Collection Views | plural domain + `ShowView.vue` | `AccountsShowView.vue`, `UsersShowView.vue` |
| Create/edit Views | singular domain + `FormView.vue` | `AccountFormView.vue`, `ActivityFormView.vue` |
| Standalone Views | descriptive PascalCase + `View.vue` | `LoginView.vue`, `DashboardView.vue`, `ReportsView.vue` |
| Vue components | PascalCase | `ChartGraphic.vue`, `TransactionsTable.vue` |
| Setup Store files | lowercase domain + `store.ts` | `accountstore.ts`, `themestore.ts`, `authstore.ts` |
| Store composables | `use[Domain]Store` | `useAccountStore`, `useAuthStore` |
| Seeder files/values | lowercase file, camelCase value | `accountseeder.ts`, `accountSeeder` |
| Variables/functions | descriptive camelCase | `currentUser`, `formatToCOP()` |
| Immutable module constants | UPPER_SNAKE_CASE | `STORAGE_KEY`, `MONTH_OPTIONS`, `ROUTES_REQUIRING_ID` |
| CSS classes | kebab-case | `page-header`, `row-actions` |

Service CRUD methods do not repeat the entity name because the class already
provides that context:

```typescript
AccountService.getAll();
AccountService.getById(id);
AccountService.create(createAccountDTO);
AccountService.update(updateAccountDTO);
AccountService.delete(id);
```

Use specific names for non-CRUD operations, such as `getBalance`,
`getTotalBalance`, `filterTransactions`, `updateRole`, and `toggleActive`.

## 2. TypeScript conventions

### Strict compiler options

`tsconfig.app.json` extends Vue's DOM strict configuration and explicitly uses:

- `noUncheckedIndexedAccess: true`
- `exactOptionalPropertyTypes: true`
- `verbatimModuleSyntax: true`
- `isolatedModules: true`
- `noEmit: true`

Do not introduce `any` without a documented interoperability reason. Prefer
domain interfaces, local presentation interfaces, generics, or `unknown` with
safe narrowing.

### Type-only imports

Use `import type` for contracts. Source imports keep the `.js` suffix expected
by the project's ESM/TypeScript setup:

```typescript
import type { TransactionInterface } from '@/interfaces/TransactionInterface.js';
import { TransactionService } from '@/services/TransactionService.js';
```

### DTOs derived from domain interfaces

Create DTOs omit generated and ownership fields as appropriate. Update DTOs
make editable fields optional while keeping `id` required:

```typescript
export type CreateAccountDTO = Omit<
  AccountInterface,
  'id' | 'userId' | 'createdAt' | 'updatedAt'
>;

export type UpdateAccountDTO = Partial<
  Omit<AccountInterface, 'id' | 'userId' | 'createdAt' | 'updatedAt'>
> & {
  id: number;
};
```

DTOs that represent operation results may define their own explicit contract;
the derivation rule applies to entity mutation DTOs.

## 3. Vue conventions

- Use Single File Components with `<script setup lang="ts">`.
- Use the Composition API (`ref`, `computed`, and `watch`).
- Keep route/page components under `src/views/`.
- Use one `FormView` for both create and edit modes when the fields and layout
  are shared.
- Use `computed` for derived presentation values instead of duplicating them
  in mutable state.
- Type props and emits with TypeScript generic declarations.
- Keep chart-library configuration in the consuming View; analytics methods
  return plain domain/report data.
- User-facing copy is currently Spanish; source-code identifiers are English.

Views may perform lightweight required-field validation to provide immediate
feedback. Domain Services remain authoritative: they validate integrity,
sanitize persisted strings, enforce ownership, and perform mutations.

## 4. Layer-specific style

### Services

- Implement domain and authentication Services as classes with static methods.
- Use guard clauses and descriptive parameter names.
- Throw for invalid domain state when the calling flow expects exceptions;
  authentication returns its documented discriminated result.
- Services may import Stores, interfaces, DTOs, and pure utilities, but never
  Vue components.

### Stores

- Use Pinia Setup Store syntax.
- Keep Stores as small reactive state containers.
- Do not add domain validation, routing, or report calculations to Stores.

### Utilities and analytics

`Formatters` and `DateRange` are pure utilities. `ReportAnalytics` is an
explicitly documented exception: it is an analytics facade located under
`src/utils/` that composes domain Services and performs report aggregations.
It must not mutate Stores directly or return Chart.js/ApexCharts configuration.

### Components

- `src/components/shared/` contains domain-agnostic presentation primitives;
  they receive prepared values through props and communicate through emits or
  slots.
- View-specific component folders may use domain interfaces and Services for
  display lookups when documented, as the transaction table components do.
- Layout components may coordinate navigation, authentication, and UI-only
  theme state.

## 5. Formatting

The active `.prettierrc.json` is:

```json
{
  "semi": true,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "all",
  "tabWidth": 2
}
```

Format the source tree with:

```bash
npm run format
```

The current script writes files under `src/`; it does not format every file in
the `frontend/` directory.

## 6. Quality commands

The package scripts are:

```bash
npm run type-check  # vue-tsc --build
npm run lint        # OXLint, then ESLint; both run with --fix
npm run format      # Prettier writes src/
npm run build       # type-check and Vite production build
```

For a read-only local review, use:

```bash
npx oxlint .
npx eslint . --no-cache
npx prettier --check src/
npx vue-tsc --noEmit --composite false --incremental false -p tsconfig.app.json
```

Do not claim a clean quality gate unless all required checks pass. At the
2026-09-08 documentation review baseline, vue-tsc and OXLint pass, while
ESLint reports 8 errors and Prettier reports 58 source files requiring
formatting. These are tracked implementation debts, not alternative style
rules.

## 7. Clean-code principles

1. Give each class, function, and component one clear responsibility.
2. Prefer guard clauses over deeply nested conditionals.
3. Remove unused code and stale generated artifacts.
4. Keep comments focused on intent, trade-offs, or non-obvious behavior.
5. Keep presentation transformations separate from domain calculations.
6. Update this Wiki and the relevant decision record whenever an architectural
   exception or naming convention changes.
