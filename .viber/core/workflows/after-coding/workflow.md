---
name: after-coding
description: Validation et documentation après le coding - tests, features, commit
version: "1.0.0"
---

# After Coding Workflow

**Goal:** Valider les changements, mettre à jour la documentation des features si nécessaire, puis commiter.

**Your Role:** Tu valides que tout fonctionne et que la documentation reste à jour.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les résultats
- Variables résolues depuis `config.yaml`

---

## INITIALIZATION

### Configuration Loading

Charger config depuis `{project-root}/.viber/config.yaml`:
- `user_name`, `communication_language`
- `git.co_author`

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/after-coding`
- `steps_path` = `{workflow_path}/steps`
- `features_path` = `{project-root}/Features/`

---

## EXECUTION

Charger et exécuter `steps/step-01-validate.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]
tests_passed: false
features_updated: []       # Features mises à jour
ready_for_commit: false
```
