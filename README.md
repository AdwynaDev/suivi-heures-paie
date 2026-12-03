
<a name="top"></a>

<div align="center">

# ◈ Suivi Heures & Paie

### Workforce Management & Payroll Estimation

*Track your time. Understand your pay.*

![Platform](https://img.shields.io/badge/Platform-AppSheet-7950B5?style=for-the-badge&logo=google)
![Database](https://img.shields.io/badge/Data-Google%20Sheets-17131F?style=for-the-badge&logo=googlesheets)
![Development](https://img.shields.io/badge/Development-Low--Code-7950B5?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Functional%20Prototype-7950B5?style=flat-square)
![Testing](https://img.shields.io/badge/Manual%20Tests-18%2F18-238636?style=flat-square)
![Privacy](https://img.shields.io/badge/Data-Fictional-7950B5?style=flat-square)
![Language](https://img.shields.io/badge/Interface-French-17131F?style=flat-square)

**A personal low-code application for working time management,
contract monitoring and payroll estimation.**

[English](#english) · [Français](#francais)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Features](#features) ·
[Technologies](#technologies) ·
[Architecture](#architecture) ·
[Screenshots](#screenshots)

[Demo](#demo) ·
[Testing](#testing) ·
[Documentation](#documentation) ·
[Privacy](#privacy) ·
[Limitations](#limitations) ·
[Credits](#credits)

---

<img src="./screenshots/01-payroll.png" width="220" alt="Payroll dashboard"/>
<img src="./screenshots/02-timesheets.png" width="220" alt="Timesheet management"/>
<img src="./screenshots/03-contracts.png" width="220" alt="Contract monitoring"/>

</div>

---

<a name="english"></a>

## English

<a name="overview"></a>

### ◈ Overview

Suivi Heures & Paie is a personal low-code application
designed to centralize working hours, employment contracts
and payroll estimates within a single mobile interface.

Initially developed to address a real administrative need,
the project explores the implementation of business rules,
data relationships, financial calculations and dynamic
reporting using AppSheet and Google Sheets.

The application distinguishes confirmed salary information
from provisional estimates and provides contextual warnings
when certain remuneration components remain uncertain.

This repository presents a documented demonstration
using entirely fictional records.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="features"></a>

### ◈ Features

#### Working time management

- Create, read, update and delete work records.
- Record work dates, positions and schedules.
- Manage breaks and calculate effective working time.
- Detect overnight shifts.
- Split working hours before and after midnight.
- Allocate working hours across calendar months.
- Distinguish planned and completed shifts.
- Monitor night, Sunday and public holiday hours.

#### Contract monitoring

- Monthly contract management.
- Contractual working time.
- Completed working hours.
- Remaining contractual hours.
- Additional working hours.
- Dynamic completion percentages.
- Visual progress indicators.
- Identification of contractual overruns.

#### Payroll estimation

- Base gross remuneration.
- Estimated complementary remuneration components.
- Night work premiums.
- Sunday and public holiday premiums.
- Gross and net salary estimates.
- Configurable contractual parameters.
- Previous-month variable remuneration.
- Separate simulation of additional hours.
- Distinction between reference salaries and estimates.
- Warnings for partial or uncertain estimates.
- Detailed remuneration breakdown.

#### Monthly reporting

- Completed working hours.
- Planned working hours.
- Monthly projected totals.
- Dynamic summaries.
- Cross-month allocation.

#### User interface

- Mobile-oriented navigation.
- Four primary application views.
- Dark visual identity.
- Purple accent color.
- Interactive data entry forms.
- Search and synchronization.
- Contextual status indicators.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="technologies"></a>

### ◈ Technologies

| Technology | Purpose |
| :--- | :--- |
| AppSheet | Low-code application development |
| Google Sheets | Structured data storage |
| AppSheet Expressions | Business rules and calculations |
| AppSheet Virtual Columns | Dynamic computed values |
| AppSheet References | Relationships between tables |
| AppSheet Actions | Record management |
| AppSheet Views | Mobile interface and navigation |
| Markdown | Technical documentation |
| GitHub | Documentation and version management |

The application relies on the native capabilities
of AppSheet rather than a custom backend or SQL database.

#### Technical skills explored

- Data modeling
- Data typing
- Primary keys and references
- Conditional logic
- Boolean expressions
- Data aggregation
- Date and time manipulation
- Financial calculations
- Data validation
- CRUD operations
- Dynamic reporting
- Mobile UX/UI
- Functional testing
- Data privacy

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="architecture"></a>

### ◈ Architecture

The application is organized around three interconnected
data tables and four primary user-facing views.

```mermaid
flowchart TD
    A["AppSheet Application"]
    B["Business Logic"]
    C["Google Sheets"]
    D["Contrats"]
    E["Heures"]
    F["Suivi mensuel"]

    A <--> B
    B <--> C
    C --> D
    C --> E
    C --> F

    E -->|"Working time aggregation"| D
    E -->|"Monthly aggregation"| F
```

#### Data model

| Table | AppSheet columns | Responsibility |
| :--- | ---: | :--- |
| Contrats | 57 | Contract and payroll management |
| Heures | 26 | Working time and shift management |
| Suivi mensuel | 10 | Monthly aggregation and reporting |
| **Total** | **93** | |

Column counts include physical, virtual
and system-generated columns.

#### Physical storage

| Table | Google Sheets columns |
| :--- | ---: |
| Contrats | 16 |
| Heures | 15 |
| Suivi mensuel | 2 |
| **Total** | **33** |

The remaining AppSheet columns include calculated
and system-generated fields.

#### Application views

| View | Purpose |
| :--- | :--- |
| Ma Paie | Payroll overview and details |
| Heures | Working time management |
| Contrats | Contract monitoring |
| Suivi mensuel | Monthly reporting |

#### Payroll workflow

```mermaid
flowchart TD
    A["Working time records"]
    B["Monthly aggregation"]
    C["Contractual parameters"]
    D["Base remuneration"]
    E["Variable remuneration"]
    F["Previous-month variables"]
    G["Payroll estimation"]
    H["Salary status and warnings"]

    A --> B
    B --> E
    C --> D
    E -->|"M+1"| F
    D --> G
    F --> G
    G --> H
```

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="screenshots"></a>

### ◈ Application screenshots

All screenshots below were captured from the dedicated
demonstration application using fictional data.

#### Main navigation

<div align="center">

<table>
<tr>
<td align="center">
<b>Payroll</b><br/>
<img src="./screenshots/01-payroll.png" width="240" alt="Payroll overview"/>
</td>
<td align="center">
<b>Timesheets</b><br/>
<img src="./screenshots/02-timesheets.png" width="240" alt="Timesheet list"/>
</td>
</tr>
<tr>
<td align="center">
<b>Contracts</b><br/>
<img src="./screenshots/03-contracts.png" width="240" alt="Contract progression"/>
</td>
<td align="center">
<b>Monthly summary</b><br/>
<img src="./screenshots/04-monthly-summary.png" width="240" alt="Monthly reporting"/>
</td>
</tr>
</table>

</div>

#### Data entry

<div align="center">

<img src="./screenshots/05-entry-form.png" width="280" alt="Working time entry form"/>

*Working time entry form with typed and required fields.*

</div>

#### Detailed payroll estimation

<div align="center">

<img src="./screenshots/06-payroll-details-part1.png" width="280" alt="Payroll details part one"/>
<img src="./screenshots/07-payroll-details-part2.png" width="280" alt="Payroll details part two"/>

*Detailed remuneration breakdown and contextual warnings.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="demo"></a>

### ◈ Demonstration dataset

A dedicated demonstration environment was created
independently of the original application.

The dataset contains three fictional monthly contracts,
39 fictional work records and three monthly summaries.

| Month | Contract | Completed | Planned | Progress |
| :--- | ---: | ---: | ---: | ---: |
| September 2026 | 120 h | 128 h | 0 h | 106.67% |
| October 2026 | 140 h | 140 h | 0 h | 100% |
| November 2026 | 130 h | 95 h | 35 h | 73.08% |

#### Demonstration scenarios

- Contractual working time exceeded.
- Contractual working time fully completed.
- Partially completed contract.
- Planned working hours.
- Overnight shifts.
- Shifts spanning two calendar months.
- Sunday and public holiday premiums.
- Previous-month remuneration variables.
- Confirmed fictional reference salary.
- Provisional and partial salary estimates.

All demonstration salary values and contractual parameters
are fictional or illustrative.

The demonstration application itself remains private.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="testing"></a>

### ◈ Functional testing

Manual functional testing was performed on
December 3, 2026, using the demonstration environment.

| Test category | Validated | Total |
| :--- | ---: | ---: |
| Data management | 4 | 4 |
| Working time calculations | 5 | 5 |
| Payroll estimation | 6 | 6 |
| User interface | 3 | 3 |
| **Total** | **18** | **18** |

#### Validation scope

- Record creation, modification and deletion.
- Google Sheets synchronization.
- Break deduction.
- Overnight shift detection.
- Cross-month working time allocation.
- Additional working hours.
- Contract progression.
- Night work premiums.
- Sunday and public holiday premiums.
- Previous-month variable remuneration.
- Gross and net estimation.
- Reference salary and estimate distinction.
- Partial estimation warnings.
- Navigation.
- Monthly reporting.
- Detailed payroll display.

These results represent manual functional validation
reported by the project creator.

They do not constitute automated testing,
an exhaustive security audit or legal payroll certification.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## Français

### ◈ Présentation

Suivi Heures & Paie est une application personnelle
de gestion administrative développée avec AppSheet
et Google Sheets.

Elle centralise les horaires de travail, les contrats,
les majorations, les estimations salariales et les
synthèses mensuelles dans une interface mobile unique.

Initialement conçu pour répondre à un besoin concret,
ce projet explore la modélisation des données,
la logique métier et l'automatisation des calculs
dans un environnement low-code.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

### ◈ Fonctionnalités

#### Gestion des heures

- Création, consultation, modification et suppression.
- Saisie des horaires et des pauses.
- Calcul automatique des durées travaillées.
- Détection du passage à minuit.
- Répartition des heures entre deux journées.
- Gestion des changements de mois.
- Distinction entre postes prévus et effectués.

#### Gestion des contrats

- Suivi des volumes horaires contractuels.
- Calcul des heures effectuées.
- Identification des dépassements horaires.
- Indicateurs de progression.
- Synthèse des objectifs contractuels.

#### Estimation salariale

- Calcul du traitement brut de base.
- Estimation des compléments de rémunération.
- Majorations de nuit.
- Majorations des dimanches et jours fériés.
- Estimation du salaire brut et net.
- Report des variables à M+1.
- Simulation distincte des heures à payer.
- Distinction entre salaire renseigné et estimation.
- Alertes sur les estimations partielles.
- Présentation détaillée de la rémunération.

#### Suivi mensuel

- Total des heures effectuées.
- Total des heures prévues.
- Projection du volume horaire mensuel.
- Synthèse dynamique des données.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

### ◈ Architecture technique

L'application repose sur trois tables comprenant
93 colonnes AppSheet, dont 33 colonnes physiques
dans Google Sheets.

Les autres colonnes comprennent notamment
les champs virtuels calculés et les champs système.

| Table | Colonnes AppSheet |
| :--- | ---: |
| Contrats | 57 |
| Heures | 26 |
| Suivi mensuel | 10 |

Les expressions AppSheet assurent la logique métier,
les agrégations, les conditions, les calculs temporels
et les estimations financières.

Aucun serveur applicatif personnalisé ni moteur SQL
n'est utilisé dans cette version.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

### ◈ Démonstration et validation

Une copie indépendante de l'application originale
a été créée pour constituer un environnement
de démonstration utilisant des données fictives.

Elle comprend :

- Trois contrats mensuels fictifs.
- 39 postes fictifs.
- Trois synthèses mensuelles.
- Sept captures d'écran.
- 18 tests fonctionnels manuels validés.

Les tests ont été réalisés le 3 décembre 2026.

Les résultats ne constituent pas une certification
de conformité réglementaire ou salariale.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<a name="documentation"></a>

## ◈ Technical documentation / Documentation technique


The complete project documentation is available below.

La documentation complète du projet est accessible ci-dessous.

### Technical documentation / Documentation technique

| Document | English | Français |
| :--- | :--- | :--- |
| [README.md](./README.md) | Project overview | Présentation du projet |
| [CHANGELOG.md](./CHANGELOG.md) | Version history | Historique des versions |
| [TESTING.md](./TESTING.md) | Functional validation | Cahier de recette |
| [Architecture](./docs/architecture.md) | Technical architecture | Architecture technique |
| [Data Model](./docs/data-model.md) | Data structure and relationships | Modèle de données |
| [Business Rules](./docs/business-rules.md) | Business logic and algorithms | Règles métier |
| [Expressions](./docs/expressions.md) | AppSheet expressions | Expressions AppSheet |
| [Privacy](./docs/privacy.md) | Privacy and data protection | Confidentialité et protection des données |

### Demonstration datasets / Données de démonstration

| Dataset | Records | Description |
| :--- | ---: | :--- |
| [contracts.csv](./demo-data/contracts.csv) | 3 | Fictional contracts / Contrats fictifs |
| [timesheets.csv](./demo-data/timesheets.csv) | 39 | Fictional work records / Postes fictifs |
| [monthly-summary.csv](./demo-data/monthly-summary.csv) | 3 | Monthly summaries / Synthèses mensuelles |
| **Total** | **45** | **Fictional records / Données fictives** |

All demonstration datasets contain fictional records.

Toutes les données de démonstration sont fictives.

### Visual resources / Ressources visuelles

[Application screenshots / Captures de l'application](./screenshots/)

---

<div align="center">

[Architecture](./docs/architecture.md) ·
[Data Model](./docs/data-model.md) ·
[Business Rules](./docs/business-rules.md) ·
[Expressions](./docs/expressions.md) ·
[Privacy](./docs/privacy.md)

[Testing](./TESTING.md) ·
[Changelog](./CHANGELOG.md) ·
[Demo Data](./demo-data/) ·
[Screenshots](./screenshots/)

</div>


<p align="right"><a href="#top">↑ Back to top / Retour en haut</a></p>

---

<a name="privacy"></a>

## ◈ Privacy / Confidentialité

### English

The original application and its data sources
are not distributed through this repository.

A separate demonstration environment was created
with independent data storage and restricted access.

The original records were removed from the demonstration
dataset and replaced with fictional records.

Personal salary reference values used in selected
expressions were replaced with an illustrative
gross-to-net conversion coefficient.

The repository does not intentionally distribute:

- Personal employment records.
- Actual salary information.
- Personal email addresses.
- Private application identifiers.
- Private spreadsheet links.
- Authentication credentials.

Only selected documentation, fictional datasets
and reviewed screenshots are intended for publication.

### Français

L'application originale et ses sources de données
ne sont pas distribuées dans ce repository.

Un environnement de démonstration indépendant
a été créé avec des accès restreints.

Les données réelles ont été remplacées par des
données fictives, et les références salariales
personnelles identifiées dans certaines expressions
ont été anonymisées.

L'application de démonstration et son classeur
Google Sheets restent privés.

Seuls les éléments sélectionnés et vérifiés
sont destinés à être publiés.

<p align="right"><a href="#top">↑ Back to top / Retour en haut</a></p>

---

<a name="limitations"></a>

## ◈ Known limitations / Limitations connues

### English

- Payroll calculations are estimates.
- The gross-to-net conversion uses a simplified
  illustrative coefficient.
- Some financial constants are hardcoded.
- Current legal payroll rates have not been independently
  verified for this demonstration.
- Additional hours are simulated separately from
  the partial payroll estimate.
- The dedicated gross overtime amount currently
  returns zero.
- Night work eligibility relies on manually entered
  values.
- No automated test suite is documented.
- The application has not undergone an exhaustive
  security or regulatory audit.
- The AppSheet application configuration is not
  distributed as standalone source code.
- The application interface is currently in French.

### Français

- Les calculs de paie restent estimatifs.
- La conversion brut/net repose sur un coefficient
  simplifié et illustratif.
- Certaines constantes financières sont codées en dur.
- Les barèmes réglementaires actuels n'ont pas fait
  l'objet d'une vérification indépendante.
- Les heures à payer font l'objet d'une simulation
  distincte de l'estimation partielle.
- Le montant brut dédié aux heures supplémentaires
  retourne actuellement zéro.
- Les heures de nuit majorables sont renseignées
  manuellement.
- Aucun test automatisé n'est documenté.
- Aucun audit exhaustif de sécurité ou de conformité
  réglementaire n'a été réalisé.
- La configuration AppSheet n'est pas distribuée
  sous forme de code source autonome.
- L'interface de l'application est actuellement
  en français.

This project is not an official payroll system
and must not be used as a substitute for certified
payroll calculations.

<p align="right"><a href="#top">↑ Back to top / Retour en haut</a></p>

---

<a name="credits"></a>

## ◈ Development & Credits

**Project creator: AdwynaDev**

Personal learning project developed with AI assistance.

Project conception, requirements, business rules,
interface configuration, data organization,
functional testing and iterative validation
by AdwynaDev, with AI-assisted development
and technical documentation.

### Project objectives

- Explore low-code application development.
- Translate real administrative requirements
  into functional business rules.
- Develop data modeling and algorithmic skills.
- Improve financial calculation logic.
- Practice functional testing.
- Produce structured technical documentation.
- Demonstrate responsible data handling.

AppSheet and Google Sheets are Google products.

This independent learning project is not affiliated
with or endorsed by Google.

<p align="right"><a href="#top">↑ Back to top / Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Track your time. Understand your pay.*

---

**AdwynaDev**

LEARN · BUILD · CREATE

[![GitHub](https://img.shields.io/badge/ADWYNADEV-7950B5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AdwynaDev)

*Every project is an opportunity to learn.*

[↑ Back to top / Retour en haut](#top)

</div>
