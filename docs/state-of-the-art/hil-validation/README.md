# Hardware-in-the-Loop (HIL) Validation pour Smart Grids

> État de l'art 2024-2026

## Vue d'Ensemble

Le Hardware-in-the-Loop (HIL) est une technique de validation qui connecte un modèle de simulation temps réel à des composants hardware physiques. Pour les Smart Grids et Microgrids, cela permet de :

- Tester des contrôleurs sur hardware réel avant déploiement
- Valider le comportement sous conditions réelles
- Réduire les risques de défaillance
- Accélérer le développement

## Types de HIL

| Type | Description | Application |
|------|-------------|-------------|
| **CHIL** | Controller Hardware-in-the-Loop | Test de contrôleurs (relais, PMU, monitoring) |
| **PHIL** | Power Hardware-in-the-Loop | Test de dispositifs avec puissance réelle (PV, EV, convertisseurs) |
| **DRTS** | Digital Real-Time Simulation | Simulation numérique temps réel |
| **GDRTS** | Geographically Distributed RTS | Simulation distribuée géographiquement |

## Papers Clés Identifiés

### 1. Electric Power Systems Research (2024)

**Titre** : "Advanced hardware-in-the-loop testing chain for investigating interactions between smart grid components during transients"

**URL** : https://www.sciencedirect.com/science/article/abs/pii/S0378779623008787

**Audience cible** :
- Utilisateurs HIL académiques et industriels
- Fabricants de relais
- Fabricants d'électronique de puissance
- DSOs/TSOs (gestionnaires de réseau)

**Contribution** : Chaîne de test HIL avancée pour investiguer les interactions entre composants smart grid pendant les transitoires.

---

### 2. ResearchGate (Mai 2025)

**Titre** : "Power Hardware-in-the-Loop Test Bed for AI-Based Grid Control"

**URL** : https://www.researchgate.net/publication/394657551_Power_Hardware-in-the-Loop_Test_Bed_for_AI_Based_Grid_Control

**Contribution** : Banc de test PHIL pour approches de contrôle basées sur l'IA

**Setup** :
- Charges EV virtuelles et réelles combinées
- Réseau BT simulé sur OPAL-RT (ePHASORSIM)

**Pertinence pour MH-U-CBF** : Montre que l'IA/RL peut être validée sur PHIL !

---

### 3. Springer (2024)

**Titre** : "Microgrid Control Assessment Using Advanced Hardware in the Loop Technologies"

**URL** : https://link.springer.com/chapter/10.1007/978-981-97-6623-9_5

**Contributions** :
- Introduction aux technologies HIL (VHIL, CHIL, PHIL)
- Importance de l'évaluation HIL pour les unités de contrôle de microgrids
- Discussion des standards IEEE et codes de réseau

**Standards mentionnés** : IEEE pertinents pour microgrids

---

### 4. MDPI Energies (Août 2024)

**Titre** : "Controller Hardware in the Loop Platform for Evaluating Current-Sharing and Hot-Swap in Microgrids"

**URL** : https://www.mdpi.com/1996-1073/17/15/3803

**Contribution** : Plateforme CHIL pour tester algorithmes de partage de courant

**Conclusion clé** : "La simulation temps réel basée sur HIL est une alternative viable et économique pour la validation de contrôleurs."

---

### 5. IEEE JESTIE Special Section (Janvier 2024)

**Titre** : "Advanced Hardware-in-the-Loop Methodologies for Breakthrough Validation and Testing of Next Generation Power Systems"

**URL** : https://iten.ieee-ies.org/announcement/2024/jestie-special-section-on-advanced-hardware-in-the-loop-methodologies-for-breakthrough-validation-and-testing-of-next-generation-power-systems/

**Focus** : Défis des approches HIL temps réel pour valider des systèmes électriques complexes et les futurs "smarter grids"

**Méthodologies couvertes** :
- DRTS (Digital Real-Time Simulation)
- CHIL (Controller HIL)
- PHIL (Power HIL)
- GDRTS (Geographically Distributed RTS)

---

### 6. Springer (2025)

**Titre** : "Hardware-in-The-Loop-Based Validation of Distribution System Control Applications with Grid Operators, Customer and Market Participants"

**URL** : https://link.springer.com/chapter/10.1007/978-3-031-74738-0_15

**Auteurs** : Otte, M., Krüger, C., Das, P., Rohjans, S., & Lehnhoff, S.

**Focus** : Validation HIL avec opérateurs de réseau, clients et participants au marché

---

## Speedgoat pour HIL

### Capacités

Speedgoat offre des solutions clé en main pour :
- **RCP** : Rapid Control Prototyping
- **HIL** : Hardware-in-the-Loop simulation
- **Intégration** : MATLAB/Simulink native

### Applications Power Systems

Source : [Speedgoat Power Systems](https://www.speedgoat.com/applications-industries/industries/power-systems)

- Réseaux de transmission et distribution
- Microgrids
- Systèmes d'alimentation embarqués

### Webinar Microgrid

Speedgoat propose un webinar dédié : [HIL Testing for Microgrids](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids)

### Hardware

Module IO397 mentionné pour simulation HIL de microgrids.

### Formation MathWorks

Cours disponible (4 demi-journées) : [Real-Time Testing with Simulink Real-Time and Speedgoat Hardware](https://www.mathworks.com/learn/training/real-time-testing-with-simulink-real-time-and-speedgoat-hardware.html)

---

## Gaps Identifiés (2026)

1. **RL + HIL** : Peu de travaux validant des contrôleurs RL sur HIL
2. **CBF + HIL** : Aucun travail trouvé validant des Control Barrier Functions sur HIL
3. **MH-U-CBF + HIL** : Opportunité de première contribution mondiale ?
4. **Incertitude + HIL** : Validation de contrôleurs uncertainty-aware sur HIL peu explorée
5. **Digital Twin + HIL** : Intégration DT et HIL en émergence mais pas mature

## Questions Ouvertes

- Comment adapter MH-U-CBF pour fonctionner en temps réel sur Speedgoat ?
- Quelles contraintes de temps réel pour les microgrids ?
- Comment valider les garanties de sécurité CBF sur HIL ?
- Quel est le setup minimal pour un POC ?

---

*Dernière mise à jour : 13 Janvier 2026*
