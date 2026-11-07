# Sapphire 3

**Programmation visuelle fondée sur un AST, pour Windows.**

Sapphire 3 est une application desktop où chaque carte posée sur le canvas est une construction d’un langage typé. Le moteur analyse, type et vérifie le programme avant toute génération. Le texte reste possible, mais il n’est plus le point de départ.

## En bref

| | |
| --- | --- |
| Version de développement | `0.1.0-beta.3` |
| Plateforme | Windows 10/11, WebView2 |
| Stack | React 19, Vite 8, JavaScript/JSX, CSS, pnpm, Neutralinojs |
| Licence | MIT |
| Tests | 536 tests Node et Python |
| Exemples | 46 projets locaux |
| Langues | 8 (anglais, français, chinois, espagnol, arabe, japonais, hindi, russe) |

## Par où commencer

- [Installation](Installation) — installer, ZIP portable ou environnement de développement.
- [Concepts](Concepts) — canvas, modules, AST, typage, point d’entrée.
- [Interface](Interface) — navigation, menus, panneaux, raccourcis.
- [Langage](Langage) — types, constructions, expressions, contrats.
- [Simulation et debug](Simulation-et-debug) — exécuter, inspecter, corriger.
- [Widgets](Widgets) — Screen, Gauge, ProgressBar, BarChart, Heatmap, LED.
- [Exercices](Exercices) — mode prof/élève, tests, verrou, solutions.
- [Fichiers `.sp3`](Fichiers-sp3) — format, autosauvegarde, sauvegardes.
- [FAQ](FAQ) — problèmes courants.

## Ce que le projet est

- Un environnement visuel **local**, sans backend ni service distant à l’exécution.
- Un moteur **pur**, indépendant de React, du DOM et des API natives.
- Un modèle source **JSON versionné**, distinct de l’AST et de la présentation.
- Un outil d’apprentissage : simulation, debug, exemples, exercices corrigeables.

## Ce que le projet n’est pas

- Pas un examen surveillé : les tests d’exercice restent lisibles dans le fichier.
- Pas un générateur de code universel : JavaScript et Python sont actifs ; C, C++ et Java sont visibles mais indisponibles.
- Pas un service cloud : les fichiers sont choisis et conservés par l’utilisateur.
- Pas un moteur de suggestions : aucune génération automatique de programme.

> Cette wiki décrit l’état courant de `master`. Une release publiée peut être en retard sur certaines fonctionnalités.
