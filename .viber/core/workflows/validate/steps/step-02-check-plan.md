# Step 2: Vérifier le plan

## BUT

S'assurer que le plan de développement est à jour et reflète le travail effectué.

## SÉQUENCE

### 1. Localiser le plan

Chercher dans l'ordre:
1. `{project-root}/.viber/output/plan.md`
2. `{project-root}/plan/*.md` (fichiers plan existants)
3. Issue GitHub liée à la branche

### 2. Vérifier l'état du plan

Si plan trouvé:
- Toutes les tâches cochées `[x]`?
- Des tâches non-cochées `[ ]` restantes?
- Notes de développement à jour?

### 3. Analyser les changements vs le plan

```bash
git diff --name-only HEAD~$(git rev-list --count origin/master..HEAD) 2>/dev/null || git diff --name-only origin/master...HEAD
```

Comparer les fichiers modifiés avec ce qui était prévu dans le plan.

### 4. Vérifications

**OK si:**
- Plan existe et toutes tâches pertinentes cochées
- OU pas de plan requis (fix mineur, doc update)

**NEEDS_FIXES si:**
- Tâches non-cochées qui semblent terminées → Mettre à jour le plan
- Fichiers modifiés non mentionnés dans le plan → Ajouter au plan
- Plan incomplet ou obsolète

### 5. Actions correctives

Si problèmes détectés:
```markdown
## Mise à jour plan requise:

- [ ] Cocher les tâches terminées: [liste]
- [ ] Ajouter les modifications non documentées: [liste fichiers]
- [ ] Mettre à jour les notes de développement si problèmes rencontrés
```

## TRANSITION

Si validation OK → Charger `step-03-check-features.md`
Si NEEDS_FIXES → Retourner avec liste des corrections

## SUCCESS METRICS

- [ ] Plan localisé (ou justification de son absence)
- [ ] Tâches terminées sont cochées
- [ ] Modifications reflétées dans le plan
