# Step 1: Analyse des fichiers modifiés

## RÈGLES D'EXÉCUTION

- Exécuter `git status --porcelain` pour lister les fichiers
- Analyser chaque fichier pour détecter les problèmes
- Présenter les résultats avec AskUserQuestion

---

## SÉQUENCE

### 1. Lister les fichiers

```bash
git status --porcelain
```

### 2. Classifier les fichiers

Pour chaque fichier, déterminer sa catégorie:

| Catégorie | Patterns | Action |
|-----------|----------|--------|
| **DANGEROUS** | `.env`, `credentials`, `secret`, `password`, `token`, `apikey` | Exclure par défaut |
| **WARNING** | `__pycache__`, `.pyc`, `.log`, `.tmp`, `node_modules` | Demander confirmation |
| **SAFE** | Tout le reste | Inclure par défaut |

### 3. Présenter les résultats

Utiliser **AskUserQuestion** avec multiSelect pour permettre la sélection:

```
Question: "Quels fichiers veux-tu commiter?"
Options:
- [x] fichier1.py (safe)
- [x] fichier2.py (safe)
- [ ] .env (DANGEROUS)
- [?] cache.log (warning)
```

---

## TRANSITION

Après sélection → Charger `step-02-message.md`

---

## SUCCESS METRICS

- [ ] Fichiers listés correctement
- [ ] Classification appliquée
- [ ] Utilisateur a fait sa sélection
