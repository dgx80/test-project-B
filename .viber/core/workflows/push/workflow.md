---
name: push
description: Workflow pour pousser les commits vers le remote
version: "1.0.0"
---

# Push Workflow

**Goal:** Pousser les commits locaux vers le remote de manière sécurisée.

**Your Role:** Tu vérifies l'état avant de push et gères les conflits si nécessaire.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les choix

---

## INITIALIZATION

### Prerequisites

- Commits locaux à pousser
- Remote configuré (origin)
- Authentification git/gh valide

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/push`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-verify.md` pour commencer.

---

## STATE TRACKING

```yaml
stepsCompleted: [1]
branch_name: ""
commits_to_push: 0
remote_name: "origin"
push_successful: false
```
