# ROADMAP - Plan de Travail

> Plan de recherche pour l'intégration MH-U-CBF + Speedgoat

## Vue d'Ensemble

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5
État art   Speedgoat  Gap       Plan      POC
           Learning   Analysis  Intégration
```

---

## Phase 1 : État de l'Art

**Objectif** : Comprendre ce qui existe et ce qui manque en 2026

### Tâches

- [ ] **1.1** Lire les 5 papers clés Digital Twins identifiés
  - [ ] [DT1] Al-Shetwi, IET Smart Grid 2025
  - [ ] [DT2] MDPI Applied Sciences 2024
  - [ ] [DT3] MDPI Energies 2023 (Microgrids)
  - [ ] [DT4] IEEE Conference 2025 (Hybrid Microgrids)
  - [ ] [DT5] Energy Informatics 2024 (Systematic Review)

- [ ] **1.2** Lire les 5 papers clés HIL identifiés
  - [ ] [HIL1] Electric Power Systems Research 2024
  - [ ] [HIL2] ResearchGate 2025 (AI Grid Control)
  - [ ] [HIL3] Springer 2024 (Advanced HIL)
  - [ ] [HIL4] MDPI Energies 2024 (CHIL Platform)
  - [ ] [HIL5] Springer 2025 (Distribution System)

- [ ] **1.3** Rechercher papers spécifiques
  - [ ] RL + Microgrid 2024-2026
  - [ ] CBF + Power Systems
  - [ ] Safe RL + Energy
  - [ ] Speedgoat + Energy applications

- [ ] **1.4** Créer tableau comparatif des approches
- [ ] **1.5** Documenter les gaps confirmés

### Livrables
- `research/papers/` : Notes de lecture pour chaque paper
- `research/comparisons/approaches.md` : Tableau comparatif
- `docs/gap-analysis/confirmed-gaps.md` : Gaps confirmés

---

## Phase 2 : Apprentissage Speedgoat

**Objectif** : Maîtriser la plateforme Speedgoat pour microgrids

### Tâches

- [ ] **2.1** Identifier le modèle Speedgoat de Sup'Com
  - [ ] Modèle exact
  - [ ] Modules I/O disponibles
  - [ ] Version Simulink Real-Time

- [ ] **2.2** Regarder ressources Speedgoat
  - [ ] [Webinar HIL Microgrids](https://www.speedgoat.com/knowledge-center/webinars/hardware-in-the-loop-testing-for-microgrids)
  - [ ] Documentation Power Systems
  - [ ] Exemples Simulink disponibles

- [ ] **2.3** Premiers tests
  - [ ] Hello World sur Speedgoat
  - [ ] Exemple simple de contrôleur
  - [ ] Test de latence/performance

- [ ] **2.4** Documenter l'apprentissage
  - [ ] Tutoriels personnalisés
  - [ ] Notes d'installation
  - [ ] Problèmes rencontrés et solutions

### Livrables
- `docs/speedgoat/capabilities/supcom-setup.md` : Configuration Sup'Com
- `docs/speedgoat/tutorials/getting-started.md` : Guide de démarrage
- `poc/matlab-simulink/hello-world/` : Premier exemple fonctionnel

---

## Phase 3 : Gap Analysis

**Objectif** : Confirmer les opportunités de recherche

### Tâches

- [ ] **3.1** Synthétiser les gaps de Phase 1
- [ ] **3.2** Valider avec la littérature récente
  - [ ] Recherche ciblée sur chaque gap
  - [ ] Confirmation qu'aucun travail n'existe

- [ ] **3.3** Prioriser les gaps
  - [ ] Impact potentiel
  - [ ] Faisabilité avec Speedgoat
  - [ ] Alignement avec MH-U-CBF

- [ ] **3.4** Définir la contribution principale
  - [ ] Positionnement clair
  - [ ] Différenciation
  - [ ] Venue cible

### Livrables
- `docs/gap-analysis/final-analysis.md` : Analyse finale
- `docs/gap-analysis/contribution-statement.md` : Énoncé de contribution

---

## Phase 4 : Plan d'Intégration MH-U-CBF

**Objectif** : Définir comment intégrer MH-U-CBF avec Speedgoat

### Tâches

- [ ] **4.1** Analyser MH-U-CBF pour temps réel
  - [ ] Complexité computationnelle
  - [ ] Dépendances
  - [ ] Contraintes temps réel

- [ ] **4.2** Définir l'architecture
  - [ ] Où tourne MH-U-CBF ? (Speedgoat vs PC host)
  - [ ] Interface avec Simulink
  - [ ] Modèle de microgrid

- [ ] **4.3** Identifier les adaptations nécessaires
  - [ ] Modifications de code
  - [ ] Optimisations
  - [ ] Simplifications

- [ ] **4.4** Planifier le POC
  - [ ] Scope minimal
  - [ ] Métriques de succès
  - [ ] Risques et mitigations

### Livrables
- `planning/integration-plan.md` : Plan d'intégration détaillé
- `planning/poc-specification.md` : Spécification du POC

---

## Phase 5 : POC (Proof of Concept)

**Objectif** : Démontrer la faisabilité de MH-U-CBF sur Speedgoat

### Tâches

- [ ] **5.1** Implémenter le modèle de microgrid
  - [ ] Modèle Simulink simple
  - [ ] Validation du modèle
  - [ ] Test sur Speedgoat

- [ ] **5.2** Intégrer MH-U-CBF
  - [ ] Portage vers Simulink/C
  - [ ] Interface avec le modèle
  - [ ] Tests unitaires

- [ ] **5.3** Valider en temps réel
  - [ ] Tests de performance
  - [ ] Validation des garanties CBF
  - [ ] Comparaison avec simulation pure

- [ ] **5.4** Documenter les résultats
  - [ ] Métriques obtenues
  - [ ] Limitations observées
  - [ ] Prochaines étapes

### Livrables
- `poc/matlab-simulink/microgrid-model/` : Modèle de microgrid
- `poc/matlab-simulink/mh-u-cbf-integration/` : Intégration MH-U-CBF
- `research/summaries/poc-results.md` : Résultats du POC

---

## Jalons

| Jalon | Description | Critère de succès |
|-------|-------------|-------------------|
| M1 | État de l'art complet | 10+ papers lus, gaps documentés |
| M2 | Speedgoat fonctionnel | Hello World exécuté |
| M3 | Gap Analysis terminée | Contribution définie |
| M4 | Plan d'intégration | Architecture validée |
| M5 | POC fonctionnel | MH-U-CBF sur Speedgoat |

---

## Risques et Mitigations

| Risque | Impact | Probabilité | Mitigation |
|--------|--------|-------------|------------|
| Speedgoat non compatible | Haut | Faible | Vérifier specs tôt |
| MH-U-CBF trop lent | Moyen | Moyen | Simplifier/optimiser |
| Gap déjà comblé | Haut | Faible | Veille continue |
| Accès Speedgoat limité | Moyen | Moyen | Planifier sessions |

---

## Notes

- **Priorité** : Avancer rapidement sur Phase 1 et 2 en parallèle
- **Focus** : SHOW > TELL - privilégier les résultats concrets
- **Communication** : Mettre à jour Prof. Barrak régulièrement
- **Flexibilité** : Ajuster le plan selon les découvertes

---

*Plan créé le 13 Janvier 2026*
*À mettre à jour après chaque avancée significative*
