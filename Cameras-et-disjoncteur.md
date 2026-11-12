# Caméras de surveillance et disjoncteur (retirés)

> **Retirés du jeu le 12 novembre 2026** (journal 191, issue #154). Demande de Rahim : « il faut ducoup supprimer le concept des caméras dans les couloirs et au niveau des écrans, au final ça sert à rien ».

## Ce que voit le joueur maintenant

- Plus de caméras dans les couloirs, la cuisine et le stockage (boîtiers, supports et lumières infrarouges retirés).
- Le bureau de l'ancien poste de surveillance n'a plus d'écrans : il reste l'étagère (vide), l'enregistreur à LEDs, le clavier, la radio, le tabouret et l'horloge, en simple décor.
- Le boîtier électrique du mur est du bunker reste, sans levier ni voyant : il n'y a plus de disjoncteur à actionner.
- Le [tutoriel](Tutoriel) passe de 10 à 8 étapes ; la [version PC](Version-PC) n'affiche plus « Regarder la caméra » ni « Fermer l'écran ».

## Ce qui a été retiré

| Où | Quoi |
|---|---|
| `MainScene` (modifiée sans reconstruction) | 5 caméras `CCTV_Camera_01..05`, boîtiers et supports `CCTV_CameraMesh_*` / `CCTV_Mount_*`, lumières `Light_CCTV_IR_*` et `Light_Bunker_CCTV_Glow`, moniteurs `Bunker_CCTV_Monitor_*` avec cadres, dalles et voyants, 5e écran et vue plein écran (`MonitorStation`, `MonitorOverlay`), levier et voyant du disjoncteur, composant `Breaker` |
| Scripts | `CctvOverlay`, `CctvRoundRobin`, `MonitorStation`, `MonitorScreen`, `MonitorOverlayClose`, `Breaker` |
| Assets | shader `SAE501/CCTV`, `Assets/Generated/Feed_0..4.renderTexture`, `Screen_0..4.mat`, `Assets/Decor/Surveillance/Poste_Moniteur.fbx` |
| Générateur de scène | `RoomBuilder` : `BuildCameras`, `BuildMonitors`, `BuildExtraScreen`, `BuildBreaker` retirés, lumières `CCTV` ignorées ; objets du FBX ajoutés à `Assets/Editor/objets_retires.txt` |

Le script `Lever` reste (levier du générateur) ; son mode « sans ressort » ne sert plus.

**Testé** : compilation sans erreur, aucun « Missing script » (4 scènes et prefabs), captures du bureau et du boîtier avant / après, éclairage recuit. **Pas testé** : en mode Play, ni au casque.

---

## Historique (avant le retrait)

Le pupitre du bunker a **5 écrans** reliés à **5 caméras** : les 4 de la carte (couloir gauche, couloir droit, cuisine, stockage) et, depuis le 19 octobre, **CAM 05 EXTÉRIEUR SUD** (issue #103).

> État : testé dans l'éditeur Unity (écrans noirs au départ, levier abaissé → écrans allumés, image de la caméra 05, plein écran, contours corrigés le 9 octobre). Le geste de la main sur le levier a été simulé. **Pas encore testé au casque.**

## Disjoncteur

- Boîtier électrique sur le mur est du bunker (`Bunker_PowerBox_East`), avec un **levier** et un **voyant**.
- Au départ il est **coupé** : écrans noirs, voyant rouge, les caméras ne sont pas rendues (économie pour le Quest).
- **Levier physique** (issue #111, `Lever`) : attraper la boule rouge (grip) et **abaisser la main** jusqu'en bas : clac, voyant **vert**, les écrans s'allument. **Remonter** le levier jusqu'en haut coupe. Lâché entre les deux, il bascule vers la butée la plus proche. La main à plus de 50 cm de la boule lâche le levier.

## Caméra extérieure sud (issue #103)

- Au niveau 1, les zombies arrivent par les deux fenêtres sud : aucune des 4 caméras de la carte ne les montrait.
- `CCTV_Camera_05_Exterieur_Sud` : à 1,5 m de l'angle sud-ouest du bunker, à 2,6 m de haut, filmant le long du mur sud. On voit les **deux fenêtres** et le **point d'apparition extérieur**. Placement choisi par l'IA après 4 essais en capture (les autres étaient masqués par un tronc ou trop rasants).
- Le fichier Blender n'a que 4 écrans : `RoomBuilder.BuildExtraScreen` pose un **5e moniteur** sur le bureau de surveillance, à droite de l'écran 01.
- Avec 5 caméras rendues à tour de rôle, chaque écran est rafraîchi **~14 fois par seconde** au lieu de ~18.

![Point de vue de la caméra 05 (éclairage remonté pour la capture ; à l'écran, image verte en vision nocturne)](images/cam05_exterieur_sud.png)

## Écrans

- Image en **vision nocturne** (les couloirs sont très sombres) : luminosité remontée dans le shader `CCTV.shader` (gain 5), teinte verte.
- Une caméra est rendue par image, à tour de rôle (`CctvRoundRobin`), et seulement quand le disjoncteur est enclenché.
- Main sur un écran + grip : l'image passe en **plein écran** devant le joueur ; grip à nouveau pour fermer.

## Correctif du 9 octobre : forme jaune devant les écrans

Au casque, une grande forme jaune apparaissait devant les écrans. C'était le **contour** des écrans (voir [Contour des objets](Contour-des-objets)) : avec l'éclairage précalculé, les objets de la carte sont regroupés en un seul maillage au lancement (*static batching*) ; le contour entourait alors toute la carte (≈ 60 m). Les objets interactifs ne sont plus regroupés et le contour ignore tout maillage regroupé. Mesuré : contours des écrans 0,42 × 0,32 m.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Breaker.cs` | Disjoncteur (état selon le levier, voyant, `_CctvPower`) |
| `Assets/Scripts/Lever.cs` | Levier physique qui suit la main |
| `Assets/Editor/RoomBuilder.cs` | `BuildCameras` (dont la caméra 05), `BuildMonitors`, `BuildExtraScreen`, `BuildBreaker`, `MakeLever` |
| `Assets/Scripts/CctvRoundRobin.cs` / `MonitorScreen.cs` / `MonitorStation.cs` | Rendu des caméras, écrans, plein écran |
| `Assets/Shaders/CCTV.shader` | Image des écrans (vision nocturne, écran noir si coupé) |
