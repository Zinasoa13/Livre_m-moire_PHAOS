# Module 11 : Transfert de stock (début de transfert, réception et traitement des anomalies)

## Acteurs
- **Agent Terrain Entreprise (Mobile — indépendant sans organisation)**
- **Superadmin (Web)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain Entreprise Mobile))
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))

    UC1([Déclarer début de transfert + photos + GPS auto])
    UC2([Passer produit/stock en cours de transfert et afficher unités en transit])
    UC3([Déclarer réception transfert + photos + GPS auto])
    UC4([Mettre quantité à déduire en brouillon])
    UC5([Vérifier cohérence stock reçu vs brouillon])
    UC6([Valider transfert et ajuster stocks source et destination])
    UC7([Créer anomalie écart de stock et lancer contrôle auto])
    UC8([Traiter anomalie et ajuster stocks])
    UC9([Bloquer action et passer transfert en bloqué])

    AG --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    AG --> UC3
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    UC4 --> UC5
    UC5 --> SA
    UC5 -.->|"<<extend>>"| UC6
    UC6 --> PH
    UC5 -.->|"<<extend>>"| UC7
    UC7 --> PH
    UC7 -.->|"<<extend>>"| UC8
    UC8 --> SA
    UC8 --> PH
    UC7 -.->|"<<extend>>"| UC9
    UC9 --> PH
```