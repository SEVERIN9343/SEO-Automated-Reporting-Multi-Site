# Guide de reconfiguration

## Prérequis

- Une instance n8n locale ou Cloud.
- Un compte Google autorisé.
- Des propriétés Google Search Console accessibles.
- Un compte Gmail autorisé.
- Un accès à l'API OpenAI.

## 1. Préparation du classeur

Importer le fichier suivant dans Google Sheets :

[Classeur SEO](../data/tables/seo-tables.xlsx)

Conserver les noms des feuilles et les en-têtes existants.

Renseigner les sites, les propriétés Search Console, les destinataires et les paramètres nécessaires.

## 2. Importation du workflow

Importer dans n8n :

[Workflow anonymisé](../workflows/seo-automated-reporting.json)

Conserver le workflow inactif pendant la configuration.

## 3. Configuration des credentials

Reconfigurer les connexions utilisées par les nœuds :

- Google Search Console.
- Google Sheets et Google Service Account.
- OpenAI.
- Gmail.

Les références privées ne sont pas fournies dans le dépôt.

## 4. Configuration Google Sheets

Sélectionner le nouveau classeur dans les nœuds de lecture et d'écriture.

Vérifier les feuilles sélectionnées ainsi que les correspondances entre les colonnes et les expressions n8n.

## 5. Configuration SEO

Vérifier les propriétés Search Console autorisées.

Contrôler les paramètres de collecte, notamment la période d'analyse, les dimensions et les indicateurs demandés.

## 6. Configuration de l'envoi

Renseigner une adresse de destination de test.

Vérifier le sujet, le contenu HTML et les expressions dynamiques.

## 7. Tests

Exécuter manuellement le workflow.

Contrôler :

- La sélection des sites.
- La collecte des données.
- L'analyse OpenAI.
- La génération du rapport HTML.
- La réception du rapport.
- L'historisation.
- Le traitement des erreurs.

## 8. Activation

Vérifier la planification et le fuseau horaire avant activation.

Ne jamais activer le workflow avec des credentials incomplets ou des destinataires non vérifiés.