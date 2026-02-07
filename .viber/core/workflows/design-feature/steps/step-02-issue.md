# Step 2: Créer l'issue GitHub

## OBJECTIF

Créer l'issue GitHub avec les specs définies.

## SEQUENCE

### 1. Générer le titre

Format: `feat: {description courte}`
- Court et descriptif
- Commence par le type (feat, fix, etc.)

### 2. Formater le body

```markdown
## Contexte

{Pourquoi cette feature est nécessaire}

## Description

{Ce que la feature fait}

## Critères d'acceptation

- [ ] {Critère 1}
- [ ] {Critère 2}
- [ ] {Critère 3}

## Notes techniques

- Composants concernés: {liste}
- Dépendances: {liste}
```

### 3. Créer l'issue

```bash
gh issue create --title "{title}" --body "{body}" --label feature
```

### 4. Capturer le numéro

Parser la sortie pour obtenir `issue_number`.

## TRANSITION

Après issue créée -> Charger `step-03-branch.md`

## SUCCESS METRICS

- [ ] Issue créée
- [ ] Numéro d'issue capturé
- [ ] Labels appropriés
