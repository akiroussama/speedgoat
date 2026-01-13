# Initial Research Findings

**Date:** 13 Janvier 2026
**Auteur:** Oussama AKIR (Abu Bakr)
**Contexte:** État de l'art Digital Twins, HIL, et Microgrids (2024-2026)

---

## 🎯 Objectif de la Recherche

Identifier l'état de l'art récent (2024-2026) sur :
1. Digital Twins pour Microgrids
2. Hardware-in-the-Loop (HIL) pour Smart Grid
3. Applications Speedgoat pour Microgrids

**But final:** Identifier les gaps et opportunités pour intégrer MH-U-CBF avec Speedgoat HIL.

---

## 📚 Résultats de Recherche

### 1. Digital Twins pour Microgrids (2024-2026)

#### Papers et Articles Clés Identifiés

1. **"A Comprehensive Review of Digital Twin Technology for Grid-Connected Microgrid Systems: State of the Art, Potential and Challenges Faced"**
   - **Source:** MDPI Energies, 2023
   - **URL:** https://www.mdpi.com/1996-1073/16/14/5525
   - **Pertinence:** Review complet sur DT pour microgrids connectés au réseau

2. **"Digital Twin Technology for Renewable Energy, Smart Grids, Energy Storage and Vehicle‐to‐Grid Integration"**
   - **Source:** IET Smart Grid, 2025
   - **URL:** https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/stg2.70026
   - **Pertinence:** État de l'art 2025 sur DT pour énergies renouvelables et smart grids

3. **"Digital twin enabled smart microgrid system for complete automation: An overview"**
   - **Source:** ScienceDirect, 2025
   - **URL:** https://www.sciencedirect.com/science/article/pii/S2590123025000982
   - **Pertinence:** Focus sur automation complète des microgrids via DT

4. **"Digital Twins for IoT-Driven Energy Systems: A Survey"**
   - **Source:** IEEE Access, 2024
   - **URL:** https://sandip.ece.ufl.edu/wp-content/uploads/sites/119/2025/01/ieeeaccess_iot24.pdf
   - **Pertinence:** Survey sur DT pour systèmes énergétiques IoT

5. **"A digital twin based forecasting framework for power flow management in DC microgrids"**
   - **Source:** Nature Scientific Reports, 2025
   - **URL:** https://www.nature.com/articles/s41598-025-91074-0
   - **Pertinence:** Framework de prévision pour gestion power flow avec DT

6. **"Digital twin-enhanced opportunistic maintenance of smart microgrids based on the risk importance measure"**
   - **Source:** ScienceDirect, 2024
   - **URL:** https://www.sciencedirect.com/science/article/abs/pii/S0951832024006203
   - **Pertinence:** Maintenance opportuniste des microgrids avec DT

7. **"A Review on Digital Twin Integration in Hybrid Microgrids: Challenges, Opportunities, and Innovations"**
   - **Source:** IEEE Conference, 2024
   - **URL:** https://ieeexplore.ieee.org/document/10963330/
   - **Pertinence:** Review sur intégration DT dans microgrids hybrides

8. **"Cognitive Digital Twins for the Microgrid"**
   - **Source:** ACM/IEEE Micro, 2024
   - **URL:** https://dl.acm.org/doi/abs/10.1109/MIC.2024.3488896
   - **Pertinence:** Digital Twins cognitifs pour microgrids (AI-driven)

#### Insights Clés

**Applications Principales:**
- ✅ **Monitoring & Forecasting temps réel** : Frameworks modulaires pour monitoring en ligne et prévision
- ✅ **Maintenance opportuniste** : Nouvelles solutions pour maintenance basée sur risque
- ✅ **Sécurité & Résilience** : Challenges clés = situational awareness, sécurité, résilience
- ✅ **Decision-making AI-driven** : DT permet data analysis, modeling, simulation et décisions IA

**ROI et Impact (2024):**
- **Réduction coûts moyenne** : 19%
- **ROI annuel moyen** : 22%
- **Réduction émissions carbone** : 78% des organisations rapportent une réduction

**Investissements Majeurs:**
- **TwinEU (Europe)** : 25 millions €, 3 ans, 75 partenaires, 11 pays
- **Objectif** : Digital Twin de l'ensemble du réseau électrique européen

#### Limitations et Gaps Potentiels

❌ **Peu de focus sur safety-critical control avec garanties formelles**
❌ **Intégration DT + Control Barrier Functions (CBF) : littérature limitée**
❌ **Validation HIL des contrôleurs sécurisés : gap identifié**
❌ **DT + Reinforcement Learning sécurisé : peu d'approches**

---

### 2. Speedgoat HIL pour Microgrids

#### Ressources Officielles Speedgoat

1. **HIL Testing for Microgrids - Webinar**
   - **URL:** https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids
   - **Contenu:** Introduction au HIL testing pour microgrids

2. **Power Hardware-in-the-Loop Simulation**
   - **URL:** https://www.speedgoat.com/applications-industries/applications/power-hardware-in-the-loop
   - **Contenu:** Solutions Power HIL pour tester et vérifier composants power

3. **Reference Example: HIL Testing of Microgrid Energy Management Systems**
   - **URL:** https://www.speedgoat.com/knowledge-center/reference-examples/reference-example-hardware-in-the-loop-testing-of-microgrid-energy-management-systems
   - **Contenu:** Exemple de référence avec code/modèles

4. **Demo: HIL Testing of Microgrid Energy Management Systems**
   - **URL:** https://www.speedgoat.com/knowledge-center/reference-examples/demo-hardware-in-the-loop-testing-of-microgrid-energy-management-systems
   - **Contenu:** Démo vidéo

5. **Hardware in the Loop Testing for Microgrids and Renewables**
   - **URL:** https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids-and-renewables
   - **Contenu:** Webinar sur microgrids et renouvelables

#### Capabilities Speedgoat

**Plateforme Technique:**
- ✅ Ordinateurs temps réel x86/FPGA avec I/O
- ✅ Intégration native avec MATLAB/Simulink
- ✅ Plant simulator en temps réel = Digital Twin du système
- ✅ Test de contrôleurs sans hardware complet

**Bénéfices HIL pour Microgrids:**
- ✅ Analyse et test approfondis avant déploiement
- ✅ Réduction des risques
- ✅ Livraison rapide et économique de contrôleurs embarqués de haute qualité
- ✅ Test sûr d'Energy Management Systems (EMS)

**Use Cases Identifiés:**
- Energy Management Systems (EMS)
- Battery Management Systems (BMS)
- Renewable energy integration
- Grid-connected devices

#### Gaps Identifiés

❌ **Pas de mention de validation de safety filters (CBF, etc.)**
❌ **Focus sur functional testing, peu sur safety-critical verification**
❌ **Intégration Python/RL : non documentée (uniquement MATLAB/Simulink)**

---

### 3. Hardware-in-the-Loop pour Smart Grid Control (2024-2025)

#### Papers Récents Identifiés

1. **"Advanced hardware-in-the-loop testing chain for investigating interactions between smart grid components during transients"**
   - **Source:** ScienceDirect, 2023
   - **URL:** https://www.sciencedirect.com/science/article/abs/pii/S0378779623008787
   - **Pertinence:** Testing chain avancée pour interactions smart grid

2. **"Power Hardware-in-the-Loop Test Bed for AI-Based Grid Control"**
   - **Source:** ResearchGate, 2024
   - **URL:** https://www.researchgate.net/publication/394657551_Power_Hardware-in-the-Loop_Test_Bed_for_AI-Based_Grid_Control
   - **Pertinence:** Test bed pour contrôle grid basé IA (très pertinent!)

3. **"Microgrid Control Assessment Using Advanced Hardware in the Loop Technologies"**
   - **Source:** Springer, 2024
   - **URL:** https://link.springer.com/chapter/10.1007/978-981-97-6623-9_5
   - **Pertinence:** Évaluation de contrôleurs microgrid avec HIL avancé

4. **"Hardware In The Loop Simulation of the Smart Grid with the inclusion of IEC61850 Communication Protocol"**
   - **Source:** IEEE Conference
   - **URL:** https://ieeexplore.ieee.org/abstract/document/9589309
   - **Pertinence:** HIL avec protocole IEC61850

5. **"Design of a hardware-in-the-loop simulation platform for virtual synchronous control"**
   - **Source:** SciOpen, 2025
   - **URL:** https://www.sciopen.com/article/10.16791/j.cnki.sjg.2025.04.025?issn=1002-4956
   - **Pertinence:** Plateforme HIL pour contrôle synchrone virtuel

6. **"Power Hardware-in-the-Loop (PHIL): A Review to Advance Smart Inverter-Based Grid-Edge Solutions"**
   - **Source:** MDPI Energies, 2023
   - **URL:** https://www.mdpi.com/1996-1073/16/2/916
   - **Pertinence:** Review sur PHIL pour smart inverters

7. **"Comparison of Power Hardware-in-the-Loop Approaches for the Testing of Smart Grid Controls"**
   - **Source:** MDPI Energies, 2018
   - **URL:** https://www.mdpi.com/1996-1073/11/12/3381
   - **Pertinence:** Comparaison d'approches PHIL

#### Applications Récentes

**AI-Based Grid Control (2024):**
- Test d'algorithmes adaptatifs de charge avec véhicules électriques réels
- Utilisation de données de charge commerciales

**Cybersecurity Testing:**
- Évaluation de réponses d'inverseurs PV face à cyberattaques
- Test de 20 cyberattaques différentes (3 classes) avec Power HIL

**Communication Protocols:**
- Test de réseaux IEC61850 avec dispositifs électroniques intelligents
- Investigation de messages GOOSE et communication serveur MMS

**Virtual Synchronous Control (2025):**
- Amélioration de performance dynamique pour intégration renouvelables + stockage

#### Types HIL Identifiés

1. **Virtual Hardware-in-the-Loop (VHIL)**
2. **Controller Hardware-in-the-Loop (CHIL)**
3. **Power Hardware-in-the-Loop (PHIL)**

---

## 🔍 Gap Analysis Préliminaire

### Gaps Identifiés

#### 1. Safety-Critical Control + HIL Validation

❌ **Peu de littérature sur validation HIL de contrôleurs avec garanties safety formelles**
- Digital Twins pour microgrids : focus monitoring, forecasting, maintenance
- HIL testing : focus functional testing, performance
- **Gap:** Validation expérimentale de safety filters (CBF, etc.) via HIL

#### 2. Control Barrier Functions + Digital Twins

❌ **Intégration CBF + DT : quasi-inexistante dans la littérature 2024-2026**
- CBF largement utilisés en robotique, automotive
- Digital Twins pour microgrids en plein essor
- **Gap:** Comment intégrer CBF dans DT pour garanties safety temps réel ?

#### 3. Reinforcement Learning Sécurisé + HIL

❌ **RL pour microgrids : beaucoup de travaux, mais validation safety limitée**
- AI-based control testé via HIL (2024)
- Mais focus sur performance, pas sur safety guarantees
- **Gap:** Validation HIL de RL sécurisé (RL + safety filters)

#### 4. MH-U-CBF : Uniqueness

✅ **Multi-Horizon + Uncertainty-aware + CBF : combinaison unique**
- CBF classiques : single-horizon, pas d'incertitude explicite
- MH-U-CBF : prédiction multi-horizon avec gestion incertitude
- **Opportunité:** Validation HIL de MH-U-CBF = contribution originale

#### 5. Intégration Python/RL avec Speedgoat

❌ **Documentation Speedgoat : MATLAB/Simulink uniquement**
- Pas de workflow clair pour intégrer RL agents Python
- **Gap technique:** Comment interfacer Python (RL) ↔ Speedgoat (HIL) ?

---

## 🚀 Opportunités pour MH-U-CBF + Speedgoat

### 1. Première Validation HIL de Safe RL pour Microgrids

**Contribution:**
- MH-U-CBF comme safety filter pour RL
- Validation expérimentale via Speedgoat HIL
- Metrics : CSR, réactivité, robustesse

**Impact:**
- Bridge le gap entre théorie (CBF) et pratique (HIL)
- Démontre feasibility pour déploiement réel

### 2. Framework DT + Safe RL + HIL

**Contribution:**
- Digital Twin microgrid (Simulink)
- RL agent sécurisé (Python + MH-U-CBF)
- Validation HIL (Speedgoat)

**Impact:**
- Framework complet de la simulation au hardware
- Méthodologie réutilisable pour autres systèmes

### 3. Benchmark Standardisé

**Contribution:**
- Scenarios de test standardisés pour safe RL
- Metrics de safety + performance
- Open-source (modèles + résultats)

**Impact:**
- Facilite comparaisons futures
- Accélère adoption de safe RL dans l'industrie

---

## 📋 Questions Ouvertes

### Questions Techniques

1. **Interface Python ↔ Speedgoat** : Quelle architecture ? UDP/TCP ? Simulink Real-Time API ?
2. **Fréquence HIL** : MH-U-CBF peut tourner à quelle fréquence temps réel ?
3. **Scalabilité** : Nombre de contraintes CBF gérables en temps réel ?
4. **Latence** : Impact de la latence communication sur safety guarantees ?

### Questions Scientifiques

1. **Certification** : Comment certifier un contrôleur RL + CBF via HIL ?
2. **Robustesse** : MH-U-CBF vs perturbations non modélisées en HIL ?
3. **Incertitude** : Gestion incertitude en HIL (capteurs, actionneurs, timing) ?
4. **Transfert sim-to-real** : MH-U-CBF entraîné en simulation → performance HIL ?

### Questions Pratiques

1. **Accès Speedgoat Sup'Com** : Quand ? Configuration ? Support ?
2. **Modèle microgrid** : Utiliser modèle existant ou créer from scratch ?
3. **Collaboration** : Autres doctorants utilisant Speedgoat ?
4. **Funding** : Budget pour composants additionnels (si nécessaire) ?

---

## 📅 Prochaines Étapes

### Semaine 1-2 : Approfondissement État de l'Art

- [ ] Lire les 8 papers Digital Twins identifiés
- [ ] Lire les 7 papers HIL Smart Grid identifiés
- [ ] Chercher papers spécifiques : "CBF + microgrid", "Safe RL + HIL"
- [ ] Créer tableaux comparatifs (research/comparisons/)

### Semaine 3 : Apprentissage Speedgoat

- [ ] Suivre webinars Speedgoat (microgrids, renewables)
- [ ] Étudier reference example : Microgrid EMS
- [ ] Documenter capabilities (docs/speedgoat/capabilities/)
- [ ] Identifier contraintes techniques (I/O, timing, etc.)

### Semaine 4 : Gap Analysis Finale

- [ ] Rédiger gap analysis détaillée (docs/gap-analysis/)
- [ ] Valider gaps avec directrice de thèse
- [ ] Prioriser contributions potentielles
- [ ] Définir scope exact de la thèse

### Semaine 5+ : Plan d'Intégration

- [ ] Concevoir architecture MH-U-CBF + Speedgoat
- [ ] Identifier POCs à réaliser
- [ ] Créer roadmap technique détaillée
- [ ] Préparer proposition pour réunion avec Prof. Barrak

---

## 📚 Sources

### Digital Twins pour Microgrids

- [A Comprehensive Review of Digital Twin Technology for Grid-Connected Microgrid Systems](https://www.mdpi.com/1996-1073/16/14/5525)
- [Digital Twin Technology for Renewable Energy, Smart Grids (IET 2025)](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/stg2.70026)
- [Digital twin enabled smart microgrid system for complete automation](https://www.sciencedirect.com/science/article/pii/S2590123025000982)
- [Digital Twins for IoT-Driven Energy Systems: A Survey (IEEE Access 2024)](https://sandip.ece.ufl.edu/wp-content/uploads/sites/119/2025/01/ieeeaccess_iot24.pdf)
- [A digital twin based forecasting framework for DC microgrids (Nature 2025)](https://www.nature.com/articles/s41598-025-91074-0)
- [Digital twin-enhanced opportunistic maintenance (ScienceDirect 2024)](https://www.sciencedirect.com/science/article/abs/pii/S0951832024006203)
- [A Review on Digital Twin Integration in Hybrid Microgrids (IEEE 2024)](https://ieeexplore.ieee.org/document/10963330/)
- [Cognitive Digital Twins for the Microgrid (ACM/IEEE 2024)](https://dl.acm.org/doi/abs/10.1109/MIC.2024.3488896)

### Speedgoat HIL pour Microgrids

- [HIL Testing for Microgrids - Webinar](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids)
- [Power Hardware-in-the-Loop Simulation](https://www.speedgoat.com/applications-industries/applications/power-hardware-in-the-loop)
- [Reference Example: HIL Testing of Microgrid EMS](https://www.speedgoat.com/knowledge-center/reference-examples/reference-example-hardware-in-the-loop-testing-of-microgrid-energy-management-systems)
- [Demo: HIL Testing of Microgrid EMS](https://www.speedgoat.com/knowledge-center/reference-examples/demo-hardware-in-the-loop-testing-of-microgrid-energy-management-systems)
- [Hardware in the Loop Testing for Microgrids and Renewables](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids-and-renewables)

### HIL pour Smart Grid Control

- [Advanced HIL testing chain for smart grid components (ScienceDirect 2023)](https://www.sciencedirect.com/science/article/abs/pii/S0378779623008787)
- [Power HIL Test Bed for AI-Based Grid Control (ResearchGate 2024)](https://www.researchgate.net/publication/394657551_Power_Hardware-in-the-Loop_Test_Bed_for_AI-Based_Grid_Control)
- [Microgrid Control Assessment Using Advanced HIL (Springer 2024)](https://link.springer.com/chapter/10.1007/978-981-97-6623-9_5)
- [HIL Simulation with IEC61850 (IEEE)](https://ieeexplore.ieee.org/abstract/document/9589309)
- [HIL platform for virtual synchronous control (SciOpen 2025)](https://www.sciopen.com/article/10.16791/j.cnki.sjg.2025.04.025?issn=1002-4956)
- [Power HIL Review for Smart Inverters (MDPI 2023)](https://www.mdpi.com/1996-1073/16/2/916)
- [Comparison of Power HIL Approaches (MDPI 2018)](https://www.mdpi.com/1996-1073/11/12/3381)

---

## 🎯 Conclusion Préliminaire

**Points Forts:**
- ✅ État de l'art Digital Twins pour microgrids très actif (2024-2026)
- ✅ Speedgoat a des solutions dédiées microgrids
- ✅ HIL pour smart grid en pleine expansion
- ✅ ROI et impact DT démontrés (19% cost reduction, 22% ROI)

**Gaps Majeurs Identifiés:**
- ❌ Validation HIL de contrôleurs avec safety guarantees formelles
- ❌ Intégration CBF + Digital Twins
- ❌ RL sécurisé + HIL validation
- ❌ Interface Python/RL ↔ Speedgoat

**Opportunité MH-U-CBF + Speedgoat:**
- 🎯 **Unique:** Validation HIL de safe RL multi-horizon avec incertitude
- 🎯 **Impact:** Bridge théorie (CBF) ↔ pratique (HIL)
- 🎯 **Valorisation:** Speedgoat 150k$ de Sup'Com
- 🎯 **Contribution:** Framework DT + Safe RL + HIL réutilisable

**Recommandation:**
Continuer sur cette direction. Les gaps identifiés sont réels et l'opportunité est forte.
