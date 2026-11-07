# Distribution

## Dépôt et licence

- Dépôt unique : [lalBi94/Sapphire3](https://github.com/lalBi94/Sapphire3).
- Sources sur `master`, paquets en assets de GitHub Releases.
- Licence **MIT** (`LICENSE`), incluse dans le ZIP et l’installateur.

## Construire

```sh
pnpm dist:win        # ZIP portable
pnpm dist:installer  # ZIP + installateur Inno Setup
```

`pnpm dist:installer` nécessite `ISCC.exe` (Inno Setup 6 ou 7) sur la machine de construction, pas sur les postes utilisateurs.

Le paquet contient :

```text
Sapphire3.exe
resources.neu
updater.ps1
VERSION.txt
CREDITS.md
LICENSE.txt
LIRE-MOI.txt
README.txt
licenses/
```

## Installateur

- Installation **par utilisateur** dans `%LOCALAPPDATA%\Programs\Sapphire 3`.
- Aucun droit administrateur.
- Page de licence, avertissement si WebView2 manque.
- Raccourcis menu Démarrer, bureau optionnel.
- Désinstallation sans toucher aux `.sp3`, préférences ni récupération.

## Signature Authenticode

La chaîne est prête, mais **aucun certificat n’est fourni**. Sans certificat, le paquet est explicitement **non signé**.

```powershell
$env:SAPPHIRE_SIGN_PFX = 'C:\certificats\sapphire3.pfx'
$env:SAPPHIRE_SIGN_PASSWORD = '...'
pnpm dist:installer
```

Variables : `SAPPHIRE_SIGN_PFX`, `SAPPHIRE_SIGN_PASSWORD`, `SAPPHIRE_SIGN_THUMBPRINT`, `SAPPHIRE_TIMESTAMP_URL`, `SIGTOOL_PATH`, `ISCC_PATH`.

Sont signés : `Sapphire3.exe` avant le ZIP, puis l’installateur. `scripts/sign-windows.ps1` vérifie avec `Get-AuthenticodeSignature` et échoue si la chaîne n’est pas valide.

> Un certificat neuf peut conserver un avertissement SmartScreen le temps d’établir sa réputation. Ce n’est pas un défaut de signature.

## Release

1. Mettre à jour `package.json` et les notes dans `docs/releases/`.
2. `pnpm test`, `pnpm build`, `pnpm dist:installer`.
3. Vérifier l’archive, les licences, `resources.neu`, l’installation/désinstallation.
4. Créer une release GitHub avec le tag `v<version>` et le ZIP/installateur.
5. Vérifier la release distante, la taille et le SHA-256 avant de l’annoncer.

Une bêta est publiée en **pré-release**.

## Mise à jour intégrée

L’application consulte les releases publiées du dépôt configuré. Après confirmation :

- téléchargement de l’archive ;
- vérification taille + SHA-256 ;
- fermeture de l’application ;
- remplacement des seuls fichiers distribués par `updater.ps1` ;
- relance.

Les données, préférences et fichiers utilisateur ne sont jamais remplacés. Les erreurs réseau ne bloquent pas les fonctionnalités hors ligne.

## Limites

- Aucun second dépôt ni manifeste `update.json`.
- Pas de mise à jour silencieuse.
- Les builds et exécutables ne sont jamais commités.
