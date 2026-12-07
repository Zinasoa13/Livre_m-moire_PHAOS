# Module 14 : Garantie (1 mois) et suivi d'usage SAV

## Acteurs
- **Agent Terrain PHAOS / Distributeur (Mobile — indépendant sans organisation)**
- **Superadmin (Web)**
- **SYSTEME PHAOS**

## Diagramme de cas d'utilisation

```mermaid
flowchart LR
    AG((Agent Terrain PHAOS / Distributeur Mobile))
    SA((Superadmin Web))
    PH((SYSTEME PHAOS))

    UC1([Activer garantie 1 mois à la réception bénéficiaire et passer Sous-garantie])
    UC2([Afficher % garantie en mode liste dans section GARANTIE])
    UC3([Saisir Suivi d'usage ménage, sensibilisation, utilisation/incident, note 1-5])
    UC4([Capturer GPS auto et horodater dans section Suivi d'usage])
    UC5([Vérifier garantie et orienter vers Retour ou Rebut])

    PH --> UC1
    UC1 -.->|"<<include>>"| UC2
    UC2 --> SA
    AG --> UC3
    UC3 -.->|"<<include>>"| UC4
    UC4 --> PH
    UC4 --> UC5
    UC5 --> SA
```