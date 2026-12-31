# Robot VI: install by hand

*Version française plus bas.*

Use this page if you want to place every file yourself, or if **Installer.cmd** does not work for you. It gives the same result as **Installer.cmd**.

## Before you start
1. Install [VISE](https://github.com/letilav0/VISE/releases/latest) **1.2.2 or newer**, then [VI Emotes](https://github.com/skicarver522/VI-Emotes/releases).
2. Close the game. On Tequila, close its launcher too.
3. Make a copy of your `mods` and `scripts` folders.
4. Extract the whole **Robot-VI.zip**. Everything below is in `Robot-VI\fichiers`.

"Your build's folder" means the folder that holds `tequila.exe`, `vodka.exe`, `larp.exe`...

## 1. ViceHook
`ViceHook.dll` must be **inside the `mods` folder, next to the robot's files**. Next to the exe, or in the game's own folder, the robot cannot use it.

| Build | The `mods` folder |
| --- | --- |
| Tequila, VODKA | `mods` in your build's folder |
| larp | the `mods` folder that already has `ViceHook.dll`: in your build's folder or in `%LOCALAPPDATA%\larp` |
| VIctory | `%LOCALAPPDATA%\victory\mods` |
| Darner | `%LOCALAPPDATA%\darner\mods` |

If there is no `ViceHook.dll` in it, copy the one from `fichiers\vicehook`. It is the official file, unchanged.

**On Tequila, look for `native\vise_core.dll` in your build's folder.** If it is there, VISE was installed by the Tequila launcher. Then:
- put a second copy of `ViceHook.dll` in `native\mods` (create the folder if needed);
- remember this for step 2: the files marked **(+ native)** go there too.

## 2. The files
Copy the **contents** of each folder of `fichiers\jeu`:

| Copy | Into |
| --- | --- |
| `personnage\mods` | the `mods` folder of step 1 |
| `pouvoirs\mods` | `mods` in your build's folder (**+ native**) |
| `pouvoirs\scripts` | `scripts` in your build's folder (**+ native**) |
| `animations\scripts` | `scripts` in your build's folder (**+ native**) |
| `flammes\mods` | `mods` in your build's folder. **Not on Tequila** |

Nothing goes into `plugins`.

## 3. Two small text files
**The key.** Add these lines at the end of `mods\VicePeds.ini`. Create the file if it does not exist. If it already has a `[quick]` part, change that one.
```ini
[quick]
key=46
character=Robot
save_every=60
```
**The game folder** (not needed on VODKA). In `mods\Custom Characters\loader`, create a file named `game.txt`. Write one line in it: the path of your game folder, the one that has `common.rpf`.

## 4. Tequila only
Tequila reads the game's archives before the mods, so the robot has to be in them already. You make a second game folder for that. Your original game does not change.

1. Copy `fichiers\jeu\tequila\packages` and `fichiers\jeu\flammes-tequila\native` into your build's folder.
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
On foot, press **Del**: you are the robot. Press **P** for the powers, then **H** to fly.

## If something is wrong
- **You are the robot, but P does nothing:** the powers need VISE. Install VISE, then VI Emotes, then run **Installer.cmd** again (or do step 2 again).
- **Odd arms in flight:** VI Emotes is missing or does not load. `plugins\vi-emotes-pose.asi` must be in your build's folder (in `native` too if VISE is there). Install it, then run **Installer.cmd** again.
- **Ctrl + O says the scene needs Tower VI:** install [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest) 1.3 or newer; an older tower is not enough.
- **"ViceHook is missing", but you have it:** that was a bug of the older installers. Take the latest Robot-VI.zip.
- **The robot does not show:** read `mods\Custom Characters\loader\log.txt`. If it did not find the game folder, check the path in `game.txt` (step 3).
- **You are the robot and you can shoot, but you see no laser beams (Tequila, native version):** VISE 1.2.1 has a known problem there. Get VISE 1.2.2 or newer. If VISE came from the Tequila launcher, drop the VISE zip on the launcher's Mods page, then run **Installer.cmd** again. Still nothing? Open an [issue](https://github.com/romsito000/Robot-VI/issues) with your `vise.log`.
- **You changed VISE, or Tequila updated itself:** run **Installer.cmd** again, or do step 2 again.

## Remove by hand
1. On Tequila, choose your original game folder in the launcher again, then delete the copy and `mods\xinputuap.dll`.
2. Delete `mods\Custom Characters\Robot.character`, then start the game once and close it.
3. Delete the folder `scripts\voltage_sons`, the files that start with `voltage_` in `mods\stream\addon`, `scripts`, `scripts\lib` and `scripts\vi_emotes\poses`, and the three `robot_...dgtex` files in `mods\textures`. Do the same in `native` if you copied them there.
4. Put back your own `VicePeds.asi`, `vicerpf_mods.dll` and `CustomCharacters.dll` if you had them, and remove the `[quick]` lines.

---

# Robot VI : installer à la main

Pour placer chaque fichier vous-même, ou si **Installer.cmd** ne marche pas chez vous. Le résultat est le même qu'avec **Installer.cmd**.

## Avant de commencer
1. Installez [VISE](https://github.com/letilav0/VISE/releases/latest) **1.2.2 ou plus récent**, puis [VI Emotes](https://github.com/skicarver522/VI-Emotes/releases).
2. Fermez le jeu. Sur Tequila, fermez aussi son launcher.
3. Gardez une copie de vos dossiers `mods` et `scripts`.
4. Décompressez tout **Robot-VI.zip**. Tout ce qui suit est dans `Robot-VI\fichiers`.

« Le dossier de votre build », c'est celui qui contient `tequila.exe`, `vodka.exe`, `larp.exe`...

## 1. ViceHook
`ViceHook.dll` doit être **dans le dossier `mods`, à côté des fichiers du robot**. À côté de l'exe, ou dans le dossier du jeu lui-même, le robot ne peut pas s'en servir.

| Build | Le dossier `mods` |
| --- | --- |
| Tequila, VODKA | `mods` dans le dossier de votre build |
| larp | le dossier `mods` où `ViceHook.dll` est déjà : dans le dossier de votre build ou dans `%LOCALAPPDATA%\larp` |
| VIctory | `%LOCALAPPDATA%\victory\mods` |
| Darner | `%LOCALAPPDATA%\darner\mods` |

S'il n'y a pas de `ViceHook.dll` dedans, copiez celui de `fichiers\vicehook`. C'est le fichier officiel, inchangé.

**Sur Tequila, cherchez `native\vise_core.dll` dans le dossier de votre build.** S'il y est, VISE a été installé par le launcher Tequila. Dans ce cas :
- mettez une deuxième copie de `ViceHook.dll` dans `native\mods` (créez le dossier s'il manque) ;
- retenez-le pour l'étape 2 : les fichiers marqués **(+ native)** y vont aussi.

## 2. Les fichiers
Copiez le **contenu** de chaque dossier de `fichiers\jeu` :

| Copiez | Dans |
| --- | --- |
| `personnage\mods` | le dossier `mods` de l'étape 1 |
| `pouvoirs\mods` | `mods` dans le dossier de votre build (**+ native**) |
| `pouvoirs\scripts` | `scripts` dans le dossier de votre build (**+ native**) |
| `animations\scripts` | `scripts` dans le dossier de votre build (**+ native**) |
| `flammes\mods` | `mods` dans le dossier de votre build. **Pas sur Tequila** |

Rien ne va dans `plugins`.

## 3. Deux petits fichiers texte
**La touche.** Ajoutez ces lignes à la fin de `mods\VicePeds.ini`. Créez le fichier s'il n'existe pas. S'il a déjà une partie `[quick]`, changez celle-là.
```ini
[quick]
key=46
character=Robot
save_every=60
```
**Le dossier du jeu** (inutile sur VODKA). Dans `mods\Custom Characters\loader`, créez un fichier `game.txt`. Écrivez-y une seule ligne : le chemin du dossier de votre jeu, celui qui contient `common.rpf`.

## 4. Seulement pour Tequila
Tequila lit les archives du jeu avant les mods : le robot doit déjà y être. Il faut donc un deuxième dossier du jeu. Votre jeu d'origine ne change pas.

1. Copiez `fichiers\jeu\tequila\packages` et `fichiers\jeu\flammes-tequila\native` dans le dossier de votre build.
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
À pied, appuyez sur **Suppr** : vous êtes le robot. **P** pour les pouvoirs, puis **H** pour voler.

## Si quelque chose ne va pas
- **Vous êtes le robot, mais P ne fait rien :** les pouvoirs demandent VISE. Installez VISE, puis VI Emotes, puis relancez **Installer.cmd** (ou refaites l'étape 2).
- **Bras de travers en vol :** VI Emotes manque ou ne se charge pas. `plugins\vi-emotes-pose.asi` doit être dans le dossier de votre build (et dans `native` si VISE y est). Installez-le, puis relancez **Installer.cmd**.
- **Ctrl + O dit que la scène demande Tower VI :** installez [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest) 1.3 ou plus récent ; une tour plus ancienne ne suffit pas.
- **« Il manque ViceHook », alors que vous l'avez :** c'était un défaut des anciens installateurs. Prenez le dernier Robot-VI.zip.
- **Le robot n'apparaît pas :** lisez `mods\Custom Characters\loader\log.txt`. S'il n'a pas trouvé le dossier du jeu, vérifiez le chemin écrit dans `game.txt` (étape 3).
- **Vous êtes le robot, vous tirez, mais vous ne voyez pas les rayons (Tequila, version native) :** VISE 1.2.1 y a un problème connu. Prenez VISE 1.2.2 ou plus récent. Si VISE vient du launcher Tequila, glissez le zip de VISE dans la page Mods du launcher, puis relancez **Installer.cmd**. Toujours rien ? Ouvrez une [issue](https://github.com/romsito000/Robot-VI/issues) avec votre `vise.log`.
- **Vous avez changé VISE, ou Tequila s'est mis à jour :** relancez **Installer.cmd**, ou refaites l'étape 2.

## Retirer à la main
1. Sur Tequila, remettez votre dossier du jeu d'origine dans le launcher, puis supprimez la copie et `mods\xinputuap.dll`.
2. Supprimez `mods\Custom Characters\Robot.character`, puis lancez le jeu une fois et fermez-le.
3. Supprimez le dossier `scripts\voltage_sons`, les fichiers qui commencent par `voltage_` dans `mods\stream\addon`, `scripts`, `scripts\lib` et `scripts\vi_emotes\poses`, et les trois fichiers `robot_...dgtex` de `mods\textures`. Faites pareil dans `native` si vous les y avez copiés.
4. Remettez vos `VicePeds.asi`, `vicerpf_mods.dll` et `CustomCharacters.dll` si vous en aviez, et enlevez les lignes `[quick]`.
