# II.2 Étude de l'existant et des solutions de traçabilité

Dans le suivi des équipements techniques et la gestion des stocks sur le terrain, les organisations s'appuient souvent sur des **méthodes manuelles** (registres papier, cahiers de suivi, fiches manuelles, classeurs) ou des **outils basiques** avant d'adopter une architecture numérique reliée à un ERP. Cette section propose une étude comparative détaillée entre ces pratiques manuelles / traditionnelles et la solution combinée **PHAOS TRACE + Dolibarr**.

## 1. Étude comparative : Pratiques manuelles / Registres vs PHAOS TRACE + Dolibarr

| Critère de comparaison | Registres papier / Cahiers manuels | Tableurs manuels (Excel saisi à la main) | ERP seul (Dolibarr sans PHAOS TRACE) | **PHAOS TRACE + Dolibarr** |
| :--- | :--- | :--- | :--- | :--- |
| **Identification et unicité des produits** | Inscription manuelle souvent incomplète ou répétitive ; risque élevé de confusion entre équipements identiques. | Numéros de série ou codes saisis manuellement sans contrôle d'unicité natif fiable en temps réel. | Gestion par référence ou lot/série standard, mais sans cycle de vie QR code terrain ni planches PDF dédiées. | Génération automatique des n° de série et n° de lot, QR codes dédiés (`non-attribué`, `activé`, `bloqué`, `vendu`, `distribué`, `rebuté`) gérés dans **PHAOS TRACE**, tandis que **Dolibarr** gère la fiche produit sans QR code. |
| **Saisie sur le terrain et preuves** | Écriture manuelle sur carnet ; photos et justificatifs séparés ou absents. | Saisie différée au bureau ; pièces jointes éparpillées dans des dossiers. | Saisie surtout orientée back-office / gestion commerciale ; peu adaptée aux preuves photo + GPS mobile. | Application mobile dédiée (inventaire, expédition, livraison, transfert, vente, distribution, retour, rebut, suivi d'usage) avec photos/preuves, horodatage et géolocalisation GPS automatique. |
| **Fiabilité et calcul des stocks** | Calculs mentaux ou manuels ; ratures fréquentes, oublis d'entrées/sorties, erreurs de report. | Formules cassées ou écrasées par plusieurs utilisateurs ; pas de verrouillage transactionnel. | Gestion des stocks liée aux commandes, livraisons et factures **Dolibarr**, mais sans suivi fin des mouvements terrain ni brouillons d'arbitrage dédiés. | Double pilotage : **Dolibarr** gère les stocks liés aux commandes/livraisons/factures, et **PHAOS TRACE** gère les stocks terrain, unités en transit, brouillons de déduction, entrées/sorties (retour/rebut) et ajustements après validation. |
| **Détection et gestion des anomalies** | Écarts remarqués tardivement ou pas du tout ; aucun statut formalisé ni historique de résolution. | Tri ou coloration manuelle ; aucune alerte automatique ni blocage systématique. | Contrôles ERP classiques, sans scoring de risque terrain ni workflow d'arbitrage unifié sur les écarts de réception/transfert. | Contrôle automatique avec scoring de risque (conforme / mineur / majeur), blocage immédiat (`bloqué`), alertes critiques, régénération de QR en doublon et historique horodaté après traitement. |
| **Suivi des acteurs et abonnements** | Liste nominative sur papier ; aucune distinction claire ou contrôle d'accès. | Onglets séparés peu sécurisés ; aucun blocage automatique d'accès. | Gestion des Tiers/Clients et utilisateurs ERP, mais sans gestion d'abonnement client (1 mois) ni statut d'agent terrain indépendant sans organisation. | Gestion des Tiers dans **Dolibarr**, abonnement client (1 mois) avec calcul du % restant et blocage/réactivation dans **PHAOS TRACE**, et gestion spécifique des agents terrain indépendants (sans organisation). |
| **Garantie et suivi d'usage (SAV)** | Fiches papier difficiles à relier au produit exact ou au ménage bénéficiaire. | Suivi fragmenté et difficile à croiser avec l'historique des mouvements. | Pas de suivi d'usage ménager structuré (sensibilisation, utilisation vs incident, satisfaction 1–5 étoiles) couplé à une garantie d'1 mois. | Activation automatique de la garantie (1 mois) dès réception bénéficiaire, suivi du % restant, formulaire de suivi d'usage (ménage, sensibilisation, utilisation/incident, note 1–5) et orientation vers **Retour** ou **Rebut**. |
| **Auditabilité et consultation** | Consultation lente, archivage physique lourd, risque de perte ou de détérioration. | Versions multiples (`v1`, `v2`, `final`) créant des incohérences. | Historique administratif et commercial fiable dans **Dolibarr**. | Traçabilité complète (qui, quand, où via GPS, quelles preuves, quel statut) et consultation rapide par scan QR ou n° de série selon les droits du rôle. |

## 2. Forces et limites des registres et méthodes manuelles

### Ce que permettent les registres manuels
* **Simplicité immédiate :** aucun matériel informatique ni connexion réseau n'est requis pour noter une information sur le terrain.
* **Accessibilité :** tout opérateur sait écrire sur un registre ou remplir une fiche papier sans formation technique préalable.

### Pourquoi ils montrent vite leurs limites à grande échelle
* **Erreurs humaines cumulatives :** fautes d'orthographe sur les références ou identifiants de ménages, oublis de report entre le terrain et le bureau, et erreurs de calcul de stock.
* **Absence de preuve fiable et vérifiable :** un registre ne garantit ni la localisation GPS réelle de l'opération ni l'authenticité chronologique des événements.
* **Difficulté de contrôle et de décision :** sans consolidation rapide ni alerte structurée, les écarts de stock, les doublons ou les problèmes récurrents sur le terrain (incidents d'usage, défauts, retours, rebuts) sont détectés trop tard.

## 3. Valeur ajoutée de l'approche PHAOS TRACE + Dolibarr

L'association de **PHAOS TRACE** et de **Dolibarr** surpasse les registres et outils isolés en répartissant clairement les responsabilités :

1. **Dolibarr** reste la référence administrative et commerciale : gestion des Tiers (`Responsable entreprise`, `Bailleur`, `Ministère`), fiches descriptives produits (sans QR code), bons de commande, bons de livraison, factures et mouvements de stock associés.
2. **PHAOS TRACE** apporte la rigueur terrain et la traçabilité : gestion des QR codes, des numéros de série et de lots, des agents terrain indépendants (sans organisation), des abonnements et garanties (1 mois), des preuves photo/GPS, des brouillons de stock, du contrôle automatique avec scoring de risque et du suivi d'usage SAV.

Ainsi, les équipes gagnent en fiabilité, en rapidité de vérification et en capacité d'audit tout en conservant une séparation claire entre la gestion ERP et le suivi opérationnel sur le terrain.