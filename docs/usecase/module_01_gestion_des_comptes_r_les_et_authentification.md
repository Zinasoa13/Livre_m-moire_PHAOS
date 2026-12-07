# Module 01 : Gestion des comptes, rôles et authentification

## Acteurs
- **Superadmin (Web)**
- **Utilisateurs** (tous rôles)
- **SYSTEME PHAOS**
- **Dolibarr API**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))
    DL((Dolibarr API))
    USR((Utilisateurs))

    UC1([Créer un compte entreprise / bailleur / ministère])
    UC2([Synchroniser Tiers / Clients Dolibarr])
    UC3([Vérifier champs obligatoires])
    UC4([Générer et hacher mot de passe JWT + bcrypt])
    UC5([Copier mot de passe généré dans modale])
    UC6([Se connecter identifiant + mot de passe])
    UC7([Vérifier identifiants et rediriger selon rôle])

    SA --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> DL
    UC1 -.->|"<<include>>"| UC3
    UC3 --> PH
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    UC4 --> UC5
    UC5 --> SA

    USR --> UC6
    UC6 -.->|"<<include>>"| UC7
    UC7 --> PH
```