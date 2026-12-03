
<a name="top"></a>

<div align="center">

# ◈ Functional Testing

### Suivi Heures & Paie

*Quality Assurance & Functional Validation*

![Tests](https://img.shields.io/badge/Tests-18%2F18-238636?style=for-the-badge)
![Validation](https://img.shields.io/badge/Validation-Manual-7950B5?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-DEMO-17131F?style=for-the-badge)

[README](./README.md) · [CHANGELOG](./CHANGELOG.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Environment](#environment) ·
[Methodology](#methodology) ·
[Test cases](#test-cases) ·
[Results](#results)

[Limitations](#limitations) ·
[Regression testing](#regression) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Overview

This document describes the manual functional validation
of the Suivi Heures & Paie demonstration application.

The objective is to verify that the application behaves
as expected according to its documented business rules.

| Parameter | Value |
| :--- | :--- |
| Project | Suivi Heures & Paie |
| Documented version | 1.0.0 |
| Validation date | December 3, 2026 |
| Tester | AdwynaDev |
| Testing method | Manual functional testing |
| Environment | Private demonstration application |
| Dataset | Fictional |
| Reported result | 18/18 validated |

The detailed acceptance criteria below formalize the
functional checks reported as validated by the project
creator. They are not automated execution logs.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="environment"></a>

## 02 — Testing environment

| Component | Configuration |
| :--- | :--- |
| Application platform | AppSheet |
| Data storage | Google Sheets |
| Business logic | AppSheet Expressions |
| Authentication | Google |
| Access | Restricted |
| Application interface | French |
| Environment | Independent demonstration copy |

### Demonstration dataset

- Three fictional monthly contracts.
- 39 fictional work records in the baseline scenario.
- Three monthly summaries.
- Fictional salary reference values.
- Illustrative financial parameters.
- Simplified gross-to-net coefficient of 80%.

### Baseline expected values

| Month | Contract | Completed | Planned | Total |
| :--- | ---: | ---: | ---: | ---: |
| September 2026 | 120 h | 128 h | 0 h | 128 h |
| October 2026 | 140 h | 140 h | 0 h | 140 h |
| November 2026 | 130 h | 95 h | 35 h | 130 h |

The original application and personal records
are excluded from the testing environment.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="methodology"></a>

## 03 — Testing methodology

The validation process focuses on observable
application behavior and expected business outcomes.

### Test identification

| Prefix | Category |
| :--- | :--- |
| TC-DATA | Data management |
| TC-TIME | Working time calculations |
| TC-PAY | Payroll estimation |
| TC-UI | User interface |

### Status definitions

| Status | Meaning |
| :--- | :--- |
| PASS | Functionality reported as validated |
| FAIL | Expected behavior not achieved |
| BLOCKED | Test cannot be completed |
| NOT TESTED | Test has not been performed |

### Validation principles

1. Use the independent demonstration environment.
2. Use fictional data only.
3. Identify the functionality under evaluation.
4. Define the expected behavior.
5. Compare the observed behavior with expectations.
6. Record the validation status.
7. Document identified limitations.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="test-cases"></a>

## 04 — Functional test cases

### 4.1 — Data management

| ID | Test | Acceptance criterion | Status |
| :--- | :--- | :--- | :---: |
| TC-DATA-01 | Record creation | A new work record can be saved and displayed. | PASS |
| TC-DATA-02 | Record modification | Changes to an existing work record can be saved. | PASS |
| TC-DATA-03 | Record deletion | A selected work record can be removed. | PASS |
| TC-DATA-04 | Synchronization | Application data can be synchronized with Google Sheets. | PASS |

**Reported result: 4/4 validated.**

<p align="right"><a href="#top">↑ Back to top</a></p>

---

### 4.2 — Working time calculations

| ID | Test | Acceptance criterion | Status |
| :--- | :--- | :--- | :---: |
| TC-TIME-01 | Break deduction | Break duration is deducted from working time. | PASS |
| TC-TIME-02 | Overnight shift | A shift ending after midnight is handled correctly. | PASS |
| TC-TIME-03 | Cross-month allocation | Working hours are allocated to their respective calendar months. | PASS |
| TC-TIME-04 | Additional working hours | Positive contractual overruns are calculated. | PASS |
| TC-TIME-05 | Contract progression | Completion percentages reflect completed and contractual hours. | PASS |

**Reported result: 5/5 validated.**

#### Reference calculation examples

The following examples illustrate expected behavior
according to the documented expressions.

| Scenario | Expected result |
| :--- | :--- |
| 08:00–16:00, 30-minute break | 7.5 hours |
| 21:00–07:00, no break | 10 hours |
| 31 October, 21:00–07:00 | 3 h in October and 7 h in November |
| 128 completed hours, 120 contractual hours | 8 additional hours |
| 110 completed hours, 120 contractual hours | 0 additional hours |

These examples are reference calculations, not
individually recorded execution results.

#### Observed contract progression

| Month | Expected | Observed | Result |
| :--- | ---: | ---: | :---: |
| September 2026 | 106.67% | 106.67% | PASS |
| October 2026 | 100% | 100% | PASS |
| November 2026 | 73.08% | 73.08% | PASS |

<div align="center">

<img src="./screenshots/03-contracts.png" width="260" alt="Validated contract progression"/>

*Contract progression in the demonstration application.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

### 4.3 — Payroll estimation

| ID | Test | Acceptance criterion | Status |
| :--- | :--- | :--- | :---: |
| TC-PAY-01 | Night work premium | Eligible night hours contribute to estimated premiums. | PASS |
| TC-PAY-02 | Sunday and public holiday premiums | Eligible completed hours contribute to estimated premiums. | PASS |
| TC-PAY-03 | Previous-month variables | Estimated variables are carried into the following month. | PASS |
| TC-PAY-04 | Gross and net estimation | Salary estimates are calculated from the configured parameters. | PASS |
| TC-PAY-05 | Reference salary distinction | Reference salaries are distinguished from calculated estimates. | PASS |
| TC-PAY-06 | Partial estimation warning | Uncertain remuneration components trigger contextual warnings. | PASS |

**Reported result: 6/6 validated.**

#### Observed demonstration salary values

| Month | Displayed net | Status |
| :--- | ---: | :--- |
| September 2026 | €1,616.00 | Fictional reference salary |
| October 2026 | €2,158.22 | Estimate including simulated additional hours |
| November 2026 | €1,840.50 | Estimate |

#### October demonstration details

| Indicator | Observed value |
| :--- | ---: |
| Estimated monthly net | €1,870.12 |
| Previous-month variables | €244.13 |
| Partial projected net | €2,065.42 |
| Separate gross hours simulation | €116.00 |
| Global estimated net | €2,158.22 |

These values are fictional application outputs.

Their observation does not constitute independent
verification of every underlying financial calculation
or certification of payroll compliance.

<div align="center">

<img src="./screenshots/06-payroll-details-part1.png" width="260" alt="Payroll estimation details"/>
<img src="./screenshots/07-payroll-details-part2.png" width="260" alt="Partial estimation warning"/>

*Payroll estimation and contextual warnings.*

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

### 4.4 — User interface

| ID | Test | Acceptance criterion | Status |
| :--- | :--- | :--- | :---: |
| TC-UI-01 | Navigation | All four primary application views are accessible. | PASS |
| TC-UI-02 | Monthly summary | Completed and planned hours are displayed in the monthly summary. | PASS |
| TC-UI-03 | Payroll details | Detailed remuneration information can be consulted. | PASS |

**Reported result: 3/3 validated.**

<div align="center">

<img src="./screenshots/01-payroll.png" width="180" alt="Payroll view"/>
<img src="./screenshots/02-timesheets.png" width="180" alt="Timesheet view"/>
<img src="./screenshots/03-contracts.png" width="180" alt="Contract view"/>
<img src="./screenshots/04-monthly-summary.png" width="180" alt="Monthly summary view"/>

</div>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="results"></a>

## 05 — Validation results

| Category | Passed | Total | Reported success rate |
| :--- | ---: | ---: | ---: |
| Data management | 4 | 4 | 100% |
| Working time calculations | 5 | 5 | 100% |
| Payroll estimation | 6 | 6 | 100% |
| User interface | 3 | 3 | 100% |
| **Total** | **18** | **18** | **100%** |

<div align="center">

![Passed](https://img.shields.io/badge/Passed-18-238636?style=for-the-badge)
![Failed](https://img.shields.io/badge/Failed-0-17131F?style=for-the-badge)
![Blocked](https://img.shields.io/badge/Blocked-0-17131F?style=for-the-badge)

</div>

### Observed monthly totals

| Month | Expected total | Observed total | Result |
| :--- | ---: | ---: | :---: |
| September 2026 | 128 h | 128 h | PASS |
| October 2026 | 140 h | 140 h | PASS |
| November 2026 | 130 h | 130 h | PASS |

<div align="center">

<img src="./screenshots/04-monthly-summary.png" width="260" alt="Validated monthly totals"/>

</div>

### Validation conclusion

All 18 selected functional checks were reported
as validated by the project creator.

The documented demonstration is considered functional
within the scope of these manual checks.

A 100% success rate applies only to the selected
test cases, not to the entire application.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 06 — Testing limitations

The current validation does not include:

- Automated unit testing.
- Automated integration testing.
- Automated end-to-end testing.
- Exhaustive edge-case testing.
- Performance and load testing.
- Cross-browser compatibility testing.
- Exhaustive mobile device compatibility testing.
- Independent security penetration testing.
- Independent regulatory payroll verification.

### Known application limitations

| Reference | Limitation |
| :--- | :--- |
| LIM-01 | Simplified gross-to-net conversion coefficient |
| LIM-02 | Hardcoded financial constants |
| LIM-03 | Manually entered eligible night hours |
| LIM-04 | Dedicated gross overtime amount returns zero |
| LIM-05 | Separate additional-hours simulation |
| LIM-06 | French-only application interface |

These limitations are documented independently
of the functional validation results.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="regression"></a>

## 07 — Future regression testing

The following checklist is proposed for future
application updates.

It is a planned testing procedure, not an additional
completed validation session.

- [ ] Verify data source connectivity.
- [ ] Verify record creation.
- [ ] Verify record modification.
- [ ] Verify record deletion.
- [ ] Verify synchronization.
- [ ] Verify break deduction.
- [ ] Verify overnight shifts.
- [ ] Verify cross-month allocation.
- [ ] Verify contractual overruns.
- [ ] Verify contract progression.
- [ ] Verify night work premiums.
- [ ] Verify Sunday and public holiday premiums.
- [ ] Verify previous-month variable remuneration.
- [ ] Verify gross and net estimates.
- [ ] Verify reference salary handling.
- [ ] Verify partial estimation warnings.
- [ ] Verify application navigation.
- [ ] Verify monthly summaries.
- [ ] Verify payroll details.
- [ ] Review confidentiality before publication.

### Future test priorities

| Priority | Proposed test |
| :--- | :--- |
| High | Missing or invalid working time values |
| High | Break duration exceeding shift duration |
| High | December-to-January allocation |
| High | Missing contract references |
| High | Financial calculation boundary cases |
| High | Unauthorized access attempts |
| Medium | Duplicate monthly contract keys |
| Medium | Large datasets |
| Medium | Different screen sizes |
| Medium | Extended regression testing |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 08 — Français : Cahier de recette

### Présentation

Ce document présente la validation fonctionnelle
manuelle de l'application Suivi Heures & Paie.

| Paramètre | Valeur |
| :--- | :--- |
| Version documentée | 1.0.0 |
| Date de validation | 03/12/2026 |
| Responsable des tests | AdwynaDev |
| Environnement | Application DEMO indépendante |
| Données | Fictives |
| Résultat déclaré | 18/18 tests validés |

Les critères ci-dessous formalisent les fonctionnalités
déclarées validées. Ils ne constituent pas des journaux
d'exécution automatisés.

### Gestion des données

| Identifiant | Test | Critère de validation | Résultat |
| :--- | :--- | :--- | :---: |
| TC-DATA-01 | Ajout | Création et affichage d'un poste | OK |
| TC-DATA-02 | Modification | Enregistrement des modifications | OK |
| TC-DATA-03 | Suppression | Suppression d'un poste sélectionné | OK |
| TC-DATA-04 | Synchronisation | Synchronisation avec Google Sheets | OK |

### Calculs horaires

| Identifiant | Test | Critère de validation | Résultat |
| :--- | :--- | :--- | :---: |
| TC-TIME-01 | Pauses | Déduction du temps de pause | OK |
| TC-TIME-02 | Passage à minuit | Gestion des postes de nuit | OK |
| TC-TIME-03 | Changement de mois | Répartition des heures entre les mois | OK |
| TC-TIME-04 | Heures complémentaires | Calcul du dépassement positif | OK |
| TC-TIME-05 | Progression | Calcul du taux de réalisation contractuelle | OK |

### Rémunération

| Identifiant | Test | Critère de validation | Résultat |
| :--- | :--- | :--- | :---: |
| TC-PAY-01 | Nuit | Calcul des majorations éligibles | OK |
| TC-PAY-02 | Dimanches et fériés | Prise en compte des heures éligibles | OK |
| TC-PAY-03 | Report M+1 | Report des variables au mois suivant | OK |
| TC-PAY-04 | Brut et net | Production des estimations salariales | OK |
| TC-PAY-05 | Salaire réel | Distinction entre référence et estimation | OK |
| TC-PAY-06 | Alertes | Affichage des avertissements contextuels | OK |

### Interface utilisateur

| Identifiant | Test | Critère de validation | Résultat |
| :--- | :--- | :--- | :---: |
| TC-UI-01 | Navigation | Accès aux quatre vues principales | OK |
| TC-UI-02 | Suivi mensuel | Affichage des heures effectuées et prévues | OK |
| TC-UI-03 | Détail paie | Consultation des composantes salariales | OK |

### Bilan

| Catégorie | Tests validés |
| :--- | ---: |
| Gestion des données | 4/4 |
| Calculs horaires | 5/5 |
| Rémunération | 6/6 |
| Interface utilisateur | 3/3 |
| **Total** | **18/18** |

### Limites de la validation

La validation est exclusivement fonctionnelle et manuelle.

Elle ne constitue ni un audit exhaustif de sécurité,
ni une certification réglementaire, ni une garantie
d'exactitude de l'ensemble des calculs de paie.

Les données utilisées sont fictives.

L'application originale et ses données personnelles
restent exclues du repository.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Quality through validation.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](./README.md) · [CHANGELOG](./CHANGELOG.md)

[↑ Back to top / Retour en haut](#top)

</div>
