# Module 04 : Génération et synchronisation des QR codes

## Acteurs
- **Superadmin (Web)**
- **SYSTEME PHAOS**
- **Dolibarr API**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))
    DL((Dolibarr API))

    UC1([Générer QR codes image + code via API QR])
    UC2([Enregistrer QR codes en base PHAOS statut non-attribué])
    UC3([Envoyer fiche produit sans QR code vers Dolibarr])
    UC4([Imprimer / exporter planche PDF des QR codes])

    PH --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> DL
    SA --> UC4
    UC4 --> PH
```