# Step 1: Vérifier la protection master

## RÈGLE ABSOLUE

**INTERDICTION de merge/push direct sur master/main.**

Toute modification vers la branche principale DOIT passer par une Pull Request.

## SÉQUENCE

### 1. Vérifier la branche courante

```bash
git branch --show-current
```

### 2. Si sur master/main

**ERREUR IMMÉDIATE:**
```
ÉCHEC: Vous êtes sur la branche master/main.
Les modifications directes sur master sont interdites.

Actions requises:
1. Créer une branche feature: git checkout -b feature/xxx
2. Commiter vos changements sur cette branche
3. Créer une Pull Request
```

Retourner status: `BLOCKED - direct_master_modification`

### 3. Si sur une feature branch

Vérifier qu'il n'y a pas de tentative de push direct vers master:

```bash
git config --get branch.$(git branch --show-current).merge
```

Si le upstream est master/main, avertir:
```
ATTENTION: Cette branche track master directement.
Assurez-vous de créer une PR au lieu de push direct.
```

### 4. Contexte pre-merge

Si `context == "pre-merge"`:
- Vérifier que la PR existe: `gh pr view --json number`
- Si pas de PR: `ÉCHEC - merge sans PR interdit`

## TRANSITION

Si validation OK → Charger `step-02-check-plan.md`
Si ÉCHEC → Retourner `NEEDS_FIXES` avec instructions

## SUCCESS METRICS

- [ ] Pas sur master/main pour modifications
- [ ] PR existe si contexte pre-merge
- [ ] Branche feature correctement configurée
