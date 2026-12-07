1. Choisir un scénario précis

- **Définition :** Un diagramme de séquence représente une seule histoire ou un cas d'utilisation particulier (par exemple : _"le client valide son panier"_ ou _"retrait d'argent au DAB"_).

- **Règle :** Formulez l'objectif du scénario en une phrase avec un déclencheur et un résultat attendu. [[1](https://asana.com/fr/resources/sequence-diagram)]

2. Identifier les acteurs et les participants

- **Acteurs :** Ce sont les entités externes (utilisateurs, systèmes tiers) qui interagissent avec le système, représentés par des bonhommes allumettes. Placez-les généralement à gauche. [[1](https://www.youtube.com/watch?v=v0yJPEGo5yA&vl=fr), [2](https://asana.com/fr/resources/sequence-diagram)]

- **Objets / Participants :** Ce sont les instances de classes, contrôleurs, interfaces ou bases de données internes au système, représentés par des rectangles. [[1](https://www.youtube.com/watch?v=fPm5NrvmXHc&t=46), [2](https://www.youtube.com/watch?v=v0yJPEGo5yA&vl=fr)]

- **Lignes de vie :** Tracez une ligne pointillée verticale sous chaque acteur et objet pour matérialiser le temps qui s'écoule du haut vers le bas. [[1](https://www.edrawsoft.com/fr/uml/atm-sequence-diagram.html?srsltid=AYCX9vKWQJa2Y2AN0Zz_8nSqXkRICb_58RFBpTtLYmgJI2a2xxyHKEI7), [2](https://www.youtube.com/watch?v=AZ4gwy-ZGC4)]

3. Tracer le scénario nominal (cas passant)

- **Chronologie :** Décrivez d'abord le déroulement idéal où tout fonctionne correctement, message par message de haut en bas.

- **Nommage :** Donnez à chaque message un nom explicite (souvent un verbe d'action correspondant à une méthode ou opération). [[1](https://www.youtube.com/watch?v=fPm5NrvmXHc&t=46), [2](https://asana.com/fr/resources/sequence-diagram)]

4. Différencier les types de messages

Dessinez les flèches entre les lignes de vie selon la nature de l'échange : [[1](https://laurent-audibert.developpez.com/Cours-UML/?page=diagrammes-interaction), [2](https://www.edrawsoft.com/fr/uml/atm-sequence-diagram.html?srsltid=AYCX9vKWQJa2Y2AN0Zz_8nSqXkRICb_58RFBpTtLYmgJI2a2xxyHKEI7)]

- **Message synchrone** _(flèche pleine avec pointe triangle)_ : L'émetteur envoie l'appel et **attend** la réponse de l'objet avant de continuer.

- **Message asynchrone** _(flèche pleine avec pointe ouverte)_ : L'émetteur poursuit son exécution **sans attendre** de réponse immédiate.

- **Message de retour** _(flèche en pointillés)_ : Indique la réponse ou le résultat renvoyé par un objet.

- **Auto-appel** _(flèche bouclant sur le même objet)_ : L'objet s'appelle l'une de ses propres méthodes internes. [[1](https://support.microsoft.com/fr-fr/visio/create-a-uml-sequence-diagram), [2](https://www.youtube.com/watch?v=fPm5NrvmXHc&t=46)]

5. Ajouter les barres d'activation

- Dessinez de petits rectangles verticaux (barres d'activation) sur les lignes de vie pour indiquer la période durant laquelle un objet est actif ou en train de traiter une opération. [[1](https://www.youtube.com/watch?v=fPm5NrvmXHc&t=46), [2](https://support.microsoft.com/fr-fr/visio/create-a-uml-sequence-diagram)]

6. Intégrer les fragments combinés (conditions et boucles)

Pour gérer la logique complexe, utilisez des cadres (fragments) : [[1](https://support.microsoft.com/fr-fr/visio/create-a-uml-sequence-diagram), [2](https://laurent-audibert.developpez.com/Cours-UML/?page=diagrammes-interaction)]

- **`alt` (Alternative / Si... sinon) :** Pour représenter des embranchements conditionnels (ex. paiement accepté vs refusé).

- **`loop` (Boucle) :** Pour les actions répétitives (ex. vérifier le stock pour chaque article d'un panier).

- **`opt` (Optionnel) :** Pour un comportement qui peut ne pas se produire. [[1](https://www.youtube.com/watch?v=PUqzTEzUuGc&t=896), [2](https://www.youtube.com/watch?v=fPm5NrvmXHc&t=46), [3](https://laurent-audibert.developpez.com/Cours-UML/?page=diagrammes-interaction)]

7. Gérer la création et la destruction d'objets

- **Création :** Si un message crée un nouvel objet (ex. constructeur), amenez la flèche directement sur le rectangle de l'objet.

- **Destruction :** Marquez la fin de vie d'un objet en plaçant une grande croix (`X`) au bas de sa ligne de vie lorsqu'il est supprimé ou que l'interaction se termine.