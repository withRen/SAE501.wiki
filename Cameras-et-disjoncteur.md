# Caméras de surveillance et disjoncteur

Le pupitre du bunker a **4 écrans** reliés aux **4 caméras** de la carte (couloir gauche, couloir droit, cuisine, stockage).

> État : testé dans l'éditeur Unity (écrans noirs au départ, levier, images, plein écran, contours corrigés le 9 octobre). **Pas encore testé au casque.**

## Disjoncteur

- Boîtier électrique sur le mur est du bunker (`Bunker_PowerBox_East`), avec un **levier** et un **voyant**.
- Au départ il est **coupé** : écrans noirs, voyant rouge, les caméras ne sont pas rendues (économie pour le Quest).
- Main sur le boîtier + **grip** : le levier bascule, voyant **vert**, petit bourdonnement, les écrans s'allument. Un nouvel appui coupe.

## Écrans

- Image en **vision nocturne** (les couloirs sont très sombres) : luminosité remontée dans le shader `CCTV.shader` (gain 5), teinte verte.
- Une caméra est rendue par image, à tour de rôle (`CctvRoundRobin`), et seulement quand le disjoncteur est enclenché.
- Main sur un écran + grip : l'image passe en **plein écran** devant le joueur ; grip à nouveau pour fermer.

## Correctif du 9 octobre : forme jaune devant les écrans

Au casque, une grande forme jaune apparaissait devant les écrans. C'était le **contour** des écrans (voir [Contour des objets](Contour-des-objets)) : avec l'éclairage précalculé, les objets de la carte sont regroupés en un seul maillage au lancement (*static batching*) ; le contour entourait alors toute la carte (≈ 60 m). Les objets interactifs ne sont plus regroupés et le contour ignore tout maillage regroupé. Mesuré : contours des écrans 0,42 × 0,32 m.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Breaker.cs` | Disjoncteur (levier, voyant, son, `_CctvPower`) |
| `Assets/Scripts/CctvRoundRobin.cs` / `MonitorScreen.cs` / `MonitorStation.cs` | Rendu des caméras, écrans, plein écran |
| `Assets/Shaders/CCTV.shader` | Image des écrans (vision nocturne, écran noir si coupé) |
