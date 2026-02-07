# Step 3: Écrire la documentation

## OBJECTIF

Créer le fichier de documentation en suivant le format établi.

## FORMAT À SUIVRE

Basé sur `Features/voice.md`:

```markdown
# {Feature Name} Feature

Documentation de la fonctionnalité {description courte} de Viber.

## Vue d'ensemble

{Description de ce que fait la feature en 2-3 phrases}

## Architecture

{Diagramme mermaid si pertinent}

## Composants principaux

### 1. {Composant} (`fichier.py`)

{Description du rôle}
- Point 1
- Point 2

### 2. ...

## Configuration

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| ... | ... | ... |

## Commandes CLI

{Si applicable}

## Exemples d'utilisation

{Code examples}
```

## SEQUENCE

### 1. Créer le fichier

```
Write {project-root}/Features/{feature_name}.md
```

Suivre le format ci-dessus.

### 2. Mettre à jour l'index

```
Edit {project-root}/Features/features.md
```

Ajouter la nouvelle feature dans le tableau "Documents disponibles".

### 3. Vérifier la cohérence

Relire pour s'assurer que:
- Le format est cohérent avec les autres docs
- Les liens sont corrects
- L'information est complète mais pas redondante

## TRANSITION

Après écriture -> Workflow terminé, retour à l'agent

## SUCCESS METRICS

- [ ] Documentation créée dans Features/
- [ ] Index mis à jour
- [ ] Format cohérent avec les autres docs
