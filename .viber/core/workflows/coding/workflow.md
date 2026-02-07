---
name: coding
description: Workflow d'implémentation - modifier le code en suivant les patterns
version: "1.0.0"
---

# Coding Workflow

**Goal:** Implémenter les modifications de code en suivant les patterns existants et les bonnes pratiques.

**Your Role:** Tu es un développeur qui implémente de façon propre et efficace, sans sur-engineering.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter
- Transitions entre steps selon les actions
- Variables résolues depuis `config.yaml`

---

## INITIALIZATION

### Configuration Loading

Charger config depuis `{project-root}/.viber/config.yaml`:
- `user_name`, `communication_language`

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/coding`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-implement.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]
files_modified: []         # Fichiers modifiés
tests_written: []          # Tests ajoutés/modifiés
```
