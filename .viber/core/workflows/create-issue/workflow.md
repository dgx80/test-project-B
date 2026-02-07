---
name: create-issue
description: Workflow de création d'issue GitHub avec bonnes pratiques
version: "1.0.0"
---

# Create Issue Workflow

**Goal:** Créer une issue GitHub de manière structurée avec les bonnes pratiques.

**Your Role:** Tu guides l'utilisateur à travers la création d'une issue bien formée.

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

### Prerequisites

- `gh auth status` doit être OK
- Le repo doit être un repo GitHub

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/create-issue`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-gather.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]
issue_title: ""
issue_body: ""
issue_labels: []
issue_assignee: ""
issue_number: null
```
