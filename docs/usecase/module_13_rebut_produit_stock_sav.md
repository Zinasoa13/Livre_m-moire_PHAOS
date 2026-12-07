# Module 13 : Rebut produit / stock (SAV)

## Acteurs
- **Agent Terrain PHAOS / Distributeur (Mobile — indépendant sans organisation)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain PHAOS / Distributeur Mobile))
    PH((SYSTEME PHAOS))

    UC1([Choisir canal Rebut et saisir formulaire + preuves / photos])
    UC2([Capturer GPS auto et horodater dans section Rebut])
    UC3([Calculer diminution de stock et passer QR code et produit en Rebuté])
    UC4([Bloquer automatiquement le QR code et le produit])

    AG --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
```