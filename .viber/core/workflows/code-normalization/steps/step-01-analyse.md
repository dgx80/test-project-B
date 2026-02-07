# Step 1: Analyse

## OBJECTIF
Analyser le code source pour identifier les incohérences de style et de conventions.

## RÈGLES D'EXÉCUTION
- Scanner tous les fichiers du projet (ou scope défini)
- Identifier les patterns de naming conventions utilisés
- Détecter les incohérences de formatage
- Documenter les écarts par rapport aux conventions cibles

## SÉQUENCE

### 1. Identification du scope
- Déterminer les fichiers/dossiers à analyser
- Exclure les fichiers générés et dépendances

### 2. Analyse des conventions
- Naming conventions (camelCase, snake_case, PascalCase)
- Indentation et espacement
- Organisation des imports
- Structure des fichiers

### 3. Rapport d'analyse
- Lister les incohérences trouvées
- Catégoriser par type et sévérité
- Proposer les corrections à appliquer

## OUTPUT
- Liste des fichiers analysés
- Incohérences identifiées avec localisation
- Plan de normalisation recommandé

## TRANSITION
Après analyse complète → Charger step-02-normalisation.md

## SUCCESS METRICS
- [ ] Tous les fichiers du scope ont été analysés
- [ ] Les incohérences sont documentées et catégorisées
- [ ] Un plan de correction est établi
