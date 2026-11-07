# Simulation et debug

## Run

**Run** exécute le point d’entrée marqué. Aucun lancement automatique n’a lieu.

- Le point d’entrée doit être sans paramètre.
- La sortie s’affiche dans le panneau de simulation.
- Par défaut, les lignes apparaissent au rythme des pas ; **Free run** détache l’affichage de cette cadence.
- **Pause**, **Reprendre**, **Stop** agissent sur l’animation en cours. Stop conserve la sortie déjà produite et marque la session « Arrêtée ».
- Vitesse : ×1, ×2, ×3 ou valeur personnalisée de 1 à 100.

La simulation tourne dans un **Web Worker** avec progression et annulation immédiate. Les calculs lourds ne bloquent pas React.

## Ce que la simulation couvre

- expressions, déclarations, affectations, appels ;
- conditions, boucles, retours, tableaux ;
- pointeurs, lambdas, génériques instanciés ;
- `ForEach` ;
- opérations natives ;
- contrats ;
- widgets Screen/Gauge/ProgressBar/BarChart/Heatmap/LED.

Elle refuse les diagnostics bloquants, les entrées paramétrées et s’arrête au budget de pas.

## Debug

Le debug prépare une trace avant navigation. Il permet :

- **Next** : pas suivant ;
- **Back** : revenir à l’arrêt précédent ;
- **Finish scope** : sortir de la portée courante ;
- **Continue** : reprendre jusqu’au prochain point d’arrêt ;
- **Restart** : revenir au premier arrêt.

Les **points d’arrêt** visuels sont locaux à la session et ne sont pas enregistrés dans le `.sp3`.

### Mémoire et pointeurs

- **Memory space** : code/fonctions, données globales, pile d’appels, adresses illustratives.
- **Pointer graph** : cibles des variables et cases, adresses et portées actives.
- Les valeurs au survol apparaissent sur les déclarations, références et paramètres du point d’arrêt.

Ces vues sont pédagogiques : aucune allocation réelle, aucune persistance.

## Exécuter une fonction choisie

Sur une fonction sélectionnée, **Run → Run this function…** ou **Debug this function…** ouvre une saisie typée des paramètres. Le résultat affiche la valeur de retour, la sortie et les variables observées. Les entrées invalides sont refusées par le moteur.

## Simulation graphique simplifiée

**Run → Graphical execution → Run simplified graphical simulation** ouvre une fenêtre dédiée :

- seules les fonctions atteignables sont représentées ;
- appels directs animés ;
- pile de fonctions, variables, sortie, statut ;
- pause/reprise/stop.

Elle est distincte du debug et ne persiste rien.

## Widgets pendant Run

- **Screen** : images rejouées à 24 fps, boucle sur la période détectée ; une séquence sans cycle peut relancer la simulation pour renouveler les images.
- **Gauge/ProgressBar/LED/RGB LED** : états synchronisés par pas ou par image.
- **BarChart** : suit les images d’écran ; **Heatmap** suit uniquement les pas Run/Debug.

## Limites

- Aucune saisie interactive pendant Run.
- Aucun effet natif, fichier ou réseau.
- Budget de pas et profondeur d’appel bornés.
- Pas de preuve générale de terminaison.
- Le debug n’édite pas les valeurs mémoire.
