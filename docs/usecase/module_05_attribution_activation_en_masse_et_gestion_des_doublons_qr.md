# Module 05 : Attribution, activation en masse et gestion des doublons QR

## Acteurs
- **Superadmin (Web)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))

    UC1([Activer en masse QR codes non-attribués])
    UC2([Vérifier statut et détecter doublons QR])
    UC3([Bloquer QR code et créer alerte grave rouge])
    UC4([Régénérer QR code pour produit ciblé])
    UC5([Activer QR code et passer produit en stock/disponible])

    SA --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<extend>>"| UC3
    UC3 --> PH
    UC3 --> UC4
    UC4 --> SA
    UC4 --> UC1
    UC2 -.->|"<<extend>>"| UC5
    UC5 --> PH
```