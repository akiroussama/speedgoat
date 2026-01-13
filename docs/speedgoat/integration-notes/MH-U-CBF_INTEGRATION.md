# Intégration MH-U-CBF avec Speedgoat

> Plan détaillé pour migrer MH-U-CBF de Python/SIL vers Speedgoat/HIL
>
> Date : 13 Janvier 2026

---

## Table des Matières

1. [État Actuel](#1-état-actuel)
2. [Architectures Possibles](#2-architectures-possibles)
3. [Migration SIL → HIL](#3-migration-sil--hil)
4. [Challenges et Solutions](#4-challenges-et-solutions)
5. [Étapes Concrètes](#5-étapes-concrètes)
6. [Timeline et Risques](#6-timeline-et-risques)

---

## 1. État Actuel

### MH-U-CBF - Composants Python

```
MH-U-CBF (Python/PyTorch)
├── RL Agent (Policy Network)
│   └── Neural Network (PyTorch)
│       └── Forward pass → Action nominale
│
├── MH-U-CBF Safety Filter
│   ├── Multi-Horizon Predictions
│   │   └── Prédictions à T+1, T+5, T+10...
│   ├── Uncertainty Estimation
│   │   └── Ensemble ou MC Dropout
│   └── CBF Optimization (QP Solver)
│       └── cvxpy ou scipy.optimize
│
└── Microgrid Environment
    └── Simulation Python du plant
```

### Stack Technique Actuel

| Composant | Technologie | Portabilité Speedgoat |
|-----------|-------------|----------------------|
| RL Policy | PyTorch | Difficile (conversion nécessaire) |
| CBF Filter | cvxpy/scipy | Moyen (MATLAB Optimization TB) |
| Uncertainty | Ensemble/Dropout | Difficile (conversion nécessaire) |
| Plant Model | Python custom | Doit être refait en Simulink |

---

## 2. Architectures Possibles

### Architecture A : Host-Based (Recommandée pour POC)

**Principe** : Python reste sur le PC Host, Speedgoat simule le plant.

```
┌─────────────────────────────────────────────────────────────────┐
│                 ARCHITECTURE A: HOST-BASED                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   HOST PC (Python)                    SPEEDGOAT                  │
│   ────────────────                    ─────────                  │
│                                                                  │
│   ┌───────────────┐                  ┌───────────────┐          │
│   │  RL Agent     │    UDP/TCP       │  Microgrid    │          │
│   │  (PyTorch)    │◀────────────────▶│  Plant Model  │          │
│   └───────┬───────┘    ~1-10ms       │  (Simscape)   │          │
│           │                          └───────────────┘          │
│           ▼                                                      │
│   ┌───────────────┐                                             │
│   │  MH-U-CBF     │    Loop:                                    │
│   │  Filter       │    1. Receive state from Speedgoat          │
│   │  (Python)     │    2. RL proposes action                    │
│   └───────────────┘    3. CBF filters action                    │
│                        4. Send safe action to Speedgoat         │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Avantages** :
- Code Python inchangé
- Développement rapide
- Validation du plant model d'abord

**Inconvénients** :
- Latence réseau (1-10 ms)
- Pas de garanties temps réel pour CBF
- Moins "impressionnant" pour publication

**Quand utiliser** : POC initial, validation concept

---

### Architecture B : Hybrid (Recommandée pour Publication)

**Principe** : CBF sur Speedgoat, RL training sur Host.

```
┌─────────────────────────────────────────────────────────────────┐
│                 ARCHITECTURE B: HYBRID                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│   HOST PC                              SPEEDGOAT                 │
│   ────────                             ─────────                 │
│                                                                  │
│   ┌───────────────┐                   ┌───────────────┐         │
│   │  RL Training  │    Export         │  Microgrid    │         │
│   │  (PyTorch)    │───────────────────│  Plant Model  │         │
│   └───────────────┘    Weights        │  (Simscape)   │         │
│           │                           └───────┬───────┘         │
│           │                                   │                  │
│           ▼                                   ▼                  │
│   ┌───────────────┐                   ┌───────────────┐         │
│   │  Policy       │    ONNX/MAT       │  RL Policy    │         │
│   │  Export       │──────────────────▶│  (Simulink)   │         │
│   └───────────────┘                   └───────┬───────┘         │
│                                               │                  │
│                                               ▼                  │
│                                       ┌───────────────┐         │
│                                       │  MH-U-CBF     │         │
│                                       │  Filter       │         │
│                                       │  (MATLAB Fn)  │         │
│                                       └───────────────┘         │
│                                                                  │
│   Tout tourne en temps réel sur Speedgoat                       │
│   Latence garantie, déterministe                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Avantages** :
- Garanties temps réel complètes
- Plus impressionnant pour publication
- Validation complète du système

**Inconvénients** :
- Conversion Python → MATLAB nécessaire
- Plus de travail de développement
- Debugging plus complexe

**Quand utiliser** : Version finale, publication

---

### Architecture C : Full Real-Time (Avancée)

**Principe** : Tout sur Speedgoat, incluant FPGA pour contrôle bas niveau.

```
┌─────────────────────────────────────────────────────────────────┐
│                 ARCHITECTURE C: FULL REAL-TIME                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│                          SPEEDGOAT                               │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │                                                          │   │
│   │    CPU (Multi-core)                    FPGA              │   │
│   │    ────────────────                    ────              │   │
│   │                                                          │   │
│   │    ┌──────────────┐               ┌──────────────┐      │   │
│   │    │  EMS Level   │               │  Inverter    │      │   │
│   │    │  ───────────  │               │  Control     │      │   │
│   │    │  RL Policy   │               │  PWM Gen     │      │   │
│   │    │  MH-U-CBF    │───────────────│  Protection  │      │   │
│   │    │  Optimization│   Commands    │  Fast I/O    │      │   │
│   │    │              │               │              │      │   │
│   │    │  ~1-10 ms    │               │  ~1-50 µs    │      │   │
│   │    └──────────────┘               └──────────────┘      │   │
│   │           │                              │               │   │
│   │           └──────────┬───────────────────┘               │   │
│   │                      │                                   │   │
│   │                      ▼                                   │   │
│   │            ┌──────────────────┐                         │   │
│   │            │  Simscape Plant  │                         │   │
│   │            │  (Microgrid)     │                         │   │
│   │            └──────────────────┘                         │   │
│   │                                                          │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Pour ton cas** : Probablement pas nécessaire. L'EMS fonctionne à 1-10 ms, pas besoin de FPGA.

---

## 3. Migration SIL → HIL

### Étape 1 : Modèle Simulink du Microgrid

Recréer le plant model en Simscape Electrical :

```
Microgrid Model (Simscape)
├── PV Array
│   └── Solar cell + MPPT inverter
├── Battery Energy Storage
│   └── Battery model + Bidirectional inverter
├── Loads
│   └── Resistive + Inductive loads
├── Grid Connection
│   └── Grid model + PCC
└── Measurements
    └── Voltages, Currents, Powers, SoC
```

**Ressources** :
- Simscape Electrical examples
- MathWorks Microgrid examples
- Speedgoat Microgrid reference

### Étape 2 : Export RL Policy

**Option 2A : ONNX Export (Recommandé)**

```python
# Python - Export PyTorch to ONNX
import torch
import torch.onnx

# Ton modèle entraîné
model = trained_policy_network

# Dummy input
dummy_input = torch.randn(1, state_dim)

# Export
torch.onnx.export(
    model,
    dummy_input,
    "policy.onnx",
    export_params=True,
    opset_version=11,
    input_names=['state'],
    output_names=['action']
)
```

```matlab
% MATLAB - Import ONNX
net = importONNXNetwork('policy.onnx', 'OutputLayerType', 'regression');

% Test
state = rand(1, state_dim);
action = predict(net, state);
```

**Option 2B : Recréer en MATLAB**

Si ONNX ne fonctionne pas, recréer le réseau :

```matlab
% MATLAB - Recréer le réseau
layers = [
    featureInputLayer(state_dim)
    fullyConnectedLayer(256)
    reluLayer
    fullyConnectedLayer(256)
    reluLayer
    fullyConnectedLayer(action_dim)
];

net = dlnetwork(layers);
% Charger les poids depuis Python (exportés en .mat)
```

### Étape 3 : Conversion CBF Filter

Le CBF est plus complexe car il inclut :
1. Prédictions multi-horizon
2. Estimation d'incertitude
3. Optimisation QP

**CBF simplifié pour temps réel** :

```matlab
function u_safe = mh_u_cbf_filter(state, u_nominal, params)
    % Multi-Horizon predictions (simplified)
    predictions = predict_horizons(state, u_nominal, params.horizons);

    % Uncertainty bounds (pre-computed or simplified)
    uncertainty = estimate_uncertainty(state, params.uncertainty_model);

    % CBF constraint check
    h_values = compute_barrier_functions(predictions, uncertainty);

    % QP solve (simplified, or use pre-computed safe set)
    if any(h_values < params.safety_margin)
        % Solve QP for safe action
        u_safe = solve_cbf_qp(state, u_nominal, h_values, params);
    else
        u_safe = u_nominal;
    end
end
```

**Optimisations pour temps réel** :
- Pré-calculer certaines matrices
- Utiliser solveurs QP optimisés (quadprog avec warmstart)
- Réduire nombre d'horizons si nécessaire
- Simplifier estimation incertitude

### Étape 4 : Assemblage Simulink

```
┌─────────────────────────────────────────────────────────────────┐
│                    SIMULINK MODEL                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    │
│    │  State  │───▶│   RL    │───▶│ MH-U-CBF│───▶│ Plant   │    │
│    │ Extract │    │ Policy  │    │ Filter  │    │(Simscape)│   │
│    └─────────┘    └─────────┘    └─────────┘    └────┬────┘    │
│         ▲                                            │          │
│         └────────────────────────────────────────────┘          │
│                         Feedback Loop                           │
│                                                                  │
│    Blocs :                                                      │
│    • State Extract : MATLAB Function                            │
│    • RL Policy : Deep Learning Predict block                    │
│    • MH-U-CBF : MATLAB Function (code generation enabled)       │
│    • Plant : Simscape Electrical subsystem                      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Challenges et Solutions

### Challenge 1 : PyTorch → MATLAB Neural Network

| Problème | Solution |
|----------|----------|
| Différences d'API | Utiliser ONNX comme intermédiaire |
| Layers non supportés | Simplifier architecture ou coder custom |
| Précision numérique | Valider outputs sur mêmes inputs |

### Challenge 2 : QP Solver Temps Réel

| Problème | Solution |
|----------|----------|
| cvxpy non disponible | Utiliser quadprog MATLAB |
| Temps de solve trop long | Warmstart, simplifier contraintes |
| Garanties temps réel | Limiter nombre d'itérations, fallback |

**Code exemple QP :**

```matlab
function u_safe = solve_cbf_qp_realtime(u_nom, A, b, lb, ub)
    % QP: min ||u - u_nom||^2 s.t. A*u <= b, lb <= u <= ub
    H = 2*eye(length(u_nom));
    f = -2*u_nom;

    options = optimoptions('quadprog', ...
        'Algorithm', 'interior-point-convex', ...
        'MaxIterations', 50, ...  % Limité pour temps réel
        'Display', 'off');

    u_safe = quadprog(H, f, A, b, [], [], lb, ub, u_nom, options);

    % Fallback si échec
    if isempty(u_safe)
        u_safe = project_to_safe_set(u_nom, lb, ub);
    end
end
```

### Challenge 3 : Uncertainty Estimation en Temps Réel

| Approche Python | Alternative MATLAB/RT |
|-----------------|----------------------|
| Ensemble (N forwards) | Réduire N, ou approximation |
| MC Dropout | Pré-calculer variance offline |
| GP | Sparse GP ou approximation |

**Solution pragmatique** :
- Pré-calculer uncertainty bounds offline
- Utiliser lookup tables
- Simplifier le modèle d'incertitude pour RT

### Challenge 4 : Multi-Horizon Predictions

| Problème | Solution |
|----------|----------|
| N predictions = N forwards | Paralléliser (multi-core Speedgoat) |
| Mémoire | Limiter nombre d'horizons |
| Temps de calcul | Réduire horizons ou approximer |

---

## 5. Étapes Concrètes

### Phase 1 : Foundation (Semaines 1-2)

- [ ] **1.1** Identifier configuration exacte Speedgoat Sup'Com
- [ ] **1.2** Vérifier licences MATLAB disponibles
- [ ] **1.3** Installer Simulink Real-Time
- [ ] **1.4** Exécuter exemple "Hello World" sur Speedgoat
- [ ] **1.5** Comprendre workflow build/deploy

### Phase 2 : Plant Model (Semaines 3-4)

- [ ] **2.1** Créer modèle Simscape du microgrid
  - [ ] PV array
  - [ ] Battery + inverter
  - [ ] Loads
  - [ ] Grid connection
- [ ] **2.2** Valider modèle desktop vs Python original
- [ ] **2.3** Configurer pour code generation
- [ ] **2.4** Déployer plant model sur Speedgoat

### Phase 3 : Host-Based Integration (Semaines 5-6)

- [ ] **3.1** Créer interface UDP Python ↔ Speedgoat
- [ ] **3.2** Tester communication basic
- [ ] **3.3** Intégrer RL agent Python avec plant Speedgoat
- [ ] **3.4** Valider fonctionnement global
- [ ] **3.5** Mesurer latences

### Phase 4 : Policy Conversion (Semaines 7-8)

- [ ] **4.1** Exporter policy PyTorch vers ONNX
- [ ] **4.2** Importer dans MATLAB
- [ ] **4.3** Valider outputs identiques
- [ ] **4.4** Intégrer dans Simulink
- [ ] **4.5** Tester sur Speedgoat

### Phase 5 : CBF Conversion (Semaines 9-10)

- [ ] **5.1** Implémenter CBF simplifié en MATLAB
- [ ] **5.2** Valider vs Python sur cas tests
- [ ] **5.3** Optimiser pour temps réel
- [ ] **5.4** Intégrer dans Simulink
- [ ] **5.5** Tester sur Speedgoat

### Phase 6 : Full Integration (Semaines 11-12)

- [ ] **6.1** Assembler système complet
- [ ] **6.2** Valider garanties CBF en RT
- [ ] **6.3** Mesurer métriques (CSR, latence, etc.)
- [ ] **6.4** Comparer avec SIL results
- [ ] **6.5** Documenter pour publication

---

## 6. Timeline et Risques

### Timeline Réaliste

```
Mois 1          Mois 2          Mois 3          Mois 4
────────────────────────────────────────────────────────
Foundation      Plant Model     Policy Conv.    Full System
& Hello World   & Host-Based    & CBF Conv.     & Validation
                                                & Paper Writing
```

### Risques et Mitigations

| Risque | Probabilité | Impact | Mitigation |
|--------|-------------|--------|------------|
| Speedgoat non accessible | Moyen | Haut | Planifier sessions, accès distant |
| ONNX import échoue | Moyen | Moyen | Backup: recréer en MATLAB |
| QP trop lent en RT | Moyen | Moyen | Simplifier, pré-calculer |
| Licences manquantes | Faible | Haut | Vérifier avec Sup'Com tôt |
| Plant model diverge | Faible | Moyen | Validation incrémentale |

### Critères de Succès POC

| Métrique | Cible | Mesure |
|----------|-------|--------|
| Système fonctionne en RT | Oui | Build + Run sans erreur |
| Latence boucle | < 10 ms | Profiling Simulink |
| CSR maintenu | ≥ 99% | Même métrique que SIL |
| Comparaison SIL/HIL | < 5% diff | Comparer trajectoires |

---

## Annexe : Questions Ouvertes

1. Quelle architecture RL (combien de couches, quels activations) ?
2. Quel solveur QP est utilisé actuellement ?
3. Combien d'horizons dans multi-horizon ?
4. Comment est calculée l'incertitude exactement ?
5. Quelle est la fréquence de contrôle actuelle ?

---

*Document créé le 13 Janvier 2026*
