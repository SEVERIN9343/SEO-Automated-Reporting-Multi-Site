# Sécurité et confidentialité

## Gestion des credentials

Les credentials doivent être configurés dans le gestionnaire d'identifiants de n8n.

Aucune clé API, aucun token OAuth ni fichier de compte de service privé ne doit être publié sur GitHub.

## Gestion des autorisations

Les comptes utilisés doivent disposer uniquement des autorisations nécessaires :

- Lecture des propriétés Search Console autorisées.
- Lecture et écriture des feuilles Google Sheets nécessaires.
- Utilisation de l'API OpenAI.
- Envoi des rapports par Gmail.

## Protection des données

Les données SEO peuvent contenir des informations commerciales confidentielles.

Les domaines réels, les coordonnées des clients, les destinataires et les statistiques privées doivent être exclus des fichiers de démonstration.

## Utilisation de l'intelligence artificielle

Les données transmises au modèle OpenAI doivent être limitées aux informations nécessaires à l'analyse SEO.

Les conditions de traitement des données doivent être vérifiées avant une utilisation professionnelle.

## Activation du workflow

La version distribuée est inactive.

Une reconfiguration et des tests sont nécessaires avant toute activation.

## Publication GitHub

Vérifier les fichiers, les captures et l'historique Git avant publication.

Le fichier .gitignore ne protège pas les secrets déjà enregistrés dans des commits.

## Limites

Ce document présente des recommandations de sécurité.

Il ne constitue pas une certification ni un audit de sécurité exhaustif.