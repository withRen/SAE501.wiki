# Vieux PC du poste de surveillance

Décor ajouté le 12 novembre 2026 à la demande de Rahim (issue [#171](https://github.com/withRen/SAE501/issues/171), journal des prompts, entrée 232). Voir aussi [Carte](Carte) et [Raccords du jardin](Raccords-du-jardin).

![Vieux PC de face](images/vieux_pc/pc_face.jpg)
![Vieux PC de biais](images/vieux_pc/pc_biais.jpg)

## Ce que voit le joueur

Sur le bureau du poste de surveillance qui était vide, un vieux PC des années 90 : écran cathodique beige jauni, clavier, tour avec lecteurs. L'écran affiche un terminal vert (« BUNKER-OS », « RESEAU EXTERIEUR … PERDU », « NE SORTEZ PAS LA NUIT ») et éclaire doucement le bureau en vert, avec un léger vacillement. C'est un décor : on ne peut pas s'en servir. Ce n'est pas un retour des écrans de caméras retirés (journal 191).

## Comment ça marche

| Élément | Détail |
|---|---|
| Modèle | `Tools/blender/vieux_pc.py` (Blender en ligne de commande) → `Assets/Decor/VieuxPC/Vieux_PC.fbx`, ~4 000 triangles, fait pour le projet |
| Matériaux | coque : `SinkEnamel` (plastique beige jauni) ; fentes : `RadioBlack` ; touches : `VieuxPC_Touches` ; écran : `VieuxPC_Ecran` (texture `Ecran_Terminal.png`, émissive) ; voyants : `VieuxPC_Led` |
| Lumière | point vert (0,45 ; 1 ; 0,6), temps réel, **sans ombres**, portée 1,4 m, intensité 0,35, au-dessus de l'écran ; `FlickerLamp` : souffle de ±4 %, baisse rare toutes les 12 à 30 s |
| Placement | `Assets/Editor/VieuxPC.cs`, sur `Bunker_Surveillance_Desk_West`, à droite de la lanterne, écran vers les tabourets ; collider boîte |
| Menu | **SAE501 → Scène → Vieux PC sur le bureau** (scène ouverte, sans reconstruction) ; aussi appelé par `RoomBuilder` |

## NavMesh après des déplacements faits à la main

Menu **SAE501 → Scène → Recuire le NavMesh (sans reconstruire)** (`NavBuilder.Recuire`) : recalcule le NavMesh des zombies et de la téléportation avec la même surface et les mêmes objets ignorés, l'enregistre dans `Assets/Generated/NavMesh_MainScene.asset` et sauve la scène. À relancer après chaque déplacement d'objet qui a un collider.

## Testé / pas testé

- Testé dans l'éditeur : captures, NavMesh recuit (2 103 → 2 111 triangles), points de contrôle sur le NavMesh.
- **Pas testé au casque** : vérifier que la lumière temps réel en plus ne fait pas passer sous 72 fps (elle est petite et sans ombres).
- Éclairage précalculé non recuit.
