# Cinématiques : mort du joueur et fin d'évasion

Deux moments mis en scène autour de l'écran de [fin de partie](Fin-de-partie) : le joueur **s'effondre** quand il meurt, et une **vidéo de fin** montre sa fuite quand il gagne en mode Évasion.

> Mise à jour du 11 novembre (journal 176) : la fin d'évasion est intégrée à `feature/multijoueur` (VR et PC), déclenchée par le passage du portail du jardin, avec une **bande-son refaite** à partir des sons du jeu et de sons de grille CC0. La chute à la mort (`PlayerDeathFall`) n'a **pas** été reprise sur cette branche.
>
> État : testé dans l'éditeur Unity en mode Play (mort et lancement de la vidéo enregistrés image par image). **Pas testé au casque** : confort de la chute, taille et netteté de l'écran, lecture de la vidéo par le Quest. La bande-son n'a pas été écoutée par l'IA qui l'a générée.

## Ce que voit le joueur

### Mort

![Mort du joueur](images/mort-du-joueur.jpg)

1. Éclair rouge au dernier coup reçu.
2. La vue tombe jusqu'au sol (35 cm du sol) en 0,8 s, petit rebond et son sourd à l'impact, vibration des manettes.
3. Trois battements de cœur de plus en plus espacés ; les bords de la vue noircissent (effet tunnel), le voile rouge s'assombrit.
4. Après 2,6 s, fondu au noir et écran « VOUS ÊTES MORT » avec le bilan, comme avant.

Le joueur ne peut plus se déplacer, tourner ni s'accroupir pendant la chute.

### Victoire (mode Évasion)

![Les trois plans de la cinématique](images/cinematique-fin-plans.jpg)

Après le démarrage du générateur, le **portail du jardin** se déverrouille ; quand le joueur le **franchit**, fondu au noir complet, puis un **grand écran** s'allume dans le noir, face au joueur, et joue une vidéo de 20 s avec son :

| Plan | Durée | Ce qu'on voit |
|---|---|---|
| A, depuis la route | 0 – 6,5 s | Le survivant (combinaison de protection) sort du jardin en courant, passe la grille de sortie, qui claque derrière lui ; les zombies qui le poursuivent arrivent contre la grille |
| B, depuis le jardin | 6,5 – 14 s | Derrière les zombies qui frappent la grille fermée, le survivant s'éloigne sur la route et disparaît dans la nuit |
| C, face à la grille | 14 – 20 s | Gros plan : les zombies tapent contre les barreaux, la grille tremble ; fondu au noir |

À la **moitié** de la vidéo (10 s, plan des zombies contre la grille), l'écran « VICTOIRE » et le bilan apparaissent **par-dessus** la vidéo, qui continue derrière puis se fige juste avant son fondu au noir (son éteint en fondu). Une **gâchette** (clic ou espace au PC), après 2 s, fait apparaître le bilan tout de suite (journal 177). En mode survie il n'y a pas de victoire, donc pas de vidéo.

## Confort en VR

- **Mort** : la chute est seulement **verticale**, sans rotation de la tête (une rotation imposée rend malade au casque).
- **Fin** : la vidéo est une image plate sur un écran **fixe dans le monde**, posé à 3,2 m devant la tête au lancement ; la tête reste libre. Aucune caméra n'est déplacée à la place du joueur. Le décor, les mains et les zombies sont masqués pendant la vidéo : il ne reste que l'écran dans le noir, comme au cinéma.

## Comment ça marche

### Mort : `PlayerDeathFall`

`GameOverUI.Run` l'appelle avant son fondu au noir quand `PlayerHealth.Died` est déclenché.

| Réglage | Valeur | Rôle |
|---|---|---|
| `Duration` | 2,6 s | Durée avant le fondu au noir |
| `FallTime` | 0,8 s | Chute (accélérée, comme un corps qui s'effondre) |
| `EyesAboveGround` | 0,35 m | Hauteur des yeux à la fin de la chute |
| Voile rouge | alpha 0,5 → 0,15, puis rouge très sombre à 0,7 | Quad collé à la vue (file 4101, après le [vignettage](Vignettage-de-degats)) |
| Tunnel | dégradé radial, alpha 0 → 1 | Taillé d'après le champ de vision de la caméra pour couvrir les coins |

La chute déplace l'objet « Camera Offset » du XR Origin. Les `LocomotionProvider`, et `Crouch` sont désactivés. Les voiles sont retirés une fois l'écran tout noir (`PlayerDeathFall.Clear`). Le battement de cœur est généré par code (`ProcAudio.Heartbeat`).

### Fin : `EscapeVideo`

`GameOverUI.ShowVictory` passe `video: true` : après le fondu, `EscapeVideo.Play` :

1. charge `Resources/Cinematique/CinematiqueFin` (le MP4) ; sans fichier, rien n'est joué ;
2. crée un quad de 4,2 m de large (16:9) à 3,2 m devant la tête, sur le calque **30** ;
3. la caméra n'affiche plus que ce calque, sur fond noir ;
4. `VideoPlayer` vers une RenderTexture, son par un `AudioSource` non spatialisé ;
5. à la fin (ou à la gâchette) : tout est remis en place et le bilan s'affiche.

### Fabrication de la vidéo (Blender)

La vidéo est rendue hors du jeu, à partir de la vraie carte (`map_final_final.blend`, non modifiée) :

1. **Unity** : SAE501 → Cinématique → Exporter les poses pour Blender (`CinematicPoseExport`). Pour chaque modèle (survivant, zombie, cogneur) et chaque clip (sprint, course, marche, coups), Unity recale le clip Mixamo sur le squelette du modèle (avatar Humanoid) et écrit, image par image, la position et la rotation de chaque os. Fichiers dans `Tools/blender/cinematique/` (non versionnés, régénérables).
2. **Blender** : `Blender -b map_final_final.blend --python Tools/blender/cinematique_fin.py -- <dossier>` importe les modèles FBX du jeu avec leurs textures, rejoue les poses os par os (recalage Unity → Blender vérifié à 0,2 cm près), anime la grille (claque, puis tremble à chaque coup), ajoute deux lampadaires sur la route, trois caméras et les fondus, puis enregistre `cinematique_fin.blend`. Rendu : `Blender -b <dossier>/cinematique_fin.blend -a` (EEVEE, 1920 × 1080, 601 images, ~45 min sur le Mac).
3. **Montage de l'image** : `ffmpeg -framerate 30 -i images/f_%04d.png -c:v libx264 -pix_fmt yuv420p -crf 20 CinematiqueFin.mp4`.
4. **Son** (refait le 11 novembre) : `python3 Tools/blender/cinematique_son.py <video_entree.mp4> <video_sortie.mp4>` mixe la bande-son et remplace la piste audio sans réencoder l'image ; copier le résultat dans `Assets/Resources/Cinematique/`.

### Bande-son (journal 176)

L'ancienne bande-son était synthétisée (bruit filtré, sinusoïdes) et sonnait faux, surtout les coups sur la grille. Elle est remplacée par :

| Moment | Son | Origine |
|---|---|---|
| Tout le long | Thème du jeu (`Musique_Menu`), très bas au plan A, plus présent au plan C, éteint avec le fondu | jeu |
| La horde arrive, puis contre la grille | Râles `Zombie_Voix_1` (5 râles) et `_2`, hauteur et place variées, étouffés de loin au plan A | jeu |
| 3,6 s : la grille claque | « Gate Close and rattle » | Freesound 494823, CC0 |
| 5,4 - 20 s : les zombies secouent la grille | « Rattling at an iron gate », 8 passages enchaînés, deux couches décalées | Freesound 274766, CC0 |
| Corps contre la grille | `flesh_zombie_hit`, étouffé, très bas | jeu |

Niveau : -16 LUFS intégrés, crête limitée à -1,5 dB. Voir [Crédits des sons](Credits-des-sons).

### Le portail du jardin (`EscapeGate`)

Ajouté tout seul au chargement d'une scène qui contient `Garden_ExitGate_Left` (aucune reconstruction de la scène). À l'ouverture (`WaveManager.EscapeOpened`) : le cadenas tombe (cliquetis de grille), 0,7 s plus tard les battants pivotent de 95° vers le jardin en 1,6 s et cognent leurs butées (claquement), la lampe au-dessus du portail passe au vert et pulse. Les battants et le cadenas ne doivent pas être « Batching Static » : `PortailFer` retire ce drapeau. En multijoueur, l'hôte ouvre le portail pour tous ; un client qui le franchit prévient l'hôte, qui déclare la victoire.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/PlayerDeathFall.cs` | Animation de mort |
| `Assets/Scripts/EscapeVideo.cs` | Lecture de la vidéo de fin (VR et PC : HUD du PC masqué, musique coupée en fondu) |
| `Assets/Scripts/EscapeGate.cs` | Portail du jardin : ouverture, passage = victoire |
| `Assets/Scripts/WaveManager.cs` | Phase `Escape` (générateur activé), `PlayerEscaped` (victoire) |
| `Tools/sons_cc0/` | Sons de grille CC0 et leurs crédits |
| `Assets/Scripts/GameOverUI.cs` | Enchaîne mort ou vidéo, puis bilan |
| `Assets/Scripts/ProcAudio.cs` | Battement de cœur |
| `Assets/Resources/Cinematique/CinematiqueFin.mp4` | La vidéo (20 s, 10 Mo, Git LFS) |
| `Assets/Editor/CinematicPoseExport.cs` | Export des poses vers Blender |
| `Tools/blender/cinematique_fin.py`, `cinematique_son.py` | Scène, rendu et bande-son |

## Limites connues

- La course du survivant est le **sprint Mixamo du Coureur** : le projet n'a pas de course humaine, il court donc un peu penché. Ajouter une course Mixamo humaine, refaire l'export des poses et relancer le rendu.
- Le modèle du survivant (« Protective suit », `Assets/Protection_suite`) n'est pas encore dans le dépôt : seule la vidéo en a besoin, le jeu non.
- La vidéo montre la carte `map_final_final` : si la grille ou le jardin changent, il faut refaire le rendu.
- Le panneau du [tutoriel](Tutoriel), s'il est encore affiché, reste visible par-dessus l'écran de fin (défaut antérieur à ces cinématiques).
