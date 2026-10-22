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

Fichiers : `Assets/Textures/Porte/` (texture), `Assets/Scripts/HingedDoor.cs` (porte), `ZoneGate.cs` (verrou par niveau), `WaveManager.cs` (déverrouillage en fin de vague, son), `Opening.cs` (planches de l'ouverture) ; construites par `RoomBuilder.Gate()`.
