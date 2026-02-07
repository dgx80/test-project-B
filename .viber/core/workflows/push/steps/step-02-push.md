# Step 2: Exécuter le push

## OBJECTIF

Pousser les commits vers le remote.

## SEQUENCE

### 1. Exécuter le push

Pour une nouvelle branche (pas encore sur remote):
```bash
git push -u origin {branch_name}
```

Pour une branche existante:
```bash
git push origin {branch_name}
```

### 2. Gérer les erreurs

Si le push échoue:

**Rejected (non-fast-forward)**:
- Le remote a des commits que tu n'as pas
- Proposer: `git pull --rebase origin {branch}` puis re-push

**Permission denied**:
- Vérifier l'authentification: `gh auth status`

**Branch protection**:
- La branche est protégée (ex: main)
- Créer une PR à la place

### 3. Confirmer le succès

```bash
git log origin/{branch}..HEAD --oneline
```

Devrait être vide si tout est poussé.

## TRANSITION

Après push réussi -> Workflow terminé

## SUCCESS METRICS

- [ ] Push exécuté sans erreur
- [ ] Commits visibles sur le remote
