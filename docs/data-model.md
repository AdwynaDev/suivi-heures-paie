
<a name="top"></a>

<div align="center">

# ◈ Data Model

### Suivi Heures & Paie

*Data structure, relationships & integrity*

![Tables](https://img.shields.io/badge/Tables-3-7950B5?style=for-the-badge)
![Columns](https://img.shields.io/badge/AppSheet%20Columns-93-17131F?style=for-the-badge)
![Storage](https://img.shields.io/badge/Storage-Google%20Sheets-7950B5?style=for-the-badge)

[README](../README.md) · [CHANGELOG](../CHANGELOG.md) · [TESTING](../TESTING.md) · [Architecture](./architecture.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Data relationships](#relationships) ·
[Contracts](#contracts) ·
[Timesheets](#timesheets) ·
[Monthly summary](#monthly)

[Calculated fields](#calculated) ·
[Data types](#types) ·
[Integrity](#integrity) ·
[Privacy](#privacy) ·
[Limitations](#limitations) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Data model overview

The application uses a structured data model
implemented through Google Sheets and AppSheet.

Data is organized into three tables with distinct
administrative responsibilities.

| Table | Responsibility | Physical columns | AppSheet columns |
| :--- | :--- | ---: | ---: |
| Contrats | Contract and payroll management | 16 | 57 |
| Heures | Individual working time records | 15 | 26 |
| Suivi mensuel | Monthly reporting | 2 | 10 |
| **Total** | | **33** | **93** |

AppSheet column counts include physical,
virtual and system-generated columns.

### Design objectives

- Separate contractual information from working time records.
- Centralize financial parameters.
- Avoid unnecessary duplication of calculated information.
- Associate records through monthly identifiers.
- Support conditional calculations.
- Provide monthly aggregation.
- Distinguish stored values from calculated results.

This document describes a logical data model.

Google Sheets is used as structured storage,
not as a conventional relational SQL database.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="relationships"></a>

## 02 — Data relationships

### Entity relationship diagram

```mermaid
erDiagram
    CONTRATS ||--o{ HEURES : "contract reference"

    CONTRATS {
        string Mois PK
        date Debut_contrat
        date Fin_contrat
        number Heures_contrat
        decimal Taux_horaire
    }

    HEURES {
        string ID PK
        date Date
        string Poste
        time Debut
        time Fin
        string Mois_contrat FK
        string Statut
    }

    SUIVI_MENSUEL {
        string Mois PK
        string Libelle
    }
```

The diagram uses simplified technical field names
for readability.

The actual application retains French column names.

### Logical aggregation relationships

```mermaid
flowchart LR
    H["Heures"]
    C["Contrats"]
    M["Suivi mensuel"]

    H -->|"Mois contrat reference"| C
    H -->|"Completed hours"| C
    H -->|"Monthly aggregation"| M
    C -->|"Previous-month variables"| C
```

### Relationship definitions

| Source | Target | Mechanism |
| :--- | :--- | :--- |
| Heures | Contrats | AppSheet Ref column |
| Heures | Contrats | Conditional aggregation |
| Heures | Suivi mensuel | Month-based expressions |
| Contrats | Contrats | Previous-month lookup and aggregation |

Only the contract reference is represented
as an explicit AppSheet reference in this model.

Other relationships are implemented through
expressions and shared monthly identifiers.

These mechanisms do not imply SQL foreign-key
constraints or database-level referential integrity.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="contracts"></a>

## 03 — Contrats table

### Purpose

The Contrats table stores monthly contractual
parameters and provides calculated indicators
for working time and payroll estimation.

### Table properties

| Property | Value |
| :--- | :--- |
| Table name | Contrats |
| Primary key | Mois |
| Key type | Text |
| Key format | YYYY-MM |
| Physical columns | 16 |
| AppSheet columns | 57 |

The documented model uses one contract record
per monthly key.

### Physical data dictionary

| Column | AppSheet type | Description |
| :--- | :--- | :--- |
| Mois | Text | Unique monthly identifier |
| Début contrat | Date | Contract start date |
| Fin contrat | Date | Contract end date |
| Heures contrat | Number | Contractual working time |
| Brut référence | Price | Entered gross salary reference |
| Net référence | Price | Entered net salary reference |
| Taux horaire brut contractuel | Price | Contractual gross hourly rate |
| IFSE brute | Price | Entered remuneration supplement |
| Indemnité différentielle | Price | Entered differential allowance |
| Variables brutes à reporter | Price | Variable remuneration parameter |
| Heures supplémentaires payées | Decimal | Entered additional hours payment parameter |
| Heures récupérées | Decimal | Recovered working hours |
| Coefficient heures supplémentaires | Decimal | Additional-hours coefficient |
| Forfait dimanche férié 8h | Price | Eight-hour Sunday or holiday allowance |
| Traitement indiciaire brut mensuel | Decimal | Monthly index-based gross remuneration |
| Taux horaire heures complémentaires | Decimal | Additional-hours hourly rate |

### Representative calculated fields

| Column | Type | Responsibility |
| :--- | :--- | :--- |
| Heures effectuées | Decimal | Completed monthly working hours |
| Heures complémentaires | Decimal | Positive contractual overrun |
| Solde heures | Decimal | Contractual working time balance |
| Taux horaire brut estimé | Price | Estimated hourly gross remuneration |
| Related Heures | List | Reverse relationship to work records |
| Paiement variables | Text | Following-month payment indicator |
| Traitement brut de base | Price | Base gross remuneration |
| CTI estimé | Price | Estimated remuneration supplement |
| Brut mensuel estimé | Price | Estimated monthly gross remuneration |
| Net mensuel estimé | Price | Estimated monthly net remuneration |
| Heures dimanche | Decimal | Sunday working hours |
| Heures fériées | Decimal | Public holiday working hours |
| Variables du mois précédent | Price | Previous-month variable remuneration |
| Brut prévisionnel à percevoir | Price | Projected gross remuneration |
| Net prévisionnel à percevoir | Price | Projected net remuneration |
| Progression contrat | Percent | Contract completion percentage |
| Barre progression | Text | Formatted progress indicator |
| Résumé progression | Text | Contract progression summary |
| Heures dimanche ou férié | Decimal | Combined eligible working hours |
| Total variables estimées | Price | Estimated variable remuneration |
| Statut estimation paie | Text | Payroll estimation status |
| Net affiché | Text | Formatted salary display |
| Net prévisionnel sécurisé | Text | Partial estimate and contextual warning |
| Détail paie | LongText | Detailed remuneration breakdown |
| Base horaire IHTS | Decimal | Calculated hourly reference |
| Simulation heures mois précédent | Price | Separate additional-hours simulation |
| Majoration nuit du mois | Price | Estimated monthly night premium |
| Net global estimé | Price | Global net salary estimate |

This is a representative inventory of calculated
fields, not an exhaustive export of the AppSheet schema.

### Demonstration records

| Mois | Contractual hours | Completed hours | Progress |
| :--- | ---: | ---: | ---: |
| 2026-09 | 120 | 128 | 106.67% |
| 2026-10 | 140 | 140 | 100% |
| 2026-11 | 130 | 95 | 73.08% |

All values in this example are fictional.

<div align="center">

<img src="../screenshots/03-contracts.png" width="260" alt="Contract data visualization"/>

*Contract monitoring based on calculated indicators.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="timesheets"></a>

## 04 — Heures table

### Purpose

The Heures table stores individual work records
and supports working time calculations,
contract monitoring and remuneration estimates.

### Table properties

| Property | Value |
| :--- | :--- |
| Table name | Heures |
| Primary key | ID |
| Key type | Text |
| Initial key expression | UNIQUEID() |
| Contract reference | Mois contrat |
| Physical columns | 15 |
| AppSheet columns | 26 |

### Physical data dictionary

| Column | AppSheet type | Description |
| :--- | :--- | :--- |
| ID | Text | Unique record identifier |
| Date | Date | Work start date |
| Poste | Enum | Selected work position |
| Début | Time | Shift start time |
| Fin | Time | Shift end time |
| Pause (min) | Number | Total break duration in minutes |
| Heures travaillées | Decimal | Calculated working duration |
| Dimanche | Yes/No | Sunday indicator |
| Férié | Yes/No | Public holiday indicator |
| Mois contrat | Ref | Reference to the monthly contract |
| Pause après minuit (min) | Number | Break duration after midnight |
| Férié après minuit | Yes/No | Following-day public holiday indicator |
| Statut | Enum | Planned or completed work status |
| Heures de nuit majorables | Decimal | Entered eligible night hours |
| Heures de nuit après minuit | Decimal | Entered eligible night hours after midnight |

Some physical columns are populated through
AppSheet calculations rather than direct user input.

### Calculated fields

| Column | Responsibility |
| :--- | :--- |
| Durée affichée | Formatted working duration |
| Traverse minuit | Overnight shift detection |
| Heures après minuit | Working time allocated after midnight |
| Heures avant minuit | Working time allocated before midnight |
| Date lendemain | Date used for following-day allocation |
| Dimanche après minuit | Following-day Sunday indicator |
| Heures dimanche férié corrigées | Adjusted eligible Sunday and holiday hours |
| Mois après minuit | Monthly identifier for following-day allocation |
| Heures prévues | Planned working time |
| Montant majoration nuit | Estimated night premium |

### Work status

| Stored value | Meaning |
| :--- | :--- |
| Prévu | Planned work record |
| Effectué | Completed work record |

The status determines which records contribute
to completed and planned monthly totals.

### Example record

| Field | Fictional value |
| :--- | :--- |
| ID | DEMO027 |
| Date | 31/10/2026 |
| Poste | Agent polyvalent |
| Début | 21:00 |
| Fin | 07:00 |
| Pause (min) | 0 |
| Statut | Effectué |
| Mois contrat | 2026-10 |

### Expected working time allocation

| Calendar period | Working time |
| :--- | ---: |
| October 2026 | 3 h |
| November 2026 | 7 h |
| **Total** | **10 h** |

The contract reference identifies the starting month,
while calculated expressions allocate working time
across the appropriate calendar months.

<div align="center">

<img src="../screenshots/02-timesheets.png" width="240" alt="Working time records"/>
<img src="../screenshots/05-entry-form.png" width="240" alt="Working time entry form"/>

*Working time records and data entry.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="monthly"></a>

## 05 — Suivi mensuel table

### Purpose

The Suivi mensuel table provides monthly
working time aggregation independently
of salary reference values.

### Table properties

| Property | Value |
| :--- | :--- |
| Table name | Suivi mensuel |
| Primary key | Mois |
| Key type | Text |
| Key format | YYYY-MM |
| Display label | Libellé |
| Physical columns | 2 |
| AppSheet columns | 10 |

### Physical data dictionary

| Column | AppSheet type | Description |
| :--- | :--- | :--- |
| Mois | Text | Unique monthly identifier |
| Libellé | Text | Human-readable monthly label |

### Calculated fields

| Column | Type | Description |
| :--- | :--- | :--- |
| Total heures effectuées | Decimal | Completed monthly hours |
| Total heures prévues | Decimal | Planned monthly hours |
| Total heures du mois | Decimal | Completed and planned hours combined |
| Heures effectuées affichées | Text | Formatted completed hours |
| Heures prévues affichées | Text | Formatted planned hours |
| Total heures affiché | Text | Formatted monthly total |
| Résumé heures mensuel | Text | Combined formatted summary |

### Aggregation workflow

```mermaid
flowchart TD
    A["Working time records"]
    B["Month-based filtering"]
    C["Completed records"]
    D["Planned records"]
    E["Completed monthly hours"]
    F["Planned monthly hours"]
    G["Projected monthly total"]
    H["Formatted monthly summary"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> F
    E --> G
    F --> G
    E --> H
    F --> H
```

### Demonstration results

| Month | Completed | Planned | Total |
| :--- | ---: | ---: | ---: |
| September 2026 | 128 h | 0 h | 128 h |
| October 2026 | 140 h | 0 h | 140 h |
| November 2026 | 95 h | 35 h | 130 h |

<div align="center">

<img src="../screenshots/04-monthly-summary.png" width="260" alt="Monthly summary"/>

*Monthly working time aggregation.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="calculated"></a>

## 06 — Stored and calculated fields

The data model distinguishes three categories
of application columns.

| Category | Description |
| :--- | :--- |
| Physical | Columns present in Google Sheets |
| Virtual | Values calculated by AppSheet without dedicated spreadsheet columns |
| System | Fields generated or managed by AppSheet |

### Column distribution

| Category | Count |
| :--- | ---: |
| Physical columns | 33 |
| Other AppSheet columns | 60 |
| **Total AppSheet columns** | **93** |

The remaining 60 columns include virtual
and system-generated fields.

### Calculation dependencies

```mermaid
flowchart TD
    A["Stored input values"]
    B["Calculated working time"]
    C["Monthly aggregation"]
    D["Contract monitoring"]
    E["Payroll estimation"]
    F["Formatted display fields"]

    A --> B
    B --> C
    C --> D
    A --> E
    C --> E
    D --> F
    E --> F
```

### Design benefits

- Reuse of intermediate calculations.
- Separation of input and output values.
- Centralized calculation logic.
- Consistent monthly reporting.
- Reduced manual calculation requirements.

### Maintenance considerations

Calculated fields may depend on several
other calculated fields.

Changes to financial or temporal expressions
can therefore affect multiple application views.

Regression testing is recommended after
changes to these dependencies.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="types"></a>

## 07 — Data typing

The application uses native AppSheet data types
to represent administrative and financial information.

| Type | Usage |
| :--- | :--- |
| Text | Identifiers, labels and formatted summaries |
| LongText | Detailed remuneration information |
| Number | Integer quantities |
| Decimal | Working hours and numerical coefficients |
| Price | Monetary amounts |
| Percent | Contract completion indicators |
| Date | Contract dates and working dates |
| Time | Shift start and end times |
| Yes/No | Boolean indicators |
| Enum | Controlled selection values |
| Ref | References to another table |
| List | Related records and expression results |

### Identifier conventions

| Identifier | Format |
| :--- | :--- |
| Monthly key | YYYY-MM |
| Work record key | Unique text identifier |
| Demonstration work record key | DEMO followed by a sequence number |

### Temporal conventions

- Working time is represented in decimal hours.
- Break duration is represented in minutes.
- Shift start and end values use time fields.
- Overnight shifts require explicit midnight handling.
- Monthly aggregation uses calendar-based identifiers.

### Financial conventions

- Monetary values use Price or Decimal fields.
- Currency values are expressed in euros.
- Financial calculations may use cent-level rounding.
- Gross-to-net conversion uses an illustrative coefficient.
- Missing reference salaries are distinguished from zero.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="integrity"></a>

## 08 — Data integrity

### Key management

The model relies on:

- Unique work record identifiers.
- Unique monthly contract keys.
- Unique monthly reporting keys.
- Consistent month formatting.
- AppSheet references.

### Input controls

The application uses native AppSheet
field configuration mechanisms.

These include:

- Required fields.
- Typed inputs.
- Controlled selection fields.
- Calculated read-only values.
- Initial value expressions.
- Reference fields.

### Initial value examples

| Column | Initial value |
| :--- | :--- |
| Heures.ID | UNIQUEID() |
| Heures.Date | TODAY() |
| Heures.Pause (min) | 0 |
| Heures.Pause après minuit (min) | 0 |
| Heures.Férié | FALSE |
| Heures.Férié après minuit | FALSE |
| Heures.Statut | Prévu |
| Contrats.Début contrat | TODAY() |
| Contrats.Fin contrat | TODAY() |

### Integrity limitations

The current data storage mechanism does not
provide independently verified SQL-style constraints.

Potential integrity risks include:

- Duplicate keys introduced through direct spreadsheet editing.
- Missing contract references.
- Invalid controlled selection values.
- Inconsistent date formats.
- Incorrect manually entered premium hours.
- Direct spreadsheet changes bypassing form validation.

### Recommended future controls

| Control | Status |
| :--- | :--- |
| Duplicate key verification | Proposed |
| Contract reference validation | Proposed |
| Break duration boundary checks | Proposed |
| Contract date consistency checks | Proposed |
| Premium hour consistency checks | Proposed |
| Extended data import validation | Proposed |

These recommendations are not presented
as implemented or validated features.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="privacy"></a>

## 09 — Data privacy

The original application contains private
administrative information and is excluded
from the portfolio repository.

The demonstration environment uses
independent data storage.

### Published data policy

| Data category | Publication policy |
| :--- | :--- |
| Original working time records | Excluded |
| Original employment contracts | Excluded |
| Actual salary information | Excluded |
| Private spreadsheet identifiers | Excluded |
| Private application identifiers | Excluded |
| Personal email addresses | Excluded |
| Fictional demonstration records | Permitted after review |
| Representative data model | Permitted after review |
| Reviewed application screenshots | Permitted after review |

The demonstration spreadsheet remains private
because its version history may contain
previously removed information.

Public demonstration datasets must be prepared
as separate, clean files.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 10 — Data model limitations

- Google Sheets is not a relational SQL database.
- The model uses one contract record per monthly key.
- Multiple simultaneous contracts are not represented
  by the current key structure.
- Some financial parameters are hardcoded.
- Some premium-related values require manual input.
- Direct spreadsheet editing may bypass application controls.
- No exhaustive integrity audit has been performed.
- No independently verified database performance
  benchmarks are documented.

A future relational database implementation
could introduce stronger constraints,
normalized financial parameters and more flexible
contract relationships.

Such an implementation is outside the scope
of the current prototype.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 11 — Français : Modèle de données

### Présentation

Le modèle de données de Suivi Heures & Paie
repose sur trois tables Google Sheets
exploitées par AppSheet.

| Table | Colonnes physiques | Colonnes AppSheet |
| :--- | ---: | ---: |
| Contrats | 16 | 57 |
| Heures | 15 | 26 |
| Suivi mensuel | 2 | 10 |
| **Total** | **33** | **93** |

Les colonnes AppSheet comprennent les champs
physiques, virtuels et système.

### Organisation des tables

#### Contrats

La table Contrats centralise les paramètres
contractuels et financiers.

Sa clé primaire est le champ `Mois`,
au format `YYYY-MM`.

Elle contient notamment les dates contractuelles,
les volumes horaires, les taux de rémunération
et les montants de référence.

Les colonnes calculées permettent de produire
les indicateurs de progression et les estimations
salariales.

#### Heures

La table Heures contient les enregistrements
individuels de travail.

Chaque poste possède un identifiant unique.

Les informations comprennent les horaires,
les pauses, le statut du poste et les données
nécessaires aux majorations.

Le champ `Mois contrat` établit une référence
vers la table Contrats.

#### Suivi mensuel

La table Suivi mensuel contient un identifiant
mensuel et un libellé.

Les autres informations sont calculées
à partir des enregistrements de la table Heures.

Elle distingue les heures effectuées,
les heures prévues et le total prévisionnel.

### Relations entre les données

| Relation | Mécanisme |
| :--- | :--- |
| Heures vers Contrats | Référence AppSheet |
| Heures vers Contrats | Agrégations conditionnelles |
| Heures vers Suivi mensuel | Agrégations par mois |
| Contrats vers Contrats | Recherche des variables du mois précédent |

Les relations logiques ne constituent pas
des contraintes de clés étrangères SQL.

### Typage

Le modèle utilise notamment les types :

- Text et LongText.
- Number et Decimal.
- Price et Percent.
- Date et Time.
- Yes/No.
- Enum.
- Ref et List.

Ce typage permet d'adapter la saisie
et le traitement aux différentes catégories
d'informations.

### Intégrité des données

L'application exploite les mécanismes natifs
d'AppSheet pour gérer les identifiants,
les champs obligatoires, les références
et les valeurs calculées.

Les modifications directes dans Google Sheets
peuvent néanmoins contourner certaines
validations de l'interface.

### Confidentialité

L'application originale et ses données
personnelles ne sont pas distribuées.

La démonstration utilise un classeur indépendant
et des données fictives.

Les fichiers destinés à GitHub doivent être
préparés séparément et vérifiés avant publication.

### Limitations

Le modèle ne repose pas sur une base
de données relationnelle SQL.

Il ne permet actuellement qu'un contrat
par identifiant mensuel.

Certaines données nécessitent une saisie
manuelle et certaines constantes financières
restent codées en dur.

Ce document présente le modèle observé
et un inventaire représentatif des champs,
sans prétendre constituer un export exhaustif
de la configuration AppSheet.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Structured data. Reliable logic.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md)

[↑ Back to top / Retour en haut](#top)

</div>
