# Portfolio Exécutif — Thomas Lamart

Architecture modulaire et évolutive conçue pour un déploiement immédiat (hébergement statique, Vercel, Netlify, GitHub Pages, OVH) et une maintenance propre.

## Structure du projet

```text
thomas-lamart-portfolio/
├── index.html                  # Structure sémantique HTML5 (point d'entrée unique)
├── README.md                   # Documentation d'architecture & guide d'évolution
└── src/
    ├── css/
    │   └── main.css            # Design System, variables CSS, animations & modale
    ├── data/
    │   └── portfolio.data.js   # Source de vérité unique (FR / EN) : KPIs, études de cas, stack, parcours
    ├── js/
    │   ├── tailwind.config.js  # Tokens couleurs & typographies Tailwind
    │   ├── i18n.js             # Gestionnaire bilingue FR | EN avec persistance localStorage
    │   ├── renderers.js        # Rendu dynamique des sections depuis portfolio.data.js
    │   ├── modal.js            # Contrôleur accessible de la modale d'études de cas
    │   ├── utils.js            # Presse-papiers, notifications toast, scroll reveal
    │   └── app.js              # Orchestrateur principal (ES Module)
    └── assets/
        ├── docs/               # Déposer ici votre fichier CV-Thomas-Lamart.pdf
        └── img/                # Photo de profil portrait.jpeg
```
