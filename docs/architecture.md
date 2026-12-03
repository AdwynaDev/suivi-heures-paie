
<a name="top"></a>

<div align="center">

# ◈ Application Architecture

### Suivi Heures & Paie

*Technical architecture & system design*

![Architecture](https://img.shields.io/badge/Architecture-Low--Code-7950B5?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-AppSheet-17131F?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-7950B5?style=for-the-badge)

[README](../README.md) · [CHANGELOG](../CHANGELOG.md) · [TESTING](../TESTING.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[System architecture](#system) ·
[Application layers](#layers) ·
[Data flow](#data-flow)

[Business logic](#logic) ·
[Interface](#interface) ·
[Security](#security) ·
[Design decisions](#decisions) ·
[Limitations](#limitations) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Architecture overview

Suivi Heures & Paie is a low-code application
designed to centralize working time management,
contract monitoring and payroll estimation.

The architecture relies on the native capabilities
of AppSheet and Google Sheets.

The project does not require a custom application
server, a manually developed REST API or a SQL database.

### Architectural objectives

- Centralize administrative information.
- Separate data storage from business calculations.
- Maintain consistent relationships between records.
- Automate recurring calculations.
- Provide readable financial estimates.
- Distinguish confirmed information from estimates.
- Protect personal and financial information.
- Provide a mobile-oriented user experience.

| Indicator | Value |
| :--- | ---: |
| Data tables | 3 |
| AppSheet columns | 93 |
| Physical spreadsheet columns | 33 |
| Primary application views | 4 |
| Validated manual functional checks | 18 |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="system"></a>

## 02 — System architecture

```mermaid
flowchart TD
    U["Authenticated user"]
    UI["AppSheet interface"]
    BL["AppSheet business logic"]
    SYNC["AppSheet synchronization"]
    GS["Google Sheets storage"]

    U <--> UI
    UI <--> BL
    BL <--> SYNC
    SYNC <--> GS

    GS --- C["Contrats"]
    GS --- H["Heures"]
    GS --- M["Suivi mensuel"]
```

### Main components

| Component | Responsibility |
| :--- | :--- |
| User | Data entry and consultation |
| AppSheet interface | Forms, views and navigation |
| AppSheet expressions | Business rules and calculations |
| AppSheet actions | Record management |
| Synchronization | Data exchange with Google Sheets |
| Google Sheets | Persistent structured data |
| Google authentication | User authentication |

This diagram represents the logical architecture
of the application rather than the internal
infrastructure of Google's services.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="layers"></a>

## 03 — Application layers

The application can be described through four
logical layers.

```mermaid
flowchart TD
    A["Presentation layer"]
    B["Business logic layer"]
    C["Data access and synchronization"]
    D["Data storage layer"]

    A <--> B
    B <--> C
    C <--> D
```

### 3.1 — Presentation layer

Implemented using AppSheet views and forms.

Responsibilities:

- Display administrative information.
- Collect user input.
- Present calculated values.
- Display contextual warnings.
- Provide navigation between application modules.
- Expose record management actions.

### 3.2 — Business logic layer

Implemented using AppSheet expressions,
calculated columns and virtual columns.

Responsibilities:

- Working time calculation.
- Break deduction.
- Overnight shift detection.
- Calendar month allocation.
- Contractual working time aggregation.
- Payroll estimation.
- Previous-month variable remuneration.
- Dynamic status generation.
- Formatted monthly summaries.

### 3.3 — Data access layer

Managed through native AppSheet data
connections and synchronization mechanisms.

Responsibilities:

- Read spreadsheet records.
- Persist authorized changes.
- Associate related records.
- Synchronize application data.
- Support native CRUD operations.

No custom data access API is implemented.

### 3.4 — Data storage layer

Implemented using Google Sheets.

Responsibilities:

- Store physical records.
- Maintain monthly contract parameters.
- Store work schedules.
- Maintain monthly summary keys.
- Preserve entered salary reference values.

The logical layers are conceptual boundaries.
They are not independently deployed software services.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="data-flow"></a>

## 04 — Data architecture and flow

### 4.1 — Table organization

| Table | Physical columns | AppSheet columns |
| :--- | ---: | ---: |
| Contrats | 16 | 57 |
| Heures | 15 | 26 |
| Suivi mensuel | 2 | 10 |
| **Total** | **33** | **93** |

AppSheet column counts include physical,
virtual and system-generated columns.

### 4.2 — Logical relationships

```mermaid
flowchart LR
    H["Heures"]
    C["Contrats"]
    M["Suivi mensuel"]

    H -->|"Contract reference"| C
    H -->|"Monthly working time aggregation"| M
    H -->|"Completed hours and premiums"| C
    C -->|"Previous-month variables"| C
```

#### Contrats

Stores monthly contractual parameters
and supports remuneration calculations.

The monthly key is represented using
the `YYYY-MM` format.

#### Heures

Stores individual working time records.

Each record has a unique identifier and
contains schedule information, break duration,
work status and premium-related information.

The `Mois contrat` column provides
a reference to the contract table.

#### Suivi mensuel

Stores monthly identifiers and display labels.

Calculated fields aggregate completed
and planned working time.

Monthly aggregation uses expressions
rather than a custom SQL query engine.

### 4.3 — Record lifecycle

```mermaid
flowchart TD
    A["User opens entry form"]
    B["User enters schedule information"]
    C["AppSheet field validation"]
    D{"Input accepted?"}
    E["Save record"]
    F["Synchronize data"]
    G["Update calculated indicators"]
    H["Display validation feedback"]

    A --> B
    B --> C
    C --> D
    D -->|Yes| E
    D -->|No| H
    H --> B
    E --> F
    F --> G
```

The workflow illustrates the expected logical
record lifecycle.

Actual calculation and synchronization timing
depends on AppSheet configuration and behavior.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="logic"></a>

## 05 — Business logic architecture

### 5.1 — Working time calculation

```mermaid
flowchart TD
    A["Start and end times"]
    B["Break duration"]
    C["Working time"]
    D["Midnight detection"]
    E["Hours before midnight"]
    F["Hours after midnight"]
    G["Monthly allocation"]

    A --> C
    B --> C
    A --> D
    C --> E
    D --> E
    D --> F
    B --> E
    B --> F
    E --> G
    F --> G
```

The application supports shifts that begin
on one day and end on the following day.

Working time is allocated to the corresponding
calendar month when a shift crosses a month boundary.

### 5.2 — Contract monitoring

```mermaid
flowchart TD
    A["Contractual hours"]
    B["Completed working hours"]
    C["Contract balance"]
    D["Additional working hours"]
    E["Completion percentage"]
    F["Visual progress indicator"]

    A --> C
    B --> C
    A --> D
    B --> D
    A --> E
    B --> E
    E --> F
```

Contract monitoring compares completed
working hours with the contractual target.

A positive contractual overrun can be identified
without automatically treating it as a confirmed
payroll amount.

### 5.3 — Payroll estimation

```mermaid
flowchart TD
    A["Contractual parameters"]
    B["Base gross remuneration"]
    C["Estimated remuneration supplements"]
    D["Monthly gross estimate"]
    E["Previous-month variables"]
    F["Partial projected gross"]
    G["Illustrative net conversion"]
    H["Partial projected net"]
    I["Separate hours simulation"]
    J["Global net estimate"]
    K["Reference net salary"]
    L["Displayed salary and status"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> F
    E --> F
    F --> G
    G --> H
    H --> J
    I --> J
    H --> L
    J --> L
    K --> L
```

The application distinguishes between:

- Estimated monthly remuneration.
- Previous-month variable remuneration.
- Partial projected remuneration.
- Separate additional-hours simulation.
- Global estimated remuneration.
- Entered reference salary.

The displayed result depends on the availability
of reference values and the estimation status.

### 5.4 — Variable remuneration

```mermaid
flowchart TD
    A["Completed work records"]
    B["Sunday and holiday variables"]
    C["Night work premiums"]
    D["Dedicated gross overtime amount"]
    E["Total estimated variables"]
    F["Following month M+1"]

    A --> B
    A --> C
    B --> E
    C --> E
    D --> E
    E --> F
```

The dedicated gross overtime amount currently
returns zero.

Additional-hours remuneration is handled
through a separate simulation.

The report to the following month represents
an estimated payment allocation, not confirmation
that payment has actually occurred.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="interface"></a>

## 06 — User interface architecture

The application uses four primary navigation views.

```mermaid
flowchart TD
    A["Application navigation"]

    A --> B["Ma Paie"]
    A --> C["Heures"]
    A --> D["Contrats"]
    A --> E["Suivi mensuel"]

    B --> F["Payroll details"]
    C --> G["Working time form"]
    D --> H["Contract details"]
    D --> I["Contract creation form"]
```

| View | Main responsibility |
| :--- | :--- |
| Ma Paie | Salary overview and estimation status |
| Heures | Working time records and data entry |
| Contrats | Contractual progress and contract management |
| Suivi mensuel | Monthly working time summary |

### Visual identity

| Element | Design |
| :--- | :--- |
| Theme | Dark |
| Accent | Purple |
| Background | Geometric cyberpunk pattern |
| Navigation | Bottom navigation bar |
| Forms | Mobile-oriented fields |
| Indicators | Contextual icons and progress bars |

<div align="center">

<img src="../screenshots/01-payroll.png" width="180" alt="Payroll interface"/>
<img src="../screenshots/02-timesheets.png" width="180" alt="Working time interface"/>
<img src="../screenshots/03-contracts.png" width="180" alt="Contract interface"/>
<img src="../screenshots/04-monthly-summary.png" width="180" alt="Monthly summary interface"/>

*Demonstration interfaces using fictional data.*

</div>

### Presentation logic

Calculated values and formatted text
are used to provide readable information.

Examples include:

- Working time displayed in hours and minutes.
- Contract completion percentages.
- Text-based progress indicators.
- Salary estimation warnings.
- Monthly summaries.
- Detailed remuneration breakdowns.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="security"></a>

## 07 — Security and environment separation

The original application and the demonstration
application use independent data sources.

```mermaid
flowchart TD
    A["Original private application"]
    B["Original private spreadsheet"]

    C["Private demonstration application"]
    D["Independent demonstration spreadsheet"]

    E["Reviewed documentation"]
    F["Fictional datasets"]
    G["Reviewed screenshots"]
    H["GitHub portfolio"]

    A <--> B
    C <--> D

    C --> G
    D --> F

    E --> H
    F --> H
    G --> H
```

### Original environment

- Contains original administrative information.
- Remains private.
- Is not distributed through GitHub.

### Demonstration environment

- Uses an independent spreadsheet.
- Uses fictional records.
- Requires authentication.
- Restricts access to authorized users.
- Has no configured AppSheet automation bots.
- Remains private.

### Portfolio environment

The GitHub repository is intended to contain
only selected and reviewed project artifacts.

It does not provide direct access to either
AppSheet environment or their private data sources.

The demonstration spreadsheet remains private
because its version history may contain
previously removed records.

### Security scope

These measures describe the reviewed configuration.

They do not constitute an exhaustive security
audit or guarantee against every possible
data exposure scenario.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="decisions"></a>

## 08 — Architectural design decisions

The following decisions describe the current
architecture and its practical trade-offs.

| ID | Decision | Rationale |
| :--- | :--- | :--- |
| ADR-01 | AppSheet platform | Rapid development of administrative workflows |
| ADR-02 | Google Sheets storage | Accessible structured data management |
| ADR-03 | Three-table organization | Separation of contracts, schedules and reporting |
| ADR-04 | Calculated columns | Centralization of recurring business calculations |
| ADR-05 | Monthly identifiers | Calendar-based aggregation |
| ADR-06 | Separate hours simulation | Avoid presenting uncertain remuneration as confirmed |
| ADR-07 | Independent demonstration | Protect original personal records |
| ADR-08 | Restricted access | Limit access to application data |
| ADR-09 | GitHub documentation | Present the project without exposing private environments |

These decision records formalize the observed
architecture retrospectively.

They are not historical decision logs
created during the initial development.

### Architectural trade-offs

| Advantage | Trade-off |
| :--- | :--- |
| Rapid low-code development | Platform dependency |
| Accessible data storage | Limited database capabilities |
| Native synchronization | Limited control over synchronization internals |
| Native forms and actions | Platform-specific interface constraints |
| Dynamic expressions | Increasing formula maintenance complexity |
| Simplified payroll estimation | Limited financial accuracy |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 09 — Architectural limitations

- Dependency on AppSheet and Google Sheets.
- No standalone application source distribution.
- No custom backend.
- No custom REST API.
- No SQL database.
- No documented automated testing pipeline.
- No independently verified performance benchmarks.
- Some financial constants are hardcoded.
- Some business rules require manual input.
- No exhaustive security audit.
- No independent regulatory payroll certification.

The current architecture is appropriate for
a documented low-code prototype.

A future migration to a conventional web
application could provide greater control
over storage, testing and business logic.

Such a migration is not part of the current
documented implementation.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 10 — Français : Architecture technique

### Présentation

Suivi Heures & Paie repose sur une architecture
low-code utilisant AppSheet et Google Sheets.

L'application centralise les données administratives,
les horaires, les contrats et les estimations salariales.

### Organisation logique

| Couche | Responsabilité |
| :--- | :--- |
| Présentation | Vues, formulaires et navigation |
| Logique métier | Expressions et calculs |
| Accès aux données | Connexions et synchronisation AppSheet |
| Stockage | Tables Google Sheets |

Cette séparation est conceptuelle.

Elle ne correspond pas à quatre services
logiciels déployés indépendamment.

### Modèle de données

| Table | Colonnes physiques | Colonnes AppSheet |
| :--- | ---: | ---: |
| Contrats | 16 | 57 |
| Heures | 15 | 26 |
| Suivi mensuel | 2 | 10 |
| **Total** | **33** | **93** |

La table Heures contient les enregistrements
individuels de travail.

La table Contrats centralise les paramètres
contractuels et les estimations salariales.

La table Suivi mensuel permet l'agrégation
des heures effectuées et prévues.

### Logique métier

Les expressions AppSheet assurent notamment :

- Le calcul des durées travaillées.
- La déduction des pauses.
- La détection du passage à minuit.
- La répartition des heures entre les mois.
- Le suivi contractuel.
- Les majorations.
- Les estimations salariales.
- Le report des variables à M+1.
- La génération des indicateurs de statut.

Les montants incertains sont distingués
des salaires de référence renseignés.

### Interface utilisateur

L'interface comprend quatre vues principales :

- Ma Paie.
- Heures.
- Contrats.
- Suivi mensuel.

Elle adopte une identité visuelle sombre,
une couleur d'accentuation violette
et une navigation adaptée aux mobiles.

### Confidentialité

L'application originale et la démonstration
utilisent des sources de données indépendantes.

La démonstration utilise des données fictives
et conserve des accès restreints.

Le repository GitHub ne distribue ni
les applications privées ni leurs classeurs.

### Choix techniques

L'utilisation d'AppSheet permet de développer
des fonctionnalités administratives sans
concevoir un serveur applicatif personnalisé.

Google Sheets assure le stockage structuré
des enregistrements.

Les expressions centralisent les règles métier.

Ces choix facilitent le prototypage,
mais impliquent une dépendance à la plateforme.

### Limites

L'application ne constitue pas un logiciel
de paie certifié.

Elle ne dispose pas d'un moteur SQL,
d'une API personnalisée ou d'une suite
de tests automatisés documentée.

Les calculs financiers restent estimatifs
et certaines constantes sont codées en dur.

Les diagrammes présentés dans ce document
décrivent l'organisation logique du projet,
et non l'infrastructure interne de Google.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Architecture through clarity.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md)

[↑ Back to top / Retour en haut](#top)

</div>
