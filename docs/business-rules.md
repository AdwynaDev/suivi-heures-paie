
<a name="top"></a>

<div align="center">

# ◈ Business Rules

### Suivi Heures & Paie

*Business requirements, algorithms & decision logic*

![Logic](https://img.shields.io/badge/Logic-Business%20Rules-7950B5?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-AppSheet-17131F?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-7950B5?style=for-the-badge)

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Conventions](#conventions) ·
[Working time](#working-time) ·
[Contracts](#contracts) ·
[Premiums](#premiums)

[Payroll](#payroll) ·
[Monthly reporting](#reporting) ·
[Decision logic](#decisions) ·
[Traceability](#traceability) ·
[Limitations](#limitations) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Overview

This document formalizes the representative business rules
implemented in Suivi Heures & Paie.

The application translates administrative requirements
into structured data, conditional expressions,
temporal calculations and financial estimates.

Business rules are implemented using native
AppSheet Expressions and calculated columns.

### Business objectives

- Centralize working time information.
- Reduce manual administrative calculations.
- Monitor contractual working time.
- Identify additional working hours.
- Estimate variable remuneration.
- Support monthly payroll forecasting.
- Distinguish confirmed values from estimates.
- Communicate financial uncertainty.
- Provide readable monthly summaries.

### Scope

The documented rules describe the observed
demonstration implementation.

They do not constitute an official interpretation
of employment law or payroll regulations.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="conventions"></a>

## 02 — Business rule conventions

Each documented rule has a unique identifier.

| Prefix | Business domain |
| :--- | :--- |
| BR-TIME | Working time management |
| BR-CTR | Contract monitoring |
| BR-PREM | Variable remuneration and premiums |
| BR-PAY | Payroll estimation |
| BR-REP | Monthly reporting |
| BR-UI | Presentation and decision logic |

### General conventions

| Parameter | Convention |
| :--- | :--- |
| Working time | Decimal hours |
| Break duration | Minutes |
| Monthly identifier | YYYY-MM |
| Currency | EUR |
| Completed work status | Effectué |
| Planned work status | Prévu |
| Financial precision | Cent-level rounding where implemented |
| Gross-to-net coefficient | Illustrative 0.80 |

### Demonstration financial parameters

| Parameter | Value |
| :--- | ---: |
| Contractual hourly rate | €14.50 |
| Additional-hours simulation rate | €14.50 |
| IFSE | €85.00 |
| Differential allowance | €0.00 |
| Night premium rate | €1.07/hour |
| Sunday and holiday variable rate | €6.28/hour |
| Eight-hour Sunday or holiday allowance | €50.24 |
| Gross-to-net conversion | 80% |

These values are fictional or illustrative.

They must not be interpreted as verified
current regulatory payroll rates.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="working-time"></a>

## 03 — Working time management

### BR-TIME-001 — Working time calculation

**Objective**

Calculate the effective duration of a work record.

**Inputs**

- Start time.
- End time.
- Break duration.

**Business rule**

Working time corresponds to the elapsed shift duration
minus the recorded break duration.

If either time value is missing, the calculation returns zero.

Negative results are limited to zero.

**Calculation**

```text
Working hours =
MAX(0, (Elapsed minutes - Break minutes) / 60)
```

**Example**

| Input | Value |
| :--- | :--- |
| Start | 07:00 |
| End | 18:00 |
| Break | 60 minutes |
| Working time | 10 hours |

---

### BR-TIME-002 — Overnight shift detection

**Objective**

Identify shifts ending on the following calendar day.

**Condition**

```text
Start time is not blank
AND End time is not blank
AND End time < Start time
```

**Business rule**

When the end time precedes the start time,
the shift is treated as crossing midnight.

A 24-hour adjustment is applied to the duration.

| Start | End | Crosses midnight |
| :--- | :--- | :---: |
| 07:00 | 18:00 | No |
| 21:00 | 07:00 | Yes |
| 08:00 | 08:00 | No |

Equal start and end times are not interpreted
as a 24-hour shift by this rule.

---

### BR-TIME-003 — Hours after midnight

**Objective**

Determine the working time allocated to
the following calendar day.

**Business rule**

For overnight shifts, calculate the elapsed time
between midnight and the end time.

Deduct the break duration occurring after midnight.

If the shift does not cross midnight, return zero.

```text
Hours after midnight =
MAX(0, (Minutes after midnight - Break after midnight) / 60)
```

---

### BR-TIME-004 — Hours before midnight

**Objective**

Determine the working time allocated to
the starting calendar day.

**Business rule**

For overnight shifts, calculate the time remaining
between the start time and midnight.

Deduct the portion of the break occurring
before midnight.

For other shifts, use the total working duration.

```text
Break before midnight =
Total break - Break after midnight
```

```text
Hours before midnight =
MAX(0, 24 - Start hour - Break before midnight / 60)
```

The second calculation applies to overnight shifts only.

---

### BR-TIME-005 — Calendar month allocation

**Objective**

Allocate working time to the correct calendar month.

**Business rule**

Hours before midnight are assigned to the starting date.

Hours after midnight are assigned to the following date.

Monthly aggregation uses the month corresponding
to each portion of the shift.

```mermaid
flowchart TD
    A["Work record"] --> B{"Crosses midnight?"}
    B -->|No| C["Allocate all hours to start date"]
    B -->|Yes| D["Calculate hours before midnight"]
    B -->|Yes| E["Calculate hours after midnight"]
    D --> F["Starting calendar date"]
    E --> G["Following calendar date"]
    C --> H["Monthly aggregation"]
    F --> H
    G --> H
```

**Reference example**

| Parameter | Value |
| :--- | :--- |
| Starting date | 31/10/2026 |
| Start time | 21:00 |
| End time | 07:00 |
| Break | 0 minutes |
| October allocation | 3 hours |
| November allocation | 7 hours |
| Total | 10 hours |

---

### BR-TIME-006 — Work status

**Objective**

Distinguish completed working time from planned activity.

| Status | Completed aggregation | Planned aggregation |
| :--- | :---: | :---: |
| Effectué | Yes | No |
| Prévu | No | Yes |

Only completed records contribute to
the documented completed-hours premium calculations.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="contracts"></a>

## 04 — Contract monitoring

### BR-CTR-001 — Monthly contract identification

Each contract is identified by a monthly key.

```text
YYYY-MM
```

The current model supports one contract
per monthly identifier.

Working time records reference the corresponding
starting-month contract.

Cross-month calculations use calendar allocation
rather than relying exclusively on this reference.

---

### BR-CTR-002 — Completed contractual hours

Completed working hours are aggregated
for the contract month.

```text
Completed monthly hours =
Completed hours before midnight
allocated to the month
+
Completed hours after midnight
allocated to the month
```

Planned working time is excluded.

---

### BR-CTR-003 — Additional working hours

**Objective**

Identify positive contractual overruns.

```text
Additional hours =
MAX(0, Completed hours - Contractual hours)
```

| Contractual hours | Completed hours | Additional hours |
| ---: | ---: | ---: |
| 120 | 128 | 8 |
| 140 | 140 | 0 |
| 130 | 95 | 0 |

A contractual overrun is not automatically
equivalent to a confirmed payable overtime amount.

---

### BR-CTR-004 — Contract completion percentage

**Objective**

Measure progress against contractual working time.

**Conceptual calculation**

```text
Completion percentage =
Completed hours / Contractual hours * 100
```

This calculation requires a positive contractual target.

| Contractual hours | Completed hours | Completion |
| ---: | ---: | ---: |
| 120 | 128 | 106.67% |
| 140 | 140 | 100% |
| 130 | 95 | 73.08% |

A completion percentage may exceed 100%.

The exact zero-target fallback expression
is not reproduced in this document.

---

### BR-CTR-005 — Visual progression

The application presents contractual progress
using a percentage and a formatted progress indicator.

The indicator provides a visual summary
of completed contractual working time.

The numeric percentage remains available
when contractual hours are exceeded.

<div align="center">

<img src="../screenshots/03-contracts.png" width="260" alt="Contract progression"/>

*Contract monitoring using fictional data.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="premiums"></a>

## 05 — Variable remuneration and premiums

### BR-PREM-001 — Sunday identification

Sunday eligibility is determined using
the calendar date of the work record.

The AppSheet expression uses:

```text
WEEKDAY([Date]) = 1
```

For overnight shifts, the following calendar day
is considered separately in the monthly aggregation.

---

### BR-PREM-002 — Public holiday identification

Public holiday eligibility is represented
through manually entered Boolean fields.

The application distinguishes:

- Public holiday status before midnight.
- Public holiday status after midnight.

No automatic public holiday calendar
integration is documented.

---

### BR-PREM-003 — Sunday and holiday aggregation

**Business rule**

Aggregate completed working hours
when either of the following conditions is true:

```text
Sunday = TRUE
OR Public holiday = TRUE
```

The calculation considers hours before
and after midnight separately.

Using an OR condition prevents the same
portion of working time from being counted twice
when a Sunday is also a public holiday.

---

### BR-PREM-004 — Sunday and holiday allowance

The application contains two representative
allowance calculations.

**Contractual allowance estimate**

```text
Allowance =
Eligible hours * (Eight-hour allowance / 8)
```

**Variable remuneration calculation**

```text
Sunday and holiday variables =
Eligible hours * 6.28
```

Both calculations use cent-level rounding.

The second value contributes to the documented
total estimated variables.

These two fields must not be added together
without checking their intended purpose.

---

### BR-PREM-005 — Night work premium

Eligible night hours are entered manually.

The application does not currently calculate
night work eligibility automatically from
the start and end times.

**Illustrative calculation**

```text
Night premium = Eligible night hours * 1.07
```

Only completed work records contribute
to the documented monthly night premium.

---

### BR-PREM-006 — Monthly night premium allocation

The monthly calculation adjusts night hours
when a shift crosses a calendar month boundary.

```text
Monthly eligible night hours =
Night hours from records starting in the month
-
Night hours after midnight from those records
+
Night hours after midnight allocated to the month
```

The resulting duration is multiplied
by the illustrative night premium rate.

This approach requires consistent manually
entered night-hour values.

---

### BR-PREM-007 — Total estimated variables

```text
Total estimated variables =
Sunday and holiday variables
+
Monthly night premium
+
Dedicated gross overtime amount
```

The dedicated gross overtime amount
currently returns zero.

Additional-hours remuneration is handled
through a separate simulation.

---

### BR-PREM-008 — Previous-month variables

Variable remuneration generated during one month
is included in the following month's estimate.

```mermaid
flowchart LR
    A["Month M working time"] --> B["Estimated variables"]
    B --> C["Month M+1 payroll estimate"]
```

The previous month is identified using
calendar month-end calculations.

This rule represents a projected payment allocation,
not confirmation of actual payment.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="payroll"></a>

## 06 — Payroll estimation

### BR-PAY-001 — Base gross remuneration

```text
Base gross remuneration =
Contractual hours * Contractual gross hourly rate
```

**Fictional example**

```text
140 * 14.50 = 2030.00 EUR
```

---

### BR-PAY-002 — Estimated CTI

The documented application uses
a proportional calculation.

```text
Estimated CTI =
Contractual hours * 241.21 / 151.67
```

The result is rounded to two decimal places.

If contractual hours are missing,
the expression returns zero.

The constants are illustrative parameters
for this documented prototype.

Their current regulatory validity
has not been independently verified.

---

### BR-PAY-003 — Estimated monthly gross remuneration

```text
Estimated monthly gross =
Base gross remuneration
+
Estimated CTI
+
IFSE
+
Differential allowance
```

Missing IFSE and differential allowance
values are treated as zero by the expression.

**Fictional October example**

| Component | Amount |
| :--- | ---: |
| Base gross remuneration | €2,030.00 |
| Estimated CTI | €222.65 |
| IFSE | €85.00 |
| Differential allowance | €0.00 |
| **Estimated monthly gross** | **€2,337.65** |

---

### BR-PAY-004 — Estimated monthly net remuneration

```text
Estimated monthly net =
Estimated monthly gross * 0.80
```

If the estimated gross amount is not positive,
the expression returns zero.

**Fictional example**

```text
2337.65 * 0.80 = 1870.12 EUR
```

The conversion coefficient is a simplified
demonstration assumption.

It does not represent an official
social contribution calculation.

---

### BR-PAY-005 — Estimated hourly gross remuneration

When a gross reference salary is available
and contractual hours are positive:

```text
Estimated hourly gross =
Gross reference salary / Contractual hours
```

Otherwise, the expression returns zero.

This rule prevents division by zero.

---

### BR-PAY-006 — Projected partial remuneration

The projected partial remuneration includes
the estimated monthly gross amount
and estimated variables from the previous month.

The net projection uses the illustrative
gross-to-net conversion coefficient
when no net reference salary is available.

**Observed fictional October values**

| Component | Amount |
| :--- | ---: |
| Estimated monthly gross | €2,337.65 |
| Previous-month variables | €244.13 |
| Partial projected gross | €2,581.78 |
| Partial projected net | €2,065.42 |

---

### BR-PAY-007 — Hourly IHTS reference

The application includes the following
hourly reference calculation:

```text
Hourly IHTS reference =
Monthly index-based gross remuneration * 12 / 1820
```

If the monthly reference is missing,
the expression returns zero.

This field is documented as an existing
calculation component.

Its presence does not establish that
a complete IHTS payroll calculation is implemented.

---

### BR-PAY-008 — Additional-hours base simulation

```text
Additional-hours base simulation =
Entered additional-hours parameter
*
Additional-hours hourly rate
```

The result is rounded to two decimal places.

If either input is missing,
the expression returns zero.

**Fictional example**

```text
8 * 14.50 = 116.00 EUR
```

This amount represents a base simulation,
not a confirmed payment.

The documented expression does not apply
the stored additional-hours coefficient.

---

### BR-PAY-009 — Global estimated net remuneration

When the required contractual inputs are available
and no net reference salary has been entered:

```text
Global estimated net =
Partial projected net
+
Previous-month hours simulation * 0.80
```

**Observed fictional October example**

| Component | Amount |
| :--- | ---: |
| Partial projected net | €2,065.42 |
| Separate gross hours simulation | €116.00 |
| Illustrative net simulation | €92.80 |
| **Global estimated net** | **€2,158.22** |

The partial estimate and global estimate
remain distinct values.

---

### BR-PAY-010 — Reference salary priority

When a net reference salary is available,
the applicable salary display expressions
prioritize that value over calculated estimates.

The exact priority depends on the expression
and its contractual completeness checks.

A missing reference value must not be
replaced with zero merely to satisfy
a required field.

A zero value can be interpreted
as a populated reference.

```mermaid
flowchart TD
    A["Salary display"] --> B{"Contract inputs available?"}
    B -->|No| C["Salary to be determined"]
    B -->|Yes| D{"Net reference available?"}
    D -->|Yes| E["Display reference salary"]
    D -->|No| F["Display calculated estimate"]
```

This diagram represents the Net affiché
decision sequence at a conceptual level.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="reporting"></a>

## 07 — Monthly reporting

### BR-REP-001 — Completed monthly hours

Aggregate working time associated
with the Effectué status.

Both portions of overnight shifts
are allocated to their respective months.

---

### BR-REP-002 — Planned monthly hours

Aggregate working time associated
with the Prévu status.

The same calendar allocation logic
is applied to planned overnight shifts.

---

### BR-REP-003 — Monthly projected total

```text
Monthly total =
Completed monthly hours + Planned monthly hours
```

### Demonstration results

| Month | Completed | Planned | Total |
| :--- | ---: | ---: | ---: |
| September 2026 | 128 h | 0 h | 128 h |
| October 2026 | 140 h | 0 h | 140 h |
| November 2026 | 95 h | 35 h | 130 h |

These values were observed
in the fictional demonstration environment.

---

### BR-REP-004 — Formatted monthly summary

The application combines completed
and planned working time in a readable text field.

```text
Completed hours | Planned hours
```

Visual indicators distinguish
the two categories.

<div align="center">

<img src="../screenshots/04-monthly-summary.png" width="260" alt="Monthly reporting"/>

*Monthly reporting using fictional records.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="decisions"></a>

## 08 — Presentation and decision logic

### BR-UI-001 — Salary display

The salary display depends on
contractual completeness, reference values
and the availability of an additional-hours simulation.

| Condition | Display |
| :--- | :--- |
| Required contract inputs missing | Salaire à déterminer |
| Net reference available | Net réel |
| Separate hours simulation available | Net estimé — heures incluses |
| Uncertain additional-hours amount | Net partiel |
| Other estimation scenario | Net estimé |

Conditions are evaluated according
to the order implemented in the expression.

---

### BR-UI-002 — Partial estimate warning

The application displays contextual warnings
when certain remuneration components
are not included in the partial estimate.

The separate hours simulation remains visible.

The global estimate may include
the illustrative net equivalent of this simulation.

---

### BR-UI-003 — Detailed remuneration breakdown

The application generates a formatted
remuneration summary containing:

- Base gross remuneration.
- Estimated CTI.
- IFSE.
- Differential allowance.
- Previous-month variables.
- Additional-hours status.
- Separate gross hours simulation.
- Partial projected gross.
- Partial projected net.

If contractual information is missing,
the detail displays an alternative message.

<div align="center">

<img src="../screenshots/06-payroll-details-part1.png" width="260" alt="Payroll details"/>
<img src="../screenshots/07-payroll-details-part2.png" width="260" alt="Partial estimation details"/>

*Financial information and uncertainty indicators.*

</div>

---

### BR-UI-004 — Financial uncertainty

Estimated remuneration must remain
distinguishable from entered reference salaries.

The term "secure estimate" used in the interface
refers to the exclusion of uncertain simulated amounts.

It does not represent a guarantee of payment,
financial accuracy or information security.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="traceability"></a>

## 09 — Requirements and testing traceability

The following matrix connects representative
business rules to the documented functional tests.

| Business rules | Test references |
| :--- | :--- |
| BR-TIME-001 | TC-TIME-01 |
| BR-TIME-002 to 004 | TC-TIME-02 |
| BR-TIME-005 | TC-TIME-03 |
| BR-TIME-006 | TC-UI-02 |
| BR-CTR-002 to 003 | TC-TIME-04 |
| BR-CTR-004 to 005 | TC-TIME-05 |
| BR-PREM-001 to 004 | TC-PAY-02 |
| BR-PREM-005 to 006 | TC-PAY-01 |
| BR-PREM-007 to 008 | TC-PAY-03 |
| BR-PAY-001 to 009 | TC-PAY-04 |
| BR-PAY-010 | TC-PAY-05 |
| BR-REP-001 to 004 | TC-UI-02 |
| BR-UI-001 | TC-PAY-05 |
| BR-UI-002 and 004 | TC-PAY-06 |
| BR-UI-003 | TC-UI-03 |

This matrix formalizes functional coverage
retrospectively.

It does not establish that every rule
or every possible input combination
was independently tested.

See [TESTING.md](../TESTING.md)
for the reported validation results.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 10 — Business rule limitations

| ID | Limitation |
| :--- | :--- |
| BR-LIM-01 | Simplified gross-to-net coefficient |
| BR-LIM-02 | Hardcoded financial constants |
| BR-LIM-03 | Manually entered night eligibility |
| BR-LIM-04 | Manually entered public holiday eligibility |
| BR-LIM-05 | Dedicated gross overtime amount returns zero |
| BR-LIM-06 | Additional-hours coefficient not applied in the documented base simulation |
| BR-LIM-07 | One contract per monthly identifier |
| BR-LIM-08 | Overnight model assumes the following calendar day |
| BR-LIM-09 | No exhaustive input boundary validation documented |
| BR-LIM-10 | No independent regulatory payroll certification |

### Future improvements

Potential improvements include:

- Centralized financial parameter management.
- Automatic night-hour eligibility calculation.
- Automatic public holiday identification.
- Extended overtime calculation rules.
- Consistency checks for break allocation.
- Improved handling of missing contract parameters.
- Additional boundary and regression testing.

These improvements are proposals,
not implemented features.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 11 — Français : Règles métier

### Présentation

Les règles métier de Suivi Heures & Paie
traduisent des besoins administratifs
en expressions conditionnelles,
calculs temporels et estimations financières.

Chaque règle documentée possède
un identifiant permettant sa traçabilité.

### Gestion des heures

| Identifiant | Règle |
| :--- | :--- |
| BR-TIME-001 | Calcul des heures travaillées après déduction des pauses |
| BR-TIME-002 | Détection du passage à minuit |
| BR-TIME-003 | Calcul des heures après minuit |
| BR-TIME-004 | Calcul des heures avant minuit |
| BR-TIME-005 | Répartition entre les mois calendaires |
| BR-TIME-006 | Distinction entre postes prévus et effectués |

### Gestion contractuelle

| Identifiant | Règle |
| :--- | :--- |
| BR-CTR-001 | Identification mensuelle des contrats |
| BR-CTR-002 | Agrégation des heures effectuées |
| BR-CTR-003 | Calcul des dépassements positifs |
| BR-CTR-004 | Pourcentage de réalisation contractuelle |
| BR-CTR-005 | Indicateur visuel de progression |

### Majorations et variables

| Identifiant | Règle |
| :--- | :--- |
| BR-PREM-001 | Identification des dimanches |
| BR-PREM-002 | Identification manuelle des jours fériés |
| BR-PREM-003 | Agrégation des heures éligibles |
| BR-PREM-004 | Estimation des indemnités dimanche et férié |
| BR-PREM-005 | Calcul des majorations de nuit |
| BR-PREM-006 | Répartition mensuelle des majorations de nuit |
| BR-PREM-007 | Total des variables estimées |
| BR-PREM-008 | Report des variables à M+1 |

### Estimation salariale

| Identifiant | Règle |
| :--- | :--- |
| BR-PAY-001 | Calcul du traitement brut de base |
| BR-PAY-002 | Estimation proportionnelle du CTI |
| BR-PAY-003 | Estimation du brut mensuel |
| BR-PAY-004 | Estimation du net mensuel |
| BR-PAY-005 | Calcul du taux horaire brut estimé |
| BR-PAY-006 | Estimation prévisionnelle partielle |
| BR-PAY-007 | Calcul de la base horaire IHTS |
| BR-PAY-008 | Simulation de base des heures à payer |
| BR-PAY-009 | Estimation globale du net |
| BR-PAY-010 | Priorité du salaire de référence |

### Suivi mensuel

| Identifiant | Règle |
| :--- | :--- |
| BR-REP-001 | Agrégation des heures effectuées |
| BR-REP-002 | Agrégation des heures prévues |
| BR-REP-003 | Calcul du total mensuel |
| BR-REP-004 | Génération du résumé mensuel |

### Présentation et décision

| Identifiant | Règle |
| :--- | :--- |
| BR-UI-001 | Sélection du salaire affiché |
| BR-UI-002 | Avertissement sur les estimations partielles |
| BR-UI-003 | Génération du détail de paie |
| BR-UI-004 | Distinction des montants incertains |

### Exemple de répartition horaire

Un poste fictif commence le 31 octobre
à 21 h et se termine le 1er novembre à 7 h.

En l'absence de pause :

| Période | Durée |
| :--- | ---: |
| Octobre | 3 h |
| Novembre | 7 h |
| **Total** | **10 h** |

### Exemple d'estimation salariale

Les montants suivants sont entièrement fictifs.

| Composante | Montant |
| :--- | ---: |
| Traitement brut de base | 2 030,00 € |
| CTI estimé | 222,65 € |
| IFSE | 85,00 € |
| Brut mensuel estimé | 2 337,65 € |
| Variables du mois précédent | 244,13 € |
| Brut prévisionnel partiel | 2 581,78 € |
| Net prévisionnel partiel | 2 065,42 € |
| Simulation brute des heures | 116,00 € |
| Net global estimé | 2 158,22 € |

La simulation des heures est distinguée
de l'estimation partielle.

Le coefficient de conversion brut/net
de 80 % constitue une hypothèse illustrative.

### Confidentialité

Les règles documentées ne contiennent
aucun montant salarial personnel identifié.

Les exemples utilisent exclusivement
des données fictives ou des paramètres
de calcul illustratifs.

### Limites

L'application ne constitue pas un logiciel
de paie certifié.

Les règles présentées décrivent
le fonctionnement du prototype,
et non une validation de la réglementation.

Certaines règles nécessitent des saisies manuelles.

Les identifiants de règles et leur matrice
de traçabilité ont été établis rétrospectivement
pour la documentation du portfolio.

Ils ne constituent pas un cahier des charges
historique de la première conception.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*From business requirements to functional logic.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md)

[↑ Back to top / Retour en haut](#top)

</div>
