# Radio de ravitaillement

Une radio fixée au mur du bunker permet de commander **un chargeur plein** une fois par vague. Il arrive dans une caisse qui tombe par le trou du toit au-dessus de l'établi. Fonction proposée par Al Amine (PR #131), intégrée le 20 octobre 2026.

## Ce que voit et fait le joueur

1. La radio est sur un mur latéral du bunker, près de l’établi (étagère, écran, antenne, bouton rouge qui clignote, étiquette « APPEL »).
2. Le joueur prend le bouton rouge (grip). La radio répond par deux bips sur un grésillement, l'écran passe au vert : « REÇU · CAISSE DANS 30 s ».
3. À la fin du compte à rebours, un souffle arrive d'en haut, puis une caisse vert olive tombe par le trou du toit côté établi (bruit sourd à l'impact).
4. Un chargeur de 12 balles apparaît dans la caisse. L'écran affiche « INDISPONIBLE · PROCHAINE VAGUE » jusqu'à la vague suivante.

## Règles et valeurs

| Règle | Valeur |
|---|---|
| Appels | 1 par vague (avant la 1re vague, l'appel compte pour la vague 1) |
| Contenu de la caisse | 1 chargeur plein (12 balles), quelle que soit la difficulté |
| Attente | Facile 15 s · Normal 30 s · Difficile 50 s |
| Pause | le compte à rebours s'arrête pendant le menu pause (temps du jeu) |
| Caisse précédente | disparaît à la livraison suivante ; ses chargeurs restent |
| Apport maximal sur une partie | 4 chargeurs, soit 48 balles |

## Comment ça marche

- `RoomBuilder.BuildSupplyRadio` (appelé par **SAE501 → Build VR Scene**) pose la radio sur le premier mur trouvé par un rayon à hauteur de poitrine (murs est et ouest du bunker), construit le bouton (`XRSimpleInteractable`, zone de prise agrandie), un modèle de caisse caché et un modèle de chargeur caché, et le point de largage `(-1.05 ; 4,0 ; 12,15)` au-dessus du trou `Toit_Etabli`.
- `SupplyRadio` gère les états Prêt, Attente, Utilisée ; il copie la caisse au point de largage, attend qu'elle touche le sol (4 s au plus), puis copie le chargeur dedans. Il redevient Prêt quand `WaveManager.Level` augmente.
- `SupplyCrate` joue le bruit d'impact au premier contact (`IgnorePlayer` : la caisse ne pousse pas le joueur).
- Sons générés par `ProcAudio.RadioChirp`, `Whoosh` et `Thud`.

## Réglages (composant `SupplyRadio`, objet `Radio_Ravitaillement`)

| Champ | Défaut | Rôle |
|---|---|---|
| `delayByDifficulty` | 15, 30, 50 | attente en secondes (Facile, Normal, Difficile) |
| `magazinesByDifficulty` | 1, 1, 1 | chargeurs par caisse |

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/SupplyRadio.cs` | logique de la radio et de la livraison |
| `Assets/Scripts/SupplyCrate.cs` | impact de la caisse |
| `Assets/Scripts/ProcAudio.cs` | sons de la radio, du souffle et de la caisse |
| `Assets/Editor/RoomBuilder.cs` | construction (`BuildSupplyRadio`) |

## Ce qui est testé

- Éditeur : le projet compile sans erreur, la scène reconstruite contient la radio sur un mur latéral (`-3,65 ; 1,25 ; 12,80`, à environ 2,7 m de l’établi), face à la pièce ; une caisse lancée du point de largage sous tous les angles descend jusqu'au sol du bunker sans rien toucher (lancer de boîte).
- **Pas testé au casque** : la prise du bouton, la lisibilité de l'écran (la radio est dans un coin sombre), la chute réelle de la caisse et la prise du chargeur dans la caisse.

## Limites connues

- Recouvre l'équilibrage des munitions (issue #124) : la radio ajoute jusqu'à 48 balles par partie, à compter dans l'économie de munitions décrite sur la page [Pistolet](Pistolet).

## Bouton : gâchette, toucher, main occupée (hotfix #164)

Au casque, le bouton ne réagissait qu'au grip d'une main vide (sur PC, le clic le sélectionne directement : le bug ne se voyait pas).
- Il se déclenche maintenant aussi à la **gâchette** et au **simple toucher** de la main.
- Une main qui **tient une arme** et touche le bouton appuie dessus **sans lâcher l'arme** : son grip est ignoré tant qu'elle reste à moins de 3 cm du bouton.
- Retour : le bouton s'enfonce, un son, une vibration de la main ; petit bip si la radio a déjà été utilisée pendant la vague ; un appui ne compte qu'une fois (anti-rebond de 0,6 s).
- Testé dans l'éditeur (clic, appuis répétés, main avec le pistolet sur le bouton) ; pas au casque.

