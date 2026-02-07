---
name: document-feature
description: Workflow de documentation d'une feature non documentée
version: "1.0.0"
---

# Document Feature Workflow

**Goal:** Documenter une fonctionnalité non documentée en suivant le format établi dans Features/.

**Your Role:** Tu analyses le code d'une feature et crées sa documentation structurée.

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

### Reference Documents

Lire les documentations existantes pour comprendre le format:
- `{project-root}/Features/features.md` (index)
- `{project-root}/Features/voice.md` (exemple de feature complète)

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/document-feature`
- `steps_path` = `{workflow_path}/steps`
- `features_path` = `{project-root}/Features/`

---

## EXECUTION

Charger et exécuter `steps/step-01-identify.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]
feature_name: ""
feature_files: []          # Fichiers source de la feature
components: []             # Composants identifiés
doc_created: false
```
