# Roadmap — Coach Pédagogique

> Point d'entrée unique pour le développement de la skill

---

## État actuel

**Version** : v0.1-alpha
**Statut** : MVP fonctionnel, non testé en conditions réelles

### Ce qui est implémenté

- Skill `coach-pedagogique` avec structure progressive disclosure
- 4 niveaux de guidage (support maximal → autonomie)
- Évaluation initiale hybride (déclaratif + Feynman)
- Gestion multi-profils avec transfert de compétences
- Archivage automatique pour contrôle du contexte
- Commandes utilisateur (`/aide+`, `/niveau`, `/valide`, etc.)
- Templates `PROGRESS.md` et `PROGRESS-archive.md`

### Ce qui manque pour tester

- Aucun profil techno (guidelines génériques uniquement)

---

## Phase 1.5 : Profils de test

**Objectif** : Créer 2-3 profils minimaux pour valider la skill en conditions réelles.

### Tâches

- [ ] Choisir les technos cibles (suggestion : Python, SQL/DBT, une techno frontend)
- [ ] Créer les profils dans `.claude/profiles/` (format minimal)
- [ ] Tester sur un projet réel ou greenfield
- [ ] Documenter les observations vs `_questions-ouvertes-mvp.md`

### Format profil minimal

```markdown
---
name: python
type: language
---

# Python

## Conventions
- snake_case pour fonctions et variables
- PascalCase pour classes
- Type hints recommandés

## Outils
- pytest pour les tests
- ruff ou black pour le formatting

## Anti-patterns
- Éviter les imports wildcards (from x import *)
- Éviter les mutable default arguments
```

### Critères de validation

| Question | Comment valider |
|----------|-----------------|
| Claude respecte-t-il "jamais de code" ? | 5+ demandes d'implémentation |
| Les niveaux sont-ils différenciés ? | Comparer niveau 1 vs niveau 3 |
| Les commandes fonctionnent-elles ? | Tester `/aide+`, `/niveau`, `/valide` |
| La persistance marche-t-elle ? | Fermer/rouvrir session |
| Le profil est-il appliqué ? | Vérifier les conventions suggérées |

---

## Phase 2 : Système de profils complet

**Prérequis** : Phase 1.5 validée

### 2a — Infrastructure

- [ ] Créer structure `.claude/profiles/{languages,frameworks,tools}/`
- [ ] Implémenter commandes `/profil add|remove|list|reset`
- [ ] Détection automatique basique (package.json, requirements.txt, go.mod)

### 2b — Profils de base

- [ ] Langages : TypeScript, Python, Go
- [ ] Frameworks : React, FastAPI
- [ ] Outils : Docker, PostgreSQL

### 2c — Raffinement

- [ ] Détection avancée (analyse des dépendances)
- [ ] Contexte dynamique selon fichier en cours
- [ ] Gestion des conflits entre profils

---

## Phase 3 : Fonctionnalités avancées

- [ ] Mode greenfield vs projet existant (détection automatique)
- [ ] Commande `/progress --stats` (synthèse analytique)
- [ ] Profils partagés user vs projet
- [ ] Import de profils communautaires

---

## Décisions actées

| Sujet | Décision | Justification |
|-------|----------|---------------|
| Format table concepts | Table complète + archivage | Richesse info > compacité |
| Archivage | Niveau 4 + stable 5 sessions | Contrôle contexte ~800 tokens |
| Multi-profils | Concepts qualifiés par profil + transfert | Précision sans rigidité |
| Structure profils | Composables + détection auto | Flexibilité + zero config |

---

## Questions ouvertes

Voir `.notes/_questions-ouvertes-mvp.md` pour la liste détaillée.

**Prioritaires pour phase 1.5** :
- Claude charge-t-il les fichiers reference à bon escient ?
- Le test Feynman est-il pertinent ou lourd ?
- Les transitions de niveau sont-elles détectées ?

---

*Dernière mise à jour : v0.1-alpha*
