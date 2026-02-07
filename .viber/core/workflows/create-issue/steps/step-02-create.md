# Step 2: Création de l'issue

## OBJECTIF

Créer l'issue sur GitHub avec les informations collectées.

## SEQUENCE

### 1. Résumer et confirmer

Afficher un résumé:
- Titre
- Description (aperçu)
- Labels
- Assignee (optionnel)

AskUserQuestion: Confirmer ou modifier

### 2. Créer l'issue

```bash
gh issue create --title "{title}" --body "{body}" --label {labels}
```

Options additionnelles:
- `--assignee {user}` si spécifié
- `--project {project}` si applicable

### 3. Récupérer le numéro

Parser la sortie pour obtenir le numéro d'issue créé.

### 4. Afficher la confirmation

- Numéro de l'issue
- Lien direct vers l'issue
- Labels appliqués

## TRANSITION

Après création -> Workflow terminé, retour à l'agent

## SUCCESS METRICS

- [ ] Issue créée avec succès
- [ ] Numéro d'issue capturé
- [ ] Confirmation affichée à l'utilisateur
