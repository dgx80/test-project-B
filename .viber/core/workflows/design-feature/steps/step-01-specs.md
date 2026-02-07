# Step 1: Définir les specs

## OBJECTIF

Comprendre et définir les spécifications de la feature à créer.

## SEQUENCE

### 1. Collecter la description

AskUserQuestion ou écouter description vocale:
- Qu'est-ce que la feature doit faire?
- Quel problème elle résout?
- Quels sont les cas d'usage principaux?

### 2. Analyser le contexte

Consulter les features existantes:
```
Read {project-root}/Features/features.md
```

Comprendre:
- Comment la nouvelle feature s'intègre
- Quels composants existants utiliser
- Quelles dépendances

### 3. Définir les critères d'acceptation

Pour chaque cas d'usage:
- Comportement attendu
- Inputs/outputs
- Edge cases

### 4. Structurer les specs

Préparer le body de l'issue:
- **Contexte**: Pourquoi cette feature
- **Description**: Ce qu'elle fait
- **Critères d'acceptation**: Liste checkbox
- **Notes techniques**: Composants concernés

## TRANSITION

Après specs définies -> Charger `step-02-issue.md`

## SUCCESS METRICS

- [ ] Description claire
- [ ] Critères d'acceptation définis
- [ ] Contexte technique identifié
