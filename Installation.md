# Installation

## Utilisateur Windows

Deux formats sont produits :

- **Installateur** `Sapphire3-<version>-windows-setup.exe` — installation par utilisateur dans `%LOCALAPPDATA%\Programs\Sapphire 3`, sans droit administrateur, avec raccourcis et désinstallation.
- **ZIP portable** `Sapphire3-<version>-windows.zip` — à décompresser dans un dossier accessible en écriture, puis lancer `Sapphire3.exe`.

Prérequis : **Windows 10/11** avec **Microsoft Edge WebView2**. Node.js n’est pas nécessaire pour exécuter l’application.

> Les paquets actuels peuvent être **non signés** : Windows SmartScreen peut afficher un avertissement. La signature Authenticode est préparée dans le dépôt, mais aucun certificat n’est fourni. Voir [Distribution](Distribution).

## Développement

Prérequis : Node.js compatible Vite 8 (22.12+ ou 24+), pnpm 11.5, Windows avec WebView2.

```sh
pnpm install
pnpm desktop:setup
pnpm dev
```

`desktop:setup` télécharge le runtime Neutralinojs épinglé dans `bin/` (ignoré par Git). `pnpm dev` démarre Vite et ouvre la fenêtre native avec rechargement à chaud.

### Commandes utiles

| Commande | Effet |
| --- | --- |
| `pnpm dev:web` | Frontend seul dans le navigateur, `http://127.0.0.1:5173` |
| `pnpm test` | Tests Node et Python du moteur, du workspace et de la transpilation |
| `pnpm build` | Compilation Vite dans `dist/` |
| `pnpm desktop:start` | Build puis lancement natif sans Vite |
| `pnpm dist:win` | Paquet portable Windows + ZIP |
| `pnpm dist:installer` | ZIP + installateur Inno Setup |
| `pnpm docs:ast` | Recompile `abstract/ARCHITECTURE_AST.pdf` |

## Premier lancement

1. Ouvrir un exemple depuis **Examples**, ou créer un module par clic droit sur le canvas.
2. Poser une fonction, cocher **Entry point** si elle doit être exécutée par **Run**.
3. Utiliser **Run** pour simuler, **Debug** pour avancer pas à pas.
4. Enregistrer en `.sp3` via **Settings → Save .sp3**.

## Où sont mes données ?

L’application n’impose aucun dossier de projets. Vous choisissez chaque `.sp3` via les dialogues Windows. Les préférences (langue, thème, chemins récents, raccourcis) et la copie de récupération vivent dans le répertoire de données persistant de l’application, jamais dans le dossier d’installation.
