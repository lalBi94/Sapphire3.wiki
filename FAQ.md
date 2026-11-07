# FAQ et dépannage

## L’application dit que les dialogues de fichiers sont indisponibles

Les imports/exports nécessitent la **fenêtre Neutralinojs**, pas `pnpm dev:web`. Lancez l’application desktop (`pnpm dev` ou `pnpm desktop:start`) ou installez le paquet Windows.

## Windows affiche un avertissement SmartScreen

Le paquet peut être **non signé** : aucun certificat de signature n’est fourni dans le dépôt. Voir [Distribution](Distribution). Ne distribuez pas un paquet non signé comme version officielle pour un établissement.

## WebView2 est absent

Installez le **Microsoft Edge WebView2 Runtime** (Evergreen) depuis Microsoft, puis relancez Sapphire 3. L’installateur affiche un avertissement si le runtime manque.

## Un exercice ne s’ouvre pas / s’ouvre en édition normale

Trois causes possibles :

1. **Mauvaise version** : le mode exercice n’existe que dans le build actuel, pas dans les anciennes releases.
2. **Fichier sans exercice** : ouvrez le `.sp3` dans un éditeur de texte et cherchez `"exercise"`. S’il est absent, l’exercice n’a pas été enregistré après sa création.
3. **Solution laissée dans le fichier** : faites **Reset to starter** avant d’enregistrer le fichier élève.

Même avec la bonne version, le canvas reste éditable : il n’y a pas encore de mode élève verrouillé. Le panneau **Exercise** doit s’ouvrir automatiquement.

## Le bouton Edit exercise est remplacé par Unlock to edit

L’exercice est protégé par un mot de passe. Saisissez-le pour modifier les consignes ou les tests. Le déverrouillage vaut pour la session.

Le mot de passe est une empreinte **PBKDF2-SHA256** ; il ne chiffre pas le `.sp3`. Le fichier reste modifiable dans un éditeur de texte.

## Save solution n’apparaît pas

Il n’apparaît qu’après un **Check** dont **tous** les tests passent. Relancez Check après avoir corrigé le programme.

## J’ai perdu mon travail

- Un `.sp3` associé est autosauvegardé après chaque modification.
- Un document neuf non vierge est protégé par `sapphire3-recovery.sp3` dans le répertoire de données persistant, restauré au lancement.
- Les enregistrements directs conservent jusqu’à trois `.backup-N.sp3`.

## Un import est refusé

Le fichier peut être :

- une version future ou malformée ;
- un ancien workspace avec un module `main` (non migré) ;
- un JSON avec doublons d’identifiants, géométrie invalide ou carte incohérente ;
- un fichier de plus de 20 Mio.

L’import est validé avant remplacement ; en cas d’erreur, le document courant reste intact.

## Undo ne restaure pas un déplacement ou une annotation

Undo/redo couvre les **mutations structurelles** (insertion, suppression, édition, transferts). Les déplacements, redimensionnements, textes d’annotation et pliage ne créent pas d’étape dédiée.

## Les widgets ne se transpilent pas

Screen, Gauge, ProgressBar, BarChart, Heatmap, LED et RGB LED reposent sur des modules cachés et des opérations natives. Leur présence bloque explicitement la transpilation (`TRANSPILE_*_UNSUPPORTED`). Ils restent simulables.

## C, C++ et Java sont indisponibles

Seuls **JavaScript** et **Python** sont actifs. Les autres cibles sont visibles dans le catalogue mais désactivées.

## Où sont mes fichiers et préférences ?

- Les `.sp3` sont enregistrés **où vous choisissez**.
- Langue, thème, chemins récents, dernier fichier et raccourcis sont dans le répertoire de données persistant de l’application.
- La copie de récupération y est aussi. Rien de tout cela n’est dans le dossier d’installation.

## Les tests d’exercice sont visibles dans le JSON

Oui. C’est un outil d’entraînement, pas un examen surveillé. Le verrou protège l’interface, pas le fichier.

## Combien de tests ?

**536** tests Node et Python. Voir [Architecture](Architecture).
