# Step 1: Validation

## OBJECTIF

Vérifier que les changements fonctionnent correctement.

## SEQUENCE

### 1. Exécuter les tests

```bash
uv run pytest
```

Si les tests échouent:
- Analyser l'erreur
- Retourner au coding pour corriger
- Re-valider

### 2. Vérifier les types (si applicable)

Si le projet utilise mypy ou pyright:
```bash
uv run mypy
```

### 3. Vérifier le linting (si applicable)

```bash
uv run ruff check
```

## TRANSITION

- Si tests passent -> Charger `step-02-features.md`
- Si tests échouent -> Retourner au workflow coding

## SUCCESS METRICS

- [ ] Tests passent
- [ ] Pas d'erreurs de types
- [ ] Code propre (linting)
