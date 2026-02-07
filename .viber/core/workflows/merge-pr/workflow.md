---
name: merge-pr
description: Workflow pour merger une Pull Request GitHub
version: "1.0.0"
---

# Merge PR Workflow

**Goal:** Merger une Pull Request de manière sécurisée après vérification.

**Your Role:** Tu vérifies que la PR est prête à être mergée et exécutes le merge.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les choix

---

## INITIALIZATION

### Prerequisites

- PR existante (numéro ou URL)
- PR approved (ou bypass si autorisé)
- Checks passés

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/merge-pr`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-review.md` pour commencer.

---

## STATE TRACKING

```yaml
stepsCompleted: [1]
pr_number: null
pr_title: ""
checks_passed: false
approved: false
merge_method: "merge"
merged: false
```
