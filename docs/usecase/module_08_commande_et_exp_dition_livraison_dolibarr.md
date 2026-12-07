# Module 08 : Commande et expédition / livraison (avec Dolibarr)

## Acteurs
- **Superadmin (Web)**
- **Agent Terrain PHAOS (Mobile — indépendant sans organisation)**
- **SYSTEME PHAOS**
- **Dolibarr API**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    AG((Agent Terrain PHAOS Mobile))
    PH((SYSTEME PHAOS))
    DL((Dolibarr API))

    UC1([Saisir commande validée et générer bon de commande])
    UC2([Réserver produit et QR code statut réservé])
    UC3([Déclarer début d'expédition + photos + GPS auto])
    UC4([Passer commande en cours d'expédition et afficher unités en transit])
    UC5([Déclarer livraison + photos + GPS auto])
    UC6([Passer commande délivrée, générer BL et mettre brouillon déduction])
    UC7([Vérifier cohérence stock livré BL vs brouillon])
    UC8([Valider livraison et diminuer stock automatiquement])
    UC9([Créer anomalie écart de stock, lancer contrôle auto et alerter])
    UC10([Traiter anomalie et diminuer stock])
    UC11([Bloquer action et passer expédition en bloqué])

    SA --> UC1
    UC1 --> DL
    UC1 -.->|"<<include>>"| UC2
    UC2 --> DL

    AG --> UC3
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    UC4 --> DL

    AG --> UC5
    UC5 -.->|"<<include>>"| UC6
    UC6 --> DL
    UC6 --> PH

    UC6 --> UC7
    UC7 --> SA
    UC7 -.->|"<<extend>>"| UC8
    UC8 --> DL
    UC7 -.->|"<<extend>>"| UC9
    UC9 --> PH
    UC9 -.->|"<<extend>>"| UC10
    UC10 --> SA
    UC10 --> DL
    UC9 -.->|"<<extend>>"| UC11
    UC11 --> PH
```