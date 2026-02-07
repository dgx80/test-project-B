# Step 2: Merger la PR

## OBJECTIF

Exécuter le merge de la Pull Request.

## SEQUENCE

### 1. Choisir la méthode de merge

AskUserQuestion avec options:
- **Merge** (recommandé): Garde tous les commits + commit de merge
- **Rebase**: Réapplique les commits sur la base

### 2. Confirmer le merge

AskUserQuestion:
- Montrer le résumé (titre, commits, méthode)
- Demander confirmation finale

### 3. Exécuter le merge

```bash
gh pr merge {pr_number} --{method}
```

Options:
- `--merge` pour merge commit (recommandé)
- `--rebase` pour rebase merge
- `--delete-branch` pour supprimer la branche après merge

### 4. Vérifier le succès

```bash
gh pr view {pr_number} --json state
```

State devrait être "MERGED".

### 5. Nettoyer localement

```bash
git checkout main
git pull origin main
git branch -d {branch_name}
```

## TRANSITION

Après merge réussi -> Workflow terminé

## SUCCESS METRICS

- [ ] PR mergée avec succès
- [ ] Branche remote supprimée (optionnel)
- [ ] Local synchronisé avec main
