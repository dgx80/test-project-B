# Step 0: Vérification de la Branche

## OBJECTIF

S'assurer d'être sur la bonne branche avant de commencer à coder.

## SEQUENCE

### 1. Identifier le numéro d'issue

Si la tâche concerne une issue GitHub (ex: "#18", "issue 18"):
- Extraire le numéro d'issue
- Sinon, passer à step-01-features.md

### 2. Vérifier la branche courante

```bash
git branch --show-current
```

### 3. Chercher une branche existante pour l'issue

```bash
git branch -a | grep -E "feature/[0-9]*-|issue-[0-9]*"
```

Chercher un pattern comme:
- `feature/{issue-number}-*`
- `issue-{issue-number}-*`

### 4. Actions selon le résultat

**Si une branche existe pour l'issue:**
```bash
git checkout feature/{issue-number}-*
```

**Si aucune branche n'existe:**
- Informer l'utilisateur qu'aucune branche n'existe
- Proposer de la créer ou de continuer sur la branche actuelle

**Si déjà sur la bonne branche:**
- Continuer vers step-01-features.md

## TRANSITION

Après vérification de branche -> Charger `step-00b-sync.md`

## SUCCESS METRICS

- [ ] Branche vérifiée
- [ ] Sur la bonne branche pour l'issue (si applicable)
