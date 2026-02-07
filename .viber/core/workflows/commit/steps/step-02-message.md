# Step 2: Génération du message de commit

## RÈGLES D'EXÉCUTION

- Analyser les diffs des fichiers sélectionnés
- Générer un message de commit intelligent
- Proposer le message avec option de modification

---

## SÉQUENCE

### 1. Analyser les changements

Pour chaque fichier sélectionné:
```bash
git diff -- {fichier}
git diff --cached -- {fichier}
```

### 2. Générer le message

Format conventionnel:
```
<type>: <description courte>

<corps optionnel>

Co-Authored-By: {git.co_author}
```

Types:
- `feat` - Nouvelle fonctionnalité
- `fix` - Correction de bug
- `refactor` - Refactoring
- `docs` - Documentation
- `chore` - Tâches diverses
- `test` - Tests

### 3. Proposer le message

Utiliser **AskUserQuestion**:

```
Question: "Message de commit proposé:"
Options:
- Accepter ce message
- Modifier le message
- Annuler
```

Si "Modifier" → Demander le nouveau message en texte libre

---

## TRANSITION

- Si accepté → Charger `step-03-execute.md`
- Si annulé → Fin du workflow

---

## SUCCESS METRICS

- [ ] Diffs analysés
- [ ] Message généré avec bon type
- [ ] Utilisateur a confirmé
