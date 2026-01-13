# Questions Ouvertes

**Dernière mise à jour:** 13 Janvier 2026

---

## 🔬 Questions Scientifiques

### Digital Twins + Safety

**Q1:** Existe-t-il des Digital Twins pour microgrids avec safety guarantees formelles (CBF, barrier certificates, etc.) ?
- **Status:** ⚪ À investiguer (Phase 1)
- **Recherche:** "Digital Twin safety guarantees", "Formal verification digital twin"
- **Sources potentielles:** IEEE, journals control theory

**Q2:** Comment intégrer Control Barrier Functions dans un Digital Twin temps réel ?
- **Status:** ⚪ À investiguer (Phase 1)
- **Implications:** Architecture logicielle, fréquence calcul, latences
- **Gap potentiel ?** Oui, selon INITIAL_FINDINGS.md

**Q3:** Quelle est la différence entre validation SIL (Software-in-the-Loop) et HIL pour contrôleurs safety-critical ?
- **Status:** ⚪ À investiguer (Phase 1)
- **Papers:** Chercher comparaisons SIL vs HIL dans literature
- **Pertinence:** Justifier nécessité HIL (vs simulation pure)

### Control Barrier Functions

**Q4:** MH-U-CBF vs CBF classiques : quelles sont les contributions spécifiques ?
- **Status:** ⚪ À clarifier (Phase 3 - Gap Analysis)
- **Action:** Relire papers MH-U-CBF, identifier uniqueness
- **Output:** Section "Positioning" dans gap analysis

**Q5:** Quels sont les papers état de l'art sur CBF pour microgrids / power systems ?
- **Status:** ⚪ À rechercher (Phase 1)
- **Recherche:** "Control Barrier Functions microgrid", "CBF power systems", "Safety filters energy"
- **Objectif:** Identifier si CBF déjà appliqués à microgrids

**Q6:** CBF + incertitude : état de l'art ?
- **Status:** ⚪ À rechercher (Phase 1)
- **Mots-clés:** "Robust CBF", "Stochastic CBF", "CBF under uncertainty"
- **Pertinence:** Positionner MH-U-CBF (uncertainty-aware)

### Safe Reinforcement Learning

**Q7:** Safe RL pour microgrids : état de l'art 2024-2026 ?
- **Status:** ⚪ À rechercher (Phase 1)
- **Recherche:** "Safe Reinforcement Learning microgrid", "Constrained RL power systems"
- **Focus:** Quelles méthodes ? Quelles garanties safety ?

**Q8:** Safe RL + HIL validation : existe-t-il des précédents ?
- **Status:** ⚪ À rechercher (Phase 1)
- **Gap potentiel ?** Oui, selon INITIAL_FINDINGS.md
- **Impact:** Si gap confirmé = contribution forte

**Q9:** Comment transférer un RL agent entraîné en simulation vers HIL (sim-to-real) ?
- **Status:** ⚪ À investiguer (Phase 4-5)
- **Challenges:** Domain shift, latences, capteurs/actionneurs réels
- **Pertinence:** Méthodologie POC 4

---

## 🛠️ Questions Techniques

### Speedgoat Platform

**Q10:** Quelles sont les specs exactes du Speedgoat à Sup'Com ?
- **Status:** ⚪ À identifier (Phase 2)
- **Action:** Contacter responsable Speedgoat Sup'Com
- **Infos nécessaires:** Modèle, CPU, FPGA, I/O disponibles, software versions

**Q11:** Quelle est la fréquence de contrôle temps réel maximale atteignable ?
- **Status:** ⚪ À tester (Phase 6)
- **Pertinence:** MH-U-CBF calculs (combien de contraintes en temps réel ?)
- **Benchmark:** Tester avec POC 3

**Q12:** Quelles sont les latences de communication typiques (PC hôte ↔ Speedgoat) ?
- **Status:** ⚪ À mesurer (Phase 6)
- **Protocoles:** UDP ? TCP ? Simulink Real-Time API ?
- **Impact:** Garanties safety si latence > seuil ?

### Interface Python ↔ Speedgoat

**Q13:** Quelle architecture pour interfacer Python (RL agent) avec Speedgoat ?
- **Status:** ⚪ À investiguer (Phase 2)
- **Options:**
  1. MATLAB Engine API (Python ↔ MATLAB)
  2. UDP/TCP sockets
  3. Simulink Real-Time API (direct ?)
  4. Autre ?
- **Action:** Recherche doc + test POC 2

**Q14:** MH-U-CBF doit tourner sur PC hôte (Python) ou embarqué sur Speedgoat (MATLAB/C) ?
- **Status:** ⚪ À décider (Phase 4)
- **Trade-offs:**
  - PC hôte : facilité dev, mais latence communication
  - Embarqué : latence minimale, mais complexité déploiement
- **Recommandation:** Tester les deux (POC 2 vs POC 4)

### Modèle Microgrid

**Q15:** Quel modèle de microgrid utiliser pour validation ?
- **Status:** ⚪ À décider (Phase 4)
- **Options:**
  1. Modèle reference example Speedgoat (si disponible)
  2. Modèle from literature (IEEE benchmark ?)
  3. Modèle custom
- **Critères:** Réalisme, complexité, disponibilité composants Simulink

**Q16:** Quels composants inclure dans le modèle ?
- **Status:** ⚪ À spécifier (Phase 4)
- **Candidats:** PV, éolien, batteries, charges, grid connection
- **Critères:** Pertinence pour MH-U-CBF (contraintes safety)

**Q17:** Quelles sont les contraintes safety à considérer ?
- **Status:** ⚪ À spécifier (Phase 4)
- **Exemples:**
  - State of Charge (SoC) batteries : [SoC_min, SoC_max]
  - Puissance grid connection : [-P_max, P_max]
  - Tension/fréquence : [V_min, V_max], [f_min, f_max]
  - Autre ?

---

## 📚 Questions Méthodologiques

### Validation & Metrics

**Q18:** Quelles metrics utiliser pour valider MH-U-CBF en HIL ?
- **Status:** ⚪ À définir (Phase 4)
- **Catégories:**
  - Safety : CSR, nb violations, temps avant violation
  - Performance : coût, tracking error, réactivité
  - Robustness : performance sous perturbations, incertitudes
- **Standards ?** Existe-t-il des standards industrie/académie ?

**Q19:** Comment comparer SIL vs HIL ?
- **Status:** ⚪ À définir (Phase 4)
- **Metrics:** Mêmes scénarios, mêmes metrics
- **Insights attendus:** Impact latences, capteurs/actionneurs, timing réel

**Q20:** Comment certifier un contrôleur RL + CBF via HIL ?
- **Status:** ⚪ À investiguer (Phase 3)
- **Recherche:** Standards certification, normes industrie (IEC 61508 ?)
- **Pertinence:** Argument pour adoption industrielle

### Scénarios de Test

**Q21:** Quels scénarios de test pour validation HIL ?
- **Status:** ⚪ À définir (Phase 4)
- **Candidats:**
  1. Opération normale (tracking références)
  2. Perturbations de charge (steps, rampes)
  3. Changements de génération (clouds, vent)
  4. Pannes de composants (fautes)
  5. Incertitudes paramétriques
- **Critères:** Représentatifs, challengeants, reproductibles

**Q22:** Comment tester robustesse face à incertitudes ?
- **Status:** ⚪ À définir (Phase 4)
- **Approches:**
  - Monte Carlo (N runs avec paramètres aléatoires)
  - Worst-case scenarios
  - Sensibilité analysis
- **Output:** Garanties probabilistes ou déterministes ?

---

## 🎯 Questions Stratégiques (Thèse)

### Scope & Contributions

**Q23:** Quelle est la contribution scientifique #1 (la plus forte) ?
- **Status:** ⚪ À valider avec Prof. Barrak (Phase 3)
- **Candidats:**
  1. Première validation HIL de safe RL multi-horizon pour microgrids
  2. Framework DT + Safe RL + HIL réutilisable
  3. Méthodologie certification contrôleurs RL + CBF
- **Décision:** Réunion Phase 3

**Q24:** Quelles contributions secondaires ?
- **Status:** ⚪ À définir (Phase 3)
- **Candidats:**
  - Benchmark standardisé (scénarios + metrics)
  - Open-source framework (code + modèles)
  - Comparaison SIL vs HIL
  - Interface Python ↔ Speedgoat (méthodologie)

**Q25:** Scope réaliste pour la thèse (timeline) ?
- **Status:** ⚪ À ajuster selon feedback (Phase 3)
- **Contraintes:** Temps, accès Speedgoat, ressources
- **Roadmap actuel:** 4.5 mois (Jan-Mai 2026) pour validation HIL

### Publications

**Q26:** Quelle venue pour publication ?
- **Status:** ⚪ À décider (Phase 3-4)
- **Options:**
  - Conférence 2026 : CDC, ACC, IFAC (deadlines ?)
  - Journal : IEEE Trans Smart Grid, IEEE Trans Control Systems
- **Critères:** Deadlines, prestige, temps review

**Q27:** Co-auteurs potentiels ?
- **Status:** ⚪ À identifier (Phase 3)
- **Profils:** Expertise DT, CBF, safe RL, HIL
- **Action:** Discuter avec Prof. Barrak

---

## 🏢 Questions Pratiques (Sup'Com)

### Accès Speedgoat

**Q28:** Quand accès physique à Speedgoat possible ?
- **Status:** ⚪ À planifier (Phase 2)
- **Action:** Contacter responsable Speedgoat
- **Timeline roadmap:** Phase 6 (17-30 Mars 2026)

**Q29:** Quelle procédure pour réserver Speedgoat ?
- **Status:** ⚪ À identifier (Phase 2)
- **Infos nécessaires:** Booking system ? Priorités ? Durées max ?

**Q30:** Configuration actuelle Speedgoat ?
- **Status:** ⚪ À documenter (Phase 2)
- **Infos:** Software versions (MATLAB, Simulink RT), I/O installés, modèles existants

### Support & Formation

**Q31:** Formation Speedgoat disponible à Sup'Com ?
- **Status:** ⚪ À demander (Phase 2)
- **Contenu:** Setup, workflow, troubleshooting

**Q32:** Autres doctorants utilisent Speedgoat ?
- **Status:** ⚪ À identifier (Phase 2)
- **Opportunité:** Partage d'expérience, best practices

### Budget & Ressources

**Q33:** Budget disponible pour composants additionnels ?
- **Status:** ⚪ À vérifier (Phase 2)
- **Exemples:** I/O cards, sensors, actuators (si nécessaire)

**Q34:** Serveurs calcul disponibles pour entraînement RL ?
- **Status:** ⚪ À vérifier (Phase 5)
- **Besoin:** GPU pour entraînement rapide RL agents

---

## 📋 Suivi Questions

### Prochaines Actions

**Phase 1 (en cours) :**
- [ ] Recherche papers : Q5, Q6, Q7, Q8 (CBF + Safe RL)
- [ ] Lecture papers Digital Twins : Q1, Q2, Q3
- [ ] Synthèses thématiques

**Phase 2 :**
- [ ] Contact responsable Speedgoat : Q28, Q29, Q30, Q31, Q32, Q33
- [ ] Recherche interface Python : Q13, Q14
- [ ] Documentation capabilities : Q10, Q11, Q12

**Phase 3 :**
- [ ] Gap analysis : Q4, Q23, Q24, Q25
- [ ] Réunion Prof. Barrak : Valider scope + contributions
- [ ] Décision venue publication : Q26, Q27

**Phase 4 :**
- [ ] Architecture : Q14, Q15, Q16, Q17
- [ ] Metrics : Q18, Q19, Q20
- [ ] Scénarios : Q21, Q22

---

## 📝 Notes

- Mettre à jour ce fichier au fur et à mesure
- Marquer questions résolues avec ✅
- Ajouter nouvelles questions au fil de la recherche
- Prioriser questions critiques pour avancement
