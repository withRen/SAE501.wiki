# Portes

Les 4 portes de niveau sont de **vraies portes sur charnière** : on les ouvre en **tirant la poignée**.

Aspect : porte à 4 panneaux en bois peint écaillé, comme les portes du fichier Blender (texture faite par `Tools/blender/make_door_texture.py` à partir de `distressed_painted_planks`, couleur + relief, 512 x 1024). Les passages larges (couloir droit, stockage : plus de 1,6 m) montrent deux portes côte à côte sur le même battant. Poignée en métal.

> État : testé dans l'éditeur Unity (ouverture à la main, verrouillage, blocage par planche, porte forcée par un zombie). **Pas encore testé au casque.**

| Porte | Ouverte à partir du | Barricadable |
|---|---|---|
| Bunker ouest → couloir gauche (et cuisine) | niveau 2 | **oui** |
| Bunker est → couloir droit | niveau 2 | **oui** |
| Stockage | niveau 3 | non |
| Salle du générateur | niveau 4 | non |

- **Verrouillée** (niveau pas atteint) : la poignée ne répond pas, panneau rouge « VERROUILLÉ » (voir [Niveaux et vagues](Niveaux-et-vagues)).
- **Ouvrir** : main sur la poignée + grip, puis tirer : la porte suit la main autour de la charnière (0 à 100°). Grip à nouveau (ou main trop loin) : elle reste où elle est.
- **Barricader** (portes du bunker) : tant qu'une planche est posée sur l'ouverture, la porte ne s'ouvre plus.
- **Zombies** : une porte fermée découpe le NavMesh ; un zombie qui arrive devant la **frappe** et elle cède au bout de **3 coups**.

Fichiers : `Assets/Textures/Porte/` (texture), `Assets/Scripts/HingedDoor.cs` (porte), `ZoneGate.cs` (verrou par niveau), `Opening.cs` (planches de l'ouverture) ; construites par `RoomBuilder.Gate()`.
