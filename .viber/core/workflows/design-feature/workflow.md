---
name: design-feature
description: Workflow complet de conception et création d'une feature
version: "1.0.0"
---

# Design Feature Workflow

**Goal:** Concevoir une feature de A à Z: issue, branche, plan, implémentation.

**Your Role:** Tu guides le cycle complet de développement d'une feature.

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
- `git.default_branch` (pour créer la branche depuis main)

### Prerequisites

- `gh auth status` doit être OK
- Repo doit être clean (pas de changements non commités)

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/design-feature`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-specs.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]
feature_name: ""
issue_number: null
branch_name: ""
plan_items: []
implementation_done: false
```
