# Module 09 : Vente terrain (Revendeur) et synchronisation facturation / fiche produit

## Acteurs
- **Agent Terrain Revendeur (Mobile — indépendant sans organisation)**
- **SYSTEME PHAOS**
- **Dolibarr API**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain Revendeur Mobile))
    PH((SYSTEME PHAOS))
    DL((Dolibarr API))

    UC1([Saisir formulaire de vente + prix + preuves / photos])
    UC2([Capturer GPS auto, horodater et marquer paiement payé])
    UC3([Diminuer stock et passer QR code et produit en vendu])
    UC4([Créer facture et synchroniser infos vers fiche produit Dolibarr])

    AG --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> DL
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> DL
```