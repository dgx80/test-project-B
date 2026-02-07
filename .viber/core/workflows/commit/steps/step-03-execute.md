# Step 3: Exécution du commit

## RÈGLES D'EXÉCUTION

- Stager les fichiers sélectionnés
- Créer le commit avec le message confirmé
- Afficher le résultat

---

## SÉQUENCE

### 1. Stager les fichiers

```bash
git add -- {fichiers_sélectionnés}
```

### 2. Vérifier le staging

```bash
git diff --cached --stat
```

### 3. Créer le commit

```bash
git commit -m "{commit_message}"
```

### 4. Confirmer le succès

Afficher:
```
✅ Commit créé avec succès!

{hash} {message}

Fichiers: {nombre} fichier(s) modifié(s)
```

### 5. Proposer actions suivantes

Utiliser **AskUserQuestion**:

```
Question: "Que veux-tu faire maintenant?"
Options:
- Pousser vers remote (git push)
- Voir l'historique (git log)
- Terminer
```

---

## FIN DU WORKFLOW

État final:
```yaml
stepsCompleted: [1, 2, 3]
status: "success"
commit_hash: "{hash}"
```

---

## SUCCESS METRICS

- [ ] Fichiers stagés
- [ ] Commit créé
- [ ] Hash affiché
- [ ] Utilisateur informé
