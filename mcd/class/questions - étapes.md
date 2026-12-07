1. Identifier les classes (Le "Quoi ?")

L'objectif est de repérer les entités principales de votre système.

- **La question à se poser :** Quels sont les objets, concepts ou acteurs réels et virtuels que le système doit manipuler et mémoriser ?

- **Astuce :** Reprenez votre cahier des charges ou vos cas d'utilisation (_Use Cases_) et **surlignez les noms communs** (ex: Client, Commande, Produit). Ce sont vos futures classes.

2. Définir les attributs (Le "Avec quoi ?")

Il s'agit de caractériser chaque classe en déterminant ses données internes.

- **La question à se poser :** Quelles informations caractérisent cette classe ? De quelles données ai-je besoin pour identifier et décrire cet objet ?

- **Exemple :** Pour une classe `Client`, vous aurez besoin de : `id`, `nom`, `email`, `adresse`.

- **Règle d'or :** Un attribut doit être une valeur simple (texte, nombre, date). Si un attribut est complexe, c'est probablement une autre classe liée.

3. Définir les méthodes (Le "Comment ?")

Vous déterminez ici le comportement et les actions des classes.

- **La question à se poser :** Que doit faire cette classe ? Quelles opérations ou calculs peut-elle réaliser sur ses propres données ?

- **Exemple :** Pour une classe `Commande`, les méthodes peuvent être : `calculerTotal()`, `valider()`, `annuler()`.

4. Établir les relations (Le "Qui est lié à qui ?")

C'est le moment de connecter vos classes entre elles.

- **La question à se poser :** Comment ces classes interagissent-elles ? Est-ce qu'une classe "possède", "utilise" ou "fait partie" d'une autre ?

- **Les types de relations à identifier :**
    - **Association simple :** Un lien général (ex: Un _Client_ passe une _Commande_).
    - **Agrégation / Composition :** Un lien de forte dépendance (ex: Une _Commande_ est composée de _Lignes de commande_). Si on supprime la commande, les lignes n'ont plus de sens (Composition).
    - **Héritage (Généralisation) :** Un lien de parenté (ex: _ClientParticulier_ et _ClientEntreprise_ héritent de la classe générale _Client_).

5. Déterminer les multiplicités / cardinalités (Le "Combien ?")

Il faut quantifier les relations à chaque extrémité de vos liens.

- **Les questions à se poser :**
    - Un objet de la classe A est-il lié à **combien** d'objets de la classe B (au minimum et au maximum) ?
    - Et inversement, un objet de la classe B est-il lié à combien d'objets de la classe A ?

- **Exemple :**
    - Un `Client` peut passer de **0 à plusieurs (`0..*`)** `Commandes`.
    - Une `Commande` appartient à **1 et un seul (`1`)** `Client`.

---

📝 Synthèse des questions clés (Checklist)

|Étape|Question principale à se poser|Résultat attendu|
|---|---|---|
|**1. Classes**|Quels sont les concepts clés (les substantifs) de mon sujet ?|Une liste de rectangles (boîtes).|
|**2. Attributs**|De quelles informations de base ai-je besoin pour chaque concept ?|Les variables dans les boîtes.|
|**3. Méthodes**|Quelles actions ce concept doit-il effectuer ?|Les fonctions dans les boîtes.|
|**4. Relations**|Quel est le verbe qui lie la classe A à la classe B ?|Des flèches et des lignes entre les boîtes.|
|**5. Cardinalités**|Au minimum et au maximum, combien d'éléments participent au lien ?|Des chiffres aux extrémités (`1`, `0..*`, `1..*`).|
