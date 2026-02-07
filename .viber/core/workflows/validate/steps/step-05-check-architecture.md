# Step 5: Vérifier l'architecture

## BUT

S'assurer que le code respecte les règles d'architecture définies et les bonnes pratiques.

## SÉQUENCE

### 1. Chercher les règles d'architecture

Localiser dans l'ordre:
1. `{project-root}/.viber/architecture/` → Règles définies
2. `{project-root}/docs/architecture/` → Documentation archi
3. `{project-root}/ARCHITECTURE.md` → Fichier unique
4. `{project-root}/CLAUDE.md` → Section architecture si présente

### 2. Si règles trouvées

**Charger et valider chaque règle:**
- Lire les fichiers de règles
- Analyser le code modifié contre ces règles
- Reporter les violations

### 3. Vérifications obligatoires (toujours appliquées)

#### A. Pas de copier-coller (DRY)

Détecter le code dupliqué:
```bash
# Chercher des blocs similaires dans les fichiers modifiés
git diff origin/master...HEAD --name-only | xargs -I {} sh -c 'echo "=== {} ===" && cat {}'
```

**NEEDS_FIXES si:**
- Même bloc de code (>5 lignes) apparaît à plusieurs endroits
- Logique identique implémentée différemment
- Fonctions qui font la même chose avec noms différents

#### B. Architecture modulaire

**NEEDS_FIXES si:**
- Fichier >500 lignes sans justification
- Fichier "fourre-tout" avec responsabilités multiples
- Imports circulaires détectés
- Couplage fort entre modules non-liés

#### C. Séparation des concerns

**Vérifier:**
- UI séparée de la logique métier
- Data access séparé de la présentation
- Configuration externalisée

### 4. Métriques à vérifier

| Métrique | Seuil | Action si dépassé |
|----------|-------|-------------------|
| Lignes par fichier | 500 | Refactor ou justifier |
| Fonctions par fichier | 20 | Découper le fichier |
| Paramètres par fonction | 5 | Utiliser objet config |
| Profondeur d'imbrication | 4 | Extraire en fonctions |

### 5. Actions correctives

```markdown
## Problèmes d'architecture détectés:

### Code dupliqué
- [ ] Extraire en fonction commune: [description]
- [ ] Fichiers concernés: [liste]

### Fichiers trop gros
- [ ] Découper `{fichier}` ({lignes} lignes)
- [ ] Suggestion: extraire [responsabilité] vers nouveau module

### Violations de règles
- [ ] Règle: [nom]
- [ ] Violation: [description]
- [ ] Correction: [suggestion]
```

## TRANSITION

Si validation OK → Charger `step-06-run-tests.md`
Si NEEDS_FIXES → Retourner avec liste des refactors nécessaires

## SUCCESS METRICS

- [ ] Pas de code dupliqué significatif
- [ ] Fichiers de taille raisonnable
- [ ] Architecture modulaire respectée
- [ ] Règles projet respectées (si définies)
