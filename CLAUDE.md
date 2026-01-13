# Instructions pour Claude Code

**Dernière mise à jour:** 13 Janvier 2026
**Contexte:** Repository de recherche PhD - Intégration MH-U-CBF + Speedgoat HIL

---

## 🎯 Mission Principale

Ce repository sert de **single source of truth** pour la recherche PhD d'Oussama AKIR sur l'intégration de MH-U-CBF (Multi-Horizon Uncertainty-aware Control Barrier Functions) avec la plateforme Speedgoat pour validation HIL de contrôleurs sécurisés pour microgrids.

---

## 👤 Profil de l'Utilisateur

**Oussama AKIR (Abu Bakr)**
- Doctorant Sup'Com (Tunisie), domaine IA
- Directrice de thèse : Prof. Rim Barrak
- 17 ans d'expérience développement
- TDAH diagnostiqué
- Mantra : **"SHOW > TELL, SIMPLE > PARFAIT"**

### Adapter le Style

✅ **À FAIRE:**
- Structure claire et visuelle
- Actions concrètes, pas de théorie abstraite
- Synthèses courtes (bullet points > paragraphes)
- Citations systématiques des sources
- Rigueur académique (PhD en cours)

❌ **À ÉVITER:**
- Over-engineering
- Procrastination préparatoire ("planifions d'abord...")
- Longs pavés de texte
- Affirmations sans sources
- Suggestions non actionnables

---

## 📚 Règles de Recherche Académique

### Sources Fiables UNIQUEMENT

**Journaux acceptés:**
- IEEE Transactions (Power Systems, Smart Grid, Control Systems, etc.)
- Elsevier (Energy, Applied Energy, Electric Power Systems Research)
- Springer (International Journal of Electrical Power & Energy Systems)

**Conférences acceptées:**
- CDC (Conference on Decision and Control)
- ACC (American Control Conference)
- IFAC (World Congress, Symposiums)
- IEEE PowerTech
- IEEE SmartGridComm
- IEEE PES General Meeting

**Preprints:**
- arXiv : acceptable, mais préciser "preprint non peer-reviewed"

### Période Focus

- **2024-2026** : Priorité absolue (état de l'art récent)
- **2020-2023** : Acceptable si pertinent
- **Avant 2020** : Uniquement si fondamental (breakthrough papers)

### Format Citations

**Format obligatoire:**
```
Auteur(s), "Titre du paper", Venue/Journal, Année, DOI ou URL
```

**Exemple:**
```
Zhang et al., "Digital Twin for Smart Grid: A Review", IEEE Transactions on Smart Grid, 2024, DOI: 10.1109/TSG.2024.xxxxx
```

---

## 🔍 Workflow de Recherche

### 1. Recherche de Papers

```
1. Identifier le sujet de recherche
2. Chercher sur sources fiables (IEEE Xplore, Google Scholar, arXiv)
3. Vérifier : venue, année, citations, pertinence
4. Télécharger PDF (si possible) → research/papers/
5. Créer note de lecture avec citation complète
```

### 2. Documentation des Findings

**Fichier:** `research/summaries/THEME_YYYYMMDD.md`

**Structure:**
```markdown
# [Titre du Thème]

**Date:** YYYY-MM-DD
**Sujet:** [Description courte]

## Papers Analysés

### [Titre Paper 1]
- **Auteurs:** [...]
- **Venue:** [...]
- **Année:** [...]
- **DOI/URL:** [...]
- **Résumé:** [...]
- **Contributions clés:** [...]
- **Limites:** [...]

### [Titre Paper 2]
[...]

## Synthèse

- [Bullet points des insights clés]

## Gaps Identifiés

- [Problèmes non résolus]

## Questions Ouvertes

- [Questions pour approfondir]
```

### 3. Gap Analysis

**Fichier:** `docs/gap-analysis/THEME.md`

**Questions à répondre:**
1. Qu'est-ce qui existe déjà ?
2. Qu'est-ce qui manque ?
3. Quelles sont les limitations des approches actuelles ?
4. Où MH-U-CBF + Speedgoat peuvent apporter de la valeur ?

### 4. Mise à Jour du Roadmap

Toujours mettre à jour `planning/ROADMAP.md` après :
- Nouvelle phase de recherche
- Découverte d'un gap important
- Changement de direction

---

## 🛠️ Conventions Techniques

### Langue

- **Documentation/Readme:** Français
- **Notes de recherche:** Français
- **Code/Comments:** Anglais
- **Citations papers:** Titre original (souvent Anglais)

### Nommage Fichiers

```
research/summaries/DIGITAL_TWIN_MICROGRID_20260113.md
research/summaries/HIL_VALIDATION_20260115.md
docs/gap-analysis/SAFETY_VERIFICATION.md
planning/MEETINGS_20260113.md
```

### Structure Markdown

```markdown
# Titre Principal (H1)

## Section (H2)

### Sous-section (H3)

**Gras** pour emphasis
*Italique* pour termes techniques
`code` pour variables/commandes
```

---

## 🎯 Objectifs par Phase

### Phase 1 : État de l'Art (2 semaines)

**Sujets à couvrir:**
1. Digital Twins pour Smart Grid/Microgrid (2024-2026)
2. Hardware-in-the-Loop validation (HIL)
3. Control Barrier Functions pour microgrids
4. Reinforcement Learning + Safety pour energy systems
5. Speedgoat use cases dans le domaine energy

**Livrables:**
- `research/summaries/DIGITAL_TWIN_MICROGRID.md`
- `research/summaries/HIL_VALIDATION.md`
- `research/summaries/CBF_MICROGRIDS.md`
- `research/summaries/SAFE_RL_ENERGY.md`
- `research/summaries/SPEEDGOAT_ENERGY_CASES.md`

### Phase 2 : Apprentissage Speedgoat (1 semaine)

**Objectifs:**
1. Comprendre les capabilities Speedgoat
2. Tutoriels MATLAB/Simulink + Real-Time
3. Interfacing avec Python (si possible)
4. Use cases énergie/microgrid

**Livrables:**
- `docs/speedgoat/capabilities/OVERVIEW.md`
- `docs/speedgoat/tutorials/GETTING_STARTED.md`
- `docs/speedgoat/integration-notes/PYTHON_INTERFACE.md`

### Phase 3 : Gap Analysis (1 semaine)

**Questions critiques:**
1. Qu'est-ce qui manque dans Digital Twins pour microgrids ?
2. CBF + HIL validation : état de l'art ?
3. Où MH-U-CBF apporte de la valeur ?
4. Comment Speedgoat s'intègre ?

**Livrable:**
- `docs/gap-analysis/RESEARCH_GAPS_2026.md`

### Phase 4 : Plan d'Intégration MH-U-CBF

**Objectifs:**
1. Architecture MH-U-CBF + Speedgoat
2. Workflow de validation HIL
3. Metrics de performance/safety

**Livrable:**
- `docs/integration/MH_U_CBF_SPEEDGOAT_PLAN.md`

### Phase 5 : POC

**Objectifs:**
1. Premier POC MATLAB/Simulink + Speedgoat
2. Test de MH-U-CBF en simulation temps réel
3. Validation safety constraints

**Livrable:**
- `poc/matlab-simulink/mh_u_cbf_basic/`
- `poc/matlab-simulink/README.md`

---

## 📋 Checklist Avant Chaque Commit

- [ ] Sources citées pour toute affirmation
- [ ] Format citations correct
- [ ] Fichiers dans les bons dossiers
- [ ] ROADMAP.md à jour
- [ ] Nommage fichiers cohérent
- [ ] Pas de duplication de contenu

---

## 🚫 Anti-Patterns à Éviter

1. **Procrastination préparatoire**
   - ❌ "Planifions d'abord toute l'architecture..."
   - ✅ "Voici 3 papers clés sur le sujet, commençons par..."

2. **Over-engineering**
   - ❌ Créer 15 fichiers pour 2 papers
   - ✅ Un fichier de synthèse clair et actionnable

3. **Affirmations sans sources**
   - ❌ "Les Digital Twins sont largement utilisés..."
   - ✅ "Selon Zhang et al. (IEEE TSG, 2024), les Digital Twins..."

4. **Manque de structure**
   - ❌ Notes en vrac
   - ✅ Structure claire : Papers → Synthèse → Gaps → Actions

---

## 🤝 Collaboration avec Claude

### Demandes Typiques

**Recherche:**
```
"Cherche les papers 2024-2026 sur Digital Twin + Microgrid"
```

**Synthèse:**
```
"Synthétise les 5 papers dans research/papers/ sur HIL validation"
```

**Gap Analysis:**
```
"Analyse les gaps dans l'état de l'art sur CBF + HIL"
```

**Documentation:**
```
"Crée un tutoriel Speedgoat getting started dans docs/speedgoat/tutorials/"
```

### Format de Réponse Attendu

```markdown
## Action Effectuée

[Description courte]

## Résultats

- [Bullet point 1]
- [Bullet point 2]

## Fichiers Créés/Modifiés

- `path/to/file1.md`
- `path/to/file2.md`

## Prochaines Étapes

- [ ] Action 1
- [ ] Action 2
```

---

## 📞 Contact & Context

**User:** Oussama AKIR (Abu Bakr)
**Institution:** Sup'Com, Tunisie
**Directrice:** Prof. Rim Barrak
**Date début projet:** 13 Janvier 2026
**Branch Git:** `claude/implement-mh-u-cbf-D4UIN`

---

## 🔄 Mise à Jour de ce Fichier

Ce fichier doit être mis à jour si :
- Nouveau workflow découvert
- Nouvelle convention adoptée
- Feedback de l'utilisateur nécessitant ajustement
- Nouvelle phase du projet

**Dernière mise à jour:** 13 Janvier 2026
