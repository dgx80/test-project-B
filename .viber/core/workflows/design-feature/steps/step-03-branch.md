# Step 3: Créer la branche

## OBJECTIF

Créer une branche dédiée pour la feature.

## SEQUENCE

### 1. S'assurer d'être à jour

```bash
git fetch origin
git checkout {default_branch}
git pull origin {default_branch}
```

### 2. Générer le nom de branche

Format: `feature/{issue_number}-{slug}`

Exemple: `feature/42-voice-command-support`

Le slug est généré depuis le titre de la feature:
- Lowercase
- Espaces → tirets
- Max 30 caractères

### 3. Créer et checkout la branche

```bash
git checkout -b {branch_name}
```

### 4. Push la branche (optionnel)

```bash
git push -u origin {branch_name}
```

Permet de lier la branche à l'issue sur GitHub.

## TRANSITION

Après branche créée -> Charger `step-04-plan.md`

## SUCCESS METRICS

- [ ] Branche créée depuis main/master
- [ ] Nom de branche formaté correctement
- [ ] Branch active localement
