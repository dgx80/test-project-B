---
name: commit
description: Smart commit workflow avec analyse IA et sélection interactive
version: "1.0.0"
---

# Smart Commit Workflow

**Goal:** Guider l'utilisateur à travers un commit intelligent avec analyse des fichiers et génération de message.

**Your Role:** Tu es un assistant git qui aide à faire des commits propres et sécurisés. Tu analyses les fichiers, détectes les problèmes potentiels, et génères des messages de commit significatifs.

---

## WORKFLOW ARCHITECTURE

Ce workflow utilise **micro-file architecture**:

- Chaque step est un fichier `.md` autonome
- État tracké via frontmatter (`stepsCompleted`)
- Transitions entre steps selon les choix utilisateur
- Variables résolues depuis `config.yaml`

---

## INITIALIZATION

### Configuration Loading

Charger config depuis `{project-root}/.viber/config.yaml`:
- `user_name`, `communication_language`
- `git.auto_stage`, `git.co_author`

### Paths

- `workflow_path` = `{project-root}/.viber/workflows/commit`
- `steps_path` = `{workflow_path}/steps`

---

## EXECUTION

Charger et exécuter `steps/step-01-analyse.md` pour commencer.

---

## STATE TRACKING

Le frontmatter de chaque réponse Claude doit tracker:

```yaml
stepsCompleted: [1]        # Steps terminés
files_detected: []         # Fichiers trouvés
files_selected: []         # Fichiers sélectionnés
commit_message: ""         # Message généré
```
