# Step 2: Créer la PR

## OBJECTIF

Créer la Pull Request sur GitHub.

## SEQUENCE

### 1. S'assurer que la branche est poussée

```bash
git push -u origin {branch_name}
```

### 2. Créer la PR

```bash
gh pr create --title "{title}" --body "$(cat <<'EOF'
## Summary
{summary_points}

## Changes
{changes_list}

## Test plan
{test_checklist}

{closes_issue}

---
🤖 Generated with [Claude Code](https://claude.ai/claude-code)
EOF
)" --base {base_branch}
```

Options additionnelles:
- `--assignee @me` pour s'assigner
- `--label {labels}` pour les labels
- `--draft` pour PR draft

### 3. Capturer le résultat

Parser la sortie pour obtenir:
- `pr_number`
- `pr_url`

### 4. Afficher la confirmation

- Lien vers la PR
- Statut (draft ou ready)
- Reviewers assignés

## TRANSITION

Après création -> Workflow terminé

Proposer:
- Ouvrir la PR dans le navigateur
- Continuer avec une autre tâche

## SUCCESS METRICS

- [ ] PR créée avec succès
- [ ] URL de la PR capturée
- [ ] Issue liée (si applicable)
