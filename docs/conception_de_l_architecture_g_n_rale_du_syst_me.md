### Conception de l'architecture générale du système

#### 1. Vue d'ensemble et principes architecturaux

L'architecture du système repose sur une approche **modulaire, découplée et résiliente**, conçue pour assurer la traçabilité unitaire des équipements de cuisson propre depuis leur enregistrement en stock jusqu'à leur distribution et leur suivi sur le terrain. 

Elle s'articule autour de quatre principes structurants :
* **Séparation des responsabilités** : découplage clair entre les interfaces utilisateurs (web et terrain), l'API métier centrale, le moteur de persistance/traçabilité et les services de gestion commerciale ou d'inventaire (ERP back-office).
* **Approche *Offline-First* sur le terrain** : capacité des applications mobiles à enregistrer localement les mouvements de distribution (scans QR, localisation GPS, preuves de remise) en l'absence de connexion Internet, avec synchronisation différée et résolution des conflits au retour du réseau.
* **Traçabilité immuable et orientée événements** : chaque action sur une unité (identification, affectation, transfert, livraison, installation) est enregistrée comme un événement horodaté lié à un identifiant unique.
* **Sécurité et contrôle d'accès granulaire** : gestion stricte des droits par profil métier (administrateur, gestionnaire stock, commercial, agent terrain, responsable programme).

---

#### 2. Découpage en couches architecturales

```
+-----------------------------------------------------------------------------------+
|                            1. COUCHE PRÉSENTATION (CLIENTS)                       |
|  +-----------------------------------+   +-------------------------------------+  |
|  |   Portail Web d'Administration    |   |   Application Mobile Terrain        |  |
|  |   & Pilotage (Back-office)        |   |   (Mode Connecté & Hors Ligne)      |  |
|  +-----------------------------------+   +-------------------------------------+  |
+-----------------------------------------|-----------------------------------------+
                                          | HTTPS / REST API (JSON) + JWT
+-----------------------------------------v-----------------------------------------+
|                         2. COUCHE PASSERELLE & SÉCURITÉ                           |
|          Passerelle API (Reverse Proxy, Rate Limiting, Authentification)          |
+-----------------------------------------|-----------------------------------------+
                                          |
+-----------------------------------------v-----------------------------------------+
|                          3. COUCHE LOGIQUE MÉTIER (API)                           |
|  +-------------------+  +-------------------+  +-------------------------------+  |
|  | Gestion des Accès |  | Référentiels &    |  | Moteur d'Identification       |  |
|  | & Rôles (IAM)     |  | Tiers / Projets   |  | Unitaire & Génération QR      |  |
|  +-------------------+  +-------------------+  +-------------------------------+  |
|  +-------------------+  +-------------------+  +-------------------------------+  |
|  | Gestion Stock &   |  | Enregistrement    |  | Service de Traçabilité &      |  |
|  | Commandes / Ventes|  | Distributions     |  | Historique des Mouvements     |  |
|  +-------------------+  +-------------------+  +-------------------------------+  |
+-----------------------------------------|-----------------------------------------+
                                          |
+-----------------------------------------v-----------------------------------------+
|                    4. COUCHE PERSISTANCE & INTÉGRATIONS EXTERNES                  |
|  +------------------------+  +------------------------+  +---------------------+  |
|  | Base de Données        |  | Stockage Fichiers /    |  | ERP Back-Office     |  |
|  | Relationnelle & Géo    |  | Preuves (Photos/Docs)  |  | (ex. Dolibarr)      |  |
|  +------------------------+  +------------------------+  +---------------------+  |
+-----------------------------------------------------------------------------------+
```

##### a. Couche Présentation (Interfaces Utilisateurs)
* **Portail Web de gestion et de supervision** : destiné aux gestionnaires de stock, commerciaux et responsables de programmes. Il permet d'administrer les catalogues, suivre les niveaux d'entrepôts, éditer les identifiants/QR codes, valider les ventes/affectations et consulter l'historique complet des mouvements.
* **Application Mobile Terrain** : optimisée pour les agents de distribution et d'installation. Elle intègre un lecteur de QR code, la capture des coordonnées GPS, la prise de preuves (signature, photo de remise) et un **stockage local chiffré** pour opérer en zone blanche.

##### b. Couche Passerelle et Sécurité
* Point d'entrée unique exposant les points de terminaison (*endpoints*) via protocole sécurisé HTTPS.
* Assure la validation des jetons d'authentification (JWT), le contrôle des autorisations par rôle (RBAC), la validation des schémas de requêtes et la protection contre les surcharges.

##### c. Couche Logique Métier (Backend API)
Structurée en modules fonctionnels indépendants :
* **Module Authentification & Rôles** : gère les utilisateurs, les sessions et les permissions d'accès aux données selon le périmètre géographique ou organisationnel.
* **Module Référentiels & Tiers** : centralise les produits, les entrepôts, les revendeurs/points de vente, les bénéficiaires finaux et leur rattachement aux programmes.
* **Module Stock & Commandes** : orchestre les entrées/sorties de stock, les réservations sur commandes/affectations et les rapprochements d'inventaire.
* **Module Identification Unitaire** : génère les identifiants uniques, associe les numéros de série/lot et produit les codes QR correspondants.
* **Module Distribution & Synchronisation** : valide et enregistre les mouvements terrain (livraison, transfert, installation), gère la file de synchronisation des données issues du mode hors ligne et vérifie l'intégrité des coordonnées géographiques.
* **Module Traçabilité** : consolide la chronologie des événements par unité pour permettre une restitution instantanée lors d'un scan ou d'une recherche.

##### d. Couche Persistance et Intégrations
* **Base de données principale** : stocke de manière relationnelle et transactionnelle les référentiels, les unités tracées, le journal des mouvements et les données géospatiales (sites, coordonnées GPS).
* **Stockage d'objets / fichiers** : héberge les justificatifs numériques (preuves de livraison, fiches d'installation, exports).
* **Connecteur ERP Back-Office** : assure la synchronisation bidirectionnelle ou événementielle avec le système de gestion commerciale et comptable existant (ex. synchronisation des tiers, catalogues produits, commandes et niveaux de stock).

---

#### 3. Architecture de déploiement et sécurité des données

* **Conteneurisation** : l'ensemble des composants applicatifs (API backend, interface web, services de cache et base de données) est conteneurisé afin de garantir la portabilité entre les environnements de développement, de test et de production.
* **Intégrité et auditabilité** : chaque création ou modification d'un mouvement de distribution conserve la trace de l'auteur (identifiant utilisateur), de l'horodatage serveur, de l'horodatage terrain et de l'état précédent, empêchant toute altération silencieuse de l'historique de traçabilité.
* **Gestion de la résilience réseau** : utilisation d'identifiants générés côté client (UUID) et de mécanismes d'idempotence sur l'API de synchronisation afin d'éviter tout doublon lors de la retransmission des mouvements enregistrés hors ligne.