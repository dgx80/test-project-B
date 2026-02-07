# Step 1: Identifier la feature

## OBJECTIF

Identifier la feature à documenter et ses fichiers source.

## SEQUENCE

### 1. Demander la feature

AskUserQuestion:
- Quelle feature documenter?
- Options basées sur les fichiers .py principaux non documentés

Ou si l'utilisateur décrit vocalement:
- Parser la description pour identifier la feature

### 2. Vérifier si déjà documentée

```
Read {project-root}/Features/features.md
```

Si la feature est déjà dans l'index -> informer l'utilisateur et proposer de mettre à jour.

### 3. Identifier les fichiers source

Utiliser Glob et Grep pour trouver:
- Fichier principal de la feature
- Fichiers liés (imports, dépendances)
- Tests associés

### 4. Lire les fichiers

```
Read les fichiers identifiés
```

Comprendre:
- Ce que fait la feature
- Les composants principaux
- Les dépendances

## TRANSITION

Après identification -> Charger `step-02-analyse.md`

## SUCCESS METRICS

- [ ] Feature identifiée
- [ ] Fichiers source trouvés
- [ ] Code lu et compris
