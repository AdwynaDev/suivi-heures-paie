
<a name="top"></a>

<div align="center">

# ◈ Changelog

### Suivi Heures & Paie

*Project evolution & version history*

![Version](https://img.shields.io/badge/Version-1.0.0-7950B5?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Functional%20Prototype-17131F?style=for-the-badge)

[README](./README.md) · [English](#english) · [Français](#francais) · [Roadmap](#roadmap)

---

[Version 1.0.0](#version-100) · [Known limitations](#known-limitations) · [Future improvements](#roadmap)

</div>

---

<a name="english"></a>

## English

This document records the documented evolution of
Suivi Heures & Paie.

The changelog follows the principles of
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and adopts [Semantic Versioning](https://semver.org/)
for future documented releases.

<a name="version-100"></a>

## [1.0.0] — 2026-12-03

### Initial documented release

First documented portfolio version of the application.

#### Added

**Working time management**

- Creation, consultation, modification and deletion of work records.
- Working time calculation.
- Break deduction.
- Overnight shift detection.
- Working time allocation before and after midnight.
- Cross-month working time allocation.
- Planned and completed shift management.

**Contract management**

- Monthly contract records.
- Contractual working time monitoring.
- Additional working hours calculation.
- Contract completion percentages.
- Dynamic progress indicators.

**Payroll estimation**

- Base gross remuneration calculation.
- Estimated complementary remuneration components.
- Night work premiums.
- Sunday and public holiday premiums.
- Gross and net remuneration estimates.
- Previous-month variable remuneration.
- Separate simulation of additional hours.
- Reference salary and estimated salary distinction.
- Partial estimation warnings.
- Detailed remuneration breakdown.

**Monthly reporting**

- Completed working hours.
- Planned working hours.
- Monthly projected totals.
- Dynamic formatted summaries.

**User interface**

- Four primary navigation views.
- Dark visual identity.
- Purple accent color.
- Interactive data entry forms.
- Contextual status indicators.
- Search and synchronization.

#### Changed — Demonstration environment

- Created an independent AppSheet demonstration application.
- Connected independent Google Sheets data storage.
- Enabled the contract creation action.
- Made gross and net reference salary fields optional.
- Replaced identified personal salary conversion values
  with an illustrative 80% coefficient.

#### Privacy

- Removed original records from the demonstration dataset.
- Introduced fictional contract and working time records.
- Restricted access to the application and its data sources.
- Prepared seven reviewed application screenshots.
- Excluded private application and spreadsheet links
  from the portfolio documentation.

#### Testing

- 18 manual functional tests reported as validated.
- Three fictional monthly contracts.
- 39 fictional work records in the demonstration scenario.
- Three monthly summaries.
- Validation of monthly working time allocation.
- Validation of contract completion indicators.

#### Documentation

- Comprehensive bilingual README.
- Horizontal navigation menu.
- Internal navigation anchors.
- Back-to-top links.
- Architecture diagrams.
- Application screenshot gallery.
- Functional testing summary.
- Privacy and limitations documentation.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="known-limitations"></a>

## Known limitations

- Payroll calculations remain estimates.
- Gross-to-net conversion uses a simplified coefficient.
- Some financial constants are hardcoded.
- Night work eligibility relies on manually entered values.
- The dedicated gross overtime amount returns zero.
- Additional hours are simulated separately.
- No automated testing suite is documented.
- No exhaustive regulatory or security audit has been performed.
- The application configuration is not distributed as standalone source code.
- The application interface is currently in French.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a name="francais"></a>

## Français

Ce document retrace les évolutions documentées
de Suivi Heures & Paie.

La gestion des futures versions s'appuie sur les
principes de Keep a Changelog et du versionnage
sémantique.

## [1.0.0] — 03/12/2026

### Première version documentée

Première version destinée au portfolio technique.

#### Ajouts

**Gestion des heures**

- Création, consultation, modification et suppression.
- Calcul des heures travaillées.
- Déduction des pauses.
- Détection du passage à minuit.
- Répartition des heures entre deux journées.
- Gestion des changements de mois.
- Distinction entre postes prévus et effectués.

**Gestion des contrats**

- Enregistrements contractuels mensuels.
- Suivi des heures contractuelles.
- Calcul des heures complémentaires.
- Indicateurs de progression.
- Identification des dépassements horaires.

**Estimation salariale**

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

**Suivi mensuel**

- Total des heures effectuées.
- Total des heures prévues.
- Projection mensuelle.
- Résumés dynamiques.

**Interface utilisateur**

- Quatre vues principales.
- Identité visuelle sombre.
- Couleur d'accentuation violette.
- Formulaires interactifs.
- Indicateurs contextuels.
- Recherche et synchronisation.

#### Modifications — Environnement de démonstration

- Création d'une application AppSheet indépendante.
- Utilisation d'une source Google Sheets distincte.
- Activation du bouton d'ajout des contrats.
- Passage des champs brut et net de référence en facultatif.
- Remplacement des références salariales personnelles
  identifiées par un coefficient illustratif de 80 %.

#### Confidentialité

- Suppression des enregistrements réels dans les tables de démonstration.
- Création de données fictives.
- Restriction des accès.
- Préparation de sept captures vérifiées.
- Exclusion des liens privés de la documentation publique.

#### Tests

- 18 tests fonctionnels manuels déclarés validés.
- Trois contrats mensuels fictifs.
- 39 postes dans le scénario de démonstration.
- Trois synthèses mensuelles.
- Validation de la répartition mensuelle des heures.
- Validation des indicateurs de progression contractuelle.

#### Documentation

- README bilingue.
- Sommaire horizontal cliquable.
- Ancres de navigation.
- Liens de retour en haut.
- Diagrammes d'architecture.
- Galerie des captures.
- Résultats des tests fonctionnels.
- Confidentialité et limitations connues.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

## Limitations connues

- Les calculs de paie restent estimatifs.
- La conversion brut/net utilise un coefficient simplifié.
- Certaines constantes financières sont codées en dur.
- Les heures de nuit majorables sont renseignées manuellement.
- Le montant brut dédié aux heures supplémentaires retourne zéro.
- Les heures à payer font l'objet d'une simulation distincte.
- Aucun test automatisé n'est documenté.
- Aucun audit réglementaire ou de sécurité exhaustif n'a été réalisé.
- La configuration AppSheet n'est pas distribuée sous forme de code source autonome.
- L'interface est actuellement en français.

<p align="right"><a href="#top">↑ Retour en haut</a></p>

---

<a name="roadmap"></a>

## ◈ Roadmap / Pistes d'évolution

Potential future improvements, not committed features.

Pistes d'amélioration envisagées, sans engagement
de développement ni calendrier défini.

| Improvement / Amélioration | Status / Statut |
| :--- | :--- |
| Configurable financial rates / Taux financiers paramétrables | Proposed |
| Automated night hours calculation / Calcul automatique des heures de nuit | Proposed |
| Extended overtime calculation / Calcul approfondi des heures supplémentaires | Proposed |
| Additional input validation / Contrôles de saisie supplémentaires | Proposed |
| Improved form ergonomics / Ergonomie des formulaires | Proposed |
| Extended functional testing / Tests fonctionnels approfondis | Proposed |
| Automated testing / Tests automatisés | Proposed |
| Multilingual interface / Interface multilingue | Proposed |

<p align="right"><a href="#top">↑ Back to top / Retour en haut</a></p>

---

<div align="center">

### ◈ DATA · LOGIC · AUTOMATION ◈

**AdwynaDev**

LEARN · BUILD · CREATE

[Return to README / Retour au README](./README.md)

[↑ Back to top / Retour en haut](#top)

</div>
