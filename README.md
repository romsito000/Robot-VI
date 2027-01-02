# Robot VI

Jouez en robot dans votre jeu sur PC : sortez votre téléphone, appelez l'armure, entrez dedans. **[English guide below](#english)** · **[Install by hand / Installer à la main](MANUAL-INSTALL.md)**

## Nouveautés de la version 1.6
**Un seul mod à installer : [VISE](https://github.com/letilav0/VISE/releases/latest).** Le robot n'a plus besoin de **ViceHook** ni de **VI Emotes**. Si vous les avez pour d'autres mods, gardez-les : ils ne gênent pas.

**L'armure vient à vous.**
- **Pour la mettre :** à pied, sortez le téléphone du jeu et ouvrez l'appli **Armour**. L'armure tombe du ciel et s'ouvre ; approchez-vous, votre personnage entre dedans. Ça marche partout dans la ville, et les pouvoirs s'allument tout seuls.
- **Pour en sortir :** au sol, tenez **Triangle / Y** (**F** au clavier) une demi-seconde. L'armure s'ouvre, vous en sortez, et elle s'envole.
- Sous un toit, ou s'il n'y a pas assez de place, l'armure se met ou s'enlève directement.

**Nos propres animations.** Le vol, le combat, la marche et toutes les scènes sont les mêmes qu'avant, mais c'est le mod qui les joue lui-même.

**Et aussi :**
- viser ne déclenche plus « Narguer » sur les passants ;
- l'armure fait moins de bruit ;
- le robot ne tremble plus à l'écran quand il vole vite ;
- quand le jeu sauvegarde tout seul, il enregistre toujours votre vrai personnage ;
- la touche **Suppr** ne sert plus.

**Vous avez déjà le mod ?** Prenez le nouveau zip, fermez le jeu et relancez **Installer.cmd**. Il retire lui-même ce qui ne sert plus, et vos touches sont gardées. **Si vous avez Tower VI, prenez aussi [la 1.4](https://github.com/romsito000/Tower-VI/releases/latest).**

<details><summary>Les versions d'avant</summary>

- **1.5** : la scène du premier vol (**Ctrl + O**), 3 min 25 de cinéma dans le jeu, avec [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest).
- **1.4.1** : installateur en anglais aussi, prise en charge de VISE installé par le launcher Tequila, guide pour installer à la main.
- **1.4** : armure refaite, flammes blanc-bleu, nouveau vol, marche en visant, voiture portée et lancée en vol, nouvelle roue des pouvoirs.
- **1.2** : combat au corps à corps, affichage du casque, nouvelles poses de vol.
</details>

## Installer
**Avant de commencer**, il vous faut :
- une **build de votre jeu** (VODKA, Tequila, larp...), avec le jeu en **1.0.2.1** ;
- **[VISE](https://github.com/letilav0/VISE/releases/latest)** : prenez le fichier `VISE-Runner-Bundle-...-windows-x64.zip`.

**Ensuite :**
1. **[Téléchargez Robot-VI.zip](https://github.com/romsito000/Robot-VI/raw/main/Robot-VI.zip)**.
2. Clic droit sur le zip > **Extraire tout**. Ne lancez rien depuis l'intérieur du zip.
3. **Fermez le jeu.** Sur Tequila, fermez aussi son launcher.
4. Ouvrez le dossier extrait et double-cliquez sur **Installer.cmd**. Il cherche vos builds et montre ce qu'il a trouvé : choisissez celle où vous jouez.
5. Lancez le jeu. À pied, sortez votre téléphone et ouvrez l'appli **Armour**. Une fois dans l'armure, appuyez sur **H** pour voler.

**Votre build n'est pas trouvée ?** Cliquez sur **Autre dossier...**, ou glissez son dossier (ou son `.exe`) sur **Installer.cmd**. Vous préférez tout placer vous-même ? Voici le **[guide pour installer à la main](MANUAL-INSTALL.md)**.

| Build | État |
| --- | --- |
| **Tequila**, version native 1.0 | la 1.6 y est testée en jeu ; lisez [la partie Tequila](#tequila) |
| **VODKA**, **Tequila** Classic 0.7.2 | testées en jeu avec des versions plus anciennes du mod, pas encore avec la 1.6 |
| vodka-rdna, VODKA Continued, larp (LarpCity, CNF), larp-amd, larp-more-better (LMB), Nerr, VIctory, VIctory Bogdy, Darner, Korok, MiniXS | reconnues par l'installateur, **pas testées en jeu** : le robot peut ne pas marcher |
| Une autre build | acceptée si VISE y est ; pas testée |

Si ça ne marche pas sur votre build, **Desinstaller.cmd** retire le mod, et dites-le-nous dans les [Issues](https://github.com/romsito000/Robot-VI/issues).

**Quelle version de VISE ?** Prenez la dernière. La 1.6 a été testée en jeu avec **VISE 1.3.0** et **1.2.5**, les 1er et 2 janvier 2027. Une version d'avant la 1.0 est trop ancienne : l'installateur vous le dit. Évitez la 1.2.1 sur Tequila : les lasers peuvent y rester invisibles.

Les flammes bleues remplacent trois images du jeu : les réacteurs des avions et les roquettes deviennent bleus aussi.

## Tequila
**Le robot n'apparaît pas, ou le jeu plante au démarrage ?** Téléchargez la dernière version de Robot-VI.zip et relancez l'installation :
1. Ouvrez une fois le launcher Tequila et choisissez votre jeu.
2. Fermez le jeu **et** le launcher.
3. Double-cliquez sur **Installer.cmd** et choisissez Tequila. Puis lancez Tequila comme d'habitude.

L'installateur s'occupe du reste :
- il crée, à côté de votre jeu, un dossier `...-tequila-robot` que Tequila utilise à la place. Ce sont presque tous des liens vers vos fichiers : il paraît énorme mais ne prend que quelques dizaines de Mo. **Votre jeu d'origine n'est pas modifié**, et ce dossier est à garder ;
- dans la liste des mods, **CustomCharacters est désactivé et xinputuap est activé : c'est normal**, laissez-les comme ça.

**Windows Defender bloque la version native ?** Il peut bloquer `native\tequila.exe`, le programme que Tequila fabrique sur votre PC : [le problème est signalé à Tequila](https://github.com/recompdev/tequila/issues/117) et ne vient pas de ce mod. Ne désactivez pas votre antivirus pour ça : dans le launcher, décochez **Experimental: Native PC renderer** pour jouer en Classic en attendant leur correction.

Le jeu doit être sur un disque NTFS (le cas habituel sous Windows). Si vous mettez à jour le jeu, ou si vous ajoutez un autre personnage, relancez **Installer.cmd**. **Desinstaller.cmd** retire tout et redonne à Tequila votre dossier d'origine.

**Les flammes sont violettes ?** Une mise à jour de Tequila peut vider son dossier `native` : relancez **Installer.cmd**.

<details><summary>Pourquoi un deuxième dossier du jeu ? (pour les curieux)</summary>

Tequila charge les mods après le jeu, sauf quelques noms réservés : `vicerpf_mods.dll` arrive trop tard pour ajouter le robot. Sous le nom `xinputuap.dll`, il arrive à temps, mais Tequila lit aussi `common.rpf` directement dans le dossier du jeu : il cherche alors dans l'archive d'origine des données qui ne sont que dans la nouvelle, et plante (`source range past EOF`, `0x80000003`). Avec un dossier du jeu qui contient déjà les archives refaites, les deux lisent la même chose. `CustomCharacters.dll` est mis de côté, car il prendrait ces archives pour celles d'un autre mod et retirerait le robot.
</details>

## Jouer
| Clavier-souris | Manette | Effet |
| --- | --- | --- |
| **Appli Armour** du téléphone | pareil | appeler l'armure (à pied, au sol) ; l'ouvrir en robot : en sortir |
| **F** tenu une demi-seconde | Triangle / Y tenu | sortir de l'armure, au sol |
| **P** | R3 + croix droite | éteindre ou rallumer les pouvoirs (ils s'allument avec l'armure) |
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
| **Ctrl + O**, au sol, pouvoirs activés | R3 + Y | la scène du premier vol, 3 min 25 (il faut [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest)) ; refaire la touche l'arrête |
| **M**, en vol | R3 + X | volume des sons |

**Changer les touches du clavier :** ouvrez `scripts/lib/voltage_touches.luau` (dans le dossier de votre build) avec le Bloc-notes, changez la lettre et enregistrez. Vos touches sont gardées quand vous mettez le mod à jour.

**Vos propres sons (facultatif) :** mettez vos fichiers `.wav` dans `scripts/voltage_sons/perso`, dans le dossier du jeu : `garage` (la scène du garage), `armure`, `tir1` à `tir3`, `missile1` à `missile3`, `coeur_charge`, `coeur`, `turbo`, `souffle`, `retro`, `pose`, `impact`, `pas1` à `pas4` (les pas), `jambe1` à `jambe3` (le moteur des jambes). Ils passent avant ceux du mod.

**Les sauvegardes :** celles que le jeu fait tout seul attendent que le robot soit au sol et à l'arrêt ; vous restez dans l'armure. **Avant de sauvegarder à la main dans le menu pause, ou de commencer une mission, sortez de l'armure.**

## Retirer
Fermez le jeu et double-cliquez sur **Desinstaller.cmd** (si votre build n'est pas trouvée, glissez son dossier dessus). Vos autres mods ne changent pas.

---

# English
Play as the robot in your game on PC: take out your phone, call the armor, step in. **[Install by hand](MANUAL-INSTALL.md)**

## New in 1.6
**Only one mod to install: [VISE](https://github.com/letilav0/VISE/releases/latest).** The robot no longer needs **ViceHook** or **VI Emotes**. If you have them for other mods, keep them: they do no harm.

**The armor comes to you.**
- **To put it on:** on foot, take out the in-game phone and open the **Armour** app. The armor drops from the sky and opens; walk up to it and your character steps in. It works anywhere in the city, and the powers turn on by themselves.
- **To get out:** on the ground, hold **Triangle / Y** (**F** on keyboard) for half a second. The armor opens, you step out, and it flies away.
- Under a roof, or without enough room, the armor goes on or comes off directly.

**Our own animations.** Flying, fighting, walking and every scene look the same as before, but the mod now plays them itself.

**Also:**
- aiming no longer makes your character taunt passers-by;
- the armor is quieter;
- the robot no longer shakes on screen when flying fast;
- when the game saves by itself, it always saves your real character;
- the **Del** key is no longer used.

**Already have the mod?** Get the new zip, close the game and run **Installer.cmd** again. It removes what is no longer needed, and your keys are kept. **If you have Tower VI, get [1.4](https://github.com/romsito000/Tower-VI/releases/latest) too.**

## Install
**You need** a build of your game (VODKA, Tequila, larp...) with game version **1.0.2.1**, and **[VISE](https://github.com/letilav0/VISE/releases/latest)** (the `VISE-Runner-Bundle-...-windows-x64.zip` file).

1. **[Download Robot-VI.zip](https://github.com/romsito000/Robot-VI/raw/main/Robot-VI.zip)**.
2. Right-click the zip > **Extract All**. Don't run anything from inside the zip.
3. **Close the game.** On Tequila, close its launcher too.
4. Open the extracted folder and double-click **Installer.cmd**. It shows the builds it found: choose the one you play on. If yours isn't there, click **Other folder...** or drag its folder or `.exe` onto **Installer.cmd**.
5. Start the game. On foot, take out your phone and open the **Armour** app. Once inside the armor, press **H** to fly.

**Tested in game:** 1.6 on **Tequila 1.0 (native version)** with **VISE 1.3.0** and **1.2.5**, on January 1 and 2, 2027. VODKA and Tequila Classic 0.7.2 were only tested with older versions of the mod. The other builds (vodka-rdna, VODKA Continued, larp, larp-amd, LMB, Nerr, VIctory, VIctory Bogdy, Darner, Korok, MiniXS) are recognised by the installer, but the robot may not work there. Tell us how it goes in the [Issues](https://github.com/romsito000/Robot-VI/issues).

**Which VISE?** Take the latest one. 1.6 was tested in game with **1.3.0** and **1.2.5**. Versions before 1.0 are too old, and the installer tells you. Avoid 1.2.1 on Tequila: the laser beams can stay invisible.

The blue flames replace three of the game's images, so plane afterburners and rockets turn blue too.

## Tequila (English)
**Robot not showing, or crash at startup?** Get the latest Robot-VI.zip. Open the Tequila launcher once and choose your game; close the game **and** the launcher, run **Installer.cmd**, choose Tequila, then start Tequila as usual. The installer creates a `...-tequila-robot` folder next to your game and points Tequila to it. It is made almost entirely of hard links, so it looks huge but only takes a few dozen MB; your original game is not changed. Keep that folder. In the mod list, CustomCharacters off and xinputuap on is normal. The game must be on an NTFS drive. Run **Installer.cmd** again after a game update or after adding another character.

**Windows Defender blocks the native version?** It may block `native\tequila.exe`, which Tequila builds on your PC ([reported to Tequila](https://github.com/recompdev/tequila/issues/117), not caused by this mod). Don't turn your antivirus off for it: untick **Experimental: Native PC renderer** in the launcher and play on Classic until they fix it.

**Purple flames?** A Tequila update can empty its `native` folder: run **Installer.cmd** again.

## Play
| Keyboard and mouse | Pad | What it does |
| --- | --- | --- |
| **Armour** app on the phone | same | call the armor (on foot, on the ground); as the robot: get out |
| hold **F** for half a second | hold Triangle / Y | get out of the armor, on the ground |
| **P** | R3 + D-pad right | powers off or on again (they turn on with the armor) |
| **H** | R3 + D-pad down | fly, land |
| **Right click**, then **left click** | L2, then R2 | aim, then fire the laser; you can walk while firing |
| hold **Tab**, then **1 to 6** | hold L1, then right stick | choose a power |
| **C** while aiming | L2 + L1 | use the chosen power |
| **T** while aiming | L2 + R1 | missiles |
| **Left click**, on foot, not aiming | X / square | fight: keep pressing to chain the five hits; in front of a car: punch it away |
| **G** | R3 + R1 | grab or put down a car or a person; with a car you can walk, or take off with **H** |
| **Left click**, carrying a car | R2 | throw it, on foot or in flight |
| **Space** / **Ctrl**, in flight | A / B | up / down |
| **Shift**, in flight | R1 | turbo: hold it high up or over water to break the sound barrier |
| **Left or right twice**, in flight | flick the left stick twice | dodge |
| **G** in flight, a plane ahead | R3 + R1 | fly to it and hold on to its back; Space / A: jump off; Shift / R1: jump off and blow it up |
| **J** | R3 + L1 | laser brightness |
| **Ctrl + P**, on foot, standing still | R3 + L3 | garage film scene, 22 s |
| **Ctrl + O**, on the ground, powers on | R3 + Y | first flight scene, 3 min 25 s (needs [Tower VI](https://github.com/romsito000/Tower-VI/releases/latest)) |
| **M**, in flight | R3 + X | sound volume |

**Change the keyboard keys:** edit `scripts/lib/voltage_touches.luau` in your build's folder and save. Updates keep your keys.

**Your own sounds (optional):** put your `.wav` files in `scripts/voltage_sons/perso` in the game folder, with the names listed in the French part above. They replace the mod's.

**Saves:** the ones the game makes by itself wait until the robot stands still on the ground; you stay in the armor. **Get out of the armor before saving by hand in the pause menu, and before a mission.**

**Remove:** close the game and run **Desinstaller.cmd**. Your other mods don't change.

## Crédits / Credits
- Chargement du personnage / character loading: CustomCharacters and vicerpf, from [VicePeds 1.0.6](https://github.com/FrosttysBots/VicePeds) (MIT).
- `voltage_heros.asi` : d'après / based on VicePeds and [ViceHook](https://github.com/0x000NULL/vicehook) (MIT), with [MinHook](https://github.com/TsudaKageyu/minhook). Licences: `licences/`.
- Modèle 3D / 3D model: ["Iron Man"](https://sketchfab.com/3d-models/iron-man-69dde1ad49e94852984e3d83928efd65) by [Grant Riley](https://sketchfab.com/grandriley), [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Modifié / changed: squelette, conversion pour le jeu, textures recalculées en 4K, peinture métallisée, découpe en plaques (rigged, converted, textures re-baked in 4K, metallic paint, cut into plates).
- Bruit de marche, son de la scène du garage et musique de la scène du premier vol / walking sound, garage scene sound and first flight music: fournis par l'auteur du mod / supplied by the mod's author.
- Autres sons / other sounds: made for this mod, some from CC0 recordings: servomotors by [BigSoundBank](https://bigsoundbank.com/servomotor-1-45-1-s2907.html), [metal footsteps](https://opengameart.org/content/metal-footsteps-on-concrete) and [mech stomp](https://opengameart.org/content/mech-stomp-step-sound) from OpenGameArt.

**Gratuit, interdit à la vente / Free, not for sale.**
Mod de fan, non officiel : sans lien avec Marvel, Disney, Rockstar Games ou Take-Two. / Unofficial fan mod, not affiliated with or endorsed by Marvel, Disney, Rockstar Games or Take-Two.
