# Step 1: Collecte des informations

## OBJECTIF

Collecter les informations nécessaires pour créer une issue bien formée.

## SEQUENCE

### 1. Demander le type d'issue

AskUserQuestion avec options:
- bug
- feature
- enhancement
- documentation
- question

### 2. Demander le titre

AskUserQuestion ou écouter la description vocale.
Le titre doit être:
- Court et descriptif
- Commencer par un verbe (Fix, Add, Update, Remove)
- Pas de ponctuation finale

### 3. Demander la description

AskUserQuestion ou écouter la description vocale.
La description doit inclure:
- **Pour un bug**: comportement attendu vs actuel, steps to reproduce
- **Pour une feature**: contexte, besoin, critères d'acceptation
- **Pour un enhancement**: état actuel, amélioration proposée

### 4. Suggérer les labels

Basé sur le type et la description:
- Labels de priorité (P0-critical, P1-high, P2-medium, P3-low)
- Labels de type (bug, feature, enhancement, etc.)
- Labels de status (triage)

## TRANSITION

Après collecte complète -> Charger `step-02-create.md`

## SUCCESS METRICS

- [ ] Type d'issue identifié
- [ ] Titre clair et descriptif
- [ ] Description complète
- [ ] Labels suggérés
