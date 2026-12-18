# Spacer

**Français** · [English](#english)

Spacer règle l'espacement des icônes de la barre de menus de macOS et l'applique **sans redémarrer** ni fermer la session.

Ce dépôt ne contient que les versions publiées de l'app (onglet **Releases**). Le code source n'y est pas.

## Installation

1. Ouvrez l'onglet **Releases** et téléchargez `Spacer-<version>.dmg` de la dernière version.
2. Ouvrez le DMG et glissez **Spacer** dans **Applications**.
3. Lancez Spacer depuis Applications : son icône apparaît dans la barre de menus.

Configuration requise : **macOS 14 Sonoma ou plus récent**, Apple silicon ou Intel.

L'app est signée Developer ID et notarisée par Apple. Les mises à jour suivantes arrivent d'elles-mêmes, signées.

## Vérifier le téléchargement (SHA-256)

Chaque version publie un fichier `SHA256SUMS`. Placez-le dans le même dossier que le DMG, puis dans le Terminal :

```bash
shasum -a 256 -c SHA256SUMS
```

La réponse attendue est `Spacer-<version>.dmg: OK`. Toute autre réponse veut dire que le fichier est abîmé ou n'est pas celui publié : ne l'ouvrez pas.

Pour vérifier la signature d'Apple, une fois l'app dans Applications :

```bash
spctl -a -vv /Applications/Spacer.app
```

La réponse attendue est `accepted` et `source=Notarized Developer ID`.

## Désinstallation

Dans Spacer, cliquez sur « Réinitialiser » pour remettre les réglages d'origine de la barre de menus, quittez l'app, puis mettez-la à la Corbeille.

## Licence

© 2026 Christophe Kadri. Tous droits réservés.

- L'app est mise à disposition gratuitement, pour un usage personnel ou professionnel.
- La redistribution du binaire, modifié ou non, est interdite sans accord écrit. Partagez plutôt le lien de ce dépôt.
- Il est interdit de décompiler l'app ou d'en reprendre le code, sauf là où la loi l'autorise.
- L'app est fournie « telle quelle », sans aucune garantie. L'auteur n'est pas responsable des dommages liés à son usage.

---

## English

Spacer sets the spacing of macOS menu bar icons and applies it **without restarting** or logging out.

This repository only holds the published builds of the app (**Releases** tab). The source code is not here.

### Installation

1. Open the **Releases** tab and download `Spacer-<version>.dmg` from the latest release.
2. Open the DMG and drag **Spacer** into **Applications**.
3. Launch Spacer from Applications: its icon appears in the menu bar.

Requirements: **macOS 14 Sonoma or later**, Apple silicon or Intel.

The app is signed with Developer ID and notarized by Apple. Later updates arrive automatically, and they are signed too.

### Verify the download (SHA-256)

Each release ships a `SHA256SUMS` file. Put it in the same folder as the DMG, then in Terminal:

```bash
shasum -a 256 -c SHA256SUMS
```

You should see `Spacer-<version>.dmg: OK`. Any other answer means the file is damaged or is not the published one: do not open it.

To check Apple's signature once the app is in Applications:

```bash
spctl -a -vv /Applications/Spacer.app
```

You should see `accepted` and `source=Notarized Developer ID`.

### Uninstall

In Spacer, click “Reset” to restore the original menu bar settings, quit the app, then move it to the Trash.

### License

© 2026 Christophe Kadri. All rights reserved.

- The app is provided free of charge, for personal or professional use.
- Redistributing the binary, modified or not, is not allowed without written permission. Share a link to this repository instead.
- You may not decompile the app or reuse its code, except where the law allows it.
- The app is provided “as is”, without any warranty. The author is not liable for any damage arising from its use.
