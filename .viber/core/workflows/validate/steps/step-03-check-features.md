# Step 3: Vérifier les Features

## BUT

S'assurer que les Features sont documentées et à jour avec les changements.

## SÉQUENCE

### 1. Localiser le dossier Features

Chercher dans l'ordre:
1. `{project-root}/Features/`
2. `{project-root}/docs/features/`
3. `{project-root}/features/`

### 2. Si Features existe

Analyser les changements:
```bash
git diff --name-only origin/master...HEAD
```

Pour chaque fichier modifié:
- Est-ce une nouvelle feature? → Feature doc requise
- Est-ce une modification de feature existante? → Feature doc à mettre à jour
- Est-ce un fix/refactor? → Vérifier si impacte une feature documentée

### 3. Vérifications

**Chercher:**
- Nouvelles fonctionnalités sans documentation
- Features existantes avec comportement modifié mais doc non mise à jour
- Incohérences entre code et documentation

### 4. Si pas de dossier Features

**OK si:**
- Projet ne suit pas le pattern Features (pas de dossier existant)
- Changements purement techniques (refactor, deps, ci)

**Recommandation:**
```markdown
NOTE: Pas de dossier Features trouvé.
Considérer créer `Features/` pour documenter les fonctionnalités.
```

### 5. Actions correctives si problèmes

```markdown
## Features à mettre à jour:

- [ ] Créer/mettre à jour Feature doc pour: [fonctionnalité]
- [ ] Fichier suggéré: Features/[nom].md
- [ ] Sections à documenter: [liste]
```

## TRANSITION

Si validation OK → Charger `step-04-check-formatting.md`
Si NEEDS_FIXES → Retourner avec liste des corrections

## SUCCESS METRICS

- [ ] Nouvelles features documentées
- [ ] Features modifiées avec doc à jour
- [ ] Pas d'incohérence code/documentation
