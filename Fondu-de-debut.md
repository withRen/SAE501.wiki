# Fondu de début de partie

Ce que voit le joueur : au lancement d'une partie (depuis le menu, après « rejouer », ou en version PC), l'écran est noir un court instant puis l'image apparaît en douceur. Ça cache le moment où la scène se met en place.

![Fondu à mi-chemin](images/fondu_debut.png)

## Comment ça marche

1. `StartFade.cs` s'abonne au chargement des scènes au démarrage du jeu (rien à placer dans la scène, MainScene n'a pas besoin d'être reconstruite).
2. Quand une scène qui contient un `WaveManager` est chargée (la scène de jeu), il colle un voile noir devant la caméra du joueur (`HeadOverlay`, le même procédé que le fondu du menu et de l'écran de fin : un Canvas « Screen Space » ne se voit pas au casque).
3. Le voile reste noir, puis devient transparent (courbe douce), puis est supprimé.
4. Le temps utilisé est le temps réel : si le jeu est mis en pause tout de suite, le fondu continue.

| Valeur | Défaut | Rôle |
|---|---|---|
| `hold` | 0,3 s | noir complet au début |
| `duration` | 1,4 s | passage du noir à l'image |
| ordre d'affichage du voile | 4100 | sous les textes collés à la tête (4300) et le menu pause (4500) |

Pas de mouvement de caméra imposé : seule la luminosité change (confort VR).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/StartFade.cs` | Fondu de début |
| `Assets/Scripts/HeadOverlay.cs` | Quad collé à la caméra |

Testé en mode Play dans l'éditeur : voile créé au chargement de MainScene, opacité relevée pendant le fondu (0,99 puis 0,47, avec un fondu ralenti pour la capture). **Pas testé au casque.**
