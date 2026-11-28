# Déploiement — n8n Cloud

## Contexte

Le workflow SEO a initialement été développé dans un environnement Docker avant de faire l'objet d'une migration vers n8n Cloud.

## Objectifs de la migration

- Disposer d'un environnement d'exécution distant.
- Faciliter l'exécution automatique planifiée.
- Réduire la dépendance à l'environnement local.

## Opérations de migration

La migration documentée comprend :

- L'exportation du workflow depuis l'environnement local.
- Son importation dans n8n Cloud.
- La reconfiguration des credentials.
- La vérification des connexions aux services externes.
- La validation de l'envoi du rapport.
- La validation d'une exécution planifiée.

## Services externes

- Google Search Console.
- Google Sheets.
- OpenAI.
- Gmail.

## Confidentialité

Les identifiants de l'environnement Cloud et les credentials privés ne sont pas fournis dans le dépôt GitHub.

## Statut

Le déploiement Cloud fait partie de l'historique du projet.

Le workflow distribué sur GitHub est volontairement inactif.

La disponibilité actuelle de l'environnement Cloud n'est pas attestée par ce document.