# Module 07 : Consultation et suivi des fiches produits

## Acteurs
- **Superadmin (Web)**
- **Responsable Entreprise (Web & Mobile)**
- **SYSTEME PHAOS**
- **Dolibarr API**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    EN((Responsable Entreprise Web/Mobile))
    PH((SYSTEME PHAOS))
    DL((Dolibarr API))

    UC1([Rechercher produit par n° série ou scan QR])
    UC2([Vérifier existence et récupérer fiche produit Dolibarr])
    UC3([Consulter fiche produit + mouvements + carte PDV + bénéficiaires])

    SA --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 --> DL
    EN --> UC3
    UC3 -.->|"<<include>>"| UC2
    UC3 --> PH
```