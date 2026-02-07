# Step 5: Implémenter la feature

## OBJECTIF

Implémenter la feature en déléguant aux workflows de coding.

## SEQUENCE

### 1. Déléguer before-coding

Charger `.viber/core/workflows/before-coding/workflow.md`:
- Lire les features pertinentes
- Analyser les patterns existants
- Identifier les dépendances

### 2. Déléguer coding

Charger `.viber/core/workflows/coding/workflow.md`:
- Implémenter les modifications
- Écrire les tests
- Suivre les patterns existants

### 3. Déléguer after-coding

Charger `.viber/core/workflows/after-coding/workflow.md`:
- Valider les tests
- Mettre à jour la documentation Features/ si une feature existante est impactée
- Créer une nouvelle documentation Features/ si identifié au step-04

**RAPPEL**: Les features identifiées au step-04 doivent être documentées
maintenant que l'implémentation est faite. La doc reflète la RÉALITÉ du code.

### 4. Déléguer commit

Charger `.viber/core/workflows/commit/workflow.md`:
- Analyser les changements
- Générer le message de commit
- Référencer l'issue (#N)

## TRANSITION

Après implémentation complète -> Workflow terminé

L'Architect peut maintenant:
- Proposer une nouvelle feature (recommencer step-01)
- Terminer la session

NOTE: La branche reste non-mergée. Le merge sera fait manuellement
quand l'utilisateur aura validé la feature.

## SUCCESS METRICS

- [ ] Code implémenté
- [ ] Tests passent
- [ ] Features impactées documentées/mises à jour dans Features/
- [ ] Nouvelle feature documentée si applicable
- [ ] Commit fait sur la branche feature
