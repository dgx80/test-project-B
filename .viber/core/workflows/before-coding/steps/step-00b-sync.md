# Step 0b: Synchronisation avec Main

## OBJECTIF

S'assurer que la branche de travail est à jour avec `main` avant de coder.
Évite les conflits et garantit qu'on part d'une base récente.

## RÈGLES D'EXÉCUTION

- Ce step s'exécute APRÈS step-00-branch (branche vérifiée)
- Si on est sur `main`, skip ce step (pas de sync nécessaire)
- Préférer `merge` à `rebase` pour éviter de réécrire l'historique

## SEQUENCE

### 1. Vérifier si on est sur une feature branch

```bash
git branch --show-current
```

Si on est sur `main` ou `master`:
- Skip ce step → Charger `step-01-features.md`

### 2. Fetch les derniers changements

```bash
git fetch origin main
```

### 3. Comparer avec main

```bash
git rev-list --count HEAD..origin/main
```

- Si `0`: la branche est à jour → Charger `step-01-features.md`
- Si `> 0`: la branche est derrière main de N commits

### 4. Informer l'utilisateur et proposer le merge

Si la branche est derrière main:

**Message à afficher:**
> Ta branche est derrière `main` de {N} commits. Je recommande de merger `main` pour éviter les conflits plus tard.

**AskUserQuestion:**
- "Merger main maintenant" (Recommandé)
- "Continuer sans merger" (risque de conflits)

### 5. Exécuter le merge (si choisi)

```bash
git merge origin/main --no-edit
```

**Si conflit:**
- Informer l'utilisateur des fichiers en conflit
- Proposer de résoudre ou d'annuler (`git merge --abort`)
- NE PAS continuer le workflow tant que les conflits ne sont pas résolus

**Si succès:**
- Confirmer: "✅ Main mergé avec succès. Ta branche est maintenant à jour."

## TRANSITION

Après synchronisation (ou skip) → Charger `step-01-features.md`

## SUCCESS METRICS

- [ ] Branche comparée avec main
- [ ] Main mergé si nécessaire (ou skip explicite)
- [ ] Aucun conflit en suspens
