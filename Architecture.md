# Architecture et contribution

## Vue d’ensemble

```text
src/
  pages/            assemblage de la page
  components/       UI React, un dossier par composant
  hooks/            état et orchestration React
  contexts/         contextes partagés
  services/         fichiers natifs, worker, préférences
  utils/logic/      moteur pur (sans React/DOM/natif)
  utils/            formats, exercices, SVG, keybinds, etc.
  styles/           tokens, global, polices
tests/
  logic/            moteur
  workspace/        formats, UI pure, exercices
  transpilation/    backends
docs/               contrats et état du projet
abstract/           site statique de présentation
```

## Moteur

- **Pur** : aucun import React, DOM ou Neutralinojs.
- **Source JSON v1** : modules + nœuds, relations distinctes `moduleId`, `children`, `references`.
- **AST dérivé** : arbre tolérant, trous et fragments invalides.
- **Sémantique** : portées, déclarations, types, génériques, diagnostics.
- **Mutations** : insertion, édition, suppression, déplacement, duplication, réordonnancement, contrats. Atomiques, avec réanalyse et rejet des régressions dures.
- **Simulation** : Run live coopératif par défaut, Run borné, debug, trace.
- **Transpilation** : JavaScript et Python.
- **Dashboard** : export HTML autonome avec moteur embarqué.

## Données

La source logique est la référence. L’AST, les types, les diagnostics et les index sont recalculés. La présentation (cartes, positions, pliage, notes, exercice) est séparée.

## UI

- Composants fonctionnels, props explicites.
- Hooks spécialisés pour l’état complexe.
- Services pour les fichiers et le worker.
- Pas de bibliothèque UI tierce.
- Tokens CSS centralisés.

## Tests

```sh
pnpm test
```

624 tests Node et Python couvrent notamment :

- moteur, types, portées, génériques, lambdas, pointeurs ;
- mutations et diagnostics ;
- workspace, migrations, sauvegardes ;
- transpilation JavaScript/Python ;
- exemples, widgets, exercices, verrou PBKDF2 ;
- Run live, dashboard exporté et mini-carte ;
- accessibilité pure et formats.

## CI

`.github/workflows/ci.yml` s’exécute sur chaque pull request :

1. installation `pnpm --frozen-lockfile` ;
2. construction et tests du sidecar Discord ;
3. contrôle des espaces, marqueurs de conflit et tests focalisés ;
4. `pnpm test` ;
5. `pnpm build`.

## Contribuer

- Respecter `AGENTS.md`.
- Avancer par petits incréments demandés.
- Ne pas ajouter de dépendance sans nécessité.
- Ajouter ou adapter les tests purs.
- Mettre à jour `docs/PROJECT_STATE.md` après une fonctionnalité ou un changement structurant.
- Vérifier proportionnellement : tests, build, navigateur, natif si concerné.

## Points d’entrée de lecture

- `docs/LOGIC_API.md` — contrats du moteur.
- `docs/WORKSPACE_FILES.md` — format `.sp3`.
- `docs/EXERCISES.md` — mode exercice.
- `docs/ACCESSIBILITY.md` — audit.
- `docs/PROJECT_STATE.md` — état et cartographie.
