# Robot VI: install by hand

*Version française plus bas.*

Use this page if you want to place every file yourself, or if **Installer.cmd** does not work for you. It gives the same result as **Installer.cmd**.

## Before you start
1. Install [VISE](https://github.com/letilav0/VISE/releases/latest). It is the only mod the robot needs: no ViceHook, no VI Emotes.
2. Close the game. On Tequila, close its launcher too.
3. Make a copy of your `mods`, `scripts` and `plugins` folders.
4. Extract the whole **Robot-VI.zip**. Everything below is in `Robot-VI\fichiers`.

"Your build's folder" means the folder that holds `tequila.exe`, `vodka.exe`, `larp.exe`...

## 1. Find the right folders
The **character** goes into the `mods` folder your build reads:

| Build | The `mods` folder |
| --- | --- |
| Tequila, VODKA | `mods` in your build's folder |
| larp | the `mods` folder where your other mods already are: in your build's folder or in `%LOCALAPPDATA%\larp` |
| VIctory | `%LOCALAPPDATA%\victory\mods` |
| Darner | `%LOCALAPPDATA%\darner\mods` |

The **powers** go where VISE is, next to the exe. **On Tequila, look for `native\vise_core.dll` in your build's folder.** If it is there, VISE was installed by the Tequila launcher: in step 2, the files marked **(+ native)** go into the `native` folder too.

## 2. The files
Copy the **contents** of each folder of `fichiers\jeu`:

| Copy | Into |
| --- | --- |
| `personnage\mods` | the `mods` folder of step 1 |
| `pouvoirs\mods` | `mods` in your build's folder (**+ native**) |
| `pouvoirs\scripts` | `scripts` in your build's folder (**+ native**) |
| `pouvoirs\plugins` | `plugins` in your build's folder (**+ native**) |
| `flammes\mods` | `mods` in your build's folder. **Not on Tequila** |

**Coming from 1.5 or older?** Delete `mods\VicePeds.asi` if you only had it for the robot, the `[quick]` lines in `mods\VicePeds.ini`, the folder `packages\robot-vi-une-seule-fois`, and the files that start with `voltage_` in `scripts\vi_emotes\poses`. **Installer.cmd** does this by itself.

## 3. The game folder (not needed on VODKA)
In `mods\Custom Characters\loader`, create a file named `game.txt`. Write one line in it: the path of your game folder, the one that has `common.rpf`.

## 4. Tequila only
Tequila reads the game's archives before the mods, so the robot has to be in them already. You make a second game folder for that. Your original game does not change.

1. Copy `fichiers\jeu\flammes-tequila\native` into your build's folder.
2. Move `mods\CustomCharacters.dll` into `mods\disabled`.
3. Open the Command Prompt and run this line with your own two folders:
   ```
   "C:\Tequila\mods\Custom Characters\loader\CustomCharacters.exe" load --mods "C:\Tequila\mods" --game "C:\Games\GTA VI\game"
   ```
   The `--game` folder is the one that has `common.rpf`. It fills the folder `mods\rpf`.
4. Make a full copy of your game folder, on a drive with enough room. Copy the contents of `mods\rpf` over **the copy**, and accept to replace the files.
5. In `mods`, make a copy of `vicerpf_mods.dll` and name it `xinputuap.dll`. Keep both files.
6. Open the Tequila launcher and choose **the copy** as your game folder.

**Installer.cmd** does the same, but with links instead of a full copy: it takes a few dozen MB instead of the whole game. After a game update, do steps 3 and 4 again.

## Play
On foot, take out the in-game phone and open the **Armour** app: the armor comes down from the sky, step in. Then press **H** to fly. To get out, on the ground, hold **Triangle / Y** (**F** on keyboard) for half a second.

## If something is wrong
- **No Armour app on the phone:** VISE is missing, too old, or its scripts are turned off. Update VISE, then run **Installer.cmd** again (or do step 2 again). The app appears a few seconds after the game has loaded.
- **The app opens, but the game says "VOLTAGE_HEROS.ASI IS MISSING":** `plugins\voltage_heros.asi` is not in the folder where VISE is, your antivirus removed it, or your game is not version 1.0.2.1.
- **The game says "THE ROBOT IS NOT LOADED":** the character is not in the game. Read `mods\Custom Characters\loader\log.txt`. If it did not find the game folder, check the path in `game.txt` (step 3). On Tequila, do step 4 again.
- **No pictures on the power wheel, no flight display:** in `vise.ini`, `enable_overlay` must be `true`.
- **Ctrl + O says the scene needs Tower VI:** install [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest) 1.3 or newer; an older tower is not enough.
- **You are the robot and you can shoot, but you see no laser beams (Tequila, native version):** VISE 1.2.1 has a known problem there. Get VISE 1.2.2 or newer. If VISE came from the Tequila launcher, drop the VISE zip on the launcher's Mods page, then run **Installer.cmd** again. Still nothing? Open an [issue](https://github.com/romsito000/Robot-VI/issues) with your `vise.log`.
- **You changed VISE, or Tequila updated itself:** run **Installer.cmd** again, or do step 2 again.

## Remove by hand
1. On Tequila, choose your original game folder in the launcher again, then delete the copy and `mods\xinputuap.dll`.
2. Delete `mods\Custom Characters\Robot.character`, then start the game once and close it.
3. Delete the folders `scripts\voltage_sons` and `scripts\voltage_gestes`, the files that start with `voltage_` in `mods\stream\addon`, `scripts`, `scripts\lib` and `plugins`, and the three `robot_...dgtex` files in `mods\textures`. Do the same in `native` if you copied them there.
4. Put back your own `vicerpf_mods.dll` and `CustomCharacters.dll` if you had them.

---

# Robot VI : installer à la main

Pour placer chaque fichier vous-même, ou si **Installer.cmd** ne marche pas chez vous. Le résultat est le même qu'avec **Installer.cmd**.

## Avant de commencer
1. Installez [VISE](https://github.com/letilav0/VISE/releases/latest). C'est le seul mod dont le robot a besoin : ni ViceHook, ni VI Emotes.
2. Fermez le jeu. Sur Tequila, fermez aussi son launcher.
3. Gardez une copie de vos dossiers `mods`, `scripts` et `plugins`.
4. Décompressez tout **Robot-VI.zip**. Tout ce qui suit est dans `Robot-VI\fichiers`.

« Le dossier de votre build », c'est celui qui contient `tequila.exe`, `vodka.exe`, `larp.exe`...

## 1. Trouver les bons dossiers
Le **personnage** va dans le dossier `mods` que lit votre build :

| Build | Le dossier `mods` |
| --- | --- |
| Tequila, VODKA | `mods` dans le dossier de votre build |
| larp | le dossier `mods` où sont déjà vos autres mods : dans le dossier de votre build ou dans `%LOCALAPPDATA%\larp` |
| VIctory | `%LOCALAPPDATA%\victory\mods` |
| Darner | `%LOCALAPPDATA%\darner\mods` |

Les **pouvoirs** vont là où est VISE, à côté de l'exe. **Sur Tequila, cherchez `native\vise_core.dll` dans le dossier de votre build.** S'il y est, VISE a été installé par le launcher Tequila : à l'étape 2, les fichiers marqués **(+ native)** vont aussi dans le dossier `native`.

## 2. Les fichiers
Copiez le **contenu** de chaque dossier de `fichiers\jeu` :

| Copiez | Dans |
| --- | --- |
| `personnage\mods` | le dossier `mods` de l'étape 1 |
| `pouvoirs\mods` | `mods` dans le dossier de votre build (**+ native**) |
| `pouvoirs\scripts` | `scripts` dans le dossier de votre build (**+ native**) |
| `pouvoirs\plugins` | `plugins` dans le dossier de votre build (**+ native**) |
| `flammes\mods` | `mods` dans le dossier de votre build. **Pas sur Tequila** |

**Vous aviez la 1.5 ou plus ancien ?** Supprimez `mods\VicePeds.asi` si vous ne l'aviez que pour le robot, les lignes `[quick]` de `mods\VicePeds.ini`, le dossier `packages\robot-vi-une-seule-fois`, et les fichiers qui commencent par `voltage_` dans `scripts\vi_emotes\poses`. **Installer.cmd** le fait tout seul.

## 3. Le dossier du jeu (inutile sur VODKA)
Dans `mods\Custom Characters\loader`, créez un fichier `game.txt`. Écrivez-y une seule ligne : le chemin du dossier de votre jeu, celui qui contient `common.rpf`.

## 4. Seulement pour Tequila
Tequila lit les archives du jeu avant les mods : le robot doit déjà y être. Il faut donc un deuxième dossier du jeu. Votre jeu d'origine ne change pas.

1. Copiez `fichiers\jeu\flammes-tequila\native` dans le dossier de votre build.
2. Déplacez `mods\CustomCharacters.dll` dans `mods\disabled`.
3. Ouvrez l'invite de commandes et lancez cette ligne avec vos deux dossiers :
   ```
   "C:\Tequila\mods\Custom Characters\loader\CustomCharacters.exe" load --mods "C:\Tequila\mods" --game "C:\Jeux\GTA VI\game"
   ```
   Le dossier de `--game` est celui qui contient `common.rpf`. Elle remplit le dossier `mods\rpf`.
4. Faites une copie complète du dossier de votre jeu, sur un disque qui a assez de place. Copiez le contenu de `mods\rpf` par-dessus **cette copie**, en acceptant de remplacer les fichiers.
5. Dans `mods`, faites une copie de `vicerpf_mods.dll` et nommez-la `xinputuap.dll`. Gardez les deux fichiers.
6. Ouvrez le launcher Tequila et choisissez **la copie** comme dossier du jeu.

**Installer.cmd** fait la même chose, mais avec des liens au lieu d'une copie complète : quelques dizaines de Mo au lieu de tout le jeu. Après une mise à jour du jeu, refaites les étapes 3 et 4.

## Jouer
À pied, sortez le téléphone du jeu et ouvrez l'appli **Armour** : l'armure arrive du ciel, entrez dedans. Puis **H** pour voler. Pour en sortir, au sol, tenez **Triangle / Y** (**F** au clavier) une demi-seconde.

## Si quelque chose ne va pas
- **Pas d'appli Armour sur le téléphone :** VISE manque, est trop ancien, ou ses scripts sont éteints. Mettez VISE à jour, puis relancez **Installer.cmd** (ou refaites l'étape 2). L'appli apparaît quelques secondes après le chargement du jeu.
- **L'appli s'ouvre, mais le jeu dit « VOLTAGE_HEROS.ASI IS MISSING » :** `plugins\voltage_heros.asi` n'est pas dans le dossier où est VISE, votre antivirus l'a effacé, ou votre jeu n'est pas en version 1.0.2.1.
- **Le jeu dit « THE ROBOT IS NOT LOADED » :** le personnage n'est pas dans le jeu. Lisez `mods\Custom Characters\loader\log.txt`. S'il n'a pas trouvé le dossier du jeu, vérifiez le chemin écrit dans `game.txt` (étape 3). Sur Tequila, refaites l'étape 4.
- **Pas d'images sur la roue des pouvoirs, pas d'affichage en vol :** dans `vise.ini`, `enable_overlay` doit être à `true`.
- **Ctrl + O dit que la scène demande Tower VI :** installez [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest) 1.3 ou plus récent ; une tour plus ancienne ne suffit pas.
- **Vous êtes le robot, vous tirez, mais vous ne voyez pas les rayons (Tequila, version native) :** VISE 1.2.1 y a un problème connu. Prenez VISE 1.2.2 ou plus récent. Si VISE vient du launcher Tequila, glissez le zip de VISE dans la page Mods du launcher, puis relancez **Installer.cmd**. Toujours rien ? Ouvrez une [issue](https://github.com/romsito000/Robot-VI/issues) avec votre `vise.log`.
- **Vous avez changé VISE, ou Tequila s'est mis à jour :** relancez **Installer.cmd**, ou refaites l'étape 2.

## Retirer à la main
1. Sur Tequila, remettez votre dossier du jeu d'origine dans le launcher, puis supprimez la copie et `mods\xinputuap.dll`.
2. Supprimez `mods\Custom Characters\Robot.character`, puis lancez le jeu une fois et fermez-le.
3. Supprimez les dossiers `scripts\voltage_sons` et `scripts\voltage_gestes`, les fichiers qui commencent par `voltage_` dans `mods\stream\addon`, `scripts`, `scripts\lib` et `plugins`, et les trois fichiers `robot_...dgtex` de `mods\textures`. Faites pareil dans `native` si vous les y avez copiés.
4. Remettez vos `vicerpf_mods.dll` et `CustomCharacters.dll` si vous en aviez.
