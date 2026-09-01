# Entregable — FinZen

Esta página presenta los cuatro elementos principales correspondientes al entregable del proyecto:

1. Logo del equipo.
2. Modelo verbal definitivo.
3. Diagrama de clases del dominio.
4. Diagrama de arquitectura Front-end SPA.

---

## 1. Logo del equipo

<p align="center">
  <img
    src="URL_LOGO_FINZEN_TEAM"
    alt="Logo FinZen Team"
    width="650"
  />
</p>

### Identidad del equipo

El equipo adopta la identidad **FinZen Team**, manteniendo una relación visual con el proyecto
desarrollado.

El logo combina diferentes conceptos:

- **Finanzas**, representadas mediante el símbolo monetario.
- **Crecimiento financiero**, representado mediante la gráfica ascendente.
- **Tecnología**, representada mediante los elementos de circuito.
- **Equilibrio y organización**, representados mediante las formas orgánicas que acompañan el
  símbolo principal.

La identidad busca representar un equipo orientado al desarrollo de soluciones tecnológicas para la
organización y análisis de información financiera.

---

## 2. Modelo verbal definitivo

### ¿Qué es FinZen?

**FinZen** es una aplicación web tipo **Single Page Application (SPA)** orientada a la gestión de
finanzas personales.

Su propósito es permitir que una persona pueda registrar, organizar y analizar sus movimientos
financieros desde una única aplicación, facilitando el seguimiento de ingresos, gastos, ahorros y
saldos disponibles.

El sistema permite representar diferentes fuentes de dinero mediante cuentas, clasificar los
movimientos financieros mediante actividades y registrar transacciones asociadas a dichas cuentas y
actividades.

A partir de esta información, FinZen genera indicadores y visualizaciones que permiten al usuario
comprender mejor su situación financiera.

### Problema que busca resolver

La administración de las finanzas personales suele distribuirse entre diferentes medios como:

- Aplicaciones bancarias.
- Hojas de cálculo.
- Notas personales.
- Aplicaciones de billeteras digitales.
- Registros manuales.

Esta fragmentación dificulta responder preguntas como:

- ¿Cuánto dinero tengo realmente disponible?
- ¿Cuánto he gastado durante el mes?
- ¿Cuánto dinero he recibido?
- ¿En qué actividades estoy gastando más?
- ¿Cómo han evolucionado mis gastos durante los últimos meses?
- ¿Cuál es el saldo actual de cada una de mis cuentas?

FinZen busca centralizar esta información dentro de una única aplicación.

### Objetivo general

Desarrollar una SPA que permita administrar información financiera personal mediante cuentas,
actividades y transacciones, proporcionando herramientas de consulta, organización y análisis de
los movimientos económicos del usuario.

### Alcance del proyecto

El alcance actual de FinZen comprende las siguientes funcionalidades.

#### Autenticación

El sistema permite iniciar sesión mediante:

- Correo electrónico.
- Contraseña.

Además, distingue entre dos roles:

```text
user
admin
```

Los usuarios que se encuentran inactivos no pueden autenticarse.

#### Gestión de cuentas

Cada usuario puede administrar diferentes cuentas financieras.

Entre los tipos manejados se encuentran:

```text
Cuenta corriente
Cuenta de ahorros
Efectivo
Billetera digital
Inversión
```

Las cuentas mantienen un saldo base y FinZen calcula dinámicamente su saldo actual teniendo en
cuenta las transacciones asociadas.

#### Gestión de actividades

Las actividades permiten clasificar los movimientos financieros.

Ejemplos:

```text
Alimentación
Transporte
Entretenimiento
Servicios públicos
Salud
Ahorro
```

Cada actividad puede contener información como:

- Nombre.
- Tipo.
- Color.
- Monto objetivo.

#### Gestión de transacciones

Una transacción representa un movimiento financiero.

Cada transacción se relaciona con:

```text
una cuenta
+
una actividad
```

y contiene información como:

- Tipo.
- Monto.
- Fecha.
- Descripción.

Los tipos manejados permiten representar:

```text
income
expense
savings
```

#### Dashboard financiero

El Dashboard presenta un resumen de la situación financiera del usuario.

Incluye:

- Balance total.
- Ingresos del mes.
- Gastos del mes.
- Cantidad de transacciones del mes.
- Tendencia de gastos de los últimos seis meses.
- Cinco transacciones más recientes.

#### Reportes

FinZen permite analizar la información financiera mediante indicadores y gráficos relacionados con:

- Ingresos.
- Gastos.
- Balance neto.
- Gastos por actividad.
- Tendencia financiera.
- Periodos determinados.

#### Administración de usuarios

Los usuarios con rol:

```text
admin
```

pueden administrar los usuarios registrados en la plataforma.

Esto incluye:

- Consultar usuarios.
- Consultar correo.
- Consultar rol.
- Consultar estado.
- Cambiar roles.
- Activar usuarios.
- Desactivar usuarios.

### Actores involucrados

El sistema contempla principalmente dos actores.

#### Usuario

Es la persona que utiliza FinZen para administrar su información financiera.

Puede:

- Iniciar sesión.
- Consultar el Dashboard.
- Administrar sus cuentas.
- Registrar transacciones.
- Consultar movimientos.
- Consultar reportes.
- Analizar su información financiera.

#### Administrador

El administrador puede realizar las operaciones generales del sistema y adicionalmente cuenta con
funciones administrativas.

Puede:

- Administrar usuarios.
- Cambiar roles.
- Activar o desactivar usuarios.
- Administrar actividades.
- Acceder a rutas administrativas.

### Beneficio de la propuesta

FinZen busca ofrecer una visión centralizada de las finanzas personales.

La información se relaciona de la siguiente manera:

```text
Cuentas
   +
Transacciones
   +
Actividades
   ↓
Información financiera organizada
   ↓
Indicadores y reportes
```

Los principales beneficios de la propuesta son:

- Mejor organización financiera.
- Seguimiento de ingresos y gastos.
- Visualización del saldo actual de las cuentas.
- Clasificación de movimientos.
- Análisis histórico mediante gráficos.
- Centralización de la información financiera.
- Mayor facilidad para identificar patrones de gasto.

### Alcance técnico

FinZen está desarrollado como:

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

En el alcance actual no existe un Backend/API remoto.

La aplicación mantiene su información mediante:

```text
Pinia
+
localStorage
```

Por tanto, la persistencia se realiza actualmente dentro del navegador.

Quedan fuera del alcance actual:

- Backend remoto.
- Base de datos alojada en un servidor.
- Sincronización entre dispositivos.
- Integración automática con entidades bancarias.
- Transferencias bancarias reales.
- Procesamiento de pagos.
- Autenticación mediante proveedores externos.

---

## 3. Diagrama de clases

El modelo de dominio de FinZen está compuesto por cuatro entidades principales:

```text
User
Account
Activity
Transaction
```

### Diagrama de clases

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

### Relaciones del dominio

#### User — Account

```text
User 1 ─────── 0..* Account
```

Un usuario puede poseer múltiples cuentas.

Cada cuenta pertenece a un usuario mediante:

```text
Account.userId
```

#### User — Activity

```text
User 1 ─────── 0..* Activity
```

Un usuario puede tener múltiples actividades.

Cada actividad pertenece a un usuario mediante:

```text
Activity.userId
```

#### Account — Transaction

```text
Account 1 ─────── 0..* Transaction
```

Una cuenta puede contener múltiples transacciones.

La relación se establece mediante:

```text
Transaction.accountId
```

#### Activity — Transaction

```text
Activity 1 ─────── 0..* Transaction
```

Una actividad puede clasificar múltiples transacciones.

La relación se establece mediante:

```text
Transaction.activityId
```

### Representación general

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

---

## 4. Diagrama de arquitectura

FinZen está desarrollado como una **Single Page Application (SPA)** utilizando Vue 3 y TypeScript.

La arquitectura del Front-end mantiene una separación entre las diferentes responsabilidades del
sistema.

<p align="center">
  <img
    src="URL_DIAGRAMA_ARQUITECTURA_FINZEN"
    alt="Diagrama de arquitectura Front-end FinZen"
    width="1100"
  />
</p>

### Relación Cliente — Servidor

El cliente puede acceder a FinZen desde diferentes dispositivos:

```text
Computador
Teléfono
Tablet
```

utilizando un navegador web.

La comunicación inicial se realiza mediante:

```text
HTTPS Request
      ↓
Servidor
      ↓
HTTPS Response
```

El servidor entrega los archivos necesarios para ejecutar la SPA:

```text
HTML
CSS
JavaScript
Assets
```

Una vez cargada, la mayor parte de la ejecución ocurre dentro del navegador.

En el alcance actual no existe un Backend/API encargado de procesar la información financiera.

---

### Router

La navegación de la SPA es administrada por:

```text
src/router/index.ts
```

Vue Router determina qué View debe renderizarse dependiendo de la URL solicitada.

Ejemplos:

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

Además, el Router aplica los controles de:

```text
Autenticación
Autorización por rol
```

---

### View Layer

Las Views representan las diferentes páginas de FinZen.

Ejemplos:

```text
LoginView.vue
DashboardView.vue
TransactionsView.vue
AccountsIndexView.vue
ReportsView.vue
ActivitiesIndexView.vue
UsersIndexView.vue
```

Sus responsabilidades principales son:

- Renderizar información.
- Capturar las acciones del usuario.
- Manejar estado local de presentación.
- Utilizar datos reactivos.
- Llamar métodos de los Services.
- Utilizar componentes reutilizables.

---

### Shared Components

Los componentes reutilizables se encuentran en:

```text
src/components/shared/
```

Entre ellos:

```text
GenericTable.vue
SelectorFilter.vue
StatCard.vue
ChartGraphic.vue
```

Los componentes reciben datos desde las Views y se encargan exclusivamente de representar la
interfaz.

Por ejemplo:

```text
GenericTable
      ↓
Renderiza tablas reutilizables

SelectorFilter
      ↓
Renderiza controles de filtrado

StatCard
      ↓
Representa indicadores

ChartGraphic
      ↓
Renderiza gráficos
```

Los componentes compartidos no contienen lógica específica del dominio.

---

### Interfaces

Las interfaces se encuentran en:

```text
src/interfaces/
```

Definen los contratos principales de las entidades del dominio.

Ejemplos:

```text
UserInterface.ts
AccountInterface.ts
ActivityInterface.ts
TransactionInterface.ts
```

---

### DTOs

Los DTOs se encuentran en:

```text
src/dtos/
```

Permiten definir los datos necesarios para operaciones de creación y actualización.

Ejemplos:

```text
CreateAccountDTO.ts
UpdateAccountDTO.ts

CreateTransactionDTO.ts
UpdateTransactionDTO.ts
```

---

### Service Layer

Los Services contienen la lógica de negocio.

Actualmente FinZen utiliza:

```text
UserService.ts
AccountService.ts
TransactionService.ts
ActivityService.ts
ReportService.ts
```

Sus responsabilidades incluyen:

- Consultar información.
- Validar datos.
- Crear entidades.
- Modificar entidades.
- Eliminar entidades.
- Realizar cálculos.
- Coordinar diferentes Stores.

La relación principal es:

```text
View
 ↓
Service
```

Las Views no acceden directamente a los Stores.

---

### Store Layer

El estado global y reactivo es administrado mediante **Pinia**.

Los principales Stores son:

```text
userstore.ts
accountstore.ts
activitystore.ts
transactionstore.ts
```

Conceptualmente:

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

Los Services consultan o modifican estos Stores dependiendo de la operación requerida.

---

### Persistencia con localStorage

El estado de Pinia se sincroniza con:

```text
localStorage
```

Esto permite que la información permanezca después de recargar el navegador.

El flujo puede representarse como:

```text
Stores
  ↕
localStorage
```

Al iniciar la aplicación:

```text
¿Existe información persistida?
        |
    +---+---+
    |       |
   NO      SÍ
    |       |
    v       v
Seeders   localStorage
    \       /
     \     /
      v   v
      Stores
```

---

### Arquitectura por capas

La regla principal utilizada por FinZen es:

```text
View
 ↓
Service
 ↓
Store
 ↓
localStorage
```

Las responsabilidades se separan de la siguiente manera:

| Capa | Responsabilidad |
|---|---|
| View | Interfaz, interacción del usuario y estado de presentación |
| Components | Elementos visuales reutilizables |
| Interfaces / DTOs | Contratos de datos |
| Service | Lógica de negocio y operaciones |
| Store | Estado reactivo compartido |
| localStorage | Persistencia local |

---

### Ejemplo: consultar cuentas

```text
Usuario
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
Interfaz
```

---

### Ejemplo: calcular el saldo de una cuenta

```text
AccountsIndexView
       ↓
AccountService.getAccountBalance(id)
       ↓
AccountStore
       +
TransactionStore
       ↓
Balance calculado
       ↓
AccountsIndexView
```

---

### Ejemplo: crear una cuenta

```text
Usuario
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

### Ejemplo: autenticación

```text
Usuario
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

## Resumen del entregable

| Elemento | Resultado |
|---|---|
| **Logo del equipo** | Identidad visual de FinZen Team |
| **Modelo verbal definitivo** | Definición del proyecto, problema, alcance, actores y beneficios |
| **Diagrama de clases** | Modelo de dominio con `User`, `Account`, `Activity` y `Transaction` |
| **Diagrama de arquitectura** | Arquitectura SPA organizada mediante Vue Router, Views, Components, Services, Stores y persistencia local |

FinZen se plantea como una solución para centralizar y facilitar la gestión de finanzas personales
mediante una SPA modular, reactiva y organizada, manteniendo una separación clara entre
presentación, lógica de negocio y estado compartido.