# Module 12 : Retour produit / stock (SAV)

## Acteurs
- **Agent Terrain PHAOS / Distributeur / Revendeur (Mobile — indépendant sans organisation)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain PHAOS / Distributeur / Revendeur Mobile))
    PH((SYSTEME PHAOS))

    UC1([Choisir canal Retour et saisir formulaire + preuves / photos])
    UC2([Capturer GPS auto et horodater dans section Retour])
    UC3([Calculer entrée en stock et passer QR code et produit en En stock])

    AG --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> PH
```