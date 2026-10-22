# Commandes (manettes Meta Quest 3)

> Dans le jeu : bouton **COMMANDES** du menu d'accueil et du menu pause (voir plus bas).

![Schéma des commandes](images/commandes.png)

| Bouton | Manette gauche | Manette droite |
|---|---|---|
| **Gâchette** (index) | Tirer, allumer la lampe, valider dans les menus | idem |
| **Grip** (bouton latéral) | Attraper / lâcher : **1 appui = prendre, 2e appui = lâcher** (prise par clic) ; ou, avec l'option **Prise : MAINTENIR**, tenir tant que le grip est enfoncé | idem |
| **Joystick** | Se déplacer (ou, avec l'option **Téléportation** : vers l'avant = viser, relâcher = s'y rendre ; voir [Déplacement](Deplacement)) ; **enfoncé (maintenu) : s'accroupir** (vue 55 cm plus bas) | Tourner (fluide ou par à-coups, voir [Menus](Menus)) |
| **Bouton menu ☰** | [Menu pause](Menus) | — (bouton Meta : menu du casque) |
| **A** | — | **Sauter** (petit saut, voir [Déplacement](Deplacement)) |
| **X / Y**, **B** | X, Y : non utilisés en jeu ; B : passer l'attente. Pendant le [Tutoriel](Tutoriel) : **A + X maintenus 2 s** = passer le tutoriel (A fait aussi sauter) | |

- Les objets s'attrapent **à portée de main** (pas de rayon) : voir [Mains et prise des objets](Mains-et-prise-des-objets).
- Écrans de surveillance, disjoncteur, poignées de porte : la main dessus + grip.
- Dans l'éditeur sans casque : **C** = s'accroupir, **Échap** = menu pause, **espace** = gâchette et saut, **N / K** = étape suivante / passer le tutoriel.
- Version PC (clavier et souris) : **Espace** = sauter (et valider dans les menus).
- Le schéma ci-dessus date d'avant le retour du saut (20 octobre) : il n'indique pas encore A = sauter.

Commandes relevées dans le code (`VRInput`, `ClickGrab`, `PauseMenu`, `Tutorial`, rig XRI). Schéma généré à partir de ces réglages (fichier `Commandes_Quest3_TheLastEscapor.png`).

## Page COMMANDES dans le jeu

Ce que voit le joueur : un bouton **COMMANDES** dans le [menu d'accueil](Menus) et dans le [menu pause](Menus) ouvre une page avec deux onglets.

- **MANETTES** : les deux manettes Quest 3 dessinées au trait, avec un trait de rappel de chaque bouton utilisé vers son action (gâchette, grip, joystick, A, B, X, menu). En bas : où sont les objets de la ceinture et comment recharger.
- **CLAVIER + SOURIS** : les touches de la version PC (ZQSD, Espace, C, Échap, B ou Entrée, E, F, R, 1 2 3, N, F1) et les boutons de la souris.
- L'onglet ouvert d'abord est celui de la version jouée (casque : manettes ; `MainScene_PC` : clavier).

![Page COMMANDES, onglet manettes](images/page_commandes_manettes.png)
![Page COMMANDES, onglet clavier et souris](images/page_commandes_clavier.png)
![Page COMMANDES ouverte depuis le menu pause, en jeu](images/pause_commandes.png)

Comment ça marche :

1. La page est construite en code au lancement du menu, comme les autres pages (`AmberMenuControls.cs`, partie de `AmberMenu`).
2. Les manettes sont deux images (`Assets/Resources/Commandes/manette_gauche.png`, `manette_droite.png`), traits blancs sur fond transparent teintés en ambre. Elles sont produites par `Tools/make_controller_images.py` (Pillow), qui donne aussi la position de chaque bouton sur l'image ; ces positions sont recopiées dans `AmberMenuControls.cs` pour placer les traits.
3. Les textes sont **relus à chaque ouverture** de la page, d'après les [paramètres](Menus) en cours :

| Réglage | Texte affiché |
|---|---|
| Déplacement CONTINU / TÉLÉPORTATION | Joystick gauche : « Se déplacer » / « Avant : se téléporter, côtés : tourner » ; joystick droit : « Avant : se téléporter » en plus |
| Prise UN CLIC / MAINTENIR | Grip : « Prendre / lâcher : un appui » / « Prendre : maintenir enfoncé » |
| Rotation PAR À-COUPS / FLUIDE | Joystick droit : « tourner (à-coups) » / « tourner (fluide) » |

Testé : captures des deux onglets et de la page ouverte depuis le menu pause en mode Play (éditeur). **Pas testé au casque** (lisibilité à vérifier), ni en version PC jouée au clavier.

Limite connue : un panneau du [tutoriel](Tutoriel) posé dans la carte peut passer devant le menu pause (déjà le cas avant cette page).

