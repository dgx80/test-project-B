# Step 2: Documentation des Features

## OBJECTIF

Mettre à jour ou créer la documentation des features selon les changements implémentés.

## RÈGLES D'EXÉCUTION

- **Seulement si pertinent** - Pas de mise à jour si changement mineur
- **Documenter le comportement, pas l'implémentation** - L'utilisateur veut savoir QUOI, pas COMMENT
- **Maintenir la cohérence** - Même style que la doc existante

## SEQUENCE

### 1. Analyser les changements

Vérifier si les fichiers modifiés affectent une feature documentée:
- Consulter `{project-root}/Features/features.md`
- Identifier les features concernées

### 2. Décider si mise à jour nécessaire

Mise à jour requise si:
- Nouveau comportement ajouté
- Comportement existant modifié
- Nouvelle commande CLI
- Nouveau paramètre de config

Pas de mise à jour si:
- Refactoring interne
- Bug fix sans changement de comportement
- Changements de tests uniquement

### 3. Mettre à jour la documentation

Si mise à jour requise:
```
Edit {project-root}/Features/{feature}.md
```

- Ajouter/modifier les sections pertinentes
- Mettre à jour les exemples si nécessaire
- Garder le même format

### 4. Créer nouvelle documentation si nécessaire

Si l'implémentation crée une NOUVELLE feature (pas documentée):

1. Déléguer au workflow document-feature:
   ```
   Charger .viber/core/workflows/document-feature/workflow.md
   ```

2. Ou créer manuellement en suivant le format de voice.md:
   ```
   Write {project-root}/Features/{new_feature}.md
   ```

### 5. Mettre à jour l'index

Si feature ajoutée ou modifiée significativement:
```
Edit {project-root}/Features/features.md
```

Ajouter dans le tableau "Documents disponibles".

## TRANSITION

Après features -> Charger `step-03-plan.md` pour mettre à jour le plan

## SUCCESS METRICS

- [ ] Features impactées identifiées
- [ ] Documentation mise à jour si pertinent
- [ ] Nouvelle feature documentée si applicable
- [ ] Index features.md à jour
