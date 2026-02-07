# Step 4: Vérifier le formatage

## BUT

S'assurer que le code respecte les standards de formatage du projet.

## SÉQUENCE

### 1. Détecter les outils de formatage

Chercher dans le projet:
- `pyproject.toml` → ruff, black, isort
- `.prettierrc` / `package.json` → prettier
- `.eslintrc` → eslint
- `rustfmt.toml` → rustfmt
- `.editorconfig` → règles générales

### 2. Exécuter les vérifications

**Python (ruff/black):**
```bash
# Si ruff configuré
uv run ruff check . --diff

# Si black configuré
uv run black --check .
```

**JavaScript/TypeScript (prettier/eslint):**
```bash
npm run lint 2>/dev/null || npx prettier --check "**/*.{js,ts,tsx}"
```

**Rust:**
```bash
cargo fmt --check
```

### 3. Vérifications manuelles si pas d'outils

Si aucun outil de formatage configuré:
- Indentation consistante (tabs vs spaces)
- Pas de trailing whitespace excessif
- Encodage UTF-8
- Line endings consistants (LF vs CRLF)

### 4. Résultats

**OK si:**
- Tous les checks de formatage passent
- Ou pas d'outils configurés ET code visuellement propre

**NEEDS_FIXES si:**
- Erreurs de formatage détectées
- Fournir la commande pour corriger:

```markdown
## Formatage à corriger:

Exécuter:
- `uv run ruff format .` (Python)
- `npm run format` ou `npx prettier --write .` (JS/TS)
- `cargo fmt` (Rust)

Fichiers concernés: [liste]
```

## TRANSITION

Si validation OK → Charger `step-05-check-architecture.md`
Si NEEDS_FIXES → Retourner avec commandes de correction

## SUCCESS METRICS

- [ ] Formatage vérifié avec outils du projet
- [ ] Pas d'erreurs de style
- [ ] Code prêt pour review
