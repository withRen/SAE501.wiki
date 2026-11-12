# Version PC (clavier + souris)

> Le jeu se joue aussi **sans casque**, au clavier et à la souris, dans les **mêmes scènes** que la version VR (Menu, MainScene).
> Le casque reste le mode **par défaut** : la version PC ne s'active que quand aucun casque n'est actif.

## Ce que voit et fait le joueur

- Vue à la première personne : la souris est **capturée** (curseur caché) et tourne la caméra ; un **réticule** au centre de l'écran montre où l'on vise.
- Le réticule s'ouvre et passe en **ambre** quand on vise quelque chose d'utilisable ; dessous, une aide indique la touche et l'action : « **E** Prendre le pistolet », « **E** Poser la planche », « **E** Maintenir : abaisser le levier », « **CLIC** Frapper (clouer) »… L'objet visé reçoit le liseré épais du [Contour des objets](Contour-des-objets), comme une main qui le survole au casque.
- Les objets tenus sont en **vue FPS** : arme en bas à droite tenue par la main droite (poing fermé, index sur la détente), lampe dans la main gauche en bas à gauche, marteau levé, planche tenue à plat en bas de l'écran. L'arme suit la caméra, se balance un peu à la marche et au mouvement de la souris, recule au tir et ne traverse pas les murs proches.
- En bas à droite : **munitions** du pistolet en main (orange sous 4 balles, rouge clignotant à vide), chargeur à la ceinture ou non, charge de la **lampe**.
- **F1** affiche la liste des touches ; un rappel discret « F1 · commandes » est en haut à gauche.
- **Échap** met en pause : la souris est libérée et sert de pointeur dans le [menu pause](Menus) (clic gauche pour valider). Au menu d'accueil, la caméra est fixe face au panneau et la souris est libre.

### Captures (éditeur, mode Play, version PC)

| | |
|---|---|
| ![Pistolet et lampe](images/pc_pistolet_lampe.jpg) | ![Marteau en main](images/pc_marteau.jpg) |
| Pistolet (main droite) et lampe allumée (main gauche), munitions en bas à droite | Marteau en main, aide « CLIC Frapper (clouer) » |
| ![Planche visée sur la fenêtre](images/pc_planche_fenetre.jpg) | ![Coup de marteau](images/pc_clouer.jpg) |
| Planche en main, fenêtre visée : elle se cale, « E Poser la planche » | Coup de marteau sur un clou (étape du tutoriel réussie) |
| ![Levier du disjoncteur](images/pc_levier.jpg) | ![Page COMMANDES, clavier](images/pc_page_commandes_clavier.jpg) |
| E maintenu : la main tient la boule du levier et l'abaisse | Page COMMANDES, onglet CLAVIER + SOURIS |

![Paramètres en version PC](images/pc_parametres.jpg)

## Commandes

| Touche (AZERTY) | Action |
|---|---|
| **Z Q S D** | Se déplacer (touches physiques W A S D : marche aussi en QWERTY) |
| **Souris** | Regarder, viser (réticule) |
| **Espace** | Sauter (petit saut du rig, comme le bouton A) |
| **Ctrl** (ou C) | S'accroupir (tant que la touche est enfoncée) |
| **E** | Interagir avec ce que vise le réticule : prendre un objet, poser la planche sur la fenêtre visée, ouvrir / fermer une porte, appuyer sur un bouton (radio), regarder une caméra (et refermer l'image) |
| **E maintenu** | Levier (disjoncteur, générateur) : la main abaisse le levier tant que E est tenu ; lâcher E lâche le levier |
| **Clic gauche** | Tirer (pistolet), frapper (marteau, pied-de-biche, hache), recharger la lampe (pile en main) ; croix du tutoriel |
| **Clic droit** (maintenu) | Viser au pistolet : l'arme vient au centre, le champ de vision se resserre un peu. Avec le sniper du duel : lunette plein écran, zoom × 5, souris plus lente ([Lunette du sniper](Lunette-du-sniper)) |
| **R** | Recharger : la main gauche prend le chargeur à la ceinture et l'insère sous la crosse |
| **1 / 2 / 3 / 4** | Pistolet / marteau / lampe (main gauche) / arme de mêlée ; une 2e pression range l'objet |
| **Molette** | Objet suivant / précédent (pistolet, marteau, arme de mêlée, mains vides) |
| **F** | Allumer / éteindre la lampe |
| **G** | Lâcher l'objet tenu devant soi (le pistolet et la lampe retournent à la ceinture) |
| **V** (maintenu) | Inspecter l'objet : il vient près du visage, le panneau d'[inspection](Inspection-des-objets) (balles, pile) s'affiche |
| **B** (maintenu) | Lancer la vague sans attendre la fin de la pause (comme le bouton B) |
| **Échap** | Pause (souris libre) ; Échap ou REPRENDRE pour revenir |
| **K** / **T** | [Tutoriel](Tutoriel) : tout passer / le revoir (au début d'une partie) |
| **F1** | Aide à l'écran |

La page **COMMANDES** des [menus](Menus) a deux onglets : MANETTES et **CLAVIER + SOURIS** (ouvert par défaut en version PC).

## Comment ça marche

1. **Choix de la version** (`DesktopMode`, au lancement, avant la 1re scène) :
   - sur le Quest (Android) : toujours la version casque ;
   - sur PC : si OpenXR a démarré et que l'affichage du casque tourne → version casque ; sinon → version PC ;
   - on peut forcer : argument de lancement `-pc` ou `-vr` ; dans l'éditeur, menu **SAE501 > Mode de jeu** (Automatique / Casque / PC) et **SAE501 > Jouer en version PC** (ouvre le menu d'accueil et lance le mode Play) ;
   - version PC choisie avec un casque branché (`-pc`) : OpenXR est coupé pour que la souris pilote la caméra.
2. **Le joueur** (`DesktopPlayer`, ajouté au XR Origin de chaque scène chargée, jamais au casque) : on garde le **même rig et les mêmes mains XRI** que dans le casque. Les objets, leviers, portes, boutons et armes reçoivent les mêmes événements (prise, utilisation) qu'avec les manettes : toutes les règles du jeu (portée de prise, ceinture, puits du chargeur, clous, planches, armes de mêlée) restent celles de la version VR.
   - Suivi du casque et des manettes coupé (`TrackedPoseDriver`), mains rallumées (`XRInputModalityManager` coupé) ; les boutons « prendre » et « utiliser » des mains sont envoyés par le script (`ManualValue`).
   - Prendre : la paume va sur l'objet visé (la règle de portée de `GrabGuard` reste vraie), puis l'objet glisse en 0,2 s jusqu'à sa place en vue FPS.
   - **Placement des mains** : pour chaque type d'objet, une pose est définie par rapport à la caméra (pistolet, lampe, marteau / mêlée, planche, petit objet). Le script calcule la position de la **manette** pour que l'accroche de la main tombe sur l'accroche de l'objet : la main serre donc la crosse ou le manche, exactement comme au casque.
   - **Tir** : le canon est tourné vers le point visé et `Pistol` tire depuis le **centre de l'écran** en version PC (`Pistol.AimRay`) : l'impact est toujours sous le réticule.
   - **Coup de marteau / d'arme** : armer, frapper, revenir (0,34 s). La tête de l'outil va jusqu'au point visé ; si un clou est à moins de 12 cm du réticule, elle va droit dessus. Les clous (`Nail`) et les zombies (`MeleeWeapon`) détectent ce coup comme au casque (vitesse et trajet de la tête).
   - **Planche** : en main, viser une fenêtre amène la planche sur l'emplacement libre visé (elle s'y cale, comme au casque) ; E la pose. Regarder ailleurs la décroche.
   - **Levier** : E maintenu → la main pousse la boule le long de son arc vers l'autre butée (160°/s). **Porte** : E → la main tire la poignée autour de la charnière jusqu'à 92 % de l'ouverture (ou referme) ; une planche posée la bloque toujours.
   - **Recharger** (R) : la lampe de la main gauche retourne à la ceinture, la main gauche prend le chargeur (ceinture, sinon un chargeur posé à portée) et le monte sous la crosse ; c'est le puits du pistolet (`MagWell`) qui l'insère, avec les mêmes règles (balles restantes rendues).
   - **Poche** (version PC seulement) : le marteau et l'arme de mêlée n'ont pas de holster ; rangés (2e pression, molette, prise d'un autre objet), ils sont cachés et suivent le joueur.
3. **Affichage** (`DesktopHud`, uGUI en surimpression) : réticule, aide, munitions, messages courts, aide F1. Caché en pause, à la fin de la partie et pendant l'image plein écran des caméras.
4. **Menus** (`MenuPointer`) : en version PC, pas de rayons ; le bouton sous le curseur s'allume, clic gauche pour valider (aucun clic pris en compte pendant la 1re demi-seconde d'un menu).
5. **Textes** : le [Tutoriel](Tutoriel), les panneaux d'étapes, l'écran de fin (« Clic : rejouer »), l'aide des menus utilisent les touches PC (`DesktopMode.Text(texteVR, textePC)`).

## Réglages

| Réglage | Où | Valeurs |
|---|---|---|
| Sensibilité de la souris | PARAMÈTRES > SOURIS ET AFFICHAGE (version PC) | ×0,5 · ×0,75 · **×1** · ×1,25 · ×1,5 · ×2 |
| Souris inversée | idem | **NON** · OUI |
| Champ de vision (vertical) | idem | 60° · **70°** · 80° · 90° |
| VSync | idem | NON · **OUI** |
| Limite FPS | idem (grisée si VSync = OUI) | **SANS** · 60 · 72 · 90 · 144 · 240 |
| Visée au pistolet | code (`DesktopPlayer`) | champ de vision × 0,8 |
| Portée d'interaction | `DesktopPlayer.reach` | 2,2 m |
| Vitesse de marche | celle du rig XRI (`ContinuousMoveProvider`) | 2,5 m/s (moitié accroupi) |
| Pente de la caméra | code | ±85° |

Au casque, la section « CONFORT VR » reste à sa place ; ces réglages n'y apparaissent pas. Téléportation et bords sombres sont ignorés en version PC.

### Images par seconde (VSync et limite FPS)

![VSync et limite FPS dans les paramètres (version PC)](images/pc_vsync_fps.png)

On a gardé ce que Unity propose de base, sans module en plus :

- **VSync = OUI** : `QualitySettings.vSyncCount = 1`. Le jeu suit la fréquence de l'écran (60, 144, 240 Hz…), sans déchirement de l'image. Unity **ignore** alors `Application.targetFrameRate` : la ligne Limite FPS est grisée (on ne peut pas cliquer dessus).
- **VSync = NON** : `vSyncCount = 0` et `Application.targetFrameRate` = la limite choisie (60, 72, 90, 144 ou 240), ou -1 pour **SANS** limite. 240 et non 244 : 240 Hz est la fréquence réelle des écrans rapides.
- Les deux réglages sont enregistrés (`PlayerPrefs` `sae501.vsync`, `sae501.fpscap`) et appliqués à chaque scène chargée et dès qu'on clique (`GameSettings.ApplyFrameRate`).
- **Au casque** (Quest, ou PC avec casque) : rien n'est appliqué et les lignes n'apparaissent pas. C'est le runtime XR (OpenXR / Meta) qui cadence l'image sur l'écran du casque (72 Hz sur le Quest, objectif de la SAÉ) et il ignore VSync et `targetFrameRate`. Un choix 72 / 90 / 120 Hz au casque serait possible avec le SDK Meta, mais il n'a pas été ajouté : au-dessus de 72 Hz, le Quest 3 risque de ne plus tenir la cadence avec la scène actuelle.

## Fichiers

- `Assets/Scripts/Desktop/DesktopMode.cs` : choix de la version, ajout du joueur PC à chaque scène, `DesktopMode.Text`.
- `Assets/Scripts/Desktop/DesktopPlayer.cs` : caméra, déplacement, interactions, placement des mains et des objets.
- `Assets/Scripts/Desktop/DesktopHud.cs` : réticule, aide, munitions, aide F1.
- `Assets/Editor/DesktopModeMenu.cs` : menus SAE501 > Mode de jeu, Jouer en version PC.
- Cas « version PC » dans le code partagé (aucun effet au casque) : `Pistol` (tir depuis le centre de l'écran), `VRInput` (clic gauche, B), `Crouch` (Ctrl), `MenuPointer` (souris), `TutorialSkipCross` (réticule + clic), `InteractableOutline` (objet visé), `InspectHud` (touche V), `ClickGrab`, `GameSettings` (souris, champ de vision, VSync et limite FPS, pas de téléportation), `AmberMenu` / `AmberMenuControls` (réglages, onglet clavier), `Tutorial`, `TutorialBoard`, `GameOverUI`, `MainMenu`, `PauseMenu` (textes).

## Ce qui est testé (éditeur, mode Play, sans casque)

Scénario automatique en mode Play, version PC forcée, scène MainScene pendant le tutoriel, puis menu d'accueil, avec captures :

- marche ZQSD, accroupi (Ctrl), pause par Échap (souris libérée) et reprise (souris recapturée) ;
- pistolet sorti de la ceinture (1), 2 tirs (12 → 10), visée au clic droit, rechargement R (10 → 12, chargeur de la ceinture inséré par le puits du pistolet) ;
- lampe dans la main gauche (3) et allumée (F) avec le pistolet dans la droite ; rangement des deux à la ceinture ;
- marteau pris sur l'établi (E), rangé en poche en prenant une planche, ressorti avec 2 ;
- planche prise sur le râtelier (E), posée sur une fenêtre visée (E) : état « posée » ;
- disjoncteur : E maintenu → levier en bas, caméras allumées ; écran de surveillance ouvert puis refermé avec E ; radio : aide « Appeler un ravitaillement » ;
- porte de zone déverrouillée : E → ouverte à 93° ;
- menu d'accueil : caméra fixe, souris libre ; pages COMMANDES (onglet clavier) et PARAMÈTRES (souris, champ de vision).

## Ce qui n'est pas testé

- **Au casque** : rien n'a été essayé au casque après ce changement. Le code VR n'est pas modifié (seulement des cas « si version PC »), mais la détection automatique du casque (Link / Air Link sur PC) n'a pas été vérifiée avec un vrai casque.
- Une vraie partie complète au clavier (vagues de zombies, mort, victoire) n'a pas été jouée à la main ; les touches ont été simulées par script.
- Build Windows / macOS : non fait (seul le mode Play de l'éditeur a été testé).
- VSync et limite FPS (11 novembre 2026) : seule la page a été vérifiée (capture de l'éditeur, hors mode Play). L'effet réel sur le nombre d'images par seconde n'a pas été mesuré dans un build Windows ; dans l'éditeur, la vue Game a son propre réglage VSync.

## Limites connues

- Pas de modèle de corps : seules les mains et l'objet tenu sont visibles.
- Les mains sont celles du casque (modèle « Animated Hands ») : grosses quand l'arme est au centre (visée).
- Le marteau et l'arme de mêlée rangés en « poche » sont une facilité de la version PC (au casque, ils restent là où on les pose).
- Histoire : une première version PC (scène `MainScene_PC`, journal 129) avait été retirée le 22 octobre 2026 (branche `archive/version-pc`) ; celle-ci la remplace, dans les mêmes scènes que le casque.
