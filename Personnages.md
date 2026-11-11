# Personnages des joueurs

Corps des joueurs en multijoueur, ajouté le 10 novembre 2026 (branche `feature/multijoueur`). Modèles : pack « Survivalist character » de Slayver (Asset Store), 4 tenues.

## Ce que voient les joueurs

- Dans le **lobby**, chacun choisit son personnage avec les boutons **1 à 4** (CIVIL, ÉCLAIREUR, SOLDAT, TACTIQUE). Le personnage choisi apparaît en pied à gauche du panneau, et sa tenue est écrite sur la ligne du joueur. Le choix est gardé d'une partie à l'autre.
- En **partie**, les autres joueurs ont un corps complet : il marche ou court quand le joueur se déplace, regarde où il regarde, et ses bras suivent ses vraies mains. Quand une main tient un objet (pistolet, marteau, planche, chargeur, arme de mêlée), les doigts se referment et l'objet est visible dans la main.
- On ne voit pas son propre corps (seulement ses mains, comme en solo).

## Comment ça marche

Le pack ne fournit que les animations attente / marche / course. Un joueur n'a que 3 points suivis : la tête et les deux mains (casque et manettes en VR, caméra et mains flottantes en version PC). `PlayerAvatar` reconstruit le reste, de la même façon dans les deux modes :

| Partie du corps | Méthode |
|---|---|
| Jambes | Animator (attente → marche à 1,6 m/s → course à 4,5 m/s) selon la vitesse réelle de la tête |
| Corps | placé sous la tête ; tourne vers le regard au-delà de 25° ou en marche |
| Tête | l'os prend l'orientation du casque |
| Bras | cinématique inverse à deux os vers chaque main, coude vers le bas et l'extérieur |
| Mains | poignet orienté comme la manette ; doigts repliés à 18° au repos, 62° quand la main tient un objet |
| Pieds | jamais sous le sol : accroupi, les genoux plient |
| Taille | personnage mis à l'échelle de la taille debout du joueur (85 à 112 %) |

### Arme à feu tenue à la 3e personne (joueur en version PC)

En version PC, l'arme est placée comme une arme « vue FPS », collée à la caméra du joueur. Vu par l'autre joueur, le bras se repliait vers le visage et l'arme flottait. Quand un joueur PC tient une arme à feu dans la main droite, `PlayerAvatar.HoldGun` ignore donc ses mains suivies et pose le personnage comme dans Counter-Strike, avec une posture par type d'arme :

| Arme | Posture | Réglage (Inspector) |
|---|---|---|
| Pistolet (canon de moins de 40 cm) | tenu haut, à 25 cm devant le visage, deux mains, coudes pliés ; corps tourné de 18° | `pistolHold` |
| Fusil d'assaut (AK74) | bas contre le torse, crosse sous l'épaule droite, main gauche sous le garde-main ; corps tourné de 32°, buste penché de 8° | `rifleHold` |
| Fusil à lunette (à partir de 85 cm) | épaulé, lunette à hauteur de l'œil ; corps tourné de 42°, buste penché de 14° | `sniperHold` |

Règles communes :

- l'arme est placée par rapport aux yeux, canon dans l'axe du regard : elle monte et descend avec la visée ;
- le corps est de trois quarts (épaule gauche en avant), la tête reste dans l'axe du regard ;
- la colonne prend 60 % du tangage du regard (`spineShare`, ±70°) ;
- si le bras droit ne peut pas atteindre la poignée (visée très haute ou très basse), l'arme recule vers l'épaule ;
- la main de soutien est à demi fermée (35° par phalange) ; le chargeur tenu pendant le rechargement est posé dessus.

Le casque du joueur envoie un drapeau `desktop` avec sa pose (`NetPlayer`) ; au casque VR, le personnage suit toujours les vraies manettes.

Captures de contrôle : menu **SAE501 → Arène 1v1 → Captures tenue d'arme** (`Assets/Editor/AvatarPoseCaptures.cs`), images dans `docs/images/avatar/`.

Objet tenu : les objets ne sont pas partagés entre les casques. Le casque du joueur envoie le nom de l'objet tenu et sa pose dans la main ; les autres affichent une copie visuelle de l'objet du même nom de leur propre scène.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/PlayerAvatar.cs` | le corps animé |
| `Assets/Scripts/PlayerSkin.cs` | les 4 tenues, le choix enregistré |
| `Assets/Editor/SurvivalistBuilder.cs` | menu **SAE501 → Build Survivalist Skins** : textures 1024 ASTC sur Quest, matériaux URP, contrôleur, prefabs `Resources/Skins/Survivalist_1..4` |
| `Assets/Scripts/Net/NetPlayer.cs` | personnage, objet tenu, zones touchables (tête, torse) |
| `Assets/Scripts/Net/NetLobby.cs`, `MainMenuMulti.cs` | choix dans le lobby |

## Testé / pas testé

**Testé** : compilation ; tenue à la 3e personne d'un joueur PC rendue en image dans Alvéole 17 (pistolet, AK74 et sniper, visée droite, vers le haut, vers le bas) ; poses rendues en image pour les 4 tenues (pistolet tenu à deux mains, accroupi) ; lobby en mode Play dans l'éditeur (boutons, aperçu, tenue sur la ligne du joueur).

**Pas testé** : tenue à la 3e personne en vraie partie à 2 machines (recul et rechargement non animés sur l'avatar) ; à 2 joueurs (corps en mouvement, objet tenu dans la main), au casque, coût en images par seconde sur Quest (12 000 à 19 000 triangles par personnage).

## Limites connues

- Marteau, lampe et armes de mêlée d'un joueur PC gardent la tenue « bras vers l'objet vue FPS ».
- Pas d'animation de saut ni de mort : un joueur à terre devient gris, debout.
- Les objets animés par os (maillages « skinned ») ne sont pas copiés dans la main.
- Le pack n'est pas dans le dépôt git pour l'instant (214 Mo) : sans lui, les joueurs gardent l'avatar simple en cubes.
