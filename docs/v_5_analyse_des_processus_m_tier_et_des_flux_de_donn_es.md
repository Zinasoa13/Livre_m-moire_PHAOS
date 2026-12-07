### V.5 Analyse des processus métier et des flux de données du projet en général

#### 1. Périmètre et acteurs impliqués
L'analyse porte sur les processus métier et les flux de données relatifs aux équipements de cuisson propre, à leur mise en circulation et au suivi de leur utilisation sur le terrain.

Les principaux acteurs intervenant dans ces processus sont :
* **Responsable catalogue / stock / logistique** : référence les équipements, gère les entrepôts, valide les sorties de stock et réalise les rapprochements d'inventaire (stock théorique vs stock réel).
* **Équipe commerciale / points de vente / revendeurs** : enregistre les commandes, ventes ou affectations, et assure le relais vers les clients ou points de vente locaux (y compris dans des contextes à connectivité limitée ou hors ligne).
* **Équipe terrain / distribution / installation** : identifie les équipements (numéro de série/lot, QR code), réalise la livraison ou l'installation chez le bénéficiaire, collecte les données de localisation et les preuves de remise.
* **Bénéficiaires finaux (ménages, structures, institutions)** : reçoivent, utilisent et conservent l'équipement, et peuvent solliciter un support ou une intervention.
* **Responsable programme / direction / parties prenantes** : exploitent les tableaux de bord consolidés, l'historique des mouvements et les indicateurs de déploiement et d'adoption.

#### 2. Processus métier principaux

##### a. Référencement, approvisionnement et gestion de stock
Les équipements sont référencés dans le catalogue avec leurs caractéristiques techniques, leur catégorie, leur fournisseur ou fabricant et leur statut de conformité. Lors des réceptions et sorties d'entrepôt, les mouvements de stock mettent à jour les quantités disponibles. Des contrôles périodiques (inventaires physiques confrontés aux quantités enregistrées) permettent de détecter les écarts et de valider les ajustements nécessaires avant toute affectation.

##### b. Commande, vente ou affectation et identification unitaire
À la validation d'une commande, d'une vente (directe ou via un point de vente/revendeur) ou d'une affectation de programme, les équipements conformes et disponibles sont réservés ou sortis du stock. Chaque unité concernée se voit associer un identifiant unique (numéro de série/lot et code QR) afin de garantir son suivi individuel tout au long de son parcours.

##### c. Distribution, livraison et localisation terrain
L'équipe terrain exécute la livraison, le transfert ou l'installation de l'équipement vers le point de vente ou le bénéficiaire final. L'opération est enregistrée (avec saisie de formulaire ou lecture du code QR) en précisant le responsable d'intervention, la date, le statut du mouvement, les coordonnées géographiques ou le site d'implantation, ainsi que les éléments justificatifs de remise. Lorsque la connectivité réseau est absente ou instable sur le terrain, la collecte est tamponnée localement puis synchronisée dès le retour de la liaison.

##### d. Traçabilité, suivi d'usage et opérations ultérieures
Chaque consultation par identifiant ou code QR permet de reconstituer la chaîne d'événements d'un équipement : fiche produit, mouvements de stock et de distribution, entité ou bénéficiaire associé, localisation et historique complet. Les données consolidées alimentent ensuite le suivi de l'adoption, les demandes de prise en charge ou de garantie/maintenance et les analyses de pilotage.

#### 3. Flux de données globaux

| Flux | Source | Destination | Nature des données échangées | Déclencheur / Fréquence |
| :--- | :--- | :--- | :--- | :--- |
| **Flux catalogue & stock** | Gestionnaire stock / ERP back-office | Base métier & couche de traçabilité | Références produits, conformité, entrepôts, quantités, entrées/sorties, ajustements d'inventaire | À chaque mouvement de stock, validation de commande ou inventaire |
| **Flux commande & affectation** | Commercial / point de vente / gestionnaire | Module de gestion des ventes/affectations & stock | Identité client/revendeur/bénéficiaire, quantités, statuts de commande/paiement/contrat, affectation d'identifiants/QR | À la création ou validation d'une commande, vente ou affectation |
| **Flux distribution & géolocalisation** | Application terrain / agent de distribution | Base de traçabilité (avec cache local si hors ligne) | Identifiant/QR de l'équipement, type et statut du mouvement, date, responsable, preuve, coordonnées GPS/site | À chaque livraison, transfert ou installation (synchronisation au retour réseau) |
| **Flux consultation & restitution** | Base de traçabilité & données agrégées | Interfaces de contrôle, tableaux de bord et reporting | Fiche équipement, historique des mouvements, bénéficiaire, localisation, taux d'écoulement et indicateurs de suivi | À la demande (scan/recherche unitaire) ou de façon périodique pour le pilotage |

#### 4. Points de contrôle et cohérence des données
La fiabilité des flux repose sur trois garde-fous essentiels :
1. **Unicité de l'identifiant** : chaque unité tracée est rattachée sans ambiguïté à un identifiant unique et à un historique chronologique non altéré de ses mouvements.
2. **Cohérence stock / mouvement** : toute sortie ou affectation doit refléter l'état réel des équipements conformes afin d'éviter les écarts entre le stock disponible et les unités réellement distribuées.
3. **Résilience terrain** : la prise en compte des zones à faible couverture impose une capture structurée des attributs obligatoires (identifiant, bénéficiaire, localisation, date, statut) avec synchronisation différée fiable.