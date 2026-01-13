# Speedgoat Deep Dive

> Recherche approfondie sur Speedgoat pour l'intégration MH-U-CBF
>
> Date : 13 Janvier 2026

---

## Table des Matières

1. [Vue d'Ensemble](#1-vue-densemble)
2. [Produits et Configurations](#2-produits-et-configurations)
3. [Spécifications Techniques](#3-spécifications-techniques)
4. [Applications Power Systems / Microgrids](#4-applications-power-systems--microgrids)
5. [Intégration Python / RL / PyTorch](#5-intégration-python--rl--pytorch)
6. [Comparaison avec Alternatives](#6-comparaison-avec-alternatives)
7. [Limitations et Contraintes](#7-limitations-et-contraintes)
8. [Ressources d'Apprentissage](#8-ressources-dapprentissage)

---

## 1. Vue d'Ensemble

### Qu'est-ce que Speedgoat ?

**Speedgoat** est une entreprise suisse qui fabrique des **systèmes temps réel** (Real-Time Target Machines) conçus spécifiquement pour fonctionner avec **MATLAB/Simulink Real-Time**.

> **En résumé** : Speedgoat = Hardware dédié + Intégration native Simulink

### L'Écosystème Speedgoat

```
┌─────────────────────────────────────────────────────────────────┐
│                    WORKFLOW SPEEDGOAT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │   MATLAB     │───▶│  Simulink    │───▶│  Simulink    │       │
│  │   Design     │    │   Model      │    │  Real-Time   │       │
│  └──────────────┘    └──────────────┘    └──────┬───────┘       │
│                                                  │               │
│                                                  ▼               │
│                                          ┌──────────────┐       │
│                                          │   SPEEDGOAT  │       │
│                                          │   Hardware   │       │
│                                          └──────────────┘       │
│                                                  │               │
│                          ┌───────────────────────┼───────────┐  │
│                          ▼                       ▼           ▼  │
│                    ┌──────────┐          ┌──────────┐  ┌──────┐ │
│                    │   RCP    │          │   HIL    │  │ PHIL │ │
│                    │ Rapid    │          │ Hardware │  │Power │ │
│                    │ Control  │          │ in Loop  │  │ HIL  │ │
│                    │ Proto    │          │          │  │      │ │
│                    └──────────┘          └──────────┘  └──────┘ │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Relation Speedgoat ↔ MathWorks

| Aspect | Description |
|--------|-------------|
| **Partenariat** | Speedgoat est le partenaire hardware officiel de MathWorks pour Simulink Real-Time |
| **Intégration** | "One-click deployment" - du modèle Simulink au hardware en un clic |
| **Support** | Driver blocks inclus, documentation intégrée dans MATLAB |
| **Dépendance** | MATLAB/Simulink Real-Time est **OBLIGATOIRE** |

### Types de Simulation Supportés

| Type | Description | Cas d'Usage |
|------|-------------|-------------|
| **SIL** | Software-in-the-Loop | Simulation pure logicielle (ce que tu fais actuellement) |
| **RCP** | Rapid Control Prototyping | Tester un contrôleur sur hardware réel |
| **HIL** | Hardware-in-the-Loop | Simuler le plant, tester le contrôleur réel |
| **PHIL** | Power Hardware-in-the-Loop | HIL avec connexion électrique réelle via power amplifier |

**Source** : [Speedgoat Product Page](https://www.speedgoat.com/products-services/real-time-target-machines)

---

## 2. Produits et Configurations

### Gamme de Produits

| Produit | Description | Prix Estimé | Usage |
|---------|-------------|-------------|-------|
| **Baseline** | Entry-level, compact | ~15-25k$ | Éducation, petits projets |
| **Unit** | Petit form factor, modulaire | ~25-40k$ | Laboratoire, POC |
| **Performance** | Multi-core, FPGA avancé | ~40-80k$ | Recherche avancée, industrie |
| **Mobile** | Rugged, véhicules | ~50-100k$ | Tests terrain |

> **Note** : Sup'Com a investi 150 000$, donc probablement une config **Performance** avec options.

### Composants d'un Système Speedgoat

```
┌────────────────────────────────────────────────────────────┐
│                    SPEEDGOAT SYSTEM                         │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐       │
│  │   Intel     │   │   Xilinx    │   │   I/O       │       │
│  │   CPU       │   │   FPGA      │   │   Modules   │       │
│  │  (i3/i7/    │   │  (Kintex/   │   │             │       │
│  │   Xeon)     │   │   Virtex)   │   │             │       │
│  └─────────────┘   └─────────────┘   └─────────────┘       │
│        │                 │                 │                │
│        ▼                 ▼                 ▼                │
│  ┌─────────────────────────────────────────────────┐       │
│  │           Simulink Real-Time OS                 │       │
│  └─────────────────────────────────────────────────┘       │
│                                                             │
│  Interfaces possibles :                                     │
│  • Analog I/O (ADC/DAC)                                    │
│  • Digital I/O                                              │
│  • PWM, Encodeurs                                           │
│  • CAN, EtherCAT, PROFINET                                 │
│  • UDP/TCP Ethernet                                         │
│  • Fiber Optic (Aurora)                                    │
│                                                             │
└────────────────────────────────────────────────────────────┘
```

**Sources** :
- [MathWorks Speedgoat Hardware Support](https://www.mathworks.com/hardware-support/real-time-simulation-and-testing-with-speedgoat-hardware.html)
- [Speedgoat Target Computers Documentation](https://www.mathworks.com/help/slrealtime/ug/speedgoat-target-computers-and-io-hardware.html)

---

## 3. Spécifications Techniques

### Performance Temps Réel

| Paramètre | Valeur Typique | Avec FPGA | Notes |
|-----------|----------------|-----------|-------|
| **Time Step (CPU)** | 250 µs - 1 ms | N/A | Applications standards |
| **Time Step (FPGA)** | < 50 µs | Jusqu'à 1 µs | Power electronics, moteurs |
| **Latence I/O** | ~10-100 µs | < 10 µs | Dépend des modules |
| **Jitter** | < 1 µs | Déterministe | Garanti par RTOS |

### Recommandations par Application

| Application | Time Step Recommandé | Hardware |
|-------------|---------------------|----------|
| **EMS Microgrid** | 1-10 ms | CPU seul suffisant |
| **Inverter Control** | 10-100 µs | FPGA recommandé |
| **Power Electronics** | 1-50 µs | FPGA obligatoire |
| **Motor Control (FOC)** | 10-50 µs | FPGA recommandé |

### Quand utiliser FPGA ?

- Sample time < 50 µs
- Contrôle PWM haute fréquence
- Traitement signal haute bande passante
- Latence déterministe critique

**Source** : [Speedgoat FPGA Technology](https://www.mathworks.com/videos/introduction-to-speedgoat-fpga-technology-1619157121683.html)

---

## 4. Applications Power Systems / Microgrids

### Cas d'Usage Microgrids avec Speedgoat

Speedgoat fournit des solutions clé en main pour les microgrids :

```
┌─────────────────────────────────────────────────────────────────┐
│              MICROGRID HIL TESTING SETUP                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐        ┌─────────────────┐                 │
│  │  HOST PC        │        │   SPEEDGOAT     │                 │
│  │  ───────────    │  UDP   │   ───────────   │                 │
│  │  EMS Controller │◀──────▶│  Microgrid      │                 │
│  │  (Real HW ou    │  TCP   │  Plant Model    │                 │
│  │   Simulink)     │        │  (Simscape)     │                 │
│  └─────────────────┘        └─────────────────┘                 │
│         │                           │                           │
│         │                           │                           │
│         ▼                           ▼                           │
│  ┌─────────────────┐        ┌─────────────────┐                 │
│  │  Control        │        │  Real-Time      │                 │
│  │  Decisions      │        │  Simulation     │                 │
│  │  • Dispatch     │        │  • PV Models    │                 │
│  │  • Storage      │        │  • Battery      │                 │
│  │  • Grid         │        │  • Inverters    │                 │
│  └─────────────────┘        └─────────────────┘                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Exemple Officiel : Microgrid EMS HIL

Speedgoat fournit un **exemple complet** de HIL testing pour EMS de microgrid :

| Composant | Description |
|-----------|-------------|
| **Plant Model** | Modèle Simscape du microgrid (PV, batterie, charges) |
| **EMS** | Allen-Bradley PLC ou contrôleur Simulink |
| **Interface** | UDP/TCP ou signaux analogiques |
| **Workflow** | Desktop → HIL → Validation |

**Ressources** :
- [Reference Example: HIL Testing of Microgrid EMS](https://www.speedgoat.com/knowledge-center/reference-examples/reference-example-hardware-in-the-loop-testing-of-microgrid-energy-management-systems)
- [Demo Video: Microgrid EMS HIL](https://www.speedgoat.com/knowledge-center/reference-examples/demo-hardware-in-the-loop-testing-of-microgrid-energy-management-systems)
- [MathWorks Video: Microgrid Development](https://www.mathworks.com/videos/microgrid-system-development-and-analysis-part-2-from-desktop-to-real-time-testing-with-ems-hardware-1522847245782.html)

### Power Hardware-in-the-Loop (PHIL)

Pour aller plus loin que HIL classique, PHIL connecte des équipements électriques réels :

| Composant | Rôle |
|-----------|------|
| **Speedgoat** | Simulation temps réel du grid/microgrid |
| **Power Amplifier** | Interface puissance (EGSTON, Cinergia, etc.) |
| **DUT** | Device Under Test (inverter, charger, etc.) |

**Applications PHIL** :
- Test d'inverters PV/batterie
- Validation de protection relays
- Test de chargeurs EV
- Émulation de batterie/grid

**Source** : [Speedgoat Power HIL](https://www.speedgoat.com/applications-industries/applications/power-hardware-in-the-loop)

### Publications Académiques Utilisant Speedgoat pour Microgrids

| Paper | Venue | Application |
|-------|-------|-------------|
| DC Microgrid Testbed for DER Integration | arXiv 2024 | Testbed avec Speedgoat Baseline pour HIL |
| IEEE 2030.7 Microgrid Control | MDPI Energies | Validation HIL avec MATLAB/Simulink |
| Microgrid Stability Analysis | IEEE Trans. Power Systems | Définitions et validation |

**Source** : [arXiv DC Microgrid Paper](https://arxiv.org/html/2403.19176v1)

---

## 5. Intégration Python / RL / PyTorch

### Réalité : Python sur Speedgoat

> **IMPORTANT** : On ne peut PAS déployer du code Python directement sur Speedgoat.

Speedgoat exécute du code C/C++ généré par Simulink Coder. Python n'est pas supporté nativement.

### Options d'Intégration

#### Option 1 : Python comme Host (Recommandée pour toi)

```
┌─────────────────────────────────────────────────────────────────┐
│                 ARCHITECTURE RECOMMANDÉE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────────────┐    ┌─────────────────────────┐     │
│  │     HOST PC             │    │      SPEEDGOAT          │     │
│  │     ────────            │    │      ────────           │     │
│  │                         │    │                         │     │
│  │  ┌─────────────────┐   │    │  ┌─────────────────┐    │     │
│  │  │  Python/PyTorch │   │    │  │  Microgrid      │    │     │
│  │  │  RL Agent       │   │    │  │  Plant Model    │    │     │
│  │  │  + MH-U-CBF     │◀──┼────┼──│  (Simscape)     │    │     │
│  │  │  Filter         │   │UDP/│  │                 │    │     │
│  │  └─────────────────┘   │TCP │  └─────────────────┘    │     │
│  │         │              │    │          │              │     │
│  │         ▼              │    │          ▼              │     │
│  │  ┌─────────────────┐   │    │  ┌─────────────────┐    │     │
│  │  │  MATLAB Engine  │   │    │  │  Real-Time      │    │     │
│  │  │  (Python API)   │───┼────┼──│  Execution      │    │     │
│  │  └─────────────────┘   │    │  └─────────────────┘    │     │
│  │                         │    │                         │     │
│  └─────────────────────────┘    └─────────────────────────┘     │
│                                                                  │
│  Communication : UDP/TCP (ms latency acceptable pour EMS)       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Avantages** :
- Garde ton code Python/PyTorch intact
- Latence ms acceptable pour EMS (pas du contrôle µs)
- Plus simple à implémenter

**Inconvénients** :
- Latence réseau (1-10 ms)
- Pas de garanties temps réel pour le CBF

#### Option 2 : Conversion MATLAB (Pour publication)

Convertir MH-U-CBF de Python vers MATLAB/Simulink :

```
Python/PyTorch          MATLAB/Simulink           Speedgoat
─────────────          ──────────────            ──────────
RL Policy        ──▶   MATLAB Function     ──▶   C Code
Neural Network   ──▶   Deep Learning Toolbox ──▶ C Code
CBF Filter       ──▶   MATLAB Function     ──▶   C Code
Optimization     ──▶   Optimization Toolbox ──▶  C Code
```

**Toolboxes MATLAB requis** :
- Simulink Real-Time (obligatoire)
- Deep Learning Toolbox (pour réseaux)
- Reinforcement Learning Toolbox
- Optimization Toolbox (pour CBF)
- Simscape Electrical (pour plant model)

#### Option 3 : Déploiement RL Agent sur Speedgoat

MathWorks propose un workflow spécifique :

1. **Entraîner** l'agent RL dans MATLAB/Python
2. **Exporter** la policy avec `generatePolicyFunction`
3. **Remplacer** le bloc RL Agent par une MATLAB Function
4. **Générer** du code C avec Simulink Coder
5. **Déployer** sur Speedgoat

**Source** : [MathWorks Video: RL Agent Deployment on Speedgoat](https://www.mathworks.com/videos/reinforcement-learning-agent-deployment-real-time-testing-on-a-speedgoat-machine-1638925352260.html)

### Communication Python ↔ Speedgoat

| Méthode | Latence | Complexité | Notes |
|---------|---------|------------|-------|
| **MATLAB Engine API** | ~1-5 ms | Moyenne | Requiert licence MATLAB |
| **UDP/TCP** | ~1-10 ms | Simple | Standard, portable |
| **Shared Memory** | < 1 ms | Complexe | Via MATLAB Engine |

**Source** : [MathWorks Answers: Python-Speedgoat Interaction](https://www.mathworks.com/matlabcentral/answers/458589-can-i-interact-with-a-speedgoat-real-time-simulation-from-python)

---

## 6. Comparaison avec Alternatives

### Tableau Comparatif Détaillé

| Critère | Speedgoat | OPAL-RT | Typhoon HIL | dSPACE |
|---------|-----------|---------|-------------|--------|
| **Focus Principal** | MATLAB/Simulink intégration | Power systems, EVs | Power electronics, Microgrids | Automotive, Aerospace |
| **Software** | Simulink Real-Time | RT-LAB, HYPERSIM | Typhoon IDE + Simulink | dSPACE ControlDesk |
| **Dépendance MATLAB** | Obligatoire | Optionnel | Optionnel | Optionnel |
| **Time Step Min** | ~1 µs (FPGA) | ~1 µs | ~1 µs | ~1 µs |
| **FPGA** | Xilinx (via HDL Coder) | Custom solvers | Custom FPGA solvers | Xilinx |
| **Prix** | $$$ | $$$$ | $$$ | $$$$ |
| **Force** | One-click Simulink | Haute fidélité power | Ultra-haute fidélité | Écosystème mature |
| **Communauté académique** | Moyenne | Forte (power) | Forte (power) | Forte (auto) |

### Pourquoi Speedgoat pour ton cas ?

| Avantage | Explication |
|----------|-------------|
| **Intégration Simulink native** | Si Sup'Com a MATLAB/Simulink, workflow simple |
| **Workflow RL → Deployment** | Supporté officiellement par MathWorks |
| **Documentation abondante** | Beaucoup de ressources MathWorks |
| **Exemple Microgrid** | Déjà disponible comme reference example |

| Inconvénient | Mitigation |
|--------------|------------|
| **Dépendance MATLAB** | Vérifier licences Sup'Com |
| **Moins spécialisé power** | Typhoon serait plus adapté pour pure power electronics |
| **Prix** | Déjà acheté par Sup'Com |

**Sources** :
- [EE Power: HIL Tools Comparison](https://eepower.com/technical-articles/hardware-in-the-loop-simulation-tools-and-implementation-part-2/)
- [MDPI: HIL Historical Overview](https://www.mdpi.com/2079-9292/11/15/2462)

---

## 7. Limitations et Contraintes

### Limitations Techniques

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| **Pas de Python natif** | Ne peut pas exécuter PyTorch directement | Conversion MATLAB ou Host-based |
| **Dépendance MATLAB** | Licences coûteuses nécessaires | Vérifier avec Sup'Com |
| **Time Step CPU** | Limité à ~100-250 µs sans FPGA | Suffisant pour EMS |
| **FPGA Complexe** | Courbe d'apprentissage HDL Coder | Pas nécessaire pour EMS |
| **Pas de training sur device** | Seulement inference | Training reste sur PC |

### Contraintes pour MH-U-CBF

| Aspect MH-U-CBF | Contrainte Speedgoat | Solution |
|-----------------|---------------------|----------|
| **Neural Network (RL)** | Doit être exportable en C | Utiliser réseaux simples |
| **Optimization (CBF)** | Doit être temps réel | Simplifier ou pré-calculer |
| **Uncertainty Estimation** | Calcul potentiellement lourd | Optimiser ou approximer |
| **Multi-Horizon** | Multiple predictions | Paralléliser sur multi-core |

### Courbe d'Apprentissage

| Compétence | Temps Estimé | Ressources |
|------------|--------------|------------|
| Simulink basics | 1-2 semaines | MathWorks tutorials |
| Simulink Real-Time | 1 semaine | Speedgoat docs |
| Simscape Electrical | 2-3 semaines | MathWorks courses |
| HDL Coder (FPGA) | 1-2 mois | Si nécessaire |

---

## 8. Ressources d'Apprentissage

### Ressources Officielles Speedgoat

| Ressource | Lien | Description |
|-----------|------|-------------|
| **Getting Started** | [Speedgoat Demo Kit](https://www.speedgoat.com/products-services/accessories/development-kits/getting-started-demo) | Kit de démarrage |
| **Webinar Microgrids** | [HIL for Microgrids](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids) | Webinar dédié microgrids |
| **Reference Example** | [Microgrid EMS HIL](https://www.speedgoat.com/knowledge-center/reference-examples/reference-example-hardware-in-the-loop-testing-of-microgrid-energy-management-systems) | Exemple complet |
| **Workflow Guide** | [Simulink Real-Time Workflow](https://www.speedgoat.com/solutions/simulink-real-time-workflow) | Guide du workflow |

### Ressources MathWorks

| Ressource | Lien | Description |
|-----------|------|-------------|
| **Simulink Real-Time Doc** | [Documentation](https://www.mathworks.com/help/slrealtime/) | Documentation complète |
| **Training Course** | [Real-Time Testing Training](https://www.mathworks.com/learn/training/real-time-testing-with-simulink-real-time-and-speedgoat-hardware.html) | Formation officielle |
| **RL Deployment Video** | [RL Agent on Speedgoat](https://www.mathworks.com/videos/reinforcement-learning-agent-deployment-real-time-testing-on-a-speedgoat-machine-1638925352260.html) | Déploiement RL |
| **Microgrid Example** | [Microgrid Development](https://www.mathworks.com/videos/microgrid-system-development-and-analysis-part-2-from-desktop-to-real-time-testing-with-ems-hardware-1522847245782.html) | Vidéo développement |

### Tutoriels Tiers

| Ressource | Lien | Description |
|-----------|------|-------------|
| **ControlPaths Blog** | [Getting Started with Speedgoat](https://www.controlpaths.com/2023/01/16/getting-started-with-speedgoat/) | Tutorial pratique |

### Formations Recommandées (MathWorks)

1. **Simulink Fundamentals** - Si pas déjà maîtrisé
2. **Simscape Electrical** - Pour modéliser le microgrid
3. **Simulink Real-Time** - Core course pour Speedgoat
4. **Deep Learning Onramp** - Pour déployer les réseaux

---

## Annexes

### A. Workflow Typique Desktop → HIL

```
Phase 1: Desktop Simulation
────────────────────────────
• Modèle Simulink du microgrid
• Contrôleur dans Simulink
• Simulation desktop (accélérée)
• Validation fonctionnelle

Phase 2: Model Preparation
────────────────────────────
• Vérifier compatibilité code generation
• Remplacer blocs non-supportés
• Configurer solver fixe (fixed-step)
• Ajouter I/O blocks

Phase 3: Code Generation
────────────────────────────
• Build pour Simulink Real-Time
• Vérifier warnings
• Corriger erreurs

Phase 4: HIL Testing
────────────────────────────
• Connecter Speedgoat
• Déployer modèle
• Exécuter en temps réel
• Collecter données
• Valider performance
```

### B. Checklist Compatibilité Code Generation

- [ ] Solver fixed-step
- [ ] Pas de blocs interpreted MATLAB
- [ ] S-Functions compilables
- [ ] Pas de toolboxes non-supportées
- [ ] Types de données supportés (double, single, int)

### C. Glossaire

| Terme | Définition |
|-------|------------|
| **HIL** | Hardware-in-the-Loop - Plant simulé, contrôleur réel |
| **RCP** | Rapid Control Prototyping - Contrôleur sur target, plant réel |
| **PHIL** | Power HIL - HIL avec interface puissance électrique |
| **EMS** | Energy Management System |
| **DUT** | Device Under Test |
| **FPGA** | Field-Programmable Gate Array |

---

*Document créé le 13 Janvier 2026*
*Sources : Speedgoat.com, MathWorks.com, IEEE, arXiv*
