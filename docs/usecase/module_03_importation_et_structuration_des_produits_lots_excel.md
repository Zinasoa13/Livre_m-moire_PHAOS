# Module 03 : Importation et structuration des produits / lots (Excel)

## Acteurs
- **Superadmin (Web)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))

    UC1([Importer fichier Excel produits])
    UC2([Enregistrer historique des uploads])
    UC3([Mapper données et générer n° série et n° lot])
    UC4([Exécuter contrôle automatique])
    UC5([Relire et modifier une ligne du tableau])
    UC6([Sauvegarder localement le tableau])

    SA --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    UC2 -.->|"<<include>>"| UC3
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    UC4 --> UC5
    UC5 --> SA
    UC5 --> UC6
    UC6 --> PH
```