# Step 6: Exécuter les tests

## BUT

S'assurer que le code fonctionne correctement et n'introduit pas de régressions.

## SÉQUENCE

### 1. Détecter le framework de test

**Python:**
- `pytest.ini` ou `pyproject.toml [tool.pytest]` → pytest
- `tests/` ou `test_*.py` → pytest par défaut

**JavaScript/TypeScript:**
- `jest.config.js` → jest
- `vitest.config.ts` → vitest
- `package.json scripts.test` → npm test

**Rust:**
- `cargo test`

### 2. Exécuter les tests

**Python (pytest):**
```bash
uv run pytest --tb=short -q
```

**JavaScript:**
```bash
npm test 2>/dev/null || npx jest --passWithNoTests
```

**Rust:**
```bash
cargo test
```

### 3. Analyser les résultats

**Capturer:**
- Nombre de tests passés/échoués
- Couverture si disponible
- Tests skippés (et pourquoi)

### 4. Vérifications de couverture

Si coverage configuré:
```bash
# Python
uv run pytest --cov --cov-report=term-missing --cov-fail-under=70
```

**Seuils suggérés:**
| Type de code | Couverture min |
|--------------|----------------|
| Logique métier | 80% |
| Utilitaires | 70% |
| UI/Intégration | 50% |

### 5. Résultats

**OK si:**
- Tous les tests passent
- Couverture >= seuil configuré
- Pas de tests skippés sans justification

**NEEDS_FIXES si:**
- Tests échouent
- Couverture insuffisante sur code modifié
- Nouveaux fichiers sans tests

### 6. Actions correctives

```markdown
## Tests à corriger:

### Tests échoués
- [ ] `{test_name}`: {raison}
- [ ] Fix suggéré: {suggestion}

### Couverture insuffisante
- [ ] `{fichier}` ({coverage}% actuel, {seuil}% requis)
- [ ] Fonctions non testées: {liste}

### Tests manquants
- [ ] Ajouter tests pour: `{nouveau_fichier}`
- [ ] Cas à couvrir: {liste scénarios}
```

## TRANSITION

Si validation OK → Workflow `validate` terminé avec status `VALIDATED`
Si NEEDS_FIXES → Retourner avec liste des tests à corriger

## SUCCESS METRICS

- [ ] Tous les tests passent
- [ ] Couverture acceptable
- [ ] Nouveaux fichiers couverts par tests
- [ ] Pas de régressions détectées
