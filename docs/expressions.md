
<a name="top"></a>

<div align="center">

# ◈ AppSheet Expressions

### Suivi Heures & Paie

*Conditional logic, algorithms & financial calculations*

![Language](https://img.shields.io/badge/Language-AppSheet%20Expressions-7950B5?style=for-the-badge)
![Logic](https://img.shields.io/badge/Logic-Conditional%20%26%20Numerical-17131F?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-Anonymized-7950B5?style=for-the-badge)

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md) ·
[Business Rules](./business-rules.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Expression syntax](#syntax) ·
[Working time](#working-time) ·
[Contracts](#contracts) ·
[Premiums](#premiums)

[Payroll](#payroll) ·
[Monthly reporting](#reporting) ·
[Display logic](#display) ·
[Dependencies](#dependencies) ·
[Limitations](#limitations) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Overview

This document presents representative AppSheet
expressions used in Suivi Heures & Paie.

The expressions implement working time calculations,
conditional aggregation, contractual monitoring,
financial estimates and dynamic presentation logic.

The documented expressions were collected from
the application configuration and reviewed
for portfolio publication.

Personal salary reference values identified
in selected expressions were replaced
with an illustrative gross-to-net coefficient.

This document is not a complete export
of the AppSheet application configuration.

### Objectives

- Demonstrate conditional programming logic.
- Document numerical algorithms.
- Explain date and time manipulation.
- Present cross-table data aggregation.
- Document financial calculation dependencies.
- Improve expression maintainability.
- Preserve the confidentiality of original records.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="syntax"></a>

## 02 — Expression syntax

AppSheet provides a declarative expression language
for calculations, conditions and data manipulation.

It is distinct from JavaScript, Python and SQL.

### Representative functions

| Function | Purpose |
| :--- | :--- |
| IF() | Conditional evaluation |
| AND() | Logical conjunction |
| OR() | Logical disjunction |
| ISBLANK() | Missing value detection |
| ISNOTBLANK() | Populated value detection |
| MAX() | Maximum value selection |
| LIST() | List construction |
| SUM() | Numerical aggregation |
| SELECT() | Conditional record selection |
| TOTALMINUTES() | Duration conversion |
| WEEKDAY() | Calendar weekday identification |
| TEXT() | Value formatting |
| ROUND() | Numerical rounding |
| DECIMAL() | Decimal conversion |
| EOMONTH() | Calendar month-end calculation |
| CONCATENATE() | Dynamic text construction |
| CONTAINS() | Text condition evaluation |
| UNIQUEID() | Unique identifier generation |
| TODAY() | Current date |

### Column references

```text
[Column name]
```

### Cross-table column references

```text
TableName[Column name]
```

### Current record context

```text
[_THISROW].[Column name]
```

The current-record reference is particularly
important inside SELECT expressions,
where filtering evaluates records
from another row context.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="working-time"></a>

## 03 — Working time expressions

### EX-TIME-001 — Working time calculation

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Heures travaillées |
| Type | Decimal |
| Business rule | BR-TIME-001 |

```text
IF(
  OR(
    ISBLANK([Début]),
    ISBLANK([Fin])
  ),
  0,
  MAX(
    LIST(
      0.0,
      (
        TOTALMINUTES(
          ([Fin] - [Début])
          + IF(
              [Fin] < [Début],
              "024:00:00",
              "000:00:00"
            )
        )
        - [Pause (min)]
      ) / 60.0
    )
  )
)
```

#### Algorithm

1. Check whether the start or end time is missing.
2. Calculate the elapsed duration.
3. Add 24 hours when the shift crosses midnight.
4. Convert the duration to minutes.
5. Deduct the recorded break.
6. Convert the result to decimal hours.
7. Prevent negative working time.

#### Reference examples

| Start | End | Break | Result |
| :--- | :--- | ---: | ---: |
| 07:00 | 18:00 | 60 min | 10 h |
| 21:00 | 07:00 | 0 min | 10 h |
| 08:00 | 16:00 | 30 min | 7.5 h |

---

### EX-TIME-002 — Midnight detection

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Traverse minuit |
| Type | Yes/No |
| Business rule | BR-TIME-002 |

```text
AND(
  ISNOTBLANK([Début]),
  ISNOTBLANK([Fin]),
  [Fin] < [Début]
)
```

The expression returns TRUE when both
time values are populated and the end
time precedes the start time.

---

### EX-TIME-003 — Hours after midnight

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Heures après minuit |
| Type | Decimal |
| Business rule | BR-TIME-003 |

```text
IF(
  [Traverse minuit] = TRUE,
  MAX(
    LIST(
      0.0,
      (
        TOTALMINUTES([Fin] - "00:00:00")
        - [Pause après minuit (min)]
      ) / 60.0
    )
  ),
  0.0
)
```

The expression calculates the portion
of an overnight shift allocated
to the following calendar day.

Breaks occurring after midnight
are deducted from this portion.

---

### EX-TIME-004 — Hours before midnight

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Heures avant minuit |
| Type | Decimal |
| Business rule | BR-TIME-004 |

```text
IF(
  [Traverse minuit] = TRUE,
  MAX(
    LIST(
      0.0,
      24.0
      - (
          TOTALMINUTES(
            [Début] - "00:00:00"
          ) / 60.0
        )
      - (
          (
            [Pause (min)]
            - [Pause après minuit (min)]
          ) / 60.0
        )
    )
  ),
  [Heures travaillées]
)
```

For overnight shifts, the expression
calculates the working duration
before midnight.

For other shifts, it returns
the total working duration.

### Temporal calculation workflow

```mermaid
flowchart TD
    A["Start and end times"] --> B{"Crosses midnight?"}
    B -->|No| C["Total working hours"]
    B -->|Yes| D["Hours before midnight"]
    B -->|Yes| E["Hours after midnight"]
    C --> F["Starting month"]
    D --> F
    E --> G["Following-day month"]
```

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="contracts"></a>

## 04 — Contract monitoring expressions

### EX-CTR-001 — Completed monthly hours

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Heures effectuées |
| Type | Decimal |
| Business rule | BR-CTR-002 |

```text
SUM(
  SELECT(
    Heures[Heures avant minuit],
    AND(
      TEXT([Date], "YYYY-MM") =
        TEXT([_THISROW].[Début contrat], "YYYY-MM"),
      [Statut] = "Effectué"
    )
  )
)
+
SUM(
  SELECT(
    Heures[Heures après minuit],
    AND(
      TEXT([Date lendemain], "YYYY-MM") =
        TEXT([_THISROW].[Début contrat], "YYYY-MM"),
      [Statut] = "Effectué"
    )
  )
)
```

#### Technical explanation

The expression performs two conditional
aggregations.

The first selects completed working hours
allocated to the starting date.

The second selects completed working hours
allocated to the following date.

Both selections are filtered according
to the contract month.

This avoids allocating an entire overnight
shift exclusively to its starting month.

---

### EX-CTR-002 — Additional working hours

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Heures complémentaires |
| Type | Decimal |
| Business rule | BR-CTR-003 |

```text
MAX(
  LIST(
    0.0,
    [Heures effectuées] - [Heures contrat]
  )
)
```

| Completed | Contractual | Result |
| ---: | ---: | ---: |
| 128 h | 120 h | 8 h |
| 140 h | 140 h | 0 h |
| 95 h | 130 h | 0 h |

The expression identifies a positive
contractual overrun.

It does not independently establish
the amount legally payable.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="premiums"></a>

## 05 — Premium and variable remuneration expressions

### EX-PREM-001 — Sunday identification

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Dimanche |
| Type | Yes/No |
| Business rule | BR-PREM-001 |

```text
WEEKDAY([Date]) = 1
```

The expression identifies Sunday
using the weekday of the recorded date.

---

### EX-PREM-002 — Sunday and holiday hours

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Heures dimanche ou férié |
| Type | Decimal |
| Business rule | BR-PREM-003 |

```text
SUM(
  SELECT(
    Heures[Heures avant minuit],
    AND(
      TEXT([Date], "YYYY-MM") =
        TEXT([_THISROW].[Début contrat], "YYYY-MM"),
      [Statut] = "Effectué",
      OR(
        [Dimanche] = TRUE,
        [Férié] = TRUE
      )
    )
  )
)
+
SUM(
  SELECT(
    Heures[Heures après minuit],
    AND(
      TEXT([Date lendemain], "YYYY-MM") =
        TEXT([_THISROW].[Début contrat], "YYYY-MM"),
      [Statut] = "Effectué",
      OR(
        [Dimanche après minuit] = TRUE,
        [Férié après minuit] = TRUE
      )
    )
  )
)
```

The expression combines temporal filtering,
work status filtering and Boolean eligibility.

The OR condition prevents duplicate counting
within each selected portion of a shift
when both eligibility flags are true.

---

### EX-PREM-003 — Estimated Sunday and holiday allowance

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Indemnité dimanche férié estimée |
| Type | Price |
| Business rule | BR-PREM-004 |

```text
IF(
  ISBLANK([Forfait dimanche férié 8h]),
  0,
  ROUND(
    [Heures dimanche ou férié]
    * ([Forfait dimanche férié 8h] / 8.0)
    * 100
  ) / 100.0
)
```

The configured eight-hour allowance
is converted into an hourly amount.

The result is rounded to two decimal places.

---

### EX-PREM-004 — Sunday and holiday variables

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Variables dimanche férié |
| Type | Price |
| Business rule | BR-PREM-004 |

```text
ROUND(
  [Heures dimanche ou férié]
  * 6.28
  * 100
) / 100.0
```

The value 6.28 is retained as an
illustrative financial parameter.

Its current regulatory validity
has not been independently verified.

---

### EX-PREM-005 — Individual night premium

| Property | Value |
| :--- | :--- |
| Table | Heures |
| Column | Montant majoration nuit |
| Type | Decimal |
| Business rule | BR-PREM-005 |

```text
IF(
  AND(
    [Statut] = "Effectué",
    ISNOTBLANK([Heures de nuit majorables])
  ),
  DECIMAL([Heures de nuit majorables]) * 1.07,
  0.0
)
```

Eligible night hours are entered manually.

The calculation applies only
to completed work records.

---

### EX-PREM-006 — Monthly night premium

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Majoration nuit du mois |
| Type | Price |
| Business rule | BR-PREM-006 |

```text
ROUND(
  (
    SUM(
      SELECT(
        Heures[Heures de nuit majorables],
        AND(
          [Statut] = "Effectué",
          TEXT([Date], "YYYY-MM") =
          TEXT([_THISROW].[Début contrat], "YYYY-MM")
        )
      )
    )
    -
    SUM(
      SELECT(
        Heures[Heures de nuit après minuit],
        AND(
          [Statut] = "Effectué",
          TEXT([Date], "YYYY-MM") =
          TEXT([_THISROW].[Début contrat], "YYYY-MM")
        )
      )
    )
    +
    SUM(
      SELECT(
        Heures[Heures de nuit après minuit],
        AND(
          [Statut] = "Effectué",
          TEXT([Date lendemain], "YYYY-MM") =
          TEXT([_THISROW].[Début contrat], "YYYY-MM")
        )
      )
    )
  ) * 1.07 * 100
) / 100.0
```

#### Algorithm

1. Aggregate eligible night hours
   from records starting in the month.
2. Remove their after-midnight portion.
3. Add after-midnight hours allocated
   to the current month.
4. Apply the illustrative hourly premium.
5. Round the resulting monetary amount.

The calculation depends on consistent
manual entry of eligible night hours.

---

### EX-PREM-007 — Total estimated variables

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Total variables estimées |
| Type | Price |
| Business rule | BR-PREM-007 |

```text
[Variables dimanche férié]
+
[Majoration nuit du mois]
+
[Montant brut heures supplémentaires]
```

The dedicated gross overtime component
currently uses the expression:

```text
0.0
```

This limitation is preserved in the
documentation rather than presented
as a completed overtime calculation.

---

### EX-PREM-008 — Previous-month variables

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Variables du mois précédent |
| Type | Price |
| Business rule | BR-PREM-008 |

```text
SUM(
  SELECT(
    Contrats[Total variables estimées],
    EOMONTH([Début contrat], 0) =
      EOMONTH([_THISROW].[Début contrat], -1)
  )
)
```

The expression identifies the previous
calendar month using EOMONTH.

It then retrieves the corresponding
estimated variable remuneration.

```mermaid
flowchart LR
    A["Month M variables"] --> B["Previous-month lookup"]
    B --> C["Month M+1 estimate"]
```

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="payroll"></a>

## 06 — Payroll estimation expressions

### EX-PAY-001 — Base gross remuneration

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Traitement brut de base |
| Type | Price |
| Business rule | BR-PAY-001 |

```text
[Heures contrat] * [Taux horaire brut contractuel]
```

Fictional example:

```text
140 * 14.50 = 2030.00 EUR
```

---

### EX-PAY-002 — Estimated CTI

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | CTI estimé |
| Type | Price |
| Business rule | BR-PAY-002 |

```text
IF(
  ISBLANK([Heures contrat]),
  0.0,
  ROUND(
    ([Heures contrat] * 241.21 / 151.67) * 100
  ) / 100.0
)
```

The expression applies a proportional
calculation using existing financial constants.

These constants are not presented
as independently verified regulatory rates.

---

### EX-PAY-003 — Estimated monthly gross

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Brut mensuel estimé |
| Type | Price |
| Business rule | BR-PAY-003 |

```text
[Traitement brut de base]
+ [CTI estimé]
+ IF(
    ISBLANK([IFSE brute]),
    0,
    [IFSE brute]
  )
+ IF(
    ISBLANK([Indemnité différentielle]),
    0,
    [Indemnité différentielle]
  )
```

Optional remuneration components
are replaced with zero when missing.

---

### EX-PAY-004 — Estimated monthly net

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Net mensuel estimé |
| Type | Price |
| Business rule | BR-PAY-004 |

```text
IF(
  [Brut mensuel estimé] > 0,
  [Brut mensuel estimé] * 0.80,
  0
)
```

This expression uses the anonymized
demonstration coefficient of 80%.

The original personal salary references
are intentionally excluded.

---

### EX-PAY-005 — Estimated gross hourly rate

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Taux horaire brut estimé |
| Type | Price |
| Business rule | BR-PAY-005 |

```text
IF(
  AND(
    ISNOTBLANK([Brut référence]),
    [Heures contrat] > 0
  ),
  [Brut référence] / [Heures contrat],
  0
)
```

The positive-hours condition
prevents division by zero.

---

### EX-PAY-006 — Projected net remuneration

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Net prévisionnel à percevoir |
| Type | Price |
| Business rule | BR-PAY-006 |

```text
IF(
  AND(
    ISBLANK([Heures contrat]),
    ISBLANK([Net référence])
  ),
  0,
  IF(
    ISNOTBLANK([Net référence]),
    [Net référence],
    ROUND(
      [Brut prévisionnel à percevoir]
      * 0.80 * 100
    ) / 100.0
  )
)
```

An entered net reference salary
takes priority over the calculated estimate.

The simplified conversion coefficient
is used when the reference is missing.

---

### EX-PAY-007 — Hourly IHTS reference

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Base horaire IHTS |
| Type | Decimal |
| Business rule | BR-PAY-007 |

```text
IF(
  ISBLANK([Traitement indiciaire brut mensuel]),
  0.0,
  DECIMAL([Traitement indiciaire brut mensuel])
  * 12 / 1820
)
```

This expression documents an existing
hourly calculation component.

It does not constitute a complete
or certified IHTS calculation.

---

### EX-PAY-008 — Additional-hours base simulation

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Montant de base heures à payer |
| Type | Price |
| Business rule | BR-PAY-008 |

```text
IF(
  OR(
    ISBLANK([Heures supplémentaires payées]),
    ISBLANK([Taux horaire heures complémentaires])
  ),
  0.0,
  ROUND(
    [Heures supplémentaires payées]
    *
    [Taux horaire heures complémentaires]
    * 100
  ) / 100.0
)
```

The calculation multiplies the entered
additional-hours parameter by its hourly rate.

The stored overtime coefficient is not
applied by this expression.

---

### EX-PAY-009 — Global estimated net

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Net global estimé |
| Type | Price |
| Business rule | BR-PAY-009 |

```text
IF(
  OR(
    ISBLANK([Heures contrat]),
    ISBLANK([Taux horaire brut contractuel])
  ),
  0.0,
  IF(
    ISNOTBLANK([Net référence]),
    [Net référence],
    ROUND(
      (
        [Net prévisionnel à percevoir]
        +
        [Simulation heures mois précédent]
        * 0.80
      ) * 100
    ) / 100.0
  )
)
```

The global estimate combines the partial
projected net with the illustrative
net equivalent of the additional-hours simulation.

The entered reference salary takes priority
when the required contractual inputs are available.

### Observed fictional demonstration

| Component | Amount |
| :--- | ---: |
| Partial projected net | €2,065.42 |
| Separate gross hours simulation | €116.00 |
| Illustrative net simulation | €92.80 |
| Global estimated net | €2,158.22 |

These values are demonstration outputs,
not certified payroll calculations.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="reporting"></a>

## 07 — Monthly reporting expressions

### EX-REP-001 — Completed monthly hours

| Property | Value |
| :--- | :--- |
| Table | Suivi mensuel |
| Column | Total heures effectuées |
| Type | Decimal |
| Business rule | BR-REP-001 |

```text
SUM(
  SELECT(
    Heures[Heures avant minuit],
    AND(
      TEXT([Date], "YYYY-MM") = [_THISROW].[Mois],
      [Statut] = "Effectué"
    )
  )
)
+
SUM(
  SELECT(
    Heures[Heures après minuit],
    AND(
      [Mois après minuit] = [_THISROW].[Mois],
      [Statut] = "Effectué"
    )
  )
)
```

This expression aggregates completed hours
using calendar month allocation.

The closing parentheses have been restored
in this documented transcription.

---

### EX-REP-002 — Planned monthly hours

| Property | Value |
| :--- | :--- |
| Table | Suivi mensuel |
| Column | Total heures prévues |
| Type | Decimal |
| Business rule | BR-REP-002 |

```text
SUM(
  SELECT(
    Heures[Heures avant minuit],
    AND(
      TEXT([Date], "YYYY-MM") = [_THISROW].[Mois],
      [Statut] = "Prévu"
    )
  )
)
+
SUM(
  SELECT(
    Heures[Heures après minuit],
    AND(
      [Mois après minuit] = [_THISROW].[Mois],
      [Statut] = "Prévu"
    )
  )
)
```

The aggregation logic is identical
in principle to the completed-hours calculation.

The status filter selects planned records.

---

### EX-REP-003 — Monthly total

| Property | Value |
| :--- | :--- |
| Table | Suivi mensuel |
| Column | Total heures du mois |
| Type | Decimal |
| Business rule | BR-REP-003 |

```text
[Total heures effectuées] + [Total heures prévues]
```

---

### EX-REP-004 — Formatted monthly summary

| Property | Value |
| :--- | :--- |
| Table | Suivi mensuel |
| Column | Résumé heures mensuel |
| Type | Text |
| Business rule | BR-REP-004 |

```text
CONCATENATE(
  "✓ ", [Heures effectuées affichées],
  "  |  ◷ ", [Heures prévues affichées]
)
```

The expression combines formatted
completed and planned working hours
into a readable summary.

<div align="center">

<img src="../screenshots/04-monthly-summary.png" width="260" alt="Monthly summary"/>

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="display"></a>

## 08 — Dynamic display expressions

### EX-UI-001 — Displayed net remuneration

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Net affiché |
| Type | Text |
| Business rule | BR-UI-001 |

```text
IF(
  OR(
    ISBLANK([Heures contrat]),
    ISBLANK([Taux horaire brut contractuel])
  ),
  "Salaire à déterminer",
  IF(
    ISNOTBLANK([Net référence]),
    CONCATENATE(
      TEXT([Net référence]),
      " net réel"
    ),
    IF(
      [Simulation heures mois précédent] > 0,
      CONCATENATE(
        TEXT([Net global estimé]),
        " net estimé ⚠️ (heures incluses)"
      ),
      IF(
        CONTAINS(
          [Heures supplémentaires du mois précédent],
          "montant non inclus"
        ),
        CONCATENATE(
          TEXT([Net prévisionnel à percevoir]),
          " net partiel ⚠️"
        ),
        CONCATENATE(
          TEXT([Net prévisionnel à percevoir]),
          " net estimé"
        )
      )
    )
  )
)
```

### Decision sequence

```mermaid
flowchart TD
    A["Salary display"] --> B{"Contract inputs available?"}
    B -->|No| C["Salary to be determined"]
    B -->|Yes| D{"Net reference available?"}
    D -->|Yes| E["Reference salary"]
    D -->|No| F{"Hours simulation available?"}
    F -->|Yes| G["Global estimate with warning"]
    F -->|No| H{"Uncertain hours excluded?"}
    H -->|Yes| I["Partial estimate"]
    H -->|No| J["Standard estimate"]
```

The nested conditional structure
determines which financial value
and contextual message are displayed.

---

### EX-UI-002 — Partial projected net display

| Property | Value |
| :--- | :--- |
| Table | Contrats |
| Column | Net prévisionnel sécurisé |
| Type | Text |
| Business rule | BR-UI-002 |

```text
IF(
  OR(
    ISBLANK([Heures contrat]),
    ISBLANK([Taux horaire brut contractuel])
  ),
  "Salaire à déterminer",
  IF(
    ISNOTBLANK([Net référence]),
    CONCATENATE(
      TEXT([Net référence]),
      " — salaire réel"
    ),
    CONCATENATE(
      TEXT([Net prévisionnel à percevoir]),
      IF(
        [Statut estimation paie] = "⚠️ Estimation partielle",
        " — estimation partielle, heures supplémentaires non incluses",
        " — estimation provisoire"
      )
    )
  )
)
```

The expression communicates
the estimation status to the user.

The term "sécurisé" refers to the exclusion
of uncertain simulated remuneration.

It does not guarantee financial accuracy,
actual payment or information security.

<div align="center">

<img src="../screenshots/06-payroll-details-part1.png" width="260" alt="Payroll details"/>
<img src="../screenshots/07-payroll-details-part2.png" width="260" alt="Partial estimation warning"/>

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="dependencies"></a>

## 09 — Expression dependencies

### Working time dependencies

```mermaid
flowchart TD
    A["Start and end times"] --> B["Working hours"]
    C["Break duration"] --> B
    A --> D["Midnight detection"]
    B --> E["Hours before midnight"]
    D --> E
    D --> F["Hours after midnight"]
    C --> E
    C --> F
    E --> G["Monthly aggregation"]
    F --> G
    G --> H["Contract monitoring"]
```

### Payroll dependencies

```mermaid
flowchart TD
    A["Contractual parameters"] --> B["Base gross remuneration"]
    A --> C["Estimated CTI"]
    B --> D["Monthly gross estimate"]
    C --> D
    D --> E["Monthly net estimate"]
    D --> F["Projected gross"]
    G["Previous-month variables"] --> F
    F --> H["Projected net"]
    H --> I["Global net estimate"]
    J["Hours simulation"] --> I
    H --> K["Displayed salary"]
    I --> K
    L["Reference salary"] --> K
```

These diagrams represent selected
logical dependencies.

They are not an exhaustive dependency
graph of all 93 AppSheet columns.

### Expression inventory

| Category | Documented expressions |
| :--- | ---: |
| Working time | 4 |
| Contract monitoring | 2 |
| Premiums and variables | 8 |
| Payroll estimation | 9 |
| Monthly reporting | 4 |
| Dynamic display | 2 |
| **Total** | **29** |

### Maintainability considerations

- Avoid unnecessary duplication of calculations.
- Reuse intermediate calculated values.
- Preserve consistent column naming.
- Document financial assumptions.
- Review dependencies before changing expressions.
- Perform regression testing after modifications.
- Distinguish missing values from numerical zero.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 10 — Limitations and future improvements

### Known limitations

| ID | Limitation |
| :--- | :--- |
| EX-LIM-01 | Financial constants are partly hardcoded |
| EX-LIM-02 | Gross-to-net conversion is simplified |
| EX-LIM-03 | Eligible night hours require manual input |
| EX-LIM-04 | Public holiday flags require manual input |
| EX-LIM-05 | Dedicated gross overtime calculation returns zero |
| EX-LIM-06 | Additional-hours base simulation does not apply the stored coefficient |
| EX-LIM-07 | Some display conditions depend on text matching |
| EX-LIM-08 | Overnight calculations assume a shift ending on the following day |
| EX-LIM-09 | Invalid break allocation requires further validation |
| EX-LIM-10 | No exhaustive automated expression testing is documented |

### Potential improvements

- Centralize financial constants.
- Replace hardcoded rates with configurable parameters.
- Improve break allocation validation.
- Automate eligible night-hour calculations.
- Integrate a public holiday calendar.
- Extend overtime calculation rules.
- Replace text-dependent conditions with structured status values.
- Introduce systematic boundary testing.

These improvements are proposals
and are not part of the current implementation.

### Privacy and publication

Only reviewed representative expressions
are included in this document.

Identified personal salary references
are excluded.

The illustrative 0.80 conversion coefficient
does not represent an official contribution rate.

The original application configuration
and private data sources are not distributed.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 11 — Français : Expressions AppSheet

### Présentation

Ce document présente 29 expressions représentatives
de la logique métier de Suivi Heures & Paie.

Les expressions ont été relevées dans
la configuration de l'application,
puis sélectionnées pour la documentation
du portfolio.

Les références salariales personnelles
identifiées ont été anonymisées.

### Compétences techniques mobilisées

| Domaine | Application |
| :--- | :--- |
| Logique conditionnelle | IF, AND, OR |
| Gestion des valeurs manquantes | ISBLANK, ISNOTBLANK |
| Calcul numérique | MAX, ROUND, DECIMAL |
| Agrégation | SUM, SELECT |
| Manipulation temporelle | TOTALMINUTES, WEEKDAY, EOMONTH |
| Manipulation de chaînes | TEXT, CONCATENATE, CONTAINS |
| Relations entre données | Références de colonnes et contexte THISROW |

### Inventaire des expressions

| Identifiant | Expression documentée |
| :--- | :--- |
| EX-TIME-001 | Heures travaillées |
| EX-TIME-002 | Traverse minuit |
| EX-TIME-003 | Heures après minuit |
| EX-TIME-004 | Heures avant minuit |
| EX-CTR-001 | Heures effectuées |
| EX-CTR-002 | Heures complémentaires |
| EX-PREM-001 | Dimanche |
| EX-PREM-002 | Heures dimanche ou férié |
| EX-PREM-003 | Indemnité dimanche férié estimée |
| EX-PREM-004 | Variables dimanche férié |
| EX-PREM-005 | Montant majoration nuit |
| EX-PREM-006 | Majoration nuit du mois |
| EX-PREM-007 | Total variables estimées |
| EX-PREM-008 | Variables du mois précédent |
| EX-PAY-001 | Traitement brut de base |
| EX-PAY-002 | CTI estimé |
| EX-PAY-003 | Brut mensuel estimé |
| EX-PAY-004 | Net mensuel estimé |
| EX-PAY-005 | Taux horaire brut estimé |
| EX-PAY-006 | Net prévisionnel à percevoir |
| EX-PAY-007 | Base horaire IHTS |
| EX-PAY-008 | Montant de base heures à payer |
| EX-PAY-009 | Net global estimé |
| EX-REP-001 | Total heures effectuées |
| EX-REP-002 | Total heures prévues |
| EX-REP-003 | Total heures du mois |
| EX-REP-004 | Résumé heures mensuel |
| EX-UI-001 | Net affiché |
| EX-UI-002 | Net prévisionnel sécurisé |

### Principes algorithmiques

Les expressions utilisent des conditions imbriquées,
des opérations numériques, des filtres,
des agrégations et des références entre tables.

La gestion des postes traversant minuit
permet de répartir les heures entre deux journées
et, si nécessaire, deux mois calendaires.

Les calculs contractuels comparent
les heures effectuées aux objectifs mensuels.

Les calculs financiers distinguent
les montants renseignés, les estimations
partielles et les simulations complémentaires.

### Confidentialité

Les expressions de conversion brut/net
utilisent un coefficient illustratif de 80 %.

Aucune ancienne référence salariale personnelle
identifiée n'est reproduite dans ce document.

Les exemples utilisent des données fictives
ou des paramètres financiers illustratifs.

### Limitations

AppSheet utilise son propre langage d'expressions.

Ce projet ne prétend pas implémenter
un moteur SQL ou un langage de programmation
généraliste.

Les calculs financiers ne constituent pas
une certification réglementaire.

Les expressions présentées forment
un inventaire représentatif,
et non un export exhaustif de l'application.

Les identifiants techniques ont été attribués
rétrospectivement pour faciliter la documentation,
la maintenance et la traçabilité.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Turning requirements into expressions.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md) ·
[Business Rules](./business-rules.md)

[↑ Back to top / Retour en haut](#top)

</div>
