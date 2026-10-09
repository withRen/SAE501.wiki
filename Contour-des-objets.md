# Contour des objets

Tout objet avec lequel on peut interagir a un **liseré ambre** : fin au repos, plus épais et lumineux quand la main est à portée.

> État : testé dans l'éditeur Unity. Corrigé le 9 octobre (forme jaune géante, voir plus bas).

- Pas de contour sur un objet **tenu en main** ; un objet rangé à la ceinture garde son contour.
- Les clous des planches n'en ont pas.
- Technique : copie du maillage aux normales lissées, dessinée gonflée de 2,5 mm (repos) ou 6 mm (survol), faces arrière seulement (`Outline.shader`). Ajouté automatiquement à chaque chargement de scène.
- **Regroupement statique** : un objet regroupé (*static batching*, utilisé pour l'éclairage précalculé) n'a plus son propre maillage en jeu ; il ne reçoit donc pas de contour, et la construction de la scène retire ce regroupement aux objets interactifs (`RoomBuilder.UnbatchInteractables`).

Fichiers : `Assets/Scripts/InteractableOutline.cs`, `Assets/Resources/Outline.shader`.
