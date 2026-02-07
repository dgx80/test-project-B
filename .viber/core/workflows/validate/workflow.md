---
name: validate
description: "Validation complète avant push/merge - QA Gate obligatoire"
version: "1.0.0"
---

# Validate Workflow

**Goal:** S'assurer que le code est prêt pour push/merge. Gate obligatoire avant toute opération vers remote.

## RÈGLES CRITIQUES

1. **MASTER PROTÉGÉ** - Interdiction de merge direct dans master. Doit passer par PR.
2. **TOUS LES CHECKS DOIVENT PASSER** - Si un step échoue, retour en coding avec plan mis à jour
3. **PAS DE SKIP** - Chaque vérification est obligatoire

## INITIALIZATION

```yaml
inputs:
  context: "pre-push | pre-merge"  # Quand ce workflow est appelé
  plan_path: "{project-root}/.viber/output/plan.md"
  features_path: "{project-root}/Features/"
  architecture_path: "{project-root}/.viber/architecture/"
```

Charger config depuis `{project-root}/.viber/config.yaml`

## EXECUTION SEQUENCE

### Step 1: Vérifier la protection master
Charger et exécuter `steps/step-01-master-protection.md`

### Step 2: Vérifier le plan
Charger et exécuter `steps/step-02-check-plan.md`

### Step 3: Vérifier les Features
Charger et exécuter `steps/step-03-check-features.md`

### Step 4: Vérifier le formatage
Charger et exécuter `steps/step-04-check-formatting.md`

### Step 5: Vérifier l'architecture
Charger et exécuter `steps/step-05-check-architecture.md`

### Step 6: Exécuter les tests
Charger et exécuter `steps/step-06-run-tests.md`

## ON FAILURE

Si un step échoue:
1. Identifier les problèmes spécifiques
2. Mettre à jour le plan avec les corrections nécessaires
3. Retourner le status `NEEDS_FIXES` avec la liste des problèmes
4. L'agent appelant doit retourner en phase coding

## ON SUCCESS

Tous les checks passés:
1. Retourner le status `VALIDATED`
2. L'opération (push/merge) peut continuer

## SUCCESS METRICS

- [ ] Master protection vérifiée
- [ ] Plan à jour et complet
- [ ] Features documentées
- [ ] Code formaté correctement
- [ ] Architecture respectée
- [ ] Tests passent avec couverture acceptable
