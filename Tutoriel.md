# Tutoriel

Écrit par **Al Amine** (pull request withRen/SAE501#86), intégré et adapté le 9 octobre. Il apprend les gestes de base avant la première vague.

> État : testé dans l'éditeur Unity (lancement automatique, vagues en attente, enchaînement des 10 étapes, reprise normale de la partie à la fin). Les gestes eux-mêmes (prendre, clouer, tirer) **restent à tester au casque**.

## Fonctionnement

- Se lance **tout seul** au premier lancement d'une partie (rien à placer dans la scène). Pendant le tutoriel, le `WaveManager` est en pause : pas de compte à rebours, pas de zombie (il vérifie lui-même `Tutorial.Running` depuis le 9 octobre).
- Chaque étape s'affiche sur un **panneau posé dans la carte** (Canvas uGUI en espace monde, `TutorialBoard`) : à côté de l'objet de l'étape (râtelier de planches, fenêtre, disjoncteur, écrans, cible), tourné vers le joueur, relié à l'objet par un trait, avec une flèche au-dessus de l'objet. Pour les objets de la ceinture, le panneau se place devant le joueur. Le panneau devant les yeux ne sert plus qu'à l'accueil et à la fin. Chaque étape réussie : bip, vibration, « Bien joué ! ».
- Une fois terminé, il est **mémorisé** (`PlayerPrefs` `sae501.tutorialDone`) : aux parties suivantes, pendant 10 s, « Maintenez A + X pour revoir le tutoriel ».
- **Passer** : une **croix** en haut à droite de chaque panneau du tutoriel (panneaux posés dans la carte et panneau devant les yeux). On la **vise avec une manette dont la main est vide** (un rayon ambre apparaît seulement quand on vise la croix, la croix passe au rouge, petite vibration) et on appuie sur la **gâchette**. Une main qui tient un objet est ignorée (sa gâchette tire ou allume la lampe). Éditeur sans casque : viser avec le regard et appuyer sur Espace. Toujours possible : maintenir **A + X pendant 2 s** (éditeur : K ; N = étape suivante). Après la croix, le tutoriel saute aux astuces puis à « PRÊT ? », qu'on peut fermer de la même croix. Zone visée : 10 cm sur les panneaux de la carte (jusqu'à 8 m), 7 cm sur le panneau devant les yeux (`TutorialSkipCross`, journal 121). Testé dans l'éditeur (visée sur la croix / à côté, clic → fin des étapes) ; **pas testé au casque**.

## Les 10 étapes

| # | Consigne | Réussie quand |
|---|---|---|
| 1 | Prendre une planche (grip, un 2e appui la lâche) | une planche est en main |
| 2 | L'approcher d'une fenêtre et la lâcher : elle se pose toute seule | une nouvelle planche est en place |
| 3 | Prendre le marteau posé sur l'établi | marteau en main (ou planche déjà clouée) |
| 4 | Clouer : chaque clou frappé 3 fois | la planche est clouée |
| 5 | Barricader les **deux** fenêtres | les 2 fenêtres ont au moins une planche |
| 6 | Prendre le pistolet à la ceinture (à droite) | pistolet en main |
| 7 | Tirer 3 fois sur une **cible** posée devant le joueur. Consigne : « RÈGLE : VISEZ LA TÊTE. Un tir dans la tête tue un zombie. » Puis un écran rappelle : tête 1 tir, torse 3 tirs, jambes 5 tirs (vague 1), la tête reste mortelle à toutes les vagues (issue #105) | 3 touches |
| 8 | Recharger : chargeur à la ceinture (à gauche), sous la poignée | munitions remontées |
| 9 | **Allumer les caméras** : attraper le levier du disjoncteur et l'abaisser jusqu'en bas ([levier physique](Cameras-et-disjoncteur)) | `Breaker.On` (étape sautée si déjà allumé) |
| 10 | Ouvrir une caméra en plein écran, puis la fermer | vue plein écran affichée |

Un chargeur de secours est remis à la ceinture à la fin, et le pistolet est rechargé.

## Adaptations faites à l'intégration

- 4 erreurs de compilation corrigées (la PR ne compilait pas, même sur `main`) : `Plank.Placed` → `Plank.InSlot`, `Plank.State.Fixed` supprimé, `IsSelectedBy` (absent d'XRI 3.6), `CommonUsages` ambigu.
- Textes adaptés à la **prise par clic** (« appuyez une fois sur le grip ») au lieu de « serrez la poignée ».
- Étape **disjoncteur** ajoutée : sans elle, les écrans restent noirs à l'étape caméras.
- 19 octobre : règle « Visez la tête » à l'étape de la cible (avant : seulement « un tir suffit » en 2e ligne) et texte du disjoncteur adapté au levier. Nombres de tirs calculés depuis `ZombieLevels`. Textes vérifiés dans le code, étape **non rejouée** en mode Play (il faut tirer sur la cible).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Tutorial.cs` | Tutoriel (étapes, flèche, cible `TutorialTarget`, chargeur de secours) |
| `Assets/Scripts/TutorialSkipCross.cs` | Croix « passer le tutoriel » : visée main vide + gâchette (éditeur sans casque : regard + Espace ; [Version PC](Version-PC) : réticule + clic ou E) |
| `Assets/Scripts/TutorialBoard.cs` | Panneau uGUI d'une étape, posé dans la carte |

## Panneau « ASTUCES » (PR #132, 20 octobre)

Juste avant « PRÊT ? », un panneau de 8 s (passable comme les autres) explique : maintenir B pour lancer la vague sans attendre la fin de la pause, et, si la radio est dans la scène (`Radio_Ravitaillement`), le bouton rouge de la [Radio de ravitaillement](Radio-de-ravitaillement) (1 chargeur, 1 appel par vague).

## Version PC

En [Version PC](Version-PC), les étapes sont les mêmes, avec des textes aux touches du clavier et de la souris : « visez-la avec le réticule et appuyez sur E » (planche), « visez la planche fantôme… E pour la poser », « visez un clou et cliquez 3 fois », « touche 1 » (pistolet), « clic gauche, clic droit pour viser » (cible), « touche R » (recharger), « maintenez E » (disjoncteur), « E » (écran et fermeture de l'image). Passer le tutoriel : la croix (réticule + clic) ou **K** ; le revoir : **T** au début de la partie.
