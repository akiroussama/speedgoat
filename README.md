# Speedgoat Research - Digital Twins & Microgrids

> Recherche doctorale sur l'intégration Hardware-in-the-Loop (Speedgoat) pour la validation de contrôleurs RL sécurisés dans les Microgrids.

## Contexte

**Doctorant**: Oussama AKIR (Abu Bakr)
**Institution**: Sup'Com, Tunisie
**Directrice de thèse**: Prof. Rim Barrak
**Domaine**: Intelligence Artificielle appliquée aux Smart Grids

### Situation

J'ai développé **MH-U-CBF** (Multi-Horizon Uncertainty-aware Control Barrier Functions), un filtre de sécurité pour le Reinforcement Learning appliqué aux Microgrids. Le travail technique est solide (100% CSR, 6 contributions).

### Feedback de l'encadrante (13 Janvier 2026)

- "Tu as trop avancé, peut-être trop vite"
- "En recherche, ça réduit le champ d'impact"
- "Faire un pas en arrière, regarder le contexte Digital Twins pour Smart Grid/Microgrid"
- "État de l'art : qu'est-ce qui existe ? Qu'est-ce qui manque en 2026 ?"
- **"Sup'Com a acheté un Speedgoat à 150 000$ - il FAUT l'utiliser dans ma thèse"**

## Objectifs du Repository

Ce repository sert de **single source of truth** pour :

1. **État de l'art** - Digital Twins + Smart Grid/Microgrid (2024-2026)
2. **Documentation Speedgoat** - Apprentissage HIL et capabilities
3. **Gap Analysis** - Problèmes non résolus en 2026
4. **POCs** - Proof of Concepts et expérimentations
5. **Plan d'intégration** - MH-U-CBF + Speedgoat

## Structure du Projet

```
speedgoat/
├── README.md                    # Ce fichier
├── CLAUDE.md                    # Instructions pour Claude Code
├── docs/
│   ├── state-of-the-art/       # Papers et synthèses
│   │   ├── digital-twins/      # Digital Twins literature
│   │   ├── microgrids/         # Microgrid control literature
│   │   └── hil-validation/     # HIL validation methods
│   ├── speedgoat/              # Documentation Speedgoat
│   │   ├── tutorials/          # Tutoriels pratiques
│   │   ├── capabilities/       # Capacités de la plateforme
│   │   └── integration-notes/  # Notes d'intégration
│   └── gap-analysis/           # Problèmes non résolus
├── research/
│   ├── papers/                 # PDFs et notes de lecture
│   ├── summaries/              # Synthèses par thème
│   └── comparisons/            # Tableaux comparatifs
├── poc/                        # Proof of Concepts
│   ├── matlab-simulink/        # Modèles Simulink
│   └── python-integration/     # Intégration Python
├── planning/
│   ├── ROADMAP.md              # Plan de travail
│   ├── QUESTIONS.md            # Questions ouvertes
│   └── MEETINGS.md             # Notes de réunions
└── resources/
    ├── links.md                # Liens utiles
    ├── videos.md               # Tutoriels vidéo
    └── contacts.md             # Personnes ressources
```

## Qu'est-ce que Speedgoat ?

[Speedgoat](https://www.speedgoat.com/) est une plateforme Hardware-in-the-Loop (HIL) qui permet :

- **Simulation temps réel** avec MATLAB/Simulink
- **Rapid Control Prototyping (RCP)** - Test de contrôleurs sur hardware réel
- **Hardware-in-the-Loop (HIL)** - Validation avant déploiement
- **Applications** : Automotive, Aerospace, Energy, Microgrids

### Pourquoi Speedgoat pour ma thèse ?

1. **Validation réelle** de MH-U-CBF sur hardware temps réel
2. **Digital Twin** - Créer un jumeau numérique du microgrid
3. **Publication** - Résultats HIL plus impactants que simulation pure
4. **Différenciation** - Peu de travaux combinent RL + CBF + HIL

## État de l'Art Clé

### Digital Twins pour Microgrids (2024-2026)

| Source | Titre | Année |
|--------|-------|-------|
| [IET Smart Grid](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/stg2.70026) | Digital Twin Technology for Renewable Energy, Smart Grids... | 2025 |
| [MDPI Energies](https://www.mdpi.com/1996-1073/16/14/5525) | Comprehensive Review of DT for Grid-Connected Microgrids | 2023 |
| [MDPI Applied Sciences](https://www.mdpi.com/2076-3417/14/23/10933) | Applications and Challenges of DT in Smart Grids | 2024 |
| [IEEE Xplore](https://ieeexplore.ieee.org/document/10963330/) | DT Integration in Hybrid Microgrids: Challenges & Innovations | 2025 |
| [Energy Informatics](https://link.springer.com/article/10.1186/s42162-024-00385-5) | DTs of Smart Energy Systems: Systematic Literature Review | 2024 |

### Hardware-in-the-Loop pour Smart Grids

| Source | Titre | Année |
|--------|-------|-------|
| [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0378779623008787) | Advanced HIL testing chain for smart grid transients | 2024 |
| [ResearchGate](https://www.researchgate.net/publication/394657551) | Power HIL Test Bed for AI-Based Grid Control | 2025 |
| [Springer](https://link.springer.com/chapter/10.1007/978-981-97-6623-9_5) | Microgrid Control Assessment Using Advanced HIL | 2024 |
| [MDPI Energies](https://www.mdpi.com/1996-1073/17/15/3803) | CHIL Platform for Current-Sharing in Microgrids | 2024 |

## Comment Contribuer (pour moi-même)

### Workflow de Documentation

1. **Lecture d'un paper** → Notes dans `research/papers/`
2. **Synthèse** → Mise à jour dans `research/summaries/`
3. **Gaps identifiés** → Ajout dans `docs/gap-analysis/`
4. **Questions** → Ajout dans `planning/QUESTIONS.md`

### Conventions

- **Langue** : Français pour la documentation, Anglais acceptable pour les notes techniques
- **Citations** : Auteur, Titre, Venue, Année, DOI/lien
- **Sources** : IEEE, Elsevier, Springer, arXiv, CDC, ACC, IFAC
- **Période** : Focus 2024-2026

### Règles

- TOUJOURS citer les sources, pas d'affirmations sans référence
- SHOW > TELL, SIMPLE > PARFAIT
- Un fichier par thème, pas de duplication
- Mise à jour régulière du ROADMAP

## Prochaines Étapes

Voir [planning/ROADMAP.md](planning/ROADMAP.md) pour le plan détaillé.

---

*Dernière mise à jour : 13 Janvier 2026*
