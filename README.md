# GW Forever

An unofficial graphics mod for **Guild Wars 1** on Windows. It adds a day and night cycle, dynamic shadows, weather, water reflections and vegetation to the 32-bit Direct3D 9 client. The in-game menu supports **English** and **French**.

## Downloads · Téléchargements

**Insert not working?** Press **Ctrl + Shift + G** to open the menu.  
**Inser ne répond pas ?** Appuie sur **Ctrl + Maj + G** pour ouvrir le menu.

[Release notes · Notes de version v0.1.3](https://github.com/ertalor-a11y/GW_forever/releases/tag/v0.1.3)

| Download | Contents |
| --- | --- |
| [**GW_Forever_v0.1.3_EN.zip**](https://github.com/ertalor-a11y/GW_forever/releases/download/v0.1.3/GW_Forever_v0.1.3_EN.zip) | **For players** · Ready-to-use DLL and instructions. Includes English and French. |
| [GW_Forever_v0.1.3_Source.zip](https://github.com/ertalor-a11y/GW_forever/releases/download/v0.1.3/GW_Forever_v0.1.3_Source.zip) | **For developers** · C++ code, shaders, dependencies and `BUILD.txt` for Visual Studio 2022. |

For the full project, choose the ZIP ending in `_Source.zip`. GitHub’s automatic “Source code” archives only contain this README.

## Install or update

1. Close Guild Wars. Extract the `_EN.zip` package outside the game folder.
2. Copy only `d3d9.dll` next to `Gw.exe`. Back up your previous GW Forever DLL first. If another mod uses this filename, do not overwrite it.
3. Launch the game and press **Insert** or **Ctrl + Shift + G**. In Normal or Advanced, use **Menu key** to choose one of 11 keys. The change is saved immediately. **Esc** closes the menu and **F10** pauses effects.

Your graphics settings are preserved when you update. The backup shortcut **Ctrl + Shift + G** still works after you change the menu key.

To uninstall, close the game, remove the GW Forever DLL and restore your previous DLL if needed.

## Installation et mise à jour en français

1. Ferme Guild Wars et extrais [le ZIP prêt à jouer](https://github.com/ertalor-a11y/GW_forever/releases/download/v0.1.3/GW_Forever_v0.1.3_EN.zip) hors du dossier du jeu. Il inclut le français.
2. Copie uniquement `d3d9.dll` à côté de `Gw.exe`. Sauvegarde d’abord ton ancienne DLL de GW Forever. Si elle appartient à un autre mod, ne l’écrase pas.
3. Lance le jeu, appuie sur **Inser** ou **Ctrl + Maj + G**, puis sélectionne **FR**. En mode Normal ou Avancé, choisis l’une des 11 touches dans **Touche du menu**. Le choix est enregistré immédiatement. **Échap** ferme le menu et **F10** suspend les effets.

La mise à jour conserve tes réglages graphiques. Le raccourci de secours **Ctrl + Maj + G** reste disponible après le changement de touche.

Pour désinstaller le mod, ferme le jeu, retire sa DLL et restaure au besoin celle que tu avais sauvegardée.

<details>
<summary>Can’t open the menu? · Le menu reste fermé ?</summary>

Close the game. In `%LOCALAPPDATA%\GW1PT\remaster-panel.ini`, set `PanelKey=Home` under `[Panel]`. Start the game and press **Home**.

Ferme le jeu. Dans `%LOCALAPPDATA%\GW1PT\remaster-panel.ini`, ajoute ou modifie `PanelKey=Home` sous `[Panel]`. Relance le jeu et appuie sur **Début**.

</details>

<details>
<summary>SHA-256</summary>

```text
7bb057dfa6742ca9d72ddcc43ca253d012ad5fccfdb046a694fefed3c7e26832  GW_Forever_v0.1.3_EN.zip
3139c3862ee629021d46c74a234018b08e91a43317477eab0dad2d61ba13549f  GW_Forever_v0.1.3_Source.zip
```

</details>

Independent fan project. Both packages include third-party notices in `LICENSES.txt`.
