# Step 4: Confirmation avant commit

## OBJECTIF

Demander à l'utilisateur s'il est prêt à commiter ou s'il veut d'abord tester.

## RÈGLES D'EXÉCUTION

- **TOUJOURS demander** - Ne jamais commiter automatiquement
- **Proposer de tester** - L'utilisateur peut vouloir vérifier les changements
- **Respecter le choix** - Si l'utilisateur dit non, arrêter le workflow

## SEQUENCE

### 1. Demander confirmation

Utiliser **AskUserQuestion**:

```
Question: "Prêt à commiter?"
Options:
- "Oui, commiter maintenant"
- "Non, je veux tester d'abord"
- "Non, arrêter ici (pas de commit)"
```

### 2. Selon la réponse

**Si "Oui, commiter":**
- Déléguer au workflow commit
- Charger `.viber/core/workflows/commit/workflow.md`

**Si "Tester d'abord":**
- Arrêter le workflow
- Dire à l'utilisateur de rappeler quand prêt
- NE PAS commiter

**Si "Arrêter ici":**
- Confirmer que les changements restent non-commités
- Terminer le workflow

## TRANSITION

Si commit → Charger `.viber/core/workflows/commit/workflow.md`
Sinon → FIN du workflow after-coding

## SUCCESS METRICS

- [ ] Utilisateur a fait un choix explicite
- [ ] Choix respecté (pas de commit non demandé)
