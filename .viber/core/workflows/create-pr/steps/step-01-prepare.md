# Step 1: Préparer la PR

## OBJECTIF

Collecter les informations et préparer le contenu de la PR.

## SEQUENCE

### 1. Identifier la branche et l'issue

```bash
git branch --show-current
```

Extraire le numéro d'issue du nom de branche si format `feature/{issue}-{slug}`.

### 2. Analyser les commits

```bash
git log main..HEAD --oneline
```

Comprendre ce qui a été fait pour rédiger le résumé.

### 3. Vérifier l'issue liée (si applicable)

```bash
gh issue view {issue_number}
```

Récupérer:
- Titre de l'issue
- Critères d'acceptation
- Contexte

### 4. Générer le titre de la PR

Format recommandé:
- `feat: {description}` pour nouvelle feature
- `fix: {description}` pour bug fix
- Lier l'issue: `feat: add voice commands (#42)`

### 5. Préparer le body

Structure:
```markdown
## Summary
- Point 1
- Point 2

## Changes
- File 1: description
- File 2: description

## Test plan
- [ ] Test 1
- [ ] Test 2

Closes #{issue_number}
```

## TRANSITION

Après préparation -> Charger `step-02-create.md`

## SUCCESS METRICS

- [ ] Branche identifiée
- [ ] Commits analysés
- [ ] Titre et body préparés
