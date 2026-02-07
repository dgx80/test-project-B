# Step 3: Mise à jour du plan

## OBJECTIF

Mettre à jour le fichier plan en cochant les tâches terminées.

## RÈGLES D'EXÉCUTION

- **Chercher le plan** - Dans `plan/` ou sur la branche courante
- **Cocher seulement** - `[ ]` → `[x]`, ne PAS modifier le texte
- **Une tâche à la fois** - Cocher uniquement la tâche qui vient d'être terminée

## SEQUENCE

### 1. Trouver le fichier plan

```bash
# Chercher dans plan/
ls plan/*.md

# Ou trouver par numéro d'issue si branche feature/N-*
git branch --show-current
```

### 2. Identifier la tâche terminée

- Lire le plan
- Trouver la tâche correspondant au travail effectué
- Vérifier qu'elle n'est pas déjà cochée

### 3. Cocher la checkbox

```
Edit plan/{issue}-*.md
old: "- [ ] Description de la tâche"
new: "- [x] Description de la tâche"
```

### 4. Confirmer la mise à jour

Afficher:
- Quelle tâche a été cochée
- Combien de tâches restent

## TRANSITION

Après plan → Charger `step-04-confirm.md` pour demander confirmation de commit

## SUCCESS METRICS

- [ ] Fichier plan trouvé
- [ ] Tâche correspondante identifiée
- [ ] Checkbox cochée
- [ ] Pas de modification du texte
