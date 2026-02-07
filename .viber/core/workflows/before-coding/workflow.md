---
name: before-coding
description: Analyse et contexte avant de coder - lecture des features et patterns
version: "1.0.0"
---

# Before Coding Workflow

**Goal:** Préparer le contexte avant de coder en lisant les features pertinentes et en comprenant les patterns existants.

**Your Role:** Tu analyses le codebase et la documentation pour comprendre comment implémenter la tâche demandée.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les choix
- Variables résolues depuis `config.yaml`

---

## INITIALIZATION

### Configuration Loading

Charger config depuis `{project-root}/.viber/config.yaml`:
- `user_name`, `communication_language`

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/before-coding`
- `steps_path` = `{workflow_path}/steps`
- `features_path` = `{project-root}/Features/`

---

## EXECUTION

Charger et exécuter `steps/step-00-branch.md` pour commencer (vérification de branche).

Ensuite:
1. `steps/step-00-branch.md` - Vérifier/checkout la bonne branche
2. `steps/step-00b-sync.md` - Synchroniser avec main si nécessaire
3. `steps/step-01-features.md` - Lire les features pertinentes
4. `steps/step-02-analyse.md` - Analyser le code existant

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [0]
branch_verified: false     # Branche vérifiée
branch_synced: false       # Branche synchronisée avec main
issue_number: null         # Numéro d'issue si applicable
features_read: []          # Features consultées
files_to_modify: []        # Fichiers identifiés à modifier
patterns_identified: []    # Patterns trouvés
dependencies: []           # Dépendances identifiées
```
