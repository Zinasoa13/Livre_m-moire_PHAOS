# II.2 Structure générale de l'application et architecture technique

L'architecture technique du **SYSTEME PHAOS** est conçue selon une approche **modulaire, orientée services et multi-interfaces**, articulée autour d'un backend central qui fédère les applications **Web** et **Mobile** tout en communiquant avec **Dolibarr API** et les services externes (génération QR code et géolocalisation).

## 1. Architecture en couches et composants

| Couche / Composant | Responsabilités principales | Acteurs / Systèmes connectés |
| :--- | :--- | :--- |
| **Couche Présentation Web** | Tableaux de bord, gestion des comptes et abonnements (1 mois), import/revalidation Excel, gestion/export PDF/activation des QR codes, saisie de commandes, arbitrage des anomalies (livraison/transfert), suivi des garanties et alertes. | Superadmin, Responsable Entreprise, Bailleur, Ministère |
| **Couche Présentation Mobile** | Scan QR / recherche par numéro de série, inventaire de réception avec photos/GPS, expédition/livraison, vente revendeur, distribution gratuite/subventionnée, transfert début/réception, retour, rebut et suivi d'usage SAV. | Responsable Produit / Stock, Agent Terrain (indépendant), Responsable Entreprise |
| **Couche API & Orchestration (Backend PHAOS)** | Authentification (`JWT` + `bcrypt`), contrôle des rôles (RBAC) et vérification d'abonnement actif, mapping Excel & génération série/lot, moteur de contrôle automatique & scoring de risque, calcul des pourcentages (abonnement / garantie), gestion des brouillons de stock et alertes. | Clients Web & Mobile, Dolibarr API, API Génération QR Code, API Géolocalisation |
| **Couche Persistance PHAOS** | Stockage des utilisateurs locaux (dont agents terrain sans organisation), abonnements, lots/séries, QR codes (`image` & `code`), stocks/entrepôts, mouvements, preuves photo/GPS, garanties, suivis d'usage et historiques d'anomalies. | Couche API & Orchestration (Backend PHAOS) |
| **Système Externe ERP (Dolibarr API)** | Gestion des Tiers/Clients (`TIERS/CLIENTS`), enregistrement et consultation des fiches produits (sans QR code), commandes et bons de commande, expéditions/livraisons et bons de livraison, factures et mouvements de stock associés. | Couche API & Orchestration (Backend PHAOS) |

## 2. Diagramme d'architecture technique globale

```mermaid
flowchart TB
    subgraph CLIENTS_WEB["Interfaces Web"]
        WEB_SA["Dashboard Superadmin"]
        WEB_CL["Dashboards Clients (Entreprise / Bailleur / Ministère)"]
    end

    subgraph CLIENTS_MOB["Applications Mobiles"]
        MOB_ST["App Mobile - Responsable Produit / Stock"]
        MOB_AG["App Mobile - Agent Terrain (Indépendant)"]
        MOB_EN["App Mobile - Responsable Entreprise"]
    end

    subgraph BACKEND_PHAOS["Backend SYSTEME PHAOS (API REST & Métier)"]
        AUTH["Module Auth, RBAC & Abonnements (JWT + bcrypt)"]
        PROD_QR["Module Produits, Lots, Séries & QR Codes"]
        INV_CTRL["Module Inventaire, Contrôle Auto & Scoring Risque"]
        MOV_SAV["Module Mouvements (Vente, Distri, Transfert, Retour, Rebut, SAV)"]
        ALERT_MOD["Module Alertes, Brouillons & Historique"]
    end

    subgraph DATA_PHAOS["Base de Données SYSTEME PHAOS"]
        DB_PHAOS[("SGBDR Relationnel<br/>(Utilisateurs, Abonnements, QR Codes,<br/>Stocks, Mouvements, Preuves, Alertes)")]
    end

    subgraph EXT_SYS["Systèmes et APIs Externes"]
        DOLIBARR["Dolibarr API<br/>(Tiers, Fiches Produits sans QR,<br/>Commandes, BL, Factures, Stocks)"]
        QR_API["API Générateur de QR Code"]
        GEO_API["API de Géolocalisation GPS"]
    end

    WEB_SA <-->|"HTTPS / JSON"| BACKEND_PHAOS
    WEB_CL <-->|"HTTPS / JSON"| BACKEND_PHAOS
    MOB_ST <-->|"HTTPS / JSON"| BACKEND_PHAOS
    MOB_AG <-->|"HTTPS / JSON"| BACKEND_PHAOS
    MOB_EN <-->|"HTTPS / JSON"| BACKEND_PHAOS

    MOB_ST -.->|"Coordonnées GPS"| GEO_API
    MOB_AG -.->|"Coordonnées GPS"| GEO_API
    WEB_CL -.->|"Cartographie PDV"| GEO_API

    BACKEND_PHAOS <--> DB_PHAOS
    BACKEND_PHAOS <-->|"REST API Dolibarr"| DOLIBARR
    PROD_QR <-->|"Génération image/code"| QR_API
```

## 3. Flux d'échanges et règles de synchronisation

1. **Authentification et contrôle d'accès continu :** toute requête entrante sur l'API du **SYSTEME PHAOS** vérifie la validité du jeton **JWT**, le rôle de l'utilisateur et, pour les comptes soumis à abonnement (`Responsable entreprise`, `Bailleur`, `Ministère`), l'état actif de l'abonnement mensuel avant d'autoriser l'accès aux fonctionnalités ou aux données.
2. **Dissociation stricte des données produits et QR codes :** lors de l'import Excel et de la génération des QR codes, **SYSTEME PHAOS** enregistre les codes QR (`image` et `code`) et leurs statuts (`non-attribué`, `activé`, `bloqué`, `distribué`, `vendu`, `rebuté`) dans sa propre base, tandis que **Dolibarr** ne reçoit et ne conserve que la fiche descriptive du produit (sans QR code).
3. **Orchestration des mouvements et gestion des brouillons :**
   * Les opérations internes de terrain (`Inventaire`, `Transfert`, `Distribution`, `Retour`, `Rebut`, `Suivi d'usage`) sont pilotées par **SYSTEME PHAOS**, avec mise en **brouillon** des quantités à déduire lors des réceptions/livraisons afin d'attendre la validation ou le traitement d'anomalie du Superadmin.
   * Les opérations commerciales/logistiques liées aux commandes, bons de livraison, factures et synchronisations de fiches produits après vente sont échangées via **Dolibarr API** tout en conservant l'historique d'audit et la géolocalisation dans **SYSTEME PHAOS**.