# Expression des besoins fonctionnels et non fonctionnels

Ce chapitre présente de manière structurée l'ensemble des exigences métier (**besoins fonctionnels**) ainsi que les contraintes techniques, de sécurité et de qualité (**besoins non fonctionnels**) attendues pour la plateforme **SYSTEME PHAOS** et son interconnexion avec l'ERP **Dolibarr**.

---

## 1. Identification des acteurs du système

Le système s'articule autour de **cinq profils utilisateurs** et de **deux systèmes logiciels** qui interagissent selon des périmètres web et mobile distincts :

1. **Superadmin (Plateforme Web) :** administrateur central de la plateforme. Il crée les comptes organisations, gère les abonnements, importe les catalogues produits, active/régénère les QR codes, valide les commandes et arbitre les anomalies de stock et dossiers SAV.
2. **Responsable Entreprise (Web & Mobile) :** acteur rattaché à une organisation (Tiers Dolibarr). Il consulte les fiches produits via scan QR ou recherche par numéro de série, suit l'état des mouvements, visualise les bénéficiaires et consulte la cartographie des points de vente sur son tableau de bord (sous réserve d'abonnement actif).
3. **Bailleur / Ministère (Plateforme Web) :** partenaire institutionnel ou financier rattaché à une organisation. Il accède aux tableaux de bord de suivi des programmes et distributions (sous réserve d'abonnement actif).
4. **Responsable Produit / Stock (Application Mobile) :** gestionnaire logistique chargé de réaliser les inventaires physiques de réception en entrepôt avec preuves photographiques et géolocalisation.
5. **Agent Terrain (Application Mobile — Indépendant) :** acteur opérationnel **n'appartenant à aucune organisation** (géré exclusivement par SYSTEME PHAOS). Il intervient sur le terrain selon son canal d'habilitation (`PHAOS`, `Distributeur`, `Revendeur`, `Entreprise`) pour exécuter les expéditions/livraisons, ventes, distributions, transferts, retours, rebuts et suivis d'usage SAV.
6. **SYSTEME PHAOS & Dolibarr API :** les deux composantes applicatives qui orchestrent respectivement la traçabilité terrain/QR codes et la gestion administrative/commerciale (Tiers, fiches produits, commandes, bons de livraison, factures).

---

## 2. Expression des besoins fonctionnels

### BF-01 : Gestion des comptes, des rôles et des abonnements
* **Création de comptes et synchronisation Tiers :** le Superadmin doit pouvoir créer les comptes des responsables d'entreprise, bailleurs et ministères avec synchronisation automatique vers le module `TIERS/CLIENTS` de Dolibarr API, tandis que les agents terrain et responsables stock sont gérés localement dans SYSTEME PHAOS.
* **Génération sécurisée des accès :** lors de la création d'un compte, le système vérifie la complétude des champs obligatoires, génère automatiquement un mot de passe robuste, le hache (`JWT + bcrypt`) et l'affiche dans une fenêtre modale de confirmation pour copie par le Superadmin.
* **Authentification et routage :** chaque utilisateur se connecte via identifiant et mot de passe et est automatiquement redirigé vers l'interface correspondant à son rôle.
* **Gestion des abonnements (1 mois) :** pour les rôles soumis à abonnement (`Responsable entreprise`, `Bailleur`, `Ministère`), le système active automatiquement l'abonnement (`Actif`) à la création et calcule le pourcentage restant sur une période d'un mois (visible uniquement dans la section *ABONNEMENT* du Superadmin). L'interface client est automatiquement bloquée à expiration et réactivable manuellement par le Superadmin via le bouton `Activer`.

### BF-02 : Importation des produits, structuration des lots et gestion des QR codes
* **Import Excel et codification automatique :** le Superadmin importe un fichier Excel (journalisé dans l'historique d'uploads). Le système mappe les données, génère automatiquement le **numéro de série** (`id_entreprise` + `id_produit`) ainsi que le **numéro de lot** (`id_lot` + numéro de série regroupant les produits aux caractéristiques identiques), exécute un contrôle automatique et permet une revalidation/édition ligne par ligne avant sauvegarde locale.
* **Génération et dissociation QR / Dolibarr :** le système génère automatiquement l'image et le code QR à partir du numéro de série (statut initial `non-attribué`), permet l'export PDF pour impression, et synchronise **uniquement la fiche produit (sans QR code)** vers Dolibarr API.
* **Activation en masse et anti-doublon :** lors du clic sur `Activer`, le système vérifie l'absence de doublons sur les QR codes `non-attribués`. En cas de doublon, le QR code passe au statut `bloqué`, déclenche une alerte `grave` (rouge) et peut être régénéré unitairement pour le produit concerné ; sinon il passe à `activé` et le produit devient `en stock/disponible`.

### BF-03 : Inventaire de réception et moteur de contrôle / scoring de risque
* **Saisie mobile d'inventaire :** le responsable produit/stock saisit l'inventaire de réception accompagné de photos, de la localisation de l'entrepôt, du nom et du contact du responsable.
* **Contrôle automatique et scoring :** le système vérifie automatiquement l'absence de doublons, de stocks négatifs, d'écarts de stock, de références inconnues, de QR déjà utilisés, d'incohérences de dates, de pièces jointes manquantes ou d'absence de géolocalisation. Il attribue un score de risque : **Conforme** (vert — `validé`), **Anomalie mineure** (orange — `en attente`) ou **Anomalie majeure** (rouge — `bloqué` + alerte).
* **Traitement et audit :** le Superadmin peut traiter toute anomalie via le bouton `Traiter`, basculant son statut à `réglé` avec conservation d'un historique horodaté.

### BF-04 : Consultation et suivi des fiches produits
* **Recherche et scan :** le Superadmin et le Responsable Entreprise (si abonnement actif) peuvent rechercher un produit par numéro de série ou par scan de QR code sur mobile.
* **Restitution enrichie :** le système vérifie l'existence du produit dans Dolibarr et dans PHAOS, récupère la fiche descriptive depuis Dolibarr et affiche côté Responsable Entreprise l'historique complet des mouvements, les bénéficiaires ainsi que la cartographie des points de vente.

### BF-05 : Commande, expédition et livraison (intégration Dolibarr)
* **Enregistrement de commande :** le Superadmin saisit une commande validée ; Dolibarr génère le bon de commande, passe le statut commande à `validée` (`1`) et réserve le produit et son QR code (`réservé`).
* **Début d'expédition (Mobile — Agent `PHAOS`) :** capture de photos et de la géolocalisation GPS auto $\rightarrow$ validation système $\rightarrow$ synchronisation Dolibarr (`en cours d'expédition` / `2`) et affichage du nombre d'unités en transit.
* **Livraison et arbitrage (Mobile — Agent `PHAOS` & Web — Superadmin) :** capture de photos et GPS auto $\rightarrow$ passage commande à `délivrée` (`3`), génération du bon de livraison par Dolibarr et mise en **brouillon** de la quantité à déduire dans PHAOS. Le Superadmin compare le bon de livraison au brouillon : si cohérent, il valide et Dolibarr diminue automatiquement le stock ; sinon, il crée une anomalie (`écart de stock`) soumise au contrôle automatique (blocage tant que non traitée, ajustement stock Dolibarr une fois traitée).

### BF-06 : Vente et distribution terrain
* **Vente (Mobile — Agent `Revendeur`) :** saisie du formulaire (client, produits, numéro de série, prix de vente, calcul automatique du total, date/terminal, moyen de paiement) avec photos/preuves et GPS auto. À la validation, le statut de paiement passe automatiquement à `payé`, Dolibarr diminue le stock et génère la facture, le produit/QR passe à `vendu` et les informations de vente sont synchronisées dans la fiche produit Dolibarr.
* **Distribution gratuite et subventionnée (Mobile — Agent `Distributeur`) :** saisie du formulaire (produit, série, ménage bénéficiaire, projet, financement, zone géographique, et prix/statut `payé` pour le canal subventionné) avec photos/preuves et GPS auto. Le système horodate l'opération, décrémente le stock et passe le QR code et le produit à `distribué`.

### BF-07 : Transfert de stock inter-entrepôts
* **Début de transfert (Mobile — Agent `Entreprise`) :** prise de photos et récupération GPS auto $\rightarrow$ validation automatique $\rightarrow$ passage du statut produit/stock à `en cours de transfert` et affichage du nombre d'unités en transit.
* **Réception et validation (Mobile — Agent `Entreprise` & Web — Superadmin) :** saisie du formulaire de réception avec photos et GPS auto $\rightarrow$ mise en **brouillon** de la quantité à déduire. Si le Superadmin valide la cohérence, le système diminue automatiquement le stock de l'entrepôt source et augmente celui de destination ; en cas d'écart, une anomalie bloque l'opération jusqu'à son traitement manuel.

### BF-08 : Service Après-Vente (Retour, Rebut, Garantie et Suivi d'usage)
* **Retour produit/stock (Mobile — `PHAOS/Distributeur` et `Revendeur`) :** déclaration de retour avec preuves photo et GPS auto $\rightarrow$ horodatage, réintégration en stock par SYSTEME PHAOS et passage du QR code et produit au statut `En stock`.
* **Rebut produit/stock (Mobile — `PHAOS/Distributeur`) :** déclaration de rebut avec preuves photo et GPS auto $\rightarrow$ horodatage, diminution du stock, passage au statut `Rebuté` et **blocage définitif automatique** du QR code et du produit.
* **Garantie (1 mois) et Suivi d'usage (Mobile — `PHAOS/Distributeur` & Web — Superadmin) :** activation automatique d'une garantie d'un mois dès réception chez le bénéficiaire (distribution/vente), avec suivi du pourcentage restant en mode liste dans la section *GARANTIE* du Superadmin (statut `Sous-garantie`). L'agent terrain réalise des visites de suivi d'usage (sélection du ménage `id_ménage - nom_ménage`, sensibilisation réalisée, qualification d'utilisation ou d'incident via listes déroulantes dédiées, note de satisfaction de 1 à 5 étoiles, preuves et GPS). Après vérification de la garantie, le Superadmin oriente le dossier vers le flux **Retour** ou **Rebut**.

---

## 3. Expression des besoins non fonctionnels

### BNF-01 : Architecture, interopérabilité et séparation des données
* **Découplage strict des bases de données :** les codes QR (images et valeurs) ainsi que les données terrain sensibles doivent être stockés exclusivement dans la base de données du **SYSTEME PHAOS** et **jamais** dans Dolibarr.
* **Communication normalisée par API REST :** tous les échanges entre SYSTEME PHAOS et Dolibarr (Tiers/Clients, fiches produits sans QR, commandes, bons de livraison, factures et mouvements de stock) doivent transiter via des appels API sécurisés et idempotents.
* **Intégration de services tiers :** le système doit s'interfacer de manière fluide avec une API de génération de QR codes et une API de géolocalisation GPS sur mobile.

### BNF-02 : Sécurité, contrôle d'accès et traçabilité (Audit)
* **Protection des identifiants et sessions :** les mots de passe générés doivent être systématiquement chiffrés via **bcrypt** et les échanges authentifiés par jetons **JWT** (*JSON Web Tokens*).
* **Contrôle d'accès basé sur les rôles (RBAC) et l'abonnement :** cloisonnement strict des droits entre interfaces Web et Mobile, couplé à un verrouillage dynamique des accès clients dès l'expiration de leur abonnement mensuel.
* **Non-répudiation et journalisation :** toute action critique (import Excel, création/résolution d'anomalie, validation de transfert ou de livraison, mouvement terrain) doit être horodatée, géolocalisée (lorsque applicable) et conservée dans un historique inaltérable.

### BNF-03 : Ergonomie, mobilité et expérience utilisateur (UX/UI)
* **Adaptation multi-supports :** interface Web ergonomique orientée tableaux de bord, listes filtrables, exports PDF et cartographie pour le Superadmin et les décideurs ; application Mobile légère et intuitive optimisée pour la saisie rapide sur le terrain, la capture caméra et le scan QR.
* **Guidage visuel et alertes explicites :** utilisation d'un code couleur standardisé (Vert = conforme/validé, Orange = anomalie mineure/en attente, Rouge = anomalie majeure/grave/bloqué) permettant une prise de décision immédiate.

### BNF-04 : Fiabilité, intégrité des données et performance
* **Mécanisme de brouillon transactionnel :** aucune décrémentation définitive de stock liée à une réception de transfert ou à une livraison de commande ne doit être appliquée avant la validation de cohérence, garantissant l'absence de double comptabilisation ou de stock négatif.
* **Temps de réponse :** la vérification d'un QR code par scan mobile et la récupération de la fiche produit associée depuis Dolibarr doivent s'exécuter en moins de **2 secondes** dans des conditions réseau standard.
* **Disponibilité et tolérance aux pannes :** gestion propre des erreurs de communication API (Dolibarr ou géolocalisation) avec messages explicites et mécanismes de reprise sans perte des preuves saisies sur mobile.