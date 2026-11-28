# Flux de reporting SEO multi-sites

```mermaid
flowchart TD
    A["Planificateur"]
    B["Liste des sites vérifiés"]
    C["Lecture des sites SEO"]
    D{"Site actif ?"}
    E{"GSC configurée ?"}
    F["Boucle sites SEO"]
    G["GSC - Requêtes"]
    H["Préparation données SEO"]
    I["Agent rédacteur"]
    J["Modèle OpenAI"]
    K["Analyseur de sortie structurée"]
    L["Préparation rapport final"]
    M["Mise en forme rapport SEO"]
    N["Envoi du rapport"]
    O["Historique rapports SEO"]
    P["Journal erreurs GSC"]
    Q["Site exclu"]

    A --> B --> C --> D
    D -->|Oui| E
    D -->|Non| Q
    E -->|Oui| F
    E -->|Non| Q
    F --> G
    G -->|Succès| H --> I
    J -.-> I
    K -.-> I
    I --> L --> M --> N --> O
    O --> F
    G -->|Erreur| P

    classDef automation fill:#EA580C,stroke:#C2410C,color:#fff
    classDef google fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef decision fill:#7C3AED,stroke:#6D28D9,color:#fff
    classDef error fill:#DC2626,stroke:#B91C1C,color:#fff

    class A,F,H,L,M automation
    class B,C,G,N,O google
    class I,J,K ai
    class D,E decision
    class P,Q error
```

Ce schéma représente le flux fonctionnel du workflow V1.

[Retour à la documentation technique](../../docs/ARCHITECTURE.md)