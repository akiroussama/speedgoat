# Roadmap d'Apprentissage Speedgoat

> Plan structuré pour maîtriser Speedgoat et l'intégration MH-U-CBF
>
> Date : 13 Janvier 2026

---

## Vue d'Ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                    LEARNING PATH                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Level 1          Level 2          Level 3          Level 4    │
│   ────────         ────────         ────────         ────────   │
│                                                                  │
│   MATLAB/          Simulink         Speedgoat        MH-U-CBF   │
│   Simulink         Real-Time        Practice         Integration│
│   Basics           + Simscape                                    │
│                                                                  │
│   [Si pas          [Core            [Hands-on        [Ton       │
│    maîtrisé]        learning]        practice]        projet]   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Level 1 : Fondamentaux MATLAB/Simulink

> **Skip si** : Tu maîtrises déjà Simulink

### Compétences Requises

- [ ] Créer un modèle Simulink basique
- [ ] Configurer solver (fixed-step vs variable)
- [ ] Utiliser des blocs MATLAB Function
- [ ] Créer des subsystems
- [ ] Comprendre le data flow
- [ ] Debugger un modèle

### Ressources

| Ressource | Type | Durée | Lien |
|-----------|------|-------|------|
| **Simulink Onramp** | Course interactive | 3h | [MathWorks](https://www.mathworks.com/learn/tutorials/simulink-onramp.html) |
| **Stateflow Onramp** | Course interactive | 2h | [MathWorks](https://www.mathworks.com/learn/tutorials/stateflow-onramp.html) |
| **Simulink Fundamentals** | Course complète | 1-2 jours | [MathWorks Training](https://www.mathworks.com/training-schedule/simulink-fundamentals.html) |

### Exercice Validation

Créer un modèle de pendule simple avec :
- Bloc MATLAB Function pour les équations
- Scope pour visualisation
- Paramètres tunables
- Sous-système pour le contrôleur PID

---

## Level 2 : Simulink Real-Time + Simscape Electrical

### Compétences Requises

**Simulink Real-Time :**
- [ ] Comprendre différence Desktop vs Real-Time
- [ ] Configurer modèle pour code generation
- [ ] Utiliser Simulink Coder
- [ ] Comprendre contraintes temps réel
- [ ] Configurer I/O blocks

**Simscape Electrical :**
- [ ] Modéliser circuits électriques de base
- [ ] Créer modèle de batterie
- [ ] Modéliser inverter simplifié
- [ ] Comprendre les solvers Simscape
- [ ] Interfacer Simscape avec Simulink classique

### Ressources

| Ressource | Type | Durée | Lien |
|-----------|------|-------|------|
| **Simulink Real-Time Training** | Course | 1 jour | [MathWorks](https://www.mathworks.com/learn/training/real-time-testing-with-simulink-real-time-and-speedgoat-hardware.html) |
| **Simscape Onramp** | Interactive | 2h | [MathWorks](https://www.mathworks.com/learn/tutorials/simscape-onramp.html) |
| **Simscape Electrical Examples** | Examples | Variable | [MathWorks Examples](https://www.mathworks.com/help/sps/examples.html) |
| **Microgrid Example** | Video | 30min | [MathWorks Video](https://www.mathworks.com/videos/microgrid-system-development-and-analysis-part-2-from-desktop-to-real-time-testing-with-ems-hardware-1522847245782.html) |

### Exercice Validation

Créer un modèle de batterie + charge :
- Modèle Simscape de la batterie
- Contrôleur de charge/décharge
- Vérifier compatibilité code generation
- Simuler en desktop et analyser

---

## Level 3 : Pratique Speedgoat

### Compétences Requises

- [ ] Connecter à Speedgoat depuis MATLAB
- [ ] Exécuter l'exemple Getting Started
- [ ] Comprendre workflow build/deploy
- [ ] Utiliser Simulink Real-Time Explorer
- [ ] Monitorer une simulation en cours
- [ ] Modifier paramètres en temps réel
- [ ] Récupérer données de simulation
- [ ] Debugger problèmes temps réel

### Ressources

| Ressource | Type | Durée | Lien |
|-----------|------|-------|------|
| **Getting Started Kit** | Hands-on | 2-4h | [Speedgoat](https://www.speedgoat.com/products-services/accessories/development-kits/getting-started-demo) |
| **Configure Model for SLRT** | Tutorial | 1h | [Speedgoat](https://www.speedgoat.com/knowledge-center/how-to-configure-a-model-for-simulink-real-time) |
| **Webinar Real-Time Testing** | Video | 1h | [Speedgoat](https://www.speedgoat.com/learn-support/knowledge-center/real-time-simulation-and-testing-with-simulink-real-time-and-speedgoat-hardware) |
| **Workflow Overview** | Doc | 30min | [Speedgoat](https://www.speedgoat.com/solutions/simulink-real-time-workflow) |

### Exercice Validation

Exécuter sur Speedgoat :
- [ ] Hello World (LED blink ou equivalent)
- [ ] Modèle avec analog I/O
- [ ] Modèle avec logging
- [ ] Modèle avec parameter tuning

---

## Level 4 : Application Microgrids

### Compétences Requises

- [ ] Créer modèle complet de microgrid
- [ ] Intégrer EMS simplifié
- [ ] Tester en HIL
- [ ] Communiquer avec host via UDP/TCP
- [ ] Déployer modèle complexe

### Ressources

| Ressource | Type | Durée | Lien |
|-----------|------|-------|------|
| **Microgrid EMS Reference** | Example complet | Variable | [Speedgoat](https://www.speedgoat.com/knowledge-center/reference-examples/reference-example-hardware-in-the-loop-testing-of-microgrid-energy-management-systems) |
| **Microgrid EMS Demo** | Video + Code | 1h | [Speedgoat](https://www.speedgoat.com/knowledge-center/reference-examples/demo-hardware-in-the-loop-testing-of-microgrid-energy-management-systems) |
| **HIL Microgrids Webinar** | Webinar | 1h | [Speedgoat](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids) |
| **Power Systems Page** | Overview | 30min | [Speedgoat](https://www.speedgoat.com/applications-industries/industries/power-systems) |

### Exercice Validation

Créer et déployer :
- Microgrid avec PV + Batterie + Load
- EMS basique (rule-based)
- Communication host pour monitoring
- Data logging pour analyse

---

## Level 5 : Intégration MH-U-CBF

### Compétences Requises

- [ ] Exporter policy PyTorch → ONNX → MATLAB
- [ ] Implémenter CBF en MATLAB Function
- [ ] Intégrer RL + CBF dans Simulink
- [ ] Valider sur Speedgoat
- [ ] Mesurer métriques temps réel

### Ressources

| Ressource | Type | Lien |
|-----------|------|------|
| **RL Deployment on Speedgoat** | Video | [MathWorks](https://www.mathworks.com/videos/reinforcement-learning-agent-deployment-real-time-testing-on-a-speedgoat-machine-1638925352260.html) |
| **Import ONNX in MATLAB** | Doc | [MathWorks](https://www.mathworks.com/help/deeplearning/ref/importonnxnetwork.html) |
| **Deep Learning Code Generation** | Doc | [MathWorks](https://www.mathworks.com/help/deeplearning/deep-learning-code-generation.html) |

### Étapes

Voir document : `integration-notes/MH-U-CBF_INTEGRATION.md`

---

## Checklist Globale

### Avant de Commencer

- [ ] Accès au Speedgoat de Sup'Com confirmé
- [ ] MATLAB R2023b ou plus récent installé
- [ ] Licences vérifiées :
  - [ ] Simulink
  - [ ] Simulink Real-Time
  - [ ] Simulink Coder
  - [ ] Simscape Electrical
  - [ ] Deep Learning Toolbox
  - [ ] Reinforcement Learning Toolbox
  - [ ] Optimization Toolbox
- [ ] Connexion réseau au Speedgoat testée
- [ ] Documentation Speedgoat accessible

### Jalons

| Jalon | Description | Critère de succès |
|-------|-------------|-------------------|
| **J1** | Simulink basics OK | Modèle desktop fonctionne |
| **J2** | Simscape OK | Modèle électrique fonctionne |
| **J3** | Hello World Speedgoat | Code déployé et exécuté |
| **J4** | Microgrid sur Speedgoat | Plant model tourne en RT |
| **J5** | RL Policy en MATLAB | Inference identique Python |
| **J6** | CBF en MATLAB | Optimisation fonctionne |
| **J7** | Système complet | MH-U-CBF sur Speedgoat |

---

## Tips pour TDAH

### Structure Chaque Session

1. **Timer Pomodoro** : 25 min focus, 5 min pause
2. **Un seul objectif** par session (ex: "Finir Simulink Onramp")
3. **Documenter immédiatement** : Notes dans ce repo
4. **Petites victoires** : Cocher les items complétés

### Éviter les Pièges

| Piège | Alternative |
|-------|-------------|
| "Je vais tout apprendre d'abord" | Apprendre en faisant |
| "Je vais créer le modèle parfait" | Modèle minimal qui marche |
| "Je dois comprendre chaque détail" | Comprendre assez pour avancer |
| "Demain je commence" | Une petite action maintenant |

### Progression Visible

Utiliser le fichier `planning/ROADMAP.md` pour :
- Cocher les tâches complétées
- Voir la progression
- Rester motivé

---

*Document créé le 13 Janvier 2026*
