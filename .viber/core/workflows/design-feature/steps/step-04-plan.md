# Step 4: Créer le plan d'implémentation

## OBJECTIF

Créer un plan détaillé d'implémentation basé sur les specs.

## SEQUENCE

### 1. Analyser les fichiers à modifier

Basé sur les notes techniques de l'issue:
- Lire les fichiers concernés
- Identifier les points d'insertion
- Comprendre les patterns existants

### 2. Identifier les features impactées

Consulter l'index des features:
```
Read {project-root}/Features/features.md
```

Pour chaque feature documentée:
- Est-ce que cette implémentation va la modifier?
- Si oui, noter dans le plan: "Feature impactée: {feature}.md"

Si AUCUNE feature existante n'est impactée:
- Noter: "Nouvelle feature à documenter: {nom}"
- Le Coder créera la documentation après l'implémentation

**IMPORTANT**: L'Architect identifie les impacts, mais c'est le CODER
qui mettra à jour/créera la documentation dans Features/ après avoir
implémenté, car la doc doit refléter ce qui a été VRAIMENT codé.

### 3. Décomposer en tâches

Pour chaque critère d'acceptation:
- Quels fichiers modifier
- Quelles fonctions ajouter/modifier
- Quels tests écrire

### 4. Créer le plan

Utiliser TodoWrite pour tracker:
- Une tâche par modification logique
- Ordre d'exécution (dépendances)
- Tests associés
- Features impactées ou à créer

### 5. Valider avec l'utilisateur

AskUserQuestion:
- Montrer le plan
- Confirmer ou ajuster
- Prioriser si nécessaire

## TRANSITION

Après plan validé -> Charger `step-05-implement.md`

## SUCCESS METRICS

- [ ] Fichiers à modifier identifiés
- [ ] Features impactées ou à créer identifiées
- [ ] Plan décomposé en tâches
- [ ] Plan validé par l'utilisateur
