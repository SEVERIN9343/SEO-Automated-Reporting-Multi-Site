# SEO Automated Reporting — Multi-Site

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Automation](https://img.shields.io/badge/Automation-n8n-EA4B71)
![AI](https://img.shields.io/badge/AI-OpenAI-412991)
![SEO](https://img.shields.io/badge/SEO-Google_Search_Console-4285F4)
![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E)
![Deployment](https://img.shields.io/badge/Deployment-n8n_Cloud-orange)

## Présentation du projet

SEO Automated Reporting est une solution d'automatisation du reporting SEO multi-sites combinant collecte de données, intelligence artificielle, génération de rapports et distribution automatique par e-mail.

Le projet a été développé avec n8n dans un environnement Docker, puis migré vers n8n Cloud.

## Problématique métier

Le suivi manuel des performances SEO de plusieurs sites implique des tâches répétitives de collecte, d'analyse, de rédaction et de transmission des rapports.

Cette automatisation vise à :

- Réduire les tâches manuelles de reporting.
- Centraliser la configuration des sites.
- Faciliter l'analyse des performances SEO.
- Identifier les opportunités d'optimisation.
- Automatiser la transmission des rapports.
- Assurer la traçabilité des opérations.

## Fonctionnalités principales

- Déclenchement automatique planifié.
- Gestion dynamique de plusieurs sites web.
- Vérification du statut des sites.
- Contrôle de la configuration Google Search Console.
- Collecte des données de performance SEO.
- Traitement et agrégation des données en JavaScript.
- Analyse intelligente avec OpenAI.
- Structuration des résultats.
- Génération de rapports HTML.
- Envoi automatique par Gmail.
- Historisation des rapports dans Google Sheets.
- Journalisation des erreurs Google Search Console.

## Stack technique

| Technologie | Utilisation |
|---|---|
| n8n | Orchestration et automatisation |
| Google Search Console | Collecte des données SEO |
| Google Sheets | Configuration et historisation |
| JavaScript | Traitement des données |
| OpenAI | Analyse et recommandations SEO |
| HTML | Mise en forme des rapports |
| Gmail | Distribution des rapports |
| Docker | Environnement de développement |
| n8n Cloud | Environnement de déploiement |

## Architecture technique

Le workflow est organisé en cinq blocs fonctionnels.

```mermaid
flowchart TD
    A["Planification automatique"]
    B["Sélection et contrôle des sites"]
    C["Collecte Google Search Console"]
    D["Traitement JavaScript et analyse IA"]
    E["Génération du rapport HTML"]
    F["Envoi Gmail"]
    G["Historique Google Sheets"]
    H["Journal des erreurs GSC"]

    A --> B --> C --> D --> E --> F --> G
    C -->|Erreur GSC| H

    classDef google fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef automation fill:#EA580C,stroke:#C2410C,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef error fill:#DC2626,stroke:#B91C1C,color:#fff

    class A,B,E automation
    class C,F,G google
    class D ai
    class H error
```

[Documentation complète de l'architecture](docs/ARCHITECTURE.md)

[Schéma du flux de reporting](assets/architecture/flux-reporting-seo.md)

## Workflow n8n


![Workflow SEO](assets/screenshots/workflow-reporting-seo.jpg)

### Bloc 1 — Sélection et contrôle des sites

Lecture de la configuration, vérification des sites actifs et contrôle des propriétés Google Search Console.

### Bloc 2 — Collecte des données SEO

Traitement des sites éligibles dans une boucle et récupération des données Search Console.

### Bloc 3 — Traitement et analyse IA

Préparation des données en JavaScript, analyse des performances par OpenAI et structuration des résultats.

### Bloc 4 — Génération et envoi du rapport

Préparation du rapport, mise en forme HTML et distribution par Gmail.

### Bloc 5 — Historique et gestion des erreurs

Enregistrement des rapports et journalisation des erreurs Google Search Console.

## Indicateurs SEO exploités

- Clics.
- Impressions.
- CTR.
- Position moyenne.
- Requêtes de recherche.
- Pages web.

## Configuration des données

Le classeur Google Sheets centralise la configuration des sites, l'historique des rapports et les erreurs.

Un modèle anonymisé est disponible dans le dépôt.

[Modèle de données SEO](data/tables/seo-tables.xlsx)

## Installation et reconfiguration

1. Importer le workflow JSON dans n8n.
2. Importer le classeur dans Google Sheets.
3. Configurer les credentials Google, OpenAI et Gmail.
4. Renseigner les propriétés Search Console autorisées.
5. Vérifier les paramètres de collecte et les destinataires.
6. Tester manuellement avant activation.

[Workflow JSON](workflows/seo-automated-reporting.json)

[Guide de reconfiguration](docs/GUIDE_RECONFIGURATION.md)

## Déploiement Cloud

Le projet a fait l'objet d'une migration depuis un environnement Docker vers n8n Cloud.

[Documentation du déploiement](docs/DEPLOIEMENT_CLOUD.md)

## Documentation

- [Architecture technique](docs/ARCHITECTURE.md)
- [Guide de reconfiguration](docs/GUIDE_RECONFIGURATION.md)
- [Rapport d'anonymisation](docs/RAPPORT_ANONYMISATION.md)
- [Rapport de tests](docs/RAPPORT_TESTS.md)
- [Sécurité](docs/SECURITE.md)
- [Perspectives V2](docs/ROADMAP_V2.md)
- [Historique des versions](CHANGELOG.md)

## Confidentialité

Les fichiers destinés à la publication sont anonymisés. Les références aux comptes privés et aux credentials ont été retirées.

Le workflow est distribué dans un état inactif et nécessite une reconfiguration avant utilisation.

## Statut du projet

Version 1.0.0 — Automatisation SEO multi-sites.

Cette version constitue une base fonctionnelle pour automatiser le reporting SEO et faciliter son évolution vers une architecture plus avancée.
