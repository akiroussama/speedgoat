# CLAUDE.md - Instructions pour Claude Code

> Ce fichier contient les instructions pour les futures sessions Claude Code sur ce repository.

## Contexte du Projet

### Doctorant
- **Nom** : Oussama AKIR (Abu Bakr)
- **Institution** : Sup'Com, Tunisie
- **Directrice** : Prof. Rim Barrak
- **Domaine** : IA pour Smart Grids / Microgrids

### Travail Existant
- **MH-U-CBF** : Multi-Horizon Uncertainty-aware Control Barrier Functions
- Filtre de sécurité pour Reinforcement Learning appliqué aux Microgrids
- 100% Constraint Satisfaction Rate, 6 contributions techniques

### Contrainte Matérielle
- **Speedgoat** : Plateforme HIL à 150 000$ achetée par Sup'Com
- DOIT être intégrée dans la thèse

### Profil Utilisateur
- TDAH diagnostiqué → Besoin de structure claire
- 17 ans d'expérience dev → Comprend le code
- Pattern à éviter : over-engineering, procrastination préparatoire
- Mantra : "SHOW > TELL, SIMPLE > PARFAIT"

## Règles de Recherche

### Sources Fiables (OBLIGATOIRES)
- **Journaux** : IEEE, Elsevier, Springer
- **Preprints** : arXiv (avec prudence)
- **Conférences** : CDC, ACC, IFAC, PESGM, ISGT
- **Période** : Focus 2024-2026 pour l'état de l'art récent

### Sources à Éviter
- Blogs non académiques sans citations
- Wikipedia (sauf pour concepts de base)
- Articles sans peer-review
- Contenus commerciaux biaisés

### Format de Citation
```
Auteur(s), "Titre", Venue/Journal, Année, DOI ou URL
```

Exemple :
```
Al-Shetwi, A.Q., "Digital Twin Technology for Renewable Energy, Smart Grids...",
IET Smart Grid, 2025, https://doi.org/10.1049/stg2.70026
```

## Workflow de Documentation

### Lors d'une Recherche Web
1. Chercher avec des requêtes spécifiques (année, mots-clés techniques)
2. Prioriser IEEE Xplore, ScienceDirect, Springer, MDPI
3. Noter : Titre, Auteurs, Année, Venue, Contribution principale
4. Identifier les gaps et questions ouvertes

### Lors de la Lecture d'un Paper
1. Créer une note dans `research/papers/[ANNEE]-[AUTEUR]-[KEYWORDS].md`
2. Résumer : Problème, Méthode, Résultats, Limitations
3. Extraire les gaps pour `docs/gap-analysis/`
4. Ajouter à la synthèse thématique appropriée

### Structure des Notes de Lecture
```markdown
# [Titre du Paper]

**Auteurs** : ...
**Venue** : ...
**Année** : ...
**DOI** : ...

## Problème Adressé
...

## Méthode Proposée
...

## Résultats Clés
...

## Limitations
...

## Pertinence pour ma Thèse
...

## Questions Ouvertes
...
```

## Commandes Fréquentes

### Recherche État de l'Art
```
Cherche les papers récents (2024-2026) sur [TOPIC] dans IEEE, Springer, Elsevier.
Focus sur les gaps et limitations identifiées.
```

### Synthèse
```
Synthétise les papers dans research/papers/ sur le thème [TOPIC].
Crée un tableau comparatif des approches.
```

### Gap Analysis
```
À partir des papers lus, identifie les problèmes non résolus en 2026.
Focus sur : Digital Twin + Microgrid + Safety + RL + HIL
```

### Documentation Speedgoat
```
Documente les capacités de Speedgoat pour [USE_CASE].
Sources : speedgoat.com, MathWorks, papers utilisant Speedgoat
```

## Structure des Dossiers

```
docs/
├── state-of-the-art/
│   ├── digital-twins/      # Littérature Digital Twins
│   ├── microgrids/         # Contrôle de Microgrids
│   └── hil-validation/     # Méthodes de validation HIL
├── speedgoat/
│   ├── tutorials/          # Comment utiliser Speedgoat
│   ├── capabilities/       # Ce que Speedgoat peut faire
│   └── integration-notes/  # Notes d'intégration avec MH-U-CBF
└── gap-analysis/           # Problèmes non résolus

research/
├── papers/                 # Notes de lecture individuelles
├── summaries/              # Synthèses par thème
└── comparisons/            # Tableaux comparatifs

planning/
├── ROADMAP.md              # Plan de travail (TOUJOURS à jour)
├── QUESTIONS.md            # Questions à explorer
└── MEETINGS.md             # Notes de réunions
```

## Règles Importantes

1. **TOUJOURS citer les sources** - Pas d'affirmations sans référence
2. **SIMPLE > PARFAIT** - Ne pas over-engineer la documentation
3. **Un fichier par thème** - Éviter la duplication
4. **Mise à jour ROADMAP** - Après chaque session significative
5. **Focus 2024-2026** - Pour l'état de l'art récent
6. **Français par défaut** - Anglais acceptable pour notes techniques

## Questions de Recherche Ouvertes

### Principal
> Comment intégrer MH-U-CBF avec un Digital Twin validé sur Speedgoat HIL ?

### Sous-questions
1. Quel est l'état de l'art des Digital Twins pour Microgrids en 2026 ?
2. Comment Speedgoat est-il utilisé dans la recherche sur les Smart Grids ?
3. Existe-t-il des travaux combinant RL + CBF + HIL ?
4. Quels sont les gaps non résolus dans ce domaine ?
5. Comment positionner MH-U-CBF pour maximiser l'impact ?

## Contexte Technique

### MH-U-CBF (existant)
- Multi-Horizon : Prédictions à différents horizons temporels
- Uncertainty-aware : Prise en compte de l'incertitude
- Control Barrier Functions : Garanties de sécurité formelles
- Application : Microgrids avec sources renouvelables

### Speedgoat (à apprendre)
- Hardware-in-the-Loop (HIL)
- Rapid Control Prototyping (RCP)
- Intégration MATLAB/Simulink
- Simulation temps réel

### Digital Twin (à explorer)
- Réplique virtuelle du système physique
- Synchronisation temps réel
- Prédiction et optimisation
- Validation avant déploiement

---

*Fichier mis à jour le 13 Janvier 2026*
