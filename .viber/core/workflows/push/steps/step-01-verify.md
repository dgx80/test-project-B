# Step 1: Vérifier l'état

## OBJECTIF

Vérifier que le push peut être effectué en toute sécurité.

## SEQUENCE

### 1. Vérifier la branche courante

```bash
git branch --show-current
```

S'assurer qu'on n'est pas sur main/master si ce n'est pas intentionnel.

### 2. Vérifier les commits à pousser

```bash
git log origin/{branch}..HEAD --oneline
```

Afficher les commits qui seront poussés.

### 3. Vérifier s'il y a des changements non commités

```bash
git status
```

Si changements non commités:
- AskUserQuestion: commiter d'abord ou continuer?

### 4. Vérifier si le remote est à jour

```bash
git fetch origin
git status
```

Si la branche locale est derrière le remote:
- Proposer de pull d'abord

## TRANSITION

- Si tout OK -> Charger `step-02-push.md`
- Si besoin de pull -> Proposer de résoudre d'abord

## SUCCESS METRICS

- [ ] Branche identifiée
- [ ] Commits à pousser listés
- [ ] Pas de conflit détecté
