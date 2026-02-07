# Step 1: Réviser la PR

## OBJECTIF

Vérifier que la PR est prête à être mergée.

## SEQUENCE

### 1. Identifier la PR

Si pas de numéro fourni, lister les PRs ouvertes:
```bash
gh pr list --state open
```

AskUserQuestion: choisir la PR à merger.

### 2. Afficher les détails de la PR

```bash
gh pr view {pr_number}
```

Vérifier:
- Titre et description
- Fichiers modifiés
- Commits inclus

### 3. Vérifier les checks

```bash
gh pr checks {pr_number}
```

Si checks en cours:
- Attendre ou proposer de revenir plus tard

Si checks échoués:
- Afficher les erreurs
- Proposer de corriger avant de merger

### 4. Vérifier les reviews

```bash
gh pr view {pr_number} --json reviews
```

Si pas approuvé et requis:
- Informer l'utilisateur
- Proposer de demander une review

### 5. Vérifier les conflits

```bash
gh pr view {pr_number} --json mergeable
```

Si conflits:
- Proposer de résoudre les conflits d'abord

## TRANSITION

- Si tout OK -> Charger `step-02-merge.md`
- Si problèmes -> Proposer de résoudre

## SUCCESS METRICS

- [ ] PR identifiée
- [ ] Checks passés
- [ ] Pas de conflits
- [ ] Approved (si requis)
