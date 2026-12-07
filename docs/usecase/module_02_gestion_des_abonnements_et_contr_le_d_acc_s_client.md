# Module 02 : Gestion des abonnements (1 mois) et contrôle d'accès client

## Acteurs
- **Superadmin (Web)**
- **Clients Abonnés** (`Responsable entreprise` Web/Mobile, `Bailleur` / `Ministère` Web)
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    SA((Superadmin Web))
    CL((Clients Abonnés Entreprise / Bailleur / Ministère))
    PH((SYSTEME PHAOS))

    UC1([Activer abonnement statut Actif à la création du compte])
    UC2([Calculer % d'abonnement restant sur 1 mois visible Admin])
    UC3([Vérifier si l'abonnement du compte est actif])
    UC4([Accéder au dashboard / scan / carte PDV])
    UC5([Bloquer l'interface client si abonnement inactif])
    UC6([Réactiver l'abonnement via bouton Activer])

    SA --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> PH
    CL --> UC3
    UC3 --> PH
    UC3 -.->|"<<extend>>"| UC4
    UC3 -.->|"<<extend>>"| UC5
    UC5 --> CL
    SA --> UC6
    UC6 --> PH
```