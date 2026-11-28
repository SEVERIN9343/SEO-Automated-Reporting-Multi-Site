# Architecture technique — SEO Automated Reporting V1

## Présentation

Le projet repose sur un workflow n8n dédié à l'automatisation du reporting SEO multi-sites.

L'architecture comprend 16 nœuds fonctionnels et 5 blocs d'annotation.

## Composants techniques

- n8n : orchestration des opérations.
- Google Search Console : collecte des performances SEO.
- Google Sheets : configuration, historique et erreurs.
- JavaScript : préparation des données.
- OpenAI GPT-5-mini : analyse SEO.
- Structured Output Parser : structuration des résultats.
- HTML : présentation des rapports.
- Gmail : distribution des rapports.

## Architecture globale

[Consulter le schéma](../assets/architecture/architecture-globale.md)

## Flux de traitement

[Consulter le flux détaillé](../assets/architecture/flux-reporting-seo.md)

## Organisation fonctionnelle

### Sélection et contrôle des sites

Le workflow récupère les propriétés Search Console vérifiées et lit la configuration des sites enregistrés dans Google Sheets.

Des conditions permettent de contrôler le statut des sites et leur configuration avant traitement.

### Collecte SEO

Les sites éligibles sont traités dans une boucle. Les données sont récupérées depuis Google Search Console.

### Traitement et analyse IA

Les données collectées sont préparées en JavaScript puis transmises à un agent rédacteur utilisant OpenAI.

Un analyseur de sortie structurée encadre le format des résultats.

### Génération et distribution

Les résultats sont préparés puis mis en forme dans un rapport HTML envoyé au destinataire configuré.

### Historisation et erreurs

Les rapports sont enregistrés dans Google Sheets. Une branche dédiée journalise les erreurs Google Search Console.

## Limites techniques identifiées

- La fréquence individuelle des sites ne pilote pas la planification.
- La période de 28 jours annoncée doit être vérifiée dans les paramètres effectifs de collecte.
- Le mapping du champ Site_ID dans l'historique nécessite une vérification.
- La branche d'erreur GSC ne revient pas explicitement vers la boucle multi-sites.
- Google Sheets reste le support de configuration et d'historisation.

Ces points constituent des axes d'amélioration pour une future version.