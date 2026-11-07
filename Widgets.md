# Widgets

Les cartes spéciales sont adossées à un **module caché normal**. Elles partagent son identifiant, exposent des fonctions exportées et participent aux flèches de dépendance. Chaque carte propose une bascule **aperçu / code du module**.

## Screen

Grille de pixels (15×9 par défaut), redimensionnable. Le canvas de la carte se dimensionne sur la carte, avec un facteur entier pour éviter le flou.

- Globales : `SCREEN_SP3_GLOBAL_PIXELS_<N>`, `..._WIDTH_<N>`, `..._HEIGHT_<N>`.
- Exports : `SCREEN_SP3_SET_PIXEL_<N>`, `GET_PIXEL_<N>`, `GET_WIDTH_<N>`, `GET_HEIGHT_<N>`, `SET_WIDTH_<N>`, `SET_HEIGHT_<N>`, `BLIT_<N>`, `PRESENT_<N>`.
- Tampon RGBA borné à 128×128.
- Pendant Run : une image par `PRESENT`, sinon une par écriture ; lecture à **24 fps**, boucle sur la période détectée.
- Une séquence sans cycle relance la simulation pour renouveler les images.

## Gauge

Anneau avec dégradé et halo, plage configurable.

- Exports : `GAUGE_SP3_SET_VALUE_<N>`, `ADD_VALUE_<N>`, `GET_VALUE_<N>`, `GET_MIN_<N>`, `GET_MAX_<N>`, `SET_RANGE_<N>`, `RESET_<N>`.
- Valeur `double`.

## ProgressBar

Barre horizontale avec dégradé et halo.

- Exports : `PROGRESS_SP3_SET_VALUE_<N>`, `ADD_VALUE_<N>`, `GET_VALUE_<N>`, `SET_RANGE_<N>`.
- Valeur `double`, bornée à l’affichage.

## BarChart

Graphique à barres signées.

- Données : `int[]`.
- Exports : `BARCHART_SP3_SET_VALUE_<N>(index, value)`, `SET_DATA_<N>(values)`, `CLEAR_<N>()`.
- `CLEAR` remet les zéros sans changer la longueur.
- 64 barres maximum affichées.

## Heatmap

Grille fixe `int[]`.

- Dimensions par défaut 12×8, configurables de 1 à 32.
- Exports : `HEATMAP_SP3_SET_CELL_<N>(x, y, value)`, `CLEAR_<N>()`.
- Intensité relative à la plus grande cellule, du fond à la couleur primaire.
- **Pas de lecture à 24 fps** : suit uniquement les pas Run/Debug.

## LED

Voyant booléen.

- Globale : `LED_SP3_GLOBAL_VALUE_<N>`.
- Exports : `LED_SP3_SET_VALUE_<N>(value)`, `GET_VALUE_<N>()`, `TOGGLE_<N>()`.
- Suit le focus de nœud pendant Run et le curseur en Debug.
- Avec un Screen, un état par image à 24 fps.

## RGB LED

Voyant piloté par trois canaux entiers 0–255.

- Globales : `RGBLED_SP3_GLOBAL_RED_<N>`, `..._GREEN_<N>`, `..._BLUE_<N>`.
- Exports : `RGBLED_SP3_SET_COLOR_<N>(red, green, blue)`, `GET_RED_<N>()`, `GET_GREEN_<N>()`, `GET_BLUE_<N>()`.
- Halo sur le canal le plus lumineux ; valeurs affichées sous le voyant.
- Suit les pas et les images d’écran.

## Transpilation

La présence d’un widget rend le programme **non transpilable** vers JavaScript/Python. Les codes sont explicites (`TRANSPILE_SCREEN_UNSUPPORTED`, `TRANSPILE_GAUGE_UNSUPPORTED`, etc.). Les widgets restent simulables et exportables en SVG comme cartes.

## Limites

- Pas de nouveau type logique : ce sont des modules ordinaires.
- Les widgets ne sont pas des entrées interactives.
- BarChart/Heatmap ne sont pas des composants UI tiers : rendu local, thème de l’application.
