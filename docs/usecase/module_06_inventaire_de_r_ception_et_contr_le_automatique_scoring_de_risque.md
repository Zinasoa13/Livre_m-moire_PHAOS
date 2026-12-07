# Module 06 : Inventaire de réception et contrôle automatique / scoring de risque

## Acteurs
- **Responsable Produit / Stock (Mobile)**
- **Superadmin (Web)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    ST((Responsable Produit/Stock Mobile))
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))

    UC1([Saisir inventaire réception + photos + entrepôt + GPS])
    UC2([Contrôler champs, notifier et historiser inventaire])
    UC3([Exécuter contrôle automatique et scoring de risque])
    UC4([Classer conforme vert / mineur orange / majeur rouge])
    UC5([Traiter anomalie et enregistrer historique réglé])

    ST --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    SA --> UC5
    UC5 --> PH
```