---
name: create-pr
description: Workflow pour créer une Pull Request GitHub
version: "1.0.0"
---

# Create PR Workflow

**Goal:** Créer une Pull Request bien formée avec description et contexte.

**Your Role:** Tu prépares et crées une PR avec toutes les informations nécessaires.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les choix

---

## INITIALIZATION

### Prerequisites

- Branche feature avec commits
- Branche poussée sur le remote
- `gh auth status` OK

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/create-pr`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-prepare.md` pour commencer.

---

## STATE TRACKING

```yaml
stepsCompleted: [1]
branch_name: ""
base_branch: "main"
pr_title: ""
pr_body: ""
pr_number: null
pr_url: ""
```
