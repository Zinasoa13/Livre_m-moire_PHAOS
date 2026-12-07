# Module 10 : Distribution terrain (gratuite et subventionnée)

## Acteurs
- **Agent Terrain Distributeur (Mobile — indépendant sans organisation)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain Distributeur Mobile))
    PH((SYSTEME PHAOS))

    UC1([Enregistrer distribution gratuite])
    UC2([Enregistrer distribution subventionnée avec prix et paiement])
    UC3([Capturer GPS auto, photos et horodater])
    UC4([Décrémenter stock et passer QR / produit en distribué])

    AG --> UC1
    AG --> UC2
    UC1 -.->|"<<include>>"| UC3
    UC2 -.->|"<<include>>"| UC3
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
```