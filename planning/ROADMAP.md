# Roadmap - Intégration MH-U-CBF + Speedgoat HIL

**Auteur:** Oussama AKIR (Abu Bakr)
**Institution:** Sup'Com (Tunisie)
**Directrice:** Prof. Rim Barrak
**Date de début:** 13 Janvier 2026
**Dernière mise à jour:** 13 Janvier 2026

---

## 🎯 Vision Globale

**Objectif final:** Valider expérimentalement MH-U-CBF (Multi-Horizon Uncertainty-aware Control Barrier Functions) via Hardware-in-the-Loop (HIL) sur la plateforme Speedgoat de Sup'Com pour contrôle sécurisé de microgrids.

**Contribution scientifique:**
1. Premier framework DT + Safe RL + HIL validation pour microgrids
2. Validation expérimentale de safe RL multi-horizon avec incertitude
3. Méthodologie réutilisable pour certification de contrôleurs safety-critical

---

## 📅 Timeline Globale

| Phase | Durée | Dates Estimées | Status |
|-------|-------|----------------|--------|
| Phase 1 : État de l'Art | 2 semaines | 13-26 Jan 2026 | 🟢 En cours |
| Phase 2 : Apprentissage Speedgoat | 1 semaine | 27 Jan - 2 Fév 2026 | ⚪ Pending |
| Phase 3 : Gap Analysis | 1 semaine | 3-9 Fév 2026 | ⚪ Pending |
| Phase 4 : Plan d'Intégration | 2 semaines | 10-23 Fév 2026 | ⚪ Pending |
| Phase 5 : POC Simulation | 3 semaines | 24 Fév - 16 Mar 2026 | ⚪ Pending |
| Phase 6 : HIL Setup | 2 semaines | 17-30 Mar 2026 | ⚪ Pending |
| Phase 7 : Validation HIL | 4 semaines | 31 Mar - 27 Avr 2026 | ⚪ Pending |
| Phase 8 : Rédaction & Publication | 4 semaines | 28 Avr - 25 Mai 2026 | ⚪ Pending |

**Durée totale:** ~4.5 mois (mi-janvier à fin mai 2026)

---

## 📋 Phase 1 : État de l'Art (2 semaines)

**Dates:** 13-26 Janvier 2026
**Status:** 🟢 En cours

### Objectifs

1. ✅ Identifier état de l'art Digital Twins pour microgrids (2024-2026)
2. ✅ Identifier état de l'art HIL validation pour smart grid
3. ✅ Analyser applications Speedgoat dans le domaine energy
4. ⚪ Chercher papers : CBF + microgrid, Safe RL + HIL
5. ⚪ Créer synthèses thématiques détaillées

### Sujets à Couvrir

#### 1.1 Digital Twins pour Microgrids

**Papers identifiés (8):**
- ✅ "A Comprehensive Review of Digital Twin Technology" (MDPI 2023)
- ✅ "Digital Twin Technology for Renewable Energy" (IET 2025)
- ✅ "Digital twin enabled smart microgrid system" (ScienceDirect 2025)
- ✅ "Digital Twins for IoT-Driven Energy Systems" (IEEE Access 2024)
- ✅ "Digital twin based forecasting framework" (Nature 2025)
- ✅ "Digital twin-enhanced opportunistic maintenance" (ScienceDirect 2024)
- ✅ "Review on Digital Twin Integration in Hybrid Microgrids" (IEEE 2024)
- ✅ "Cognitive Digital Twins for the Microgrid" (ACM/IEEE 2024)

**Actions:**
- [ ] Télécharger PDFs (si accessibles)
- [ ] Lire et annoter chaque paper
- [ ] Créer fiche de lecture pour chaque paper
- [ ] Synthèse finale : `research/summaries/DIGITAL_TWIN_MICROGRID.md`

#### 1.2 Hardware-in-the-Loop pour Smart Grid

**Papers identifiés (7):**
- ✅ "Advanced HIL testing chain" (ScienceDirect 2023)
- ✅ "Power HIL Test Bed for AI-Based Grid Control" (ResearchGate 2024)
- ✅ "Microgrid Control Assessment Using Advanced HIL" (Springer 2024)
- ✅ "HIL Simulation with IEC61850" (IEEE)
- ✅ "HIL platform for virtual synchronous control" (SciOpen 2025)
- ✅ "Power HIL Review for Smart Inverters" (MDPI 2023)
- ✅ "Comparison of Power HIL Approaches" (MDPI 2018)

**Actions:**
- [ ] Lire papers clés (focus AI-based + 2024-2025)
- [ ] Identifier architectures HIL utilisées
- [ ] Documenter metrics de validation
- [ ] Synthèse finale : `research/summaries/HIL_VALIDATION.md`

#### 1.3 Control Barrier Functions pour Microgrids

**Recherche à faire:**
- [ ] Chercher "Control Barrier Functions microgrid" (IEEE, Elsevier)
- [ ] Chercher "CBF power systems" ou "CBF energy systems"
- [ ] Chercher "Safety filters renewable energy"
- [ ] Synthèse : `research/summaries/CBF_MICROGRIDS.md`

#### 1.4 Safe Reinforcement Learning pour Energy

**Recherche à faire:**
- [ ] Chercher "Safe Reinforcement Learning microgrid" (2024-2026)
- [ ] Chercher "Constrained RL power systems"
- [ ] Chercher "RL safety guarantees energy"
- [ ] Synthèse : `research/summaries/SAFE_RL_ENERGY.md`

#### 1.5 Speedgoat Use Cases Energy

**Actions:**
- [ ] Documenter webinars Speedgoat (microgrids, renewables)
- [ ] Analyser reference examples
- [ ] Identifier configurations hardware typiques
- [ ] Synthèse : `research/summaries/SPEEDGOAT_ENERGY_CASES.md`

### Livrables Phase 1

- [ ] 5 fichiers de synthèse détaillés (research/summaries/)
- [ ] Tableau comparatif approches DT (research/comparisons/)
- [ ] Tableau comparatif architectures HIL (research/comparisons/)
- [ ] Liste papers à lire en priorité (planning/QUESTIONS.md)

---

## 📋 Phase 2 : Apprentissage Speedgoat (1 semaine)

**Dates:** 27 Janvier - 2 Février 2026
**Status:** ⚪ Pending

### Objectifs

1. Comprendre capabilities Speedgoat (hardware + software)
2. Maîtriser workflow MATLAB/Simulink + Real-Time
3. Explorer interfacing Python (si possible)
4. Identifier contraintes techniques (I/O, timing, latence)

### Actions

#### 2.1 Documentation Capabilities

- [ ] Lire documentation officielle Speedgoat
- [ ] Identifier specs hardware (CPU, FPGA, I/O)
- [ ] Documenter : `docs/speedgoat/capabilities/HARDWARE_SPECS.md`
- [ ] Documenter : `docs/speedgoat/capabilities/SOFTWARE_STACK.md`

#### 2.2 Tutoriels & Learning

- [ ] Suivre webinar "HIL Testing for Microgrids"
- [ ] Suivre webinar "Hardware in the Loop Testing for Microgrids and Renewables"
- [ ] Étudier reference example : Microgrid EMS
- [ ] Reproduire demo (si possible, même sans hardware)
- [ ] Créer : `docs/speedgoat/tutorials/GETTING_STARTED.md`

#### 2.3 Exploration Python Interface

- [ ] Chercher documentation "Speedgoat Python API"
- [ ] Chercher "Simulink Real-Time Python interface"
- [ ] Identifier options : UDP/TCP, Simulink Real-Time API, autres
- [ ] Documenter : `docs/speedgoat/integration-notes/PYTHON_INTERFACE.md`

#### 2.4 Contact Sup'Com

- [ ] Contacter responsable Speedgoat à Sup'Com
- [ ] Demander accès machine (dates, procédure)
- [ ] Demander configuration actuelle (modèles installés, I/O disponibles)
- [ ] Documenter : `resources/contacts.md`

### Livrables Phase 2

- [ ] `docs/speedgoat/capabilities/` (2 fichiers)
- [ ] `docs/speedgoat/tutorials/GETTING_STARTED.md`
- [ ] `docs/speedgoat/integration-notes/PYTHON_INTERFACE.md`
- [ ] `resources/contacts.md` (infos Speedgoat Sup'Com)

---

## 📋 Phase 3 : Gap Analysis (1 semaine)

**Dates:** 3-9 Février 2026
**Status:** ⚪ Pending

### Objectifs

1. Synthétiser état de l'art (Phase 1)
2. Identifier gaps scientifiques précis
3. Positionner MH-U-CBF dans le landscape
4. Définir contributions scientifiques uniques

### Questions Critiques

#### 3.1 Digital Twins + Safety

- Qu'est-ce qui existe en DT pour microgrids ?
- Quelles sont les limitations actuelles ?
- Y a-t-il des DT avec safety guarantees formelles ?
- Gap : DT + CBF ?

#### 3.2 HIL Validation + Safety

- Comment valide-t-on des contrôleurs safety-critical via HIL ?
- Quelles metrics sont utilisées ?
- Y a-t-il des standards/normes ?
- Gap : HIL validation de safe RL ?

#### 3.3 MH-U-CBF : Positionnement

- MH-U-CBF vs CBF classiques : quoi de nouveau ?
- Multi-horizon : état de l'art ?
- Uncertainty-aware : état de l'art ?
- Gap : MH-U-CBF + HIL ?

#### 3.4 Contributions Potentielles

- Quelle est la contribution #1 (la plus forte) ?
- Quelles contributions secondaires ?
- Quel est le scope réaliste pour la thèse ?

### Actions

- [ ] Rédiger : `docs/gap-analysis/DIGITAL_TWIN_GAPS.md`
- [ ] Rédiger : `docs/gap-analysis/HIL_VALIDATION_GAPS.md`
- [ ] Rédiger : `docs/gap-analysis/SAFE_RL_GAPS.md`
- [ ] Rédiger : `docs/gap-analysis/MH_U_CBF_POSITIONING.md`
- [ ] Synthèse finale : `docs/gap-analysis/RESEARCH_GAPS_2026.md`

### Validation avec Directrice

- [ ] Préparer présentation gaps (slides ou doc)
- [ ] Réunion avec Prof. Barrak
- [ ] Valider gaps identifiés
- [ ] Valider contributions proposées
- [ ] Ajuster scope si nécessaire

### Livrables Phase 3

- [ ] 5 fichiers gap analysis (docs/gap-analysis/)
- [ ] Présentation gaps (slides/doc)
- [ ] Notes réunion : `planning/MEETINGS.md`
- [ ] Scope validé de la thèse

---

## 📋 Phase 4 : Plan d'Intégration MH-U-CBF + Speedgoat (2 semaines)

**Dates:** 10-23 Février 2026
**Status:** ⚪ Pending

### Objectifs

1. Concevoir architecture MH-U-CBF + Speedgoat
2. Définir workflow simulation → HIL
3. Identifier POCs à réaliser
4. Créer roadmap technique détaillée

### Actions

#### 4.1 Architecture Système

**Composants:**
- Digital Twin microgrid (Simulink)
- RL Agent (Python)
- MH-U-CBF Safety Filter (Python ou MATLAB?)
- Speedgoat Real-Time Target
- Interface communication

**Questions à répondre:**
- [ ] MH-U-CBF en Python ou MATLAB/Simulink ?
- [ ] Où tourne le RL agent ? (PC hôte ou embarqué ?)
- [ ] Protocole communication ? (UDP, TCP, autre ?)
- [ ] Fréquence de contrôle temps réel ? (1 kHz, 10 kHz ?)

**Livrable:**
- [ ] `docs/integration/ARCHITECTURE.md` (diagrammes + explications)

#### 4.2 Workflow Simulation → HIL

**Étapes:**
1. Développement modèle microgrid (Simulink)
2. Entraînement RL agent (simulation Python)
3. Intégration MH-U-CBF (Python)
4. Test Software-in-the-Loop (SIL)
5. Migration vers HIL (Speedgoat)
6. Validation HIL

**Livrable:**
- [ ] `docs/integration/WORKFLOW.md`

#### 4.3 Modèle Microgrid

**Options:**
1. Utiliser modèle Speedgoat existant (reference example)
2. Adapter modèle from literature
3. Créer modèle custom

**Décision:**
- [ ] Analyser reference example Speedgoat
- [ ] Décider quelle option
- [ ] Spécifier modèle : composants, dynamics, constraints

**Livrable:**
- [ ] `docs/integration/MICROGRID_MODEL.md`

#### 4.4 Metrics de Validation

**Safety Metrics:**
- Constraint Satisfaction Rate (CSR)
- Nombre de violations
- Temps avant violation

**Performance Metrics:**
- Coût total
- Tracking error
- Réactivité

**Robustness Metrics:**
- Performance sous perturbations
- Performance sous incertitudes (paramètres, mesures)

**Livrable:**
- [ ] `docs/integration/VALIDATION_METRICS.md`

#### 4.5 POCs à Réaliser

**POC 1 : Simulation Pure (Python)**
- Microgrid simulé en Python
- RL + MH-U-CBF
- Validation CSR = 100%

**POC 2 : Software-in-the-Loop (MATLAB/Simulink)**
- Microgrid Simulink (mode normal, pas temps réel)
- Interface Python ↔ MATLAB
- Validation interfacing

**POC 3 : HIL Basique (Speedgoat)**
- Microgrid Simulink temps réel sur Speedgoat
- Contrôleur simple (PI ou MPC)
- Validation plateforme

**POC 4 : HIL + MH-U-CBF (Final)**
- Microgrid Simulink temps réel
- RL + MH-U-CBF
- Validation complète

**Livrable:**
- [ ] `docs/integration/POC_PLAN.md`

### Livrables Phase 4

- [ ] `docs/integration/ARCHITECTURE.md`
- [ ] `docs/integration/WORKFLOW.md`
- [ ] `docs/integration/MICROGRID_MODEL.md`
- [ ] `docs/integration/VALIDATION_METRICS.md`
- [ ] `docs/integration/POC_PLAN.md`

---

## 📋 Phase 5 : POC Simulation (3 semaines)

**Dates:** 24 Février - 16 Mars 2026
**Status:** ⚪ Pending

### Objectifs

1. Réaliser POC 1 : Simulation Python pure
2. Réaliser POC 2 : Software-in-the-Loop (SIL)
3. Documenter résultats et learnings

### POC 1 : Simulation Python (1 semaine)

**Actions:**
- [ ] Créer modèle microgrid simplifié (Python)
- [ ] Implémenter RL agent (DQN, PPO, ou SAC)
- [ ] Intégrer MH-U-CBF
- [ ] Tests : scénarios normaux + perturbations
- [ ] Validation CSR = 100%

**Livrable:**
- [ ] Code : `poc/python-integration/simulation/`
- [ ] Résultats : `poc/python-integration/simulation/RESULTS.md`

### POC 2 : Software-in-the-Loop (2 semaines)

**Semaine 1 : Setup MATLAB/Simulink**
- [ ] Créer modèle microgrid Simulink
- [ ] Tester modèle en standalone
- [ ] Configurer interface MATLAB Engine API (Python ↔ MATLAB)

**Semaine 2 : Intégration + Tests**
- [ ] Interfacer RL agent Python avec Simulink
- [ ] Intégrer MH-U-CBF
- [ ] Tests : mêmes scénarios que POC 1
- [ ] Comparer résultats Python pure vs SIL

**Livrable:**
- [ ] Code : `poc/matlab-simulink/sil/`
- [ ] Résultats : `poc/matlab-simulink/sil/RESULTS.md`
- [ ] Comparaison : `poc/matlab-simulink/sil/COMPARISON.md`

### Livrables Phase 5

- [ ] POC 1 : code + résultats
- [ ] POC 2 : code + résultats + comparaison
- [ ] Learnings : `poc/LEARNINGS_PHASE5.md`

---

## 📋 Phase 6 : HIL Setup (2 semaines)

**Dates:** 17-30 Mars 2026
**Status:** ⚪ Pending

### Objectifs

1. Accès physique à Speedgoat Sup'Com
2. Configuration plateforme
3. Réalisation POC 3 : HIL basique
4. Validation plateforme + timing

### Semaine 1 : Accès & Configuration

**Actions:**
- [ ] Accès physique Speedgoat
- [ ] Vérifier configuration (I/O, software versions)
- [ ] Installer toolboxes nécessaires (si manquantes)
- [ ] Déployer modèle test simple (hello world HIL)
- [ ] Vérifier timing temps réel

**Livrable:**
- [ ] `docs/speedgoat/integration-notes/SETUP_SUPCOM.md`

### Semaine 2 : POC 3 Basique

**Actions:**
- [ ] Déployer modèle microgrid Simulink (from POC 2)
- [ ] Implémenter contrôleur simple (PI ou MPC)
- [ ] Tests : commande en temps réel
- [ ] Mesurer latences, vérifier contraintes timing
- [ ] Valider I/O (si applicable)

**Livrable:**
- [ ] Code : `poc/matlab-simulink/hil-basic/`
- [ ] Résultats : `poc/matlab-simulink/hil-basic/RESULTS.md`
- [ ] Notes timing : `poc/matlab-simulink/hil-basic/TIMING_ANALYSIS.md`

### Livrables Phase 6

- [ ] `docs/speedgoat/integration-notes/SETUP_SUPCOM.md`
- [ ] POC 3 : code + résultats + timing analysis
- [ ] Validation plateforme OK pour Phase 7

---

## 📋 Phase 7 : Validation HIL (4 semaines)

**Dates:** 31 Mars - 27 Avril 2026
**Status:** ⚪ Pending

### Objectifs

1. Réaliser POC 4 : HIL + MH-U-CBF (final)
2. Tests extensifs : scénarios, perturbations, incertitudes
3. Comparaison SIL vs HIL
4. Validation contributions scientifiques

### Semaine 1-2 : Intégration MH-U-CBF

**Actions:**
- [ ] Interfacer RL agent Python avec Speedgoat (UDP/TCP)
- [ ] Déployer MH-U-CBF (Python hôte ou embarqué ?)
- [ ] Tests initiaux : vérifier communication temps réel
- [ ] Optimiser latences si nécessaire

**Livrable:**
- [ ] Code : `poc/matlab-simulink/hil-mh-u-cbf/`

### Semaine 3 : Tests Extensifs

**Scénarios de test:**
1. Opération normale (tracking références)
2. Perturbations de charge (steps, rampes)
3. Changements de génération (PV, éolien)
4. Pannes de composants (simulations de fautes)
5. Incertitudes paramétriques

**Actions:**
- [ ] Exécuter tous scénarios
- [ ] Logger données (états, actions, contraintes, violations)
- [ ] Calculer metrics (CSR, coût, erreurs)

**Livrable:**
- [ ] Résultats : `poc/matlab-simulink/hil-mh-u-cbf/RESULTS.md`
- [ ] Données : `poc/matlab-simulink/hil-mh-u-cbf/data/`

### Semaine 4 : Analyse & Comparaison

**Actions:**
- [ ] Comparer SIL vs HIL (différences, insights)
- [ ] Analyser robustesse (performance sous perturbations)
- [ ] Valider hypothèses théoriques MH-U-CBF
- [ ] Identifier limitations

**Livrable:**
- [ ] Analyse : `poc/matlab-simulink/hil-mh-u-cbf/ANALYSIS.md`
- [ ] Comparaison : `poc/matlab-simulink/hil-mh-u-cbf/SIL_vs_HIL.md`

### Livrables Phase 7

- [ ] POC 4 complet : code + résultats + analyse
- [ ] Comparaison SIL vs HIL
- [ ] Validation contributions scientifiques
- [ ] Identification limitations et perspectives

---

## 📋 Phase 8 : Rédaction & Publication (4 semaines)

**Dates:** 28 Avril - 25 Mai 2026
**Status:** ⚪ Pending

### Objectifs

1. Rédiger paper scientifique (conférence ou journal)
2. Préparer présentation pour comité de thèse
3. Documenter méthodologie complète pour thèse

### Semaine 1-2 : Rédaction Paper

**Venues potentielles:**
- **Conférences 2026** : CDC, ACC, IFAC, PowerTech, SmartGridComm
- **Journals** : IEEE Transactions on Smart Grid, Control Systems, Applied Energy

**Sections:**
1. Introduction (contexte, gaps, contributions)
2. Background (MH-U-CBF, Digital Twins, HIL)
3. Methodology (architecture, modèle, validation)
4. Experiments (setup, scénarios, résultats)
5. Analysis (SIL vs HIL, robustesse, limitations)
6. Conclusion (contributions, perspectives)

**Actions:**
- [ ] Rédiger draft complet
- [ ] Créer figures (architecture, résultats)
- [ ] Demander feedback Prof. Barrak
- [ ] Réviser

**Livrable:**
- [ ] Draft paper : `research/papers/mh_u_cbf_hil_validation_draft.pdf`

### Semaine 3 : Présentation Comité de Thèse

**Actions:**
- [ ] Créer slides (20-30 slides)
- [ ] Préparer demo vidéo (HIL en action)
- [ ] Répéter présentation
- [ ] Présenter devant comité

**Livrable:**
- [ ] Slides : `research/presentations/comite_these_202605.pdf`
- [ ] Vidéo demo : `research/presentations/hil_demo.mp4`

### Semaine 4 : Documentation Thèse

**Actions:**
- [ ] Rédiger chapitre thèse (état de l'art)
- [ ] Rédiger chapitre thèse (méthodologie)
- [ ] Rédiger chapitre thèse (expérimentations)
- [ ] Archiver tous les résultats

**Livrable:**
- [ ] Chapitres thèse (draft) : `research/thesis/`

### Livrables Phase 8

- [ ] Paper scientifique (draft soumis ou en révision)
- [ ] Présentation comité de thèse
- [ ] Chapitres thèse (draft)

---

## 🎯 Milestones Clés

| Date | Milestone | Description |
|------|-----------|-------------|
| 26 Jan 2026 | État de l'art complet | 5 synthèses thématiques rédigées |
| 2 Fév 2026 | Speedgoat maîtrisé | Documentation capabilities + tutoriels |
| 9 Fév 2026 | Gap analysis validée | Réunion avec Prof. Barrak, scope défini |
| 23 Fév 2026 | Architecture validée | Plan d'intégration détaillé |
| 16 Mar 2026 | POCs simulation OK | Python + SIL validés |
| 30 Mar 2026 | Accès Speedgoat | Plateforme configurée, POC 3 validé |
| 27 Avr 2026 | Validation HIL complète | POC 4 terminé, résultats analysés |
| 25 Mai 2026 | Paper + Présentation | Draft paper + slides comité |

---

## 📋 Checklist Complète

### Phase 1 : État de l'Art

- [x] Recherche initiale web (Digital Twins, HIL, Speedgoat)
- [x] Création INITIAL_FINDINGS.md
- [ ] Lecture 8 papers Digital Twins
- [ ] Lecture 7 papers HIL Smart Grid
- [ ] Recherche papers CBF + microgrid
- [ ] Recherche papers Safe RL + energy
- [ ] Synthèse DIGITAL_TWIN_MICROGRID.md
- [ ] Synthèse HIL_VALIDATION.md
- [ ] Synthèse CBF_MICROGRIDS.md
- [ ] Synthèse SAFE_RL_ENERGY.md
- [ ] Synthèse SPEEDGOAT_ENERGY_CASES.md
- [ ] Tableaux comparatifs

### Phase 2 : Speedgoat

- [ ] Documentation HARDWARE_SPECS.md
- [ ] Documentation SOFTWARE_STACK.md
- [ ] Webinars Speedgoat
- [ ] Étude reference example
- [ ] GETTING_STARTED.md
- [ ] PYTHON_INTERFACE.md
- [ ] Contact Sup'Com

### Phase 3 : Gap Analysis

- [ ] DIGITAL_TWIN_GAPS.md
- [ ] HIL_VALIDATION_GAPS.md
- [ ] SAFE_RL_GAPS.md
- [ ] MH_U_CBF_POSITIONING.md
- [ ] RESEARCH_GAPS_2026.md
- [ ] Présentation gaps
- [ ] Réunion Prof. Barrak
- [ ] Scope validé

### Phase 4 : Plan Intégration

- [ ] ARCHITECTURE.md
- [ ] WORKFLOW.md
- [ ] MICROGRID_MODEL.md
- [ ] VALIDATION_METRICS.md
- [ ] POC_PLAN.md

### Phase 5 : POC Simulation

- [ ] POC 1 : Simulation Python
- [ ] POC 2 : SIL MATLAB/Simulink
- [ ] Comparaison résultats

### Phase 6 : HIL Setup

- [ ] Accès Speedgoat Sup'Com
- [ ] Configuration plateforme
- [ ] POC 3 : HIL basique
- [ ] Validation timing

### Phase 7 : Validation HIL

- [ ] POC 4 : Intégration MH-U-CBF
- [ ] Tests extensifs (scénarios)
- [ ] Analyse résultats
- [ ] Comparaison SIL vs HIL

### Phase 8 : Rédaction

- [ ] Draft paper scientifique
- [ ] Présentation comité thèse
- [ ] Chapitres thèse (draft)

---

## 📞 Contacts & Ressources

### Contacts Clés

- **Prof. Rim Barrak** : Directrice de thèse, feedback régulier
- **Responsable Speedgoat Sup'Com** : À identifier (Phase 2)
- **Co-auteurs potentiels** : À identifier selon venue publication

### Ressources Internes

- **MH-U-CBF Repository** : [à compléter]
- **Speedgoat Sup'Com** : Laboratoire [à compléter]
- **Serveurs calcul** : [à compléter]

### Ressources Externes

- **Speedgoat Support** : https://www.speedgoat.com/support
- **MATLAB/Simulink Docs** : https://www.mathworks.com/help/
- **IEEE Xplore** : Accès via Sup'Com
- **Google Scholar** : Recherche papers

---

## 🔄 Suivi et Mise à Jour

**Fréquence de mise à jour:** Hebdomadaire (chaque lundi)

**Points de synchronisation:**
- Réunions Prof. Barrak : Bimensuelles (ou selon besoin)
- Revue roadmap : Fin de chaque phase
- Ajustements : Si blocage ou opportunité

**Logs de modifications:**
- **13 Jan 2026** : Création roadmap initial
- **[Date]** : [Modification]

---

## 🎯 Indicateurs de Succès

### Succès Scientifique

- ✅ Contributions claires et validées
- ✅ Gap analysis solide
- ✅ Résultats HIL convaincants (CSR = 100%)
- ✅ Paper accepté (conférence ou journal)

### Succès Technique

- ✅ Framework MH-U-CBF + Speedgoat opérationnel
- ✅ Validation temps réel (latences acceptables)
- ✅ Robustesse démontrée (perturbations, incertitudes)
- ✅ Méthodologie réutilisable

### Succès Personnel

- ✅ Structure claire maintenue (TDAH-friendly)
- ✅ Pas d'over-engineering
- ✅ Focus sur SHOW > TELL, SIMPLE > PARFAIT
- ✅ Progression constante, pas de blocage majeur

---

**"SHOW > TELL, SIMPLE > PARFAIT"**
