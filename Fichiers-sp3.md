# Fichiers `.sp3`

## Format

`.sp3` et `.json` sont deux extensions du **même instantané JSON UTF-8** non compressé :

```json
{
  "application": "Sapphire 3",
  "workspaceVersion": 2,
  "project": { "formatVersion": 1, "id": "workspace", "modules": [], "nodes": [] },
  "presentation": {
    "cards": [],
    "camera": { "x": 0, "y": 0, "zoomLevel": 0 },
    "selected": null
  }
}
```

- `project` : source logique complète, identifiants, références, types, point d’entrée.
- `presentation` : cartes, positions, tailles, pliage, notes, images, vue, sélection.
- `exercise` : manifeste optionnel (voir [Exercices](Exercices)).
- AST, diagnostics, index et caches sont recalculés, jamais enregistrés.

## Versions

- `workspaceVersion` courant : **2**.
- Version 1 migrée à la lecture : `generic` → `typeParameters`, `screenScale` retiré.
- Version future ou malformée : refusée sans remplacer le document.
- `project.formatVersion` reste **1**.

## Autosauvegarde

- Un `.sp3` associé est réécrit après chaque modification, avec un délai de 500 ms pour regrouper les actions.
- Aucune écriture pendant un dialogue natif ou une importation en attente.
- Un document jamais enregistré mais non vierge est protégé par `sapphire3-recovery.sp3` dans le répertoire de données persistant.
- La copie est restaurée au lancement, puis effacée après sauvegarde, « Enregistrer sous », nouveau document ou remplacement confirmé.
- Une copie illisible est supprimée sans bloquer la réouverture du dernier fichier.

## Sauvegardes de secours

À chaque enregistrement direct, jusqu’à **trois** générations précédentes :

```text
mon-projet.sp3
mon-projet.backup-1.sp3
mon-projet.backup-2.sp3
mon-projet.backup-3.sp3
```

Une copie impossible n’annule pas la sauvegarde ; elle est signalée. Les sauvegardes ne tournent pas à l’autosauvegarde ni lors d’un « Enregistrer sous ».

## Ouvrir, importer, exporter

- **Open .sp3 file** : dialogue natif, confirmation de remplacement.
- **Import .sp3 / .json** : même validation ; accepte aussi une source logique JSON v1 seule, avec disposition initiale.
- **Save .sp3** / **Ctrl+S** : écrit le fichier courant, ou ouvre « Enregistrer sous ».
- **Save as…** : nouveau chemin sans écraser l’existant.
- **Export JSON** : même instantané que `.sp3`.
- **Export SVG** : vue d’ensemble dépliée, sans modifier le document.
- **Export PNG/JSON d’un nœud** : depuis le panneau de propriétés.

Les cinq chemins récents et le dernier fichier sont mémorisés localement. Un chemin inaccessible est oublié.

## Validation

Avant tout remplacement :

- structure des modules et nœuds ;
- identifiants uniques ;
- géométrie des cartes ;
- cohérence carte/module ;
- vues de widgets ;
- contrats ;
- manifeste d’exercice et `starter` ;
- JSON sérialisable sans perte.

Un programme sémantiquement incomplet peut être restauré ; le moteur conserve ses diagnostics.

## Limites

- Taille maximale : **20 Mio**, images intégrées comprises.
- Pas de fusion de documents.
- Pas de migration automatique des versions futures.
- Les menus, formulaires non validés, gestes et scrolls internes ne sont pas sauvegardés.
- Les tests d’exercice sont visibles dans le fichier.
