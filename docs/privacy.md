
<a name="top"></a>

<div align="center">

# ◈ Privacy & Data Protection

### Suivi Heures & Paie

*Privacy by design, data protection & responsible publication*

![Privacy](https://img.shields.io/badge/Privacy-Data%20Protection-7950B5?style=for-the-badge)
![Access](https://img.shields.io/badge/Access-Restricted-17131F?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-Fictional-7950B5?style=for-the-badge)

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md) ·
[Business Rules](./business-rules.md) ·
[Expressions](./expressions.md)

---

### Navigation / Sommaire

[Overview](#overview) ·
[Data classification](#classification) ·
[Environment separation](#environments) ·
[Access control](#access)

[Anonymization](#anonymization) ·
[Publication policy](#publication) ·
[Risk assessment](#risks) ·
[Verification](#verification) ·
[Limitations](#limitations) ·
[Français](#francais)

</div>

---

<a name="overview"></a>

## 01 — Privacy overview

Suivi Heures & Paie was initially developed
to address a personal administrative need.

The original application processes information
related to working time, employment contracts
and remuneration.

Such information requires careful handling
and must not be exposed through a public
technical portfolio.

A dedicated demonstration environment
was therefore created to present the application
without distributing original personal records.

### Privacy objectives

- Preserve the original application.
- Protect personal and financial information.
- Separate original and demonstration environments.
- Restrict access to private data sources.
- Replace original records with fictional records.
- Remove identified personal references from expressions.
- Review artifacts before publication.
- Prevent accidental disclosure through GitHub.

This document describes the privacy measures
applied during portfolio preparation.

It does not constitute a formal GDPR compliance
certification or an independent security audit.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="classification"></a>

## 02 — Data classification

The following classification was established
to guide portfolio publication.

| Classification | Description | Publication |
| :--- | :--- | :--- |
| Restricted | Original personal and employment records | Prohibited |
| Confidential | Salary references and private identifiers | Prohibited |
| Internal | Application configuration and private data sources | Restricted |
| Public candidate | Reviewed technical documentation | After verification |
| Public candidate | Fictional demonstration datasets | After verification |
| Public candidate | Reviewed demonstration screenshots | After verification |

### Restricted information

The following information must not be published:

- Original working time records.
- Original employment contracts.
- Actual remuneration values.
- Personal salary reference amounts.
- Personal email addresses.
- Employer-identifying information.
- Private application identifiers.
- Private spreadsheet identifiers.
- Private application links.
- Authentication credentials.
- Access tokens or secrets.
- Original spreadsheet version history.

### Permitted portfolio information

Subject to review:

- Logical application architecture.
- Representative data model.
- Documented business rules.
- Reviewed AppSheet expressions.
- Fictional contract records.
- Fictional working time records.
- Fictional monthly summaries.
- Functional testing documentation.
- Reviewed demonstration screenshots.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="environments"></a>

## 03 — Environment separation

Three distinct environments are considered
in the portfolio publication process.

```mermaid
flowchart TD
    A["Original private application"]
    B["Original private data source"]

    C["Private demonstration application"]
    D["Independent demonstration data source"]

    E["Reviewed documentation"]
    F["Clean fictional datasets"]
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

### 3.1 — Original environment

The original application remains private.

Its purpose is independent of the public
portfolio demonstration.

Original records are excluded from
the GitHub repository.

### 3.2 — Demonstration environment

A separate AppSheet application was created.

The demonstration uses an independent
Google Sheets data source.

The independence of the spreadsheets
was verified by comparing their identifiers.

The data connections of all three
application tables were checked.

| Table | Independent source confirmed |
| :--- | :---: |
| Contrats | Yes |
| Heures | Yes |
| Suivi mensuel | Yes |

### 3.3 — Portfolio environment

The GitHub repository contains selected
project documentation and demonstration artifacts.

It does not provide direct access to
the original application or its data source.

The demonstration application itself
also remains private.

### Environment comparison

| Property | Original | Demonstration | Portfolio |
| :--- | :--- | :--- | :--- |
| Original records | Present | Removed from active tables | Excluded |
| Fictional records | Not required | Present | Selected files |
| Private data source | Yes | Yes | Not distributed |
| Authentication | Private access | Required | Repository-dependent |
| Public application access | No | No | Not applicable |

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="access"></a>

## 04 — Access control

The demonstration application uses
native AppSheet access controls.

### Verified application configuration

| Control | Observed configuration |
| :--- | :--- |
| Require user sign-in | Enabled |
| Authentication provider | Google |
| Allow all signed-in users | Disabled |
| Invited users | None |
| Application owner | Project creator |
| Public application access | Not enabled in reviewed settings |

### Google Sheets access

The demonstration spreadsheet was checked
for restricted sharing.

| Control | Reported configuration |
| :--- | :--- |
| General access | Restricted |
| Additional authorized users | None reported |
| Public sharing | Disabled |
| Private spreadsheet link publication | Prohibited |

### Automation review

The AppSheet automation configuration
was reviewed before removing original records.

No configured AppSheet automation bots
were observed.

This check was intended to reduce the risk
of unintended notifications or automated
external actions during data preparation.

It does not establish the absence of every
possible external integration.

### Security boundaries

Authentication and access control
are provided by the underlying platform.

The project does not implement:

- A custom authentication server.
- A custom password storage mechanism.
- A custom authorization framework.
- Independently developed encryption mechanisms.

These capabilities must not be attributed
to custom application development.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="anonymization"></a>

## 05 — Anonymization and demonstration preparation

### 5.1 — Preparation procedure

The following procedure was applied
during demonstration preparation.

```mermaid
flowchart TD
    A["Duplicate private application"]
    B["Create independent data source"]
    C["Verify all table connections"]
    D["Review access permissions"]
    E["Review configured automation bots"]
    F["Remove original active records"]
    G["Synchronize application"]
    H["Review personal references in expressions"]
    I["Insert fictional records"]
    J["Perform functional testing"]
    K["Review screenshots"]
    L["Prepare portfolio artifacts"]

    A --> B --> C --> D --> E
    E --> F --> G --> H --> I
    I --> J --> K --> L
```

### 5.2 — Removal of original active records

Original records were removed from
the active demonstration tables.

| Table | Operation |
| :--- | :--- |
| Heures | Original work records removed |
| Contrats | Original contract records removed |
| Suivi mensuel | Original monthly records removed |

Table headers and application structure
were preserved.

After synchronization, the four primary
application views were checked to confirm
that original records were no longer displayed.

### 5.3 — Expression review

Removing spreadsheet records alone
does not remove information embedded
directly in application expressions.

Selected financial expressions were reviewed
for personal salary reference values.

Three identified gross-to-net conversion
expressions were updated in the demonstration.

| Expression | Modification |
| :--- | :--- |
| Net mensuel estimé | Illustrative coefficient |
| Net prévisionnel à percevoir | Illustrative coefficient |
| Net global estimé | Illustrative coefficient |

The replacement coefficient is:

```text
0.80
```

The original personal reference amounts
are intentionally excluded from this repository.

The coefficient is an illustrative assumption,
not a verified social contribution rate.

### 5.4 — Initial values and configuration

Selected initial values and financial
expressions were reviewed.

Application descriptions and visible
configuration elements were also checked
for personal information.

This review was representative rather than
an exhaustive audit of every configuration field.

### 5.5 — Fictional demonstration dataset

The demonstration scenario was prepared
using fictional records.

| Dataset | Scenario size |
| :--- | ---: |
| Monthly contracts | 3 |
| Working time records | 39 |
| Monthly summaries | 3 |

The fictional records were designed
to demonstrate working time calculations,
contract progression and remuneration estimates.

They are not modified copies of individual
original employment records.

### 5.6 — Screenshot preparation

Seven demonstration screenshots were prepared.

| Screenshot | Content |
| :--- | :--- |
| 01-payroll.png | Payroll overview |
| 02-timesheets.png | Working time records |
| 03-contracts.png | Contract progression |
| 04-monthly-summary.png | Monthly reporting |
| 05-entry-form.png | Working time entry form |
| 06-payroll-details-part1.png | Payroll details |
| 07-payroll-details-part2.png | Additional payroll details |

The screenshots were reviewed for visible
personal information and private identifiers.

Image metadata was removed during
portfolio image preparation.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="publication"></a>

## 06 — Publication policy

### PRIV-001 — Original data exclusion

Original personal and employment records
must not be included in the repository.

### PRIV-002 — Independent demonstration

Demonstration activities must use
the separate demonstration environment.

### PRIV-003 — Restricted application access

The original and demonstration applications
must remain private under the current
portfolio publication strategy.

### PRIV-004 — Private data source exclusion

Private Google Sheets links and identifiers
must not be published.

### PRIV-005 — Expression review

Expressions must be reviewed before publication
to identify personal reference values,
private identifiers and other sensitive content.

### PRIV-006 — Screenshot review

Screenshots must use fictional data
and exclude visible personal information.

### PRIV-007 — Metadata review

Published files must be reviewed for
unnecessary identifying metadata.

### PRIV-008 — Clean dataset publication

Public demonstration datasets must be created
as separate clean files.

The private demonstration spreadsheet
must not be distributed directly.

### PRIV-009 — Version history protection

Removing data from active spreadsheet cells
does not guarantee removal from version history.

The demonstration spreadsheet remains private
because historical versions may contain
previously removed information.

### PRIV-010 — Repository visibility

The repository is prepared privately
before final publication.

Public visibility is permitted only
after review of the intended publication artifacts.

### PRIV-011 — Commit history review

Confidential information must not be committed,
even while the repository is private.

Deleting a file from the current branch
does not necessarily remove it from Git history.

The repository history must be considered
during the final confidentiality review.

### PRIV-012 — Future publication review

New files, screenshots and documentation updates
must be reviewed before publication.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="risks"></a>

## 07 — Privacy risk assessment

The following qualitative risk register
was established retrospectively.

It describes representative disclosure risks
and the associated mitigation measures.

It is not a formal penetration test
or quantified security assessment.

| ID | Risk | Potential impact | Mitigation |
| :--- | :--- | :--- | :--- |
| RISK-01 | Shared original data source | Original records modified or exposed | Independent spreadsheet and connection checks |
| RISK-02 | Public application access | Unauthorized consultation | Restricted access and authentication |
| RISK-03 | Public spreadsheet access | Financial information disclosure | Restricted sharing |
| RISK-04 | Original records in screenshots | Personal information disclosure | Fictional demonstration and screenshot review |
| RISK-05 | Personal values embedded in expressions | Salary reference disclosure | Selected expression review and replacement |
| RISK-06 | Spreadsheet version history | Recovery of removed personal records | Keep spreadsheet private |
| RISK-07 | Unintended automation | External notifications or actions | Review configured AppSheet bots |
| RISK-08 | Private links in documentation | Exposure of internal identifiers | Exclude private links |
| RISK-09 | Identifying image metadata | Unnecessary information disclosure | Metadata removal and review |
| RISK-10 | Sensitive Git commit history | Persistent information disclosure | Pre-commit and pre-publication review |
| RISK-11 | Future unreviewed updates | Accidental disclosure | Repeat confidentiality checks |
| RISK-12 | Unreviewed configuration fields | Residual personal references | Keep application private and publish selected artifacts only |

### Residual risks

The privacy preparation reduces the identified
risks but does not eliminate every possible
disclosure scenario.

Residual considerations include:

- Historical spreadsheet versions.
- Historical application configurations.
- Unreviewed application expressions.
- Platform-managed logs and backups.
- Future configuration changes.
- Future publication errors.
- Repository commit history.

The private environments must therefore
remain separate from the public portfolio.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="verification"></a>

## 08 — Privacy verification

### 8.1 — Completed preparation checks

The following checks were reported as completed
during demonstration preparation.

| ID | Verification | Status |
| :--- | :--- | :---: |
| PRIV-TC-01 | Separate AppSheet application created | PASS |
| PRIV-TC-02 | Different spreadsheet identifiers confirmed | PASS |
| PRIV-TC-03 | Contrats data connection checked | PASS |
| PRIV-TC-04 | Heures data connection checked | PASS |
| PRIV-TC-05 | Suivi mensuel data connection checked | PASS |
| PRIV-TC-06 | Application authentication reviewed | PASS |
| PRIV-TC-07 | Invited users reviewed | PASS |
| PRIV-TC-08 | Spreadsheet sharing reviewed | PASS |
| PRIV-TC-09 | Configured AppSheet bots reviewed | PASS |
| PRIV-TC-10 | Original active records removed from demonstration | PASS |
| PRIV-TC-11 | Empty application views verified after synchronization | PASS |
| PRIV-TC-12 | Identified personal conversion references replaced | PASS |
| PRIV-TC-13 | Fictional demonstration records introduced | PASS |
| PRIV-TC-14 | Demonstration screenshots reviewed | PASS |

These statuses reflect manual preparation checks
and confirmations by the project creator.

They do not represent independently executed
security tests.

### 8.2 — Final repository publication checklist

The following checklist must be completed
before making the repository public.

- [ ] Review README content.
- [ ] Review all technical documentation.
- [ ] Review all published expressions.
- [ ] Review fictional CSV datasets.
- [ ] Review every screenshot.
- [ ] Review file metadata.
- [ ] Verify absence of personal salary references.
- [ ] Verify absence of personal email addresses.
- [ ] Verify absence of private application identifiers.
- [ ] Verify absence of private spreadsheet identifiers.
- [ ] Verify absence of authentication credentials.
- [ ] Review repository commit history.
- [ ] Verify original application remains private.
- [ ] Verify demonstration application remains private.
- [ ] Verify both spreadsheets remain private.
- [ ] Approve final repository visibility change.

The checklist remains intentionally unmarked
until the final publication review is completed.

### 8.3 — Future maintenance

Repeat the relevant privacy checks whenever:

- New demonstration records are introduced.
- New expressions are documented.
- New screenshots are prepared.
- Application access settings change.
- Data sources are modified.
- Repository visibility changes.
- Additional files are published.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="limitations"></a>

## 09 — Security and compliance limitations

The project uses platform-provided
authentication and access controls.

The privacy measures described in this document
are limited to the reviewed application
configuration and portfolio preparation process.

The following have not been independently
verified or certified:

- Full GDPR compliance.
- Exhaustive application security.
- Encryption implementation.
- Platform infrastructure security.
- Complete data retention behavior.
- Historical data deletion.
- Automated vulnerability scanning.
- Penetration testing.
- Comprehensive configuration auditing.
- Formal data protection impact assessment.

### Regulatory considerations

The project applies practical principles
of data minimization, access restriction,
environment separation and publication review.

These measures are not sufficient by themselves
to establish regulatory compliance.

### Scope of publication

The repository is a technical portfolio
and documentation project.

It is not intended to operate as a public
payroll service or to collect third-party
employment information.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## 10 — Français : Confidentialité et protection des données

### Présentation

Suivi Heures & Paie a initialement été conçu
pour répondre à un besoin administratif personnel.

L'application originale contient des informations
relatives aux horaires, aux contrats et
à la rémunération.

La préparation du portfolio a donc nécessité
une séparation des environnements et
un contrôle des informations publiées.

### Classification des données

| Catégorie | Politique de publication |
| :--- | :--- |
| Données personnelles originales | Interdite |
| Contrats réels | Interdite |
| Montants salariaux réels | Interdite |
| Identifiants privés | Interdite |
| Informations d'authentification | Interdite |
| Documentation technique vérifiée | Autorisée après contrôle |
| Données fictives | Autorisée après contrôle |
| Captures de démonstration vérifiées | Autorisée après contrôle |

### Séparation des environnements

Trois environnements sont distingués :

1. Application originale privée.
2. Application de démonstration privée.
3. Repository GitHub destiné au portfolio.

La démonstration utilise un classeur indépendant.

Les identifiants des deux classeurs ont été
comparés et les connexions des trois tables
ont été vérifiées.

### Contrôle des accès

Les paramètres examinés comprennent :

- Authentification obligatoire.
- Authentification Google.
- Accès limité aux utilisateurs autorisés.
- Absence d'utilisateurs invités.
- Partage restreint du classeur.
- Absence de Bots AppSheet configurés.

Ces mécanismes reposent sur les fonctionnalités
natives des plateformes utilisées.

### Préparation des données fictives

La préparation de la démonstration comprend :

- Duplication de l'application.
- Vérification de l'indépendance des sources.
- Vérification des accès.
- Suppression des enregistrements réels des tables actives.
- Synchronisation de l'application.
- Vérification des vues vides.
- Anonymisation des références salariales identifiées.
- Création des enregistrements fictifs.
- Tests fonctionnels.
- Vérification des captures.

Les trois expressions de conversion brut/net
identifiées utilisent désormais un coefficient
illustratif de 80 % dans la démonstration.

### Protection des historiques

La suppression des données dans les cellules
actives ne garantit pas leur disparition
de l'historique des versions.

Le classeur de démonstration reste donc privé.

Les données destinées à GitHub doivent être
préparées dans des fichiers propres et distincts.

L'historique Git doit également être pris
en compte avant la publication du repository.

### Politique de publication

| Identifiant | Règle |
| :--- | :--- |
| PRIV-001 | Exclusion des données originales |
| PRIV-002 | Environnement de démonstration indépendant |
| PRIV-003 | Accès restreint aux applications |
| PRIV-004 | Exclusion des sources privées |
| PRIV-005 | Vérification des expressions |
| PRIV-006 | Vérification des captures |
| PRIV-007 | Contrôle des métadonnées |
| PRIV-008 | Création de fichiers fictifs propres |
| PRIV-009 | Protection des historiques |
| PRIV-010 | Contrôle de la visibilité du repository |
| PRIV-011 | Vérification de l'historique Git |
| PRIV-012 | Contrôle des futures publications |

### Gestion des risques

Les principaux risques identifiés concernent :

- L'utilisation accidentelle du classeur original.
- La publication de données salariales.
- Les références personnelles dans les expressions.
- Les captures contenant des informations privées.
- Les historiques de versions.
- Les liens et identifiants privés.
- Les métadonnées.
- Les futures modifications non vérifiées.

Des mesures de réduction de ces risques
ont été appliquées pendant la préparation.

### Contrôle final

Une vérification finale du repository
doit être réalisée avant sa publication.

Les applications et leurs classeurs
resteront privés.

Seuls les documents techniques,
les captures vérifiées et les fichiers
de démonstration propres seront publiés.

### Limites

Ce document ne constitue pas :

- Une certification de conformité au RGPD.
- Un audit exhaustif de sécurité.
- Un test d'intrusion.
- Une analyse d'impact réglementaire.
- Une garantie d'effacement définitif des données.

Les contrôles réalisés sont manuels
et limités au périmètre examiné.

La confidentialité constitue une exigence
permanente du projet.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

*Protect data. Build responsibly.*

**AdwynaDev**

LEARN · BUILD · CREATE

[README](../README.md) ·
[CHANGELOG](../CHANGELOG.md) ·
[TESTING](../TESTING.md) ·
[Architecture](./architecture.md) ·
[Data Model](./data-model.md) ·
[Business Rules](./business-rules.md) ·
[Expressions](./expressions.md)

[↑ Back to top / Retour en haut](#top)

</div>
