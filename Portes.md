# Portes

Les 4 portes de niveau sont de **vraies portes sur charnière** : on les ouvre en **tirant la poignée**.

Aspect : porte à 4 panneaux en bois peint écaillé, comme les portes du fichier Blender (texture faite par `Tools/blender/make_door_texture.py` à partir de `distressed_painted_planks`, couleur + relief, 512 x 1024). Les passages larges (couloir droit, stockage : plus de 1,6 m) montrent deux portes côte à côte sur le même battant. Poignée en métal.

> État : testé dans l'éditeur Unity (ouverture à la main, verrouillage, blocage par planche, porte forcée par un zombie). **Pas encore testé au casque.**

| Porte | Se déverrouille à la fin de la | Barricadable |
|---|---|---|
| Bunker ouest → couloir gauche (et cuisine) | vague 1 | **oui** |
| Bunker est → couloir droit | vague 1 | **oui** |
| Stockage | vague 2 | non |
| Salle du générateur | vague 3 | non |

- **Verrouillée** : la poignée ne répond pas, panneau rouge « VERROUILLÉ … (ouverte après la vague N) » (voir [Niveaux et vagues](Niveaux-et-vagues#portes-de-zone)).
- **Déverrouillage** : dès que la vague se termine (tous les zombies morts), avant la pause ; un son de porte (`Assets/Resources/Audio/Porte_Deverrouillee.mp3`) joue une fois, entendu partout, et l'écran du bunker annonce « OUVERT : zone ». Testé en mode Play (vagues terminées par script) ; son non écouté, **pas testé au casque**.
- **Ouvrir** : main sur la poignée + grip, puis tirer : la porte suit la main autour de la charnière (0 à 100°). Grip à nouveau (ou main trop loin) : elle reste où elle est.
- **Barricader** (portes du bunker) : tant qu'une planche est posée sur l'ouverture, la porte ne s'ouvre plus.
- **Zombies** : une porte fermée découpe le NavMesh ; un zombie qui arrive devant la **frappe** et elle cède au bout de **3 coups**.

Fichiers : `Assets/Textures/Porte/` (texture), `Assets/Shaders/WorldText.shader` (panneaux), `Assets/Scripts/HingedDoor.cs` (porte), `ZoneGate.cs` (verrou par niveau), `WaveManager.cs` (déverrouillage en fin de vague, son), `Opening.cs` (planches de l'ouverture) ; construites par `RoomBuilder.Gate()`.

## Panneaux des portes (9 novembre 2026)

Journal 147. Le panneau rouge « VERROUILLÉ » (zone, contenu, vague d'ouverture) ne se voit plus à travers les murs, et il n'apparaît que quand le joueur s'approche de la porte.

| Règle | Valeur |
|---|---|
| Caché par les murs, portes, meubles | oui (test de profondeur normal) |
| Texte plein jusqu'à | 3,5 m de la caméra |
| Invisible au-delà de | 5 m (fondu entre les deux) |

Comment : avant, les textes utilisaient le matériau par défaut de la police (`GUI/Text Shader`), dessiné sans test de profondeur dans URP. Ils utilisent maintenant le shader `SAE501/WorldText` (matériau `Assets/Resources/WorldText.mat`) : le fondu est calculé dans le shader, sans script par image ni raycast (le moins coûteux sur Quest 3), en VR comme sur PC. Même matériau pour l'état du générateur et l'affichage de la radio. `WorldTextMaterial.cs` recopie la texture de la police quand Unity la reconstruit. Réglages : `_FadeNear` et `_FadeFar` dans `RoomBuilder.WorldTextMat()`.

**Testé** : captures dans l'éditeur (lisible à 1,6 m, estompé à 4,2 m, invisible à 6 m et derrière la porte). **Non testé** au casque.

> La porte de la salle du générateur a aussi une serrure : voir [Clé du générateur](Cle-du-generateur).

## Version PC : l'arme reste en main (journal 221, issue #168)

Avant, **E** sur une porte libérait la main droite pour tirer la poignée : le pistolet partait à la ceinture et la clé tombait. Maintenant la poignée est tirée par la **main libre** (droite, sinon gauche) ; si les deux mains sont prises (lampe + pistolet, lampe + clé), la porte **s'ouvre ou se ferme seule** (`HingedDoor.DriveTo`), sans rien lâcher. Porte barricadée ou verrouillée : rien ne se passe. Testé dans l'éditeur (deux mains prises : porte ouverte à 92°, clé et lampe gardées) ; pas testé : l'ouverture tirée par la main gauche en jeu réel.
