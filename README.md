# Robot VI

Jouez en robot dans votre jeu sur PC, avec une seule touche. *(English below.)*

## Nouveautés de la version 1.4
- **Une armure refaite.** Peinture rouge et or lisse comme une carrosserie, images plus nettes, plus de taches noires. Le réacteur du torse s'allume dans son propre cercle.
- **Des flammes blanc-bleu** aux mains et aux pieds, avec l'effet de roquette du jeu.
- **Un nouveau vol.** Le turbo pousse en deux temps, puis passe le mur du son en altitude ou au-dessus de l'eau. La caméra reste derrière le robot, et il ralentit tout seul près de la ville pour que le décor ait le temps de se charger. En vol sur place, le corps bouge un peu : il a l'air vivant.
- **Marcher en visant.** Le robot avance, recule et va de côté pendant qu'il tire au laser.
- **Porter une voiture partout.** Marchez avec, envolez-vous avec, et lancez-la en plein vol.
- **Une nouvelle roue des pouvoirs**, avec l'aide des touches.
- **Des jambes plus droites**, en marche comme en vol, et des bruits de pas et de moteurs moins forts.
- **Les textes à l'écran sont en anglais** pour tout le monde. La vue casque et le choix des flammes sont retirés.

**Vous avez déjà le mod ?** Téléchargez le nouveau zip, fermez le jeu et relancez **Installer.cmd** par-dessus. Vos touches sont gardées.

Cette version a été jouée sur Tequila (version native). Elle n'a pas encore été essayée en jeu sur VODKA ni sur les autres builds : dites-nous dans les [Issues](https://github.com/romsito000/Robot-VI/issues) comment ça se passe chez vous. Les flammes bleues remplacent trois images du jeu : les réacteurs des avions et les roquettes deviennent bleus aussi.

## Nouveautés de la version 1.2
- **Le combat.** À pied, le robot fonce sur l'ennemi et enchaîne cinq coups : poing propulsé, tir de paume, genou, coup de pied retourné, puis il l'emporte en l'air et l'écrase au sol.
- **L'affichage du casque.** Vie, énergie et pouvoir choisi dans un réacteur en bas à droite, vitesse et altitude en vol, viseur et cibles, compteur de coups.
- **Le vol.** Le corps reste droit et penche d'un seul bloc dans les virages, les jambes ne bougent plus toutes seules, les paumes poussent vers l'arrière avec les doigts vers l'extérieur.
- **La caméra.** Au turbo, elle se rapproche et l'image s'élargit : on sent beaucoup mieux la vitesse.
- **Les flammes** se voient mieux en plein jour.

## Installer
**Avant de commencer**, il vous faut :
- une **build de votre jeu** (VODKA, Tequila, larp...) ;
- **[ViceHook](https://github.com/0x000NULL/vicehook/releases)**, obligatoire ;
- **[VISE](https://github.com/letilav0/VISE/releases/latest)**, pour les pouvoirs (vol, lasers, missiles) : prenez le fichier `VISE-Runner-Bundle-...-windows-x64.zip` ;
- **[VI Emotes](https://github.com/skicarver522/VI-Emotes/releases)**, pour les animations de vol (à installer après VISE).

**Ensuite :**
1. **[Téléchargez Robot-VI.zip](https://github.com/romsito000/Robot-VI/raw/main/Robot-VI.zip)**.
2. Clic droit sur le zip > **Extraire tout**. Ne lancez rien depuis l'intérieur du zip.
3. **Fermez le jeu.** Sur Tequila, fermez aussi son launcher.
4. Ouvrez le dossier extrait et double-cliquez sur **Installer.cmd**. Il cherche vos builds tout seul ; s'il y en a plusieurs, il demande laquelle.
5. Lancez le jeu. À pied, appuyez sur **Suppr (Del)** : vous êtes le robot. Appuyez sur **P** pour activer les pouvoirs, puis sur **H** pour voler.

**Votre build n'est pas trouvée ?** Glissez son dossier (ou son `.exe`) sur **Installer.cmd**.

| Build | État |
| --- | --- |
| **VODKA** | testée en jeu avec une version plus ancienne du mod, pas encore avec la 1.4 |
| **Tequila**, version native 1.0 et version Classic 0.7.2 | testée en jeu (la 1.4 seulement sur la version native) ; lisez [la partie Tequila](#tequila) |
| vodka-rdna, VODKA Continued, larp (LarpCity, CNF), larp-amd, larp-more-better (LMB), Nerr, VIctory, VIctory Bogdy, Darner, Korok, MiniXS | reconnues par l'installateur, **pas testées en jeu** : le robot peut ne pas marcher |
| Une autre build | acceptée si ViceHook est dans son dossier `mods` ; pas testée |

Si ça ne marche pas sur votre build, **Desinstaller.cmd** remet tout comme avant.

**Quelles versions prendre ?** Les dernières de chaque : l'installateur n'exige pas de version précise. Testées en jeu, avec VI Emotes 2.0.1 et le jeu 1.0.2.1 :
- **Tequila 1.0 (version native)** avec **VISE 1.2.0** et **ViceHook 0.36.0**, le 30 décembre 2026 ;
- **VODKA** avec VISE 0.9.7 et ViceHook 0.29.2. Les dernières versions de VISE et de ViceHook n'ont pas encore été essayées sur VODKA, ni sur Tequila Classic.

## Installer à la main
Pour ceux qui ont d'autres mods et veulent choisir où va chaque fichier. **Pas pour Tequila** : là, il faut aussi préparer un dossier du jeu à part, utilisez **Installer.cmd**.

Installez d'abord ViceHook, VISE et VI Emotes, puis fermez le jeu. **Gardez une copie de vos dossiers `mods` et `scripts`.** Ouvrez ensuite `Robot-VI\fichiers\jeu` dans le zip extrait :

| Copiez le contenu de | Dans | Ce que ça ajoute |
| --- | --- | --- |
| `personnage\mods` | le dossier `mods` qui contient `ViceHook.dll` | le robot |
| `pouvoirs\mods` | le dossier `mods` à côté de l'exe de votre build (souvent le même) | les lasers et les effets |
| `pouvoirs\scripts` | le dossier `scripts` à côté de l'exe | les pouvoirs, l'affichage et les sons |
| `animations\scripts` | le même dossier `scripts` | les animations de vol, de marche, de combat et du garage |
| `flammes\mods` | le dossier `mods` à côté de l'exe | les flammes bleues (sans lui, elles sont violettes) |

Rien ne va dans `plugins`. Les dossiers `tequila` et `flammes-tequila` ne servent que pour Tequila.

Ajoutez ensuite ces lignes à la fin de `mods\VicePeds.ini` (créez le fichier s'il n'existe pas ; s'il a déjà une partie `[quick]`, changez-la) :
```ini
[quick]
key=46
character=Robot
save_every=60
```

**Avec d'autres mods :**
- `VicePeds.asi`, `vicerpf_mods.dll` et `CustomCharacters.dll` peuvent déjà être dans votre dossier `mods`. Le robot a besoin des versions du zip : gardez une copie des vôtres avant de les remplacer.
- Vos autres personnages dans `mods\Custom Characters` peuvent rester.
- Un mod qui remplace lui aussi la liste des tenues du jeu peut empêcher le robot de se charger.
- **Le robot n'apparaît pas ?** Regardez `mods\Custom Characters\loader\log.txt`. S'il dit que le dossier du jeu est introuvable, écrivez le chemin de ce dossier (celui qui contient `common.rpf`) dans un fichier `game.txt`, dans ce même dossier `loader`.

**Retirer à la main** (Desinstaller.cmd ne connaît pas une copie faite à la main) :
1. Supprimez `mods\Custom Characters\Robot.character`, puis lancez le jeu une fois et fermez-le : le robot sort des archives.
2. Supprimez le dossier `scripts\voltage_sons` et les fichiers qui commencent par `voltage_` dans `mods\stream\addon`, `scripts`, `scripts\lib` et `scripts\vi_emotes\poses`, et les trois fichiers `robot_...dgtex` de `mods\textures`.
3. Remettez vos copies des trois fichiers du dossier `mods`, et enlevez les lignes `[quick]`.

## Tequila
**Le robot n'apparaît pas (« The game refused Robot »), ou le jeu plante au démarrage ?** Téléchargez la dernière version de Robot-VI.zip et relancez l'installation :
1. Ouvrez une fois le launcher Tequila et choisissez votre jeu. La version **Classic** est conseillée : laissez **Experimental: Native PC renderer** décoché.
2. Fermez le jeu **et** le launcher.
3. Double-cliquez sur **Installer.cmd** et choisissez Tequila. Puis lancez Tequila comme d'habitude.

L'installateur s'occupe du reste :
- il crée, à côté de votre jeu, un dossier `...-tequila-robot` que Tequila utilise à la place. Ce sont presque tous des liens vers vos fichiers : il paraît énorme mais ne prend que quelques dizaines de Mo. **Votre jeu d'origine n'est pas modifié**, et ce dossier est à garder ;
- dans la liste des mods, **CustomCharacters est désactivé et xinputuap est activé : c'est normal**, laissez-les comme ça.

**Et la version native ?** Le robot et ses pouvoirs y marchent aussi, avec **VISE 1.1.0 ou plus récent** (testé avec la 1.2.0 ; avec la 0.9.8, ça ne marchait pas). Mais Windows Defender peut bloquer `native\tequila.exe`, le programme que Tequila fabrique sur votre PC : [le problème est signalé à Tequila](https://github.com/recompdev/tequila/issues/117) et ne vient pas de ce mod. Ne désactivez pas votre antivirus pour ça : restez sur Classic en attendant leur correction.

**Deux robots, ou votre personnage à côté du robot ?** En version native, VISE peut charger le robot une deuxième fois. La dernière version de Robot-VI.zip corrige ça : fermez le jeu et le launcher, puis relancez **Installer.cmd**. Il ajoute un petit fichier dans `packages\robot-vi-une-seule-fois` : gardez-le. Dans `vise.log`, la ligne « declared native file is missing; skipped » à son sujet est normale.

Le jeu doit être sur un disque NTFS (le cas habituel sous Windows). Si vous mettez à jour le jeu, ou si vous ajoutez un autre personnage, relancez **Installer.cmd**. **Desinstaller.cmd** retire tout et redonne à Tequila votre dossier d'origine.

**Les flammes sont violettes ?** Une mise à jour de Tequila peut vider son dossier `native` : relancez **Installer.cmd**.

<details><summary>Pourquoi ? (pour les curieux)</summary>

Tequila charge les mods après le jeu, sauf quelques noms réservés : `vicerpf_mods.dll` arrive trop tard pour ajouter le robot. Sous le nom `xinputuap.dll`, il arrive à temps, mais Tequila lit aussi `common.rpf` directement dans le dossier du jeu : il cherche alors dans l'archive d'origine des données qui ne sont que dans la nouvelle, et plante (`source range past EOF`, `0x80000003`). Avec un dossier du jeu qui contient déjà les archives refaites, les deux lisent la même chose. `CustomCharacters.dll` est mis de côté, car il prendrait ces archives pour celles d'un autre mod et retirerait le robot.
</details>

## Jouer
| Clavier-souris | Manette | Effet |
| --- | --- | --- |
| **Suppr (Del)** | | devenir le robot, ou redevenir son personnage (à pied, au sol) ; si le jeu sauvegarde, le changement se fait juste après |
| **P** | R3 + croix droite | activer les pouvoirs (quand vous êtes le robot) |
| **H** | R3 + croix bas | voler ; à l'atterrissage, une arrivée différente à chaque fois |
| **Clic droit**, puis **clic gauche** | L2, puis R2 | viser, puis tirer le laser ; on peut marcher en même temps |
| **Tab** maintenu, puis **1 à 6** | L1 maintenu, puis stick droit | choisir un pouvoir |
| **C** en visant | L2 + L1 | utiliser le pouvoir choisi |
| **T** en visant | L2 + R1 | missiles |
| **Clic gauche**, à pied, sans viser | X / carré | se battre : le robot fonce sur l'ennemi devant soi et le frappe ; appuyez encore à chaque coup pour enchaîner les cinq, jusqu'à l'écrasement. Devant une voiture : un coup de poing surpuissant qui l'envoie en vol |
| **G** | R3 + R1 | attraper une voiture ou une personne devant soi ; encore une fois : poser, lâcher. Avec une voiture, on peut marcher, et s'envoler avec **H** (R3 + croix bas) |
| **Clic gauche**, en portant une voiture | R2 | la lancer, à pied ou en vol |
| **Espace** / **Ctrl**, en vol | A / B | monter / descendre |
| **Maj**, en vol | R1 | turbo : tenu en altitude ou au-dessus de l'eau, il passe le mur du son ; dans un hélico, ou dans un avion en tenant aussi le tir (clic gauche / R2) : on passe à travers et il explose ; très bas : l'eau gicle et les passants sont renversés |
| **Deux fois à gauche ou à droite**, en vol | deux coups de stick gauche | esquive sur le côté |
| **G** en vol, un avion devant soi | R3 + R1 | le robot y vole tout seul et s'accroche à son dos (le toucher en vol suffit aussi) ; Espace / A : sauter ; Maj / R1 : sauter et le faire exploser |
| **J** | R3 + L1 | lumière des lasers : normale, puissante ou douce (douce : rayon plus fin) |
| **Ctrl + P**, à pied, à l'arrêt | R3 + L3 | la scène du garage : 22 secondes de cinéma avec le son ; bouger ou refaire la touche l'arrête |
| **M**, en vol | R3 + X | volume des sons |

**Changer les touches du clavier :** ouvrez `scripts/lib/voltage_touches.luau` (dans le dossier de votre build) avec le Bloc-notes, changez la lettre et enregistrez. Vos touches sont gardées quand vous mettez le mod à jour.

**Vos propres sons (facultatif) :** mettez vos fichiers `.wav` dans `scripts/voltage_sons/perso`, dans le dossier du jeu : `garage` (la scène du garage), `armure`, `tir1` à `tir3`, `missile1` à `missile3`, `coeur_charge`, `coeur`, `turbo`, `souffle`, `retro`, `pose`, `impact`, `pas1` à `pas4` (les pas), `jambe1` à `jambe3` (le moteur des jambes). Ils passent avant ceux du mod.

Les sauvegardes du jeu se font toutes seules, sans vous sortir du robot : au sol, dès qu'il s'arrête. **Pour une mission, redevenez votre personnage avec Suppr.**
**Avant de sauvegarder à la main dans le menu pause, appuyez sur Suppr** pour redevenir votre personnage.

Pour changer la touche Suppr : `key=` dans la partie `[quick]` de `mods\VicePeds.ini`.

## Retirer
Fermez le jeu et double-cliquez sur **Desinstaller.cmd** (si votre build n'est pas trouvée, glissez son dossier dessus). Vos autres mods sont remis comme avant.

---

# English
Play as the robot in your game on PC, one key away.

**New in 1.4:**
- **Rebuilt armor.** Red and gold paint as smooth as a car body, sharper textures, no more black patches. The chest reactor lights up inside its own ring.
- **Blue-white flames** on the hands and feet, using the game's own rocket effect.
- **New flight.** Turbo kicks in two stages, then breaks the sound barrier high up or over water. The camera stays behind the robot, and it slows down by itself near the city so the scenery has time to load. The hover looks alive.
- **Walk while aiming.** Move in any direction while firing the laser.
- **Carry a car anywhere.** Walk with it, take off with it, and throw it in mid-air.
- **New power wheel** with key hints.
- **Straighter legs** when walking and flying, quieter footsteps and motors.
- **On-screen texts are in English** for everyone. The helmet view and the flame choice are gone.

**Already have the mod?** Get the new zip, close the game and run **Installer.cmd** again; your keys are kept.

This version was played on Tequila (native version). It has not been tried in game yet on VODKA or other builds: tell us how it goes in the [Issues](https://github.com/romsito000/Robot-VI/issues). The blue flames replace three of the game's images, so plane afterburners and rockets turn blue too.

**New in 1.2:** close combat (the robot rushes the enemy and chains five hits, ending with a lift and a ground slam) · helmet-style HUD (health, energy, power, speed, altitude, targets, hit counter) · new flight poses (straight body that banks as one, steady legs, palms pushing backward with the fingers pointing outward) · closer and wider camera at turbo for a real sense of speed · flames easier to see in daylight.

**Install:** you need a build of your game (VODKA, Tequila, larp...) and [ViceHook](https://github.com/0x000NULL/vicehook/releases); [VISE](https://github.com/letilav0/VISE/releases/latest) for the powers, then [VI Emotes](https://github.com/skicarver522/VI-Emotes/releases) for the flying animations. [Download Robot-VI.zip](https://github.com/romsito000/Robot-VI/raw/main/Robot-VI.zip), extract it, close the game, run **Installer.cmd**. It finds your builds and asks which one if there are several; if yours isn't found, drag its folder or `.exe` onto **Installer.cmd**. **Tequila (native version 1.0) has been tested in game with 1.4; VODKA and Tequila Classic 0.7.2 only with older versions of the mod**; the other builds (vodka-rdna, VODKA Continued, larp, larp-amd, LMB, Nerr, VIctory, VIctory Bogdy, Darner, Korok, MiniXS) are recognised by the installer, but the robot may not work there. **Which versions?** The latest of each: the installer doesn't ask for a specific one. Tested in game, with VI Emotes 2.0.1 and game 1.0.2.1: Tequila 1.0 (native version) with VISE 1.2.0 and ViceHook 0.36.0, on December 30, 2026; VODKA with VISE 0.9.7 and ViceHook 0.29.2. The latest VISE and ViceHook have not been tried yet on VODKA or on Tequila Classic.

### Manual install
For players who use other mods and want to choose where each file goes. **Not for Tequila**: it also needs a separate game folder, so use **Installer.cmd** there.

Install ViceHook, VISE and VI Emotes first, then close the game. **Back up your `mods` and `scripts` folders.** Then open `Robot-VI\fichiers\jeu` in the extracted zip:

| Copy the contents of | Into | What it adds |
| --- | --- | --- |
| `personnage\mods` | the `mods` folder that contains `ViceHook.dll` | the robot |
| `pouvoirs\mods` | the `mods` folder next to your build's exe (often the same one) | lasers and effects |
| `pouvoirs\scripts` | the `scripts` folder next to the exe | powers, HUD and sounds |
| `animations\scripts` | the same `scripts` folder | flight, walking, combat and garage animations |
| `flammes\mods` | the `mods` folder next to the exe | the blue flames (purple without it) |

Nothing goes into `plugins`. The `tequila` and `flammes-tequila` folders are only for Tequila.

Then add these lines at the end of `mods\VicePeds.ini` (create the file if it doesn't exist; if it already has a `[quick]` section, edit that one):
```ini
[quick]
key=46
character=Robot
save_every=60
```

**With other mods:**
- `VicePeds.asi`, `vicerpf_mods.dll` and `CustomCharacters.dll` may already be in your `mods` folder. The robot needs the versions from the zip: back up yours before replacing them.
- Your other characters in `mods\Custom Characters` can stay.
- Another mod that also replaces the game's outfit list can stop the robot from loading.
- **Robot not showing?** Check `mods\Custom Characters\loader\log.txt`. If it says the game folder wasn't found, write that folder's path (the one that contains `common.rpf`) in a file named `game.txt` in the same `loader` folder.

**Manual removal** (Desinstaller.cmd doesn't know about files you copied yourself):
1. Delete `mods\Custom Characters\Robot.character`, then start the game once and close it: this takes the robot out of the archives.
2. Delete the `scripts\voltage_sons` folder and the files starting with `voltage_` in `mods\stream\addon`, `scripts`, `scripts\lib` and `scripts\vi_emotes\poses`, and the three `robot_...dgtex` files in `mods\textures`.
3. Put back your copies of the three files in `mods`, and remove the `[quick]` lines.

**Tequila: robot not showing ("The game refused Robot") or crash at startup?** Get the latest Robot-VI.zip. Open the Tequila launcher once, choose your game and leave **Experimental: Native PC renderer** off (Classic, recommended); close the game **and** the launcher, run **Installer.cmd**, choose Tequila, then start Tequila as usual. The installer creates a `...-tequila-robot` folder next to your game and points Tequila to it. It is made almost entirely of hard links, so it looks huge but only takes a few dozen MB; your original game is not changed. Keep that folder. In the mod list, CustomCharacters off and xinputuap on is normal. The game must be on an NTFS drive. Run **Installer.cmd** again after a game update or after adding another character. **Desinstaller.cmd** undoes everything. **Purple flames?** A Tequila update can empty its `native` folder: run **Installer.cmd** again.
The native version works too with **VISE 1.1.0 or newer** (tested with 1.2.0), but Windows Defender may block `native\tequila.exe`, which Tequila builds on your PC ([reported to Tequila](https://github.com/recompdev/tequila/issues/117), not caused by this mod). Don't turn your antivirus off for it: stay on Classic until they fix it.
**Two robots, or your own character next to the robot?** On the native version, VISE can load the robot a second time. Get the latest Robot-VI.zip, close the game and the launcher, and run **Installer.cmd** again. It adds a small file in `packages\robot-vi-une-seule-fois`: keep it. The "declared native file is missing; skipped" line about it in `vise.log` is normal.

**Play (keyboard and mouse / pad):** **Del** turns you into the robot and back (on foot, on the ground) · **P** / R3 + D-pad right: powers on · **H** / R3 + D-pad down: fly, land · **right click then left click** / L2 then R2: aim, laser (you can walk while firing) · hold **Tab** then **1 to 6** / hold L1 + right stick: choose a power · aiming + **C** / L2 + L1: use it · aiming + **T** / L2 + R1: missiles · **left click** on foot / X (square): fight (keep pressing to chain the five hits), or punch a car away · **G** / R3 + R1: grab or put down a car or a person, in flight catch a plane; with a car you can walk, or take off with **H** · **left click** / R2: throw the car, on foot or in flight · **Space**, **Ctrl** / A, B: up, down · **Shift** / R1: turbo (hold it high up or over water to break the sound barrier) · **left or right twice** in flight: dodge · **J** / R3 + L1: laser brightness · **Ctrl + P** / R3 + L3: garage film scene · in flight **M** / R3 + X: volume.

**Change the keyboard keys:** edit `scripts/lib/voltage_touches.luau` in your build's folder and save. Updates keep your keys.

**Your own sounds (optional):** put your `.wav` files in `scripts/voltage_sons/perso` in the game folder, with the names above. They replace the mod's.
The game's saves happen by themselves once the robot stands still on the ground; you stay the robot. **For a mission, press Del to be your own character.** **Press Del before saving by hand in the pause menu.**
**Remove:** close the game, run **Desinstaller.cmd**.

## Crédits / Credits
- Personnage dans le jeu / character loading: a modified build of [VicePeds 1.0.6](https://github.com/FrosttysBots/VicePeds) (MIT). Changes: `sources/`.
- [ViceHook](https://github.com/0x000NULL/vicehook) (MIT), [MinHook](https://github.com/TsudaKageyu/minhook). Licences: `licences/`.
- Modèle 3D / 3D model: ["Iron Man"](https://sketchfab.com/3d-models/iron-man-69dde1ad49e94852984e3d83928efd65) by [Grant Riley](https://sketchfab.com/grandriley), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Modifié / changed: squelette, conversion pour le jeu, textures recalculées en 4K, peinture métallisée (rigged, converted, textures re-baked in 4K, metallic paint).
- Bruit de marche et son de la scène du garage / walking sound and garage scene sound: fournis par l'auteur du mod / supplied by the mod's author.
- Autres sons / other sounds: made for this mod, some from CC0 recordings: servomotors by [BigSoundBank](https://bigsoundbank.com/servomotor-1-45-1-s2907.html), [metal footsteps](https://opengameart.org/content/metal-footsteps-on-concrete) and [mech stomp](https://opengameart.org/content/mech-stomp-step-sound) from OpenGameArt.

**Gratuit, interdit à la vente / Free, not for sale.**
Mod de fan, non officiel : sans lien avec Marvel, Disney, Rockstar Games ou Take-Two. / Unofficial fan mod, not affiliated with or endorsed by Marvel, Disney, Rockstar Games or Take-Two.
