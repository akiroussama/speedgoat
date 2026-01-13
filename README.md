# Speedgoat Research Project

**Doctorant:** Oussama AKIR (Abu Bakr)
**Institution:** Sup'Com (Tunisie)
**Directrice de thèse:** Prof. Rim Barrak
**Domaine:** Intelligence Artificielle appliquée aux Microgrids
**Date de création:** 13 Janvier 2026

---

## 🎯 Contexte

Ce repository constitue le **single source of truth** pour ma recherche sur l'intégration de MH-U-CBF (Multi-Horizon Uncertainty-aware Control Barrier Functions) avec la plateforme Speedgoat pour la validation Hardware-in-the-Loop (HIL) de contrôleurs sécurisés pour microgrids.

### Situation Actuelle

J'ai développé MH-U-CBF, un filtre de sécurité pour le Reinforcement Learning appliqué aux Microgrids. Le travail technique est solide (100% CSR, 6 contributions majeures).

### Feedback Directrice de Thèse (13 Jan 2026)

> "Tu as trop avancé, peut-être trop vite. En recherche, ça réduit le champ d'impact. Faire un pas en arrière, comme si on commençait aujourd'hui."

**Actions demandées:**
- ✅ Regarder le contexte Digital Twins pour Smart Grid/Microgrid
- ✅ État de l'art : qu'est-ce qui existe ? Qu'est-ce qui manque en 2026 ?
- ✅ Éviter de travailler sur une problématique déjà résolue
- ✅ **Utiliser le Speedgoat de Sup'Com (150 000$) dans ma thèse**

---

## 🎯 Objectifs du Projet

1. **État de l'art exhaustif** : Digital Twins + Smart Grid/Microgrid (2024-2026)
2. **Documentation Speedgoat** : Apprentissage HIL, tutoriels, capabilities
3. **Gap analysis** : Identifier les problèmes non résolus en 2026
4. **Proof of Concepts** : Expérimentations et validation
5. **Plan d'intégration** : MH-U-CBF + Speedgoat pour validation HIL

---

## 📁 Structure du Repository

```
speedgoat/
├── README.md                    # Ce fichier
├── CLAUDE.md                    # Instructions pour Claude Code
├── docs/
│   ├── state-of-the-art/       # Papers et synthèses
│   │   ├── digital-twins/      # Digital Twins pour Smart Grid
│   │   ├── microgrids/         # Microgrid control & optimization
│   │   └── hil-validation/     # Hardware-in-the-Loop validation
│   ├── speedgoat/              # Documentation Speedgoat
│   │   ├── tutorials/          # Tutoriels étape par étape
│   │   ├── capabilities/       # Capabilities matérielles/logicielles
│   │   └── integration-notes/  # Notes d'intégration
│   └── gap-analysis/           # Problèmes non résolus
├── research/
│   ├── papers/                 # PDFs et notes de lecture
│   ├── summaries/              # Synthèses par thème
│   └── comparisons/            # Tableaux comparatifs
├── poc/                        # Proof of Concepts
│   ├── matlab-simulink/        # Simulations MATLAB/Simulink
│   └── python-integration/     # Intégration Python
├── planning/
│   ├── ROADMAP.md              # Plan de travail par phases
│   ├── QUESTIONS.md            # Questions ouvertes
│   └── MEETINGS.md             # Notes de réunions
└── resources/
    ├── links.md                # Liens utiles
    ├── videos.md               # Tutoriels vidéo
    └── contacts.md             # Personnes ressources
```

---

## 🔬 À propos de Speedgoat

[Speedgoat](https://www.speedgoat.com/) est une plateforme Hardware-in-the-Loop (HIL) de référence mondiale qui permet :

- ✅ Simulation temps réel avec MATLAB/Simulink
- ✅ Test de contrôleurs sur hardware réel
- ✅ Validation avant déploiement sur systèmes physiques
- ✅ Applications : automotive, aerospace, energy, robotics

**Speedgoat à Sup'Com:** Investissement de 150 000$ - infrastructure critique pour validation expérimentale.

---

## 📚 Règles de Recherche

### Sources Fiables
- **Journaux:** IEEE Transactions, Elsevier, Springer
- **Conférences:** CDC, ACC, IFAC, PowerTech, SmartGridComm
- **Preprints:** arXiv (avec précaution)

### Période Focus
- **2024-2026** : État de l'art récent
- Papers plus anciens acceptés si fondamentaux

### Format Citations
```
Auteur(s), "Titre", Venue, Année, DOI/URL
```

### Langue
- **Documentation:** Français
- **Notes techniques:** Anglais acceptable
- **Code/Comments:** Anglais

---

## 🚀 Comment Contribuer (pour moi-même)

### 1. Recherche de Papers

```bash
# Chercher des papers sur un sujet
# Documenter dans research/papers/ avec notes de lecture
```

### 2. Synthèse

```bash
# Créer des synthèses thématiques dans research/summaries/
# Format: THEME_YYYYMMDD.md
```

### 3. Gap Analysis

```bash
# Identifier les problèmes non résolus
# Documenter dans docs/gap-analysis/
```

### 4. POC & Expérimentations

```bash
# Créer des POCs dans poc/
# Documenter résultats et learnings
```

### 5. Mise à jour du Roadmap

```bash
# Tenir planning/ROADMAP.md à jour
# Logger questions dans planning/QUESTIONS.md
```

---

## 🧠 Mon Profil (Adaptation du Style)

- **TDAH diagnostiqué** → Besoin de structure claire et visuelle
- **17 ans d'expérience dev** → Comprend le code et l'architecture
- **PhD en cours** → Besoin de rigueur académique et citations
- **Pattern à éviter** : Over-engineering, procrastination préparatoire
- **Mantra** : **"SHOW > TELL, SIMPLE > PARFAIT"**

---

## 📅 Roadmap

Voir [planning/ROADMAP.md](planning/ROADMAP.md) pour le plan détaillé par phases.

---

## 📞 Contact

**Oussama AKIR (Abu Bakr)**
Doctorant, Sup'Com (Tunisie)
Directrice de thèse : Prof. Rim Barrak

---

## 📝 License

Ce repository est à usage académique personnel dans le cadre de mon doctorat à Sup'Com.
