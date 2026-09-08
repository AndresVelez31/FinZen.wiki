<p align="center">
  <img
    src="https://raw.githubusercontent.com/wiki/AndresVelez31/FinZen/images/Logo%20FinZen.png"
    alt="FinZen Team Logo"
    width="420"
  />
</p>

# Welcome to the FinZen Project Wiki

> **FinZen** is a Vue 3 Single Page Application for managing personal accounts,
> transactions, budgets, savings goals, and financial reports.

## Current project scope

FinZen currently provides:

- Local authentication with active/inactive users and `admin`/`user` roles.
- User-scoped accounts, activities, and transactions.
- Account, activity, and transaction create/edit flows.
- A financial dashboard with current-month indicators and recent transactions.
- Monthly and annual reports using Chart.js and ApexCharts.
- Administrative activity management and user role/status management.
- Pinia state persisted in browser `localStorage` under `finzenState.v2`.

The implemented application contains **13 routes** and **10 page Views**.

## Architecture at a glance

```mermaid
flowchart LR
    Router[Vue Router + guards] --> Views
    Views --> Services[Domain Services]
    Views --> Analytics[ReportAnalytics facade]
    Analytics --> Services
    Services --> Stores[Pinia Stores]
    Stores --> Storage[localStorage]
    Layout[App / AppLayout] --> Theme[Theme Store]
    Router --> Auth[Auth module]
    Auth --> Stores
```

Views coordinate presentation state. Domain Services are authoritative for
business integrity and Store mutations. `ReportAnalytics` is the documented
analytics-facade exception that composes report data from domain Services.

## Team members

| Name | GitHub username | Role |
|---|---|---|
| **Andrés Vélez** | [@AndresVelez31](https://github.com/AndresVelez31) | Software Architect & Developer |
| **Salazar** | [@Salazar1022](https://github.com/Salazar1022) | Fullstack Developer |
| **Nathalia Valentina Cardoza Azuaje** | [@NathaliaValentinaCardozaAzuaje](https://github.com/NathaliaValentinaCardozaAzuaje) | Fullstack Developer |

## Project documentation

1. **[Deliverable 1 — Current Architecture & Scope](https://github.com/AndresVelez31/FinZen/wiki/Deliverable-1)**
   Current domain model, routes, authentication, architecture, persistence,
   Services, Stores, Views, and components.

2. **[Coding Style Guide](https://github.com/AndresVelez31/FinZen/wiki/Coding-Style-Guide)**
   Current naming, TypeScript, Vue, formatting, import, and quality conventions.

3. **[Programming Rules](https://github.com/AndresVelez31/FinZen/wiki/Programming-Rules)**
   Mandatory responsibilities and dependency boundaries for every layer.

4. **[Architecture decisions](https://github.com/AndresVelez31/FinZen/tree/main/docs/decisions)**
   Historical and current implementation decisions. When an older decision
   references a renamed or removed element, the latest accepted decision and
   current source code describe the active design.

## Technology stack

| Area | Current implementation |
|---|---|
| UI | Vue 3.5, Composition API, `<script setup lang="ts">` |
| Build | Vite 8 and TypeScript 6 |
| Routing | Vue Router 5 with HTML5 history |
| State | Pinia 4 with Setup Stores |
| Charts | Chart.js 4 and ApexCharts 7 through `vue3-apexcharts` |
| UI feedback | SweetAlert2 and `lucide-vue-next` |
| Styling | Project CSS and Tailwind CSS Vite integration |
| Quality | vue-tsc, OXLint, ESLint, and Prettier |

## Quick links

- Repository: [github.com/AndresVelez31/FinZen](https://github.com/AndresVelez31/FinZen)
- Issues and backlog: [GitHub Issues](https://github.com/AndresVelez31/FinZen/issues)
- Contribution workflow: [CONTRIBUTING.md](https://github.com/AndresVelez31/FinZen/blob/main/CONTRIBUTING.md)
