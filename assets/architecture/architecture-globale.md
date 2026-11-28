# Architecture globale — SEO Automated Reporting

```mermaid
flowchart TD
    A["Planification n8n"]
    B["Workflow SEO multi-sites"]
    C["Google Sheets - Configuration"]
    D["Google Search Console"]
    E["JavaScript - Traitement"]
    F["OpenAI - Analyse SEO"]
    G["Rapport HTML"]
    H["Gmail"]
    I["Destinataire"]
    J[("Historique Google Sheets")]
    K[("Journal des erreurs GSC")]

    A --> B
    C --> B
    B --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    H --> J
    D -->|Erreur| K

    classDef automation fill:#EA580C,stroke:#C2410C,color:#fff
    classDef google fill:#2563EB,stroke:#1D4ED8,color:#fff
    classDef ai fill:#059669,stroke:#047857,color:#fff
    classDef error fill:#DC2626,stroke:#B91C1C,color:#fff

    class A,B,E,G automation
    class C,D,H,J google
    class F ai
    class K error
```

[Retour à la documentation technique](../../docs/ARCHITECTURE.md)