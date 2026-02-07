# Step 2: Tests

## OBJECTIF

Écrire ou mettre à jour les tests pour le nouveau code.

## RÈGLES D'EXÉCUTION

- **Tests pertinents seulement** - Pas de tests triviaux
- **Suivre les patterns de test existants** - Même structure, même nommage
- **Tests qui vérifient le comportement** - Pas l'implémentation

## SEQUENCE

### 1. Identifier les tests existants

Chercher les tests pour les fichiers modifiés:
```
Glob tests/**/test_*.py
```

### 2. Analyser la couverture nécessaire

- Quels nouveaux comportements tester?
- Quels edge cases?
- Quelles intégrations?

### 3. Écrire/mettre à jour les tests

```
Edit tests/test_{module}.py
```

- Suivre le pattern des tests existants
- Nommer clairement: `test_{comportement}_should_{résultat}`

### 4. Ne pas écrire de tests si non pertinent

Si les changements sont:
- Config seulement
- Documentation
- Refactoring sans changement de comportement

-> Pas de nouveaux tests requis

## TRANSITION

Après tests -> Workflow terminé, retour à l'agent

## SUCCESS METRICS

- [ ] Tests écrits si pertinent
- [ ] Patterns de test respectés
- [ ] Comportements clés couverts
