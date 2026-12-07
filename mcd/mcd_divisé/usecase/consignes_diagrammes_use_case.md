# Consignes pour les diagrammes de cas d'utilisation (Use Case)

Ces consignes définissent la présentation souhaitée pour les diagrammes
de cas d'utilisation réalisés avec PlantUML dans VPASCode.

## 1. Consignes de présentation

1.  **Orientation verticale** : privilégier une disposition verticale
    des cas d'utilisation plutôt qu'un diagramme trop étalé
    horizontalement.
2.  **Acteurs à gauche** : placer les acteurs humains à gauche du
    rectangle représentant le système.
3.  **Systèmes externes à droite** : placer les systèmes externes (par
    exemple, Dolibarr API) à droite du rectangle lorsque cela est
    pertinent.
4.  **Cas d'utilisation empilés** : organiser les cas d'utilisation les
    uns sous les autres afin d'obtenir un diagramme compact et lisible.
5.  **Regroupement fonctionnel** : organiser les cas d'utilisation selon
    leurs processus métier et leurs responsabilités.
6.  **Flèches bien organisées** : limiter autant que possible les
    croisements, les boucles et les connexions entremêlées.
7.  **Relations UML respectées** :
    -   `<<include>>` : relation d'inclusion.
    -   `<<extend>>` : relation d'extension.
    -   Associations entre acteurs et cas d'utilisation : traits
        simples.
    -   Relations `include` et `extend` : traits pointillés avec
        flèches.
8.  **Logique métier inchangée** : conserver les fonctionnalités, les
    acteurs et les relations UML du code initial.
9.  **Espacement équilibré** : éviter les cas d'utilisation trop
    rapprochés ou trop éloignés.
10. **Diagramme compact** : éviter les diagrammes excessivement larges
    ou inutilement longs.
11. **Cohérence visuelle** : conserver une présentation homogène entre
    les différents modules de PHAOS TRACE.

## 2. Consignes techniques PlantUML

  -----------------------------------------------------------------------
  Instruction                         Objectif
  ----------------------------------- -----------------------------------
  `left to right direction`           Organiser globalement le diagramme
                                      avec les acteurs à gauche et les
                                      systèmes externes à droite.

  `skinparam linetype ortho`          Favoriser les lignes à angles
                                      droits.

  `skinparam nodesep`                 Régler l'espacement horizontal.

  `skinparam ranksep`                 Régler l'espacement vertical.

  `-[hidden]down->`                   Suggérer un ordre vertical
                                      invisible entre les cas
                                      d'utilisation.

  `together {}`                       Encourager le rapprochement de cas
                                      d'utilisation liés
                                      fonctionnellement.
  -----------------------------------------------------------------------

Ces instructions influencent le placement automatique de PlantUML, mais
ne garantissent pas à elles seules l'absence totale de croisements.

## 3. Structure visuelle attendue

-   **À gauche** : acteurs humains.
-   **Au centre** : rectangle du système contenant les cas d'utilisation
    organisés verticalement et regroupés par processus métier.
-   **À droite** : systèmes externes, lorsque le diagramme en comporte.

Les associations et les relations `include` / `extend` doivent rester
lisibles et ne pas être modifiées uniquement pour améliorer la mise en
page.

## 4. Règle fondamentale

La priorité est de produire un diagramme **vertical, compact, bien
espacé et facile à lire**, tout en préservant intégralement la logique
fonctionnelle, les acteurs et les relations UML du code source.
