# Diagrammes de cas d'utilisation — 6 modules essentiels (MVP)

Ce document extrait de `usecase.md` les 6 modules du noyau central de PHAOS TRACE. Ils forment la chaîne complète de valeur du projet :

**identifier (QR) → stocker / transférer → acheminer (commandes / livraisons) → céder (ventes / distributions) → tracer (consultation / historique) → piloter (KPI / carte)**

Les modules de gestion des comptes, sessions, abonnements, organisations, retours, rebuts et SAV restent utiles mais s'appuient sur ce noyau dans une première phase.

## Sommaire

1. [Génération et activation des QR codes](#1-génération-et-activation-des-qr-codes)
2. [Gestion des stocks, inventaire et transferts entre entrepôts](#2-gestion-des-stocks-inventaire-et-transferts-entre-entrepôts)
3. [Gestion, expédition et livraison des commandes](#3-gestion-expédition-et-livraison-des-commandes)
4. [Enregistrement des ventes et distribution (gratuite ou subventionnée)](#4-enregistrement-des-ventes-et-distribution-gratuite-ou-subventionnée)
5. [Consultation des produits, lots et historiques](#5-consultation-des-produits-lots-et-historiques)
6. [Tableau de bord, KPI et cartographie](#6-tableau-de-bord-kpi-et-cartographie)

## Conventions de mise en page

- Acteurs humains à gauche, systèmes externes (Dolibarr API) à droite, cas d'utilisation à l'intérieur du rectangle du système.
- Le « Système PHAOS » est représenté par la frontière du système (le `rectangle`), pas par un acteur.
- Les cas d'utilisation principaux sont empilés verticalement ; les cas inclus ou étendus se placent à leur droite, près de leur cas parent.
- Directives utilisées : `left to right direction`, `skinparam linetype ortho` (lignes strictement droites, à angles droits, aucune courbe), `skinparam nodesep 110` et `skinparam ranksep 160` (grands espacements pour éviter toute superposition de lignes ou de libellés, quitte à allonger le diagramme), liens invisibles `-[hidden]left->` pour l'ordre vertical et `rectangle` imbriqués pour regrouper les cas par processus métier (module 6).
- Les modules 2, 3 et 4 regroupent deux processus chacun : ils sont présentés en deux diagrammes (x.1 et x.2) pour rester compacts et lisibles, sans modifier les acteurs, cas d'utilisation ni relations. La relation `Ajuster les stocks` → `Créer / synchroniser le produit` (module 2) apparaît dans le diagramme 2.2, où le cas d'inventaire concerné est repris.
- Remarque : avec `left to right direction`, PlantUML inverse les directions des liens invisibles. `-[hidden]down->` place les éléments côte à côte (horizontalement) ; pour obtenir un empilement vertical de haut en bas, il faut `-[hidden]left->`.
- Si, malgré ces réglages, des lignes d'un même acteur se confondent dans le rendu, remplacer `ortho` par `polyline` (lignes droites obliques, jamais courbes) sans autre modification.

---

## 1. Génération et activation des QR codes

Assure l'identification unique de chaque produit : génération, contrôle des doublons, impression / export PDF et activation en masse, avec blocage ou régénération en cas d'anomalie. C'est le socle technique de la traçabilité produit.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 1 : Génération et activation des QR codes
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Génération et activation des QR codes" {
  usecase "Prévisualiser un lot" as UC_Prev
  usecase "Régénérer un QR" as UC_Regen
  usecase "Lister les QR" as UC_Liste
  usecase "Activer en masse" as UC_Activer
  usecase "Imprimer les étiquettes" as UC_Print
  usecase "Générer les QR" as UC_Gen
  usecase "Stocker le code QR" as UC_Stock
  usecase "Vérifier les doublons" as UC_Doublon
  usecase "Bloquer un QR" as UC_Bloquer
  usecase "Générer une alerte" as UC_Alerte
  usecase "Synchroniser la fiche sans QR" as UC_Sync
  usecase "Exporter en PDF" as UC_Pdf
}

' Ordre vertical (de haut en bas)
UC_Prev -[hidden]left-> UC_Regen
UC_Regen -[hidden]left-> UC_Liste
UC_Liste -[hidden]left-> UC_Activer
UC_Activer -[hidden]left-> UC_Print
UC_Doublon -[hidden]down-> DOL

SA -- UC_Prev
SA -- UC_Regen
SA -- UC_Liste
SA -- UC_Activer
SA -- UC_Print
SA -- UC_Alerte

UC_Prev ..> UC_Gen : <<include>>
UC_Regen ..> UC_Gen : <<include>>
UC_Gen ..> UC_Stock : <<include>>
UC_Stock ..> UC_Doublon : <<include>>
UC_Bloquer ..> UC_Doublon : <<extend>>
UC_Bloquer ..> UC_Alerte : <<include>>
UC_Activer ..> UC_Sync : <<include>>
UC_Print ..> UC_Pdf : <<include>>
UC_Sync -- DOL

@enduml
```

---

## 2. Gestion des stocks, inventaire et transferts entre entrepôts

Garantit la fiabilité des quantités (entrées, sorties, unités en transit, preuves, géolocalisation) et l'arbitrage des écarts et anomalies avant la mise à jour définitive des stocks. Regroupe l'inventaire initial / contrôle d'inventaire et les transferts.

### 2.1 Inventaire initial et contrôle d'inventaire

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 2 (1/2) : Inventaire initial et contrôle d'inventaire
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Responsable produits / stock" as RESP
actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Inventaire initial et contrôle d'inventaire" {
  usecase "Effectuer le comptage physique" as UC_Compt
  usecase "Consulter les produits préparés" as UC_Prep
  usecase "Soumettre l'inventaire / la réception" as UC_Soum
  usecase "Sélectionner l'entrepôt" as UC_Entrepot
  usecase "Ajouter des photos" as UC_Photos
  usecase "Récupérer le GPS" as UC_Gps
  usecase "Contrôler les champs et détecter les anomalies" as UC_Ctrl
  usecase "Calculer le score de risque" as UC_Score
  usecase "Comparer les quantités et contrôler les écarts" as UC_Comp
  usecase "Valider l'inventaire conforme (vert)" as UC_Vert
  usecase "Mettre en attente (anomalie orange)" as UC_Orange
  usecase "Créer une alerte rouge et bloquer l'opération" as UC_Rouge
  usecase "Traiter l'anomalie" as UC_Traiter
  usecase "Consulter l'anomalie" as UC_ConsAno
  usecase "Clôturer l'anomalie" as UC_Clot
  usecase "Créer / synchroniser le produit\net augmenter le stock entrant" as UC_StockIn
  usecase "Consulter l'historique d'inventaire" as UC_Hist
}

' Ordre vertical (de haut en bas)
UC_Compt -[hidden]left-> UC_Vert
UC_Vert -[hidden]left-> UC_Orange
UC_Orange -[hidden]left-> UC_Rouge
UC_Rouge -[hidden]left-> UC_Traiter
UC_Traiter -[hidden]left-> UC_Hist
UC_StockIn -[hidden]down-> DOL

' Maintenir les cas sources dans la colonne de l'acteur
RESP -[hidden]down-> UC_Ctrl

' Acteurs
RESP -- UC_Prep
RESP -- UC_Compt
RESP -- UC_Soum
RESP -- UC_Entrepot
RESP -- UC_Hist
SA -- UC_Comp
SA -- UC_Vert
SA -- UC_Orange
SA -- UC_Rouge
SA -- UC_ConsAno
SA -- UC_Traiter
SA -- UC_Hist
UC_StockIn -- DOL

' Relations
UC_Compt ..> UC_Prep : <<include>>
UC_Compt ..> UC_Soum : <<include>>
UC_Soum ..> UC_Entrepot : <<include>>
UC_Soum ..> UC_Photos : <<include>>
UC_Soum ..> UC_Gps : <<include>>
UC_Soum ..> UC_Ctrl : <<include>>
UC_Ctrl ..> UC_Score : <<include>>
UC_Vert ..> UC_Comp : <<extend>>
UC_Orange ..> UC_Comp : <<extend>>
UC_Rouge ..> UC_Comp : <<extend>>
UC_Vert ..> UC_StockIn : <<include>>
UC_Traiter ..> UC_ConsAno : <<include>>
UC_Traiter ..> UC_Clot : <<include>>
UC_Traiter ..> UC_StockIn : <<include>>

@enduml
```

### 2.2 Transferts entre entrepôts

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 2 (2/2) : Transferts entre entrepôts
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Agent entreprise" as AG
actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Transferts entre entrepôts" {
  usecase "Créer / synchroniser le produit\net augmenter le stock entrant" as UC_StockIn
  usecase "Sélectionner les entrepôts et les produits" as UC_TSel
  usecase "Déclarer le départ" as UC_TDep
  usecase "Ajouter les preuves de départ" as UC_TPreuve
  usecase "Capturer le GPS de départ" as UC_TGps
  usecase "Passer en transit" as UC_TTransit
  usecase "Déclarer la réception" as UC_TRecep
  usecase "Scanner les produits reçus" as UC_TScan
  usecase "Créer le brouillon de réception" as UC_TBrouillon
  usecase "Comparer quantité reçue et expédiée" as UC_TComp
  usecase "Déclarer l'écart" as UC_TEcart
  usecase "Valider le transfert" as UC_TValid
  usecase "Arbitrer l'anomalie" as UC_TArbitre
  usecase "Bloquer le transfert" as UC_TBloque
  usecase "Ajuster les stocks\n(source diminue, destination augmente)" as UC_TAjuste
}

' Ordre vertical (de haut en bas)
UC_TSel -[hidden]left-> UC_TDep
UC_TDep -[hidden]left-> UC_TRecep
UC_TRecep -[hidden]left-> UC_TScan
UC_TScan -[hidden]left-> UC_TEcart
UC_TEcart -[hidden]left-> UC_TValid
UC_TValid -[hidden]left-> UC_TArbitre
UC_StockIn -[hidden]down-> DOL

' Maintenir les cas sources dans la colonne de l'acteur
AG -[hidden]down-> UC_TAjuste
AG -[hidden]down-> UC_TBloque

' Acteurs
UC_StockIn -- DOL
AG -- UC_TSel
AG -- UC_TDep
AG -- UC_TRecep
AG -- UC_TScan
SA -- UC_TValid
SA -- UC_TEcart
SA -- UC_TArbitre

' Relations
UC_TAjuste ..> UC_StockIn : <<extend>>
UC_TDep ..> UC_TPreuve : <<include>>
UC_TDep ..> UC_TGps : <<include>>
UC_TDep ..> UC_TTransit : <<include>>
UC_TRecep ..> UC_TScan : <<include>>
UC_TRecep ..> UC_TBrouillon : <<include>>
UC_TRecep ..> UC_TComp : <<include>>
UC_TEcart ..> UC_TComp : <<extend>>
UC_TValid ..> UC_TAjuste : <<include>>
UC_TArbitre ..> UC_TAjuste : <<include>>
UC_TBloque ..> UC_TArbitre : <<extend>>

@enduml
```

---

## 3. Gestion, expédition et livraison des commandes

Couvre la récupération / synchronisation des commandes validées depuis Dolibarr, la réservation des produits, l'exécution de l'expédition et de la livraison avec preuves terrain (GPS, photos, horodatage) et l'arbitrage des écarts de livraison.

### 3.1 Gestion des commandes et réservations

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 3 (1/2) : Gestion des commandes et réservations
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Commandes et réservations" {
  usecase "Afficher les commandes Dolibarr" as UC_CAff
  usecase "Afficher les commandes validées" as UC_CVal
  usecase "Aperçu du bon de commande" as UC_CApercu
  usecase "Exporter le bon de commande" as UC_CExport
  usecase "Synchroniser les commandes" as UC_CSync
  usecase "Suivre la commande" as UC_CSuivi
  usecase "Réserver les produits" as UC_CReserv
  usecase "Changer le statut de la commande" as UC_CStatut
}

' Ordre vertical (de haut en bas)
UC_CAff -[hidden]left-> UC_CVal
UC_CVal -[hidden]left-> UC_CApercu
UC_CApercu -[hidden]left-> UC_CExport
UC_CExport -[hidden]left-> UC_CSync
UC_CSync -[hidden]left-> UC_CSuivi
UC_CStatut -[hidden]down-> DOL

' Maintenir les cas sources dans la colonne de l'acteur
SA -[hidden]down-> UC_CReserv
SA -[hidden]down-> UC_CStatut

' Acteurs
SA -- UC_CAff
SA -- UC_CVal
SA -- UC_CApercu
SA -- UC_CExport
SA -- UC_CSync
SA -- UC_CSuivi
UC_CAff -- DOL
UC_CVal -- DOL
UC_CSync -- DOL

' Relations
UC_CSync ..> UC_CReserv : <<include>>
UC_CReserv ..> UC_CStatut : <<include>>
UC_CStatut ..> UC_CSuivi : <<extend>>

@enduml
```

### 3.2 Expédition et livraison des commandes

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 3 (2/2) : Expédition et livraison des commandes
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Agent PHAOS" as AG
actor "Dolibarr API" as DOL

rectangle "Expédition et livraison" {
  usecase "Choisir une commande" as UC_ECmd
  usecase "Démarrer l'expédition" as UC_EStart
  usecase "Confirmer la livraison" as UC_ELivr
  usecase "Ajouter les preuves\n(photos, GPS, horodatage)" as UC_EPreuve
  usecase "Générer le bon de livraison" as UC_EBl
  usecase "Créer la quantité brouillon" as UC_EBrouillon
  usecase "Comparer les quantités" as UC_EComp
  usecase "Valider la livraison" as UC_EValid
  usecase "Déclarer un écart" as UC_EEcart
  usecase "Arbitrer l'anomalie" as UC_EArbitre
  usecase "Diminuer définitivement le stock" as UC_EStock
  usecase "Bloquer l'expédition" as UC_EBloque
}

' Ordre vertical (de haut en bas)
UC_ECmd -[hidden]left-> UC_EStart
UC_EStart -[hidden]left-> UC_ELivr
UC_ELivr -[hidden]left-> UC_EValid
UC_EValid -[hidden]left-> UC_EEcart
UC_EEcart -[hidden]left-> UC_EArbitre

' Maintenir les cas sources dans la colonne de l'acteur
SA -[hidden]down-> UC_EBloque

' Acteurs
AG -- UC_ECmd
AG -- UC_EStart
AG -- UC_ELivr
SA -- UC_EComp
SA -- UC_EValid
SA -- UC_EEcart
SA -- UC_EArbitre
UC_EBl -- DOL
UC_EBrouillon -- DOL

' Relations
UC_EStart ..> UC_EPreuve : <<include>>
UC_ELivr ..> UC_EPreuve : <<include>>
UC_ELivr ..> UC_EBl : <<include>>
UC_ELivr ..> UC_EBrouillon : <<include>>
UC_EValid ..> UC_EComp : <<extend>>
UC_EEcart ..> UC_EComp : <<extend>>
UC_EValid ..> UC_EStock : <<include>>
UC_EBloque ..> UC_EArbitre : <<extend>>

@enduml
```

---

## 4. Enregistrement des ventes et distribution (gratuite ou subventionnée)

Capture les deux grands canaux de sortie finale vers les clients ou ménages bénéficiaires, avec validation, preuves, coordonnées GPS, mise à jour des stocks et des statuts, et synchronisation avec Dolibarr. Aucun suivi de recouvrement n'est prévu pour les ventes ; le prix n'est saisi que pour une distribution subventionnée.

### 4.1 Enregistrement des ventes

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 4 (1/2) : Enregistrement des ventes
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Revendeur" as REV
actor "Dolibarr API" as DOL

rectangle "Enregistrement des ventes" {
  usecase "Saisir la vente" as UC_V1
  usecase "Ajouter les produits" as UC_V2
  usecase "Renseigner le moyen de paiement" as UC_V4
  usecase "Ajouter les preuves" as UC_V5
  usecase "Valider la vente" as UC_V6
  usecase "Calculer le montant" as UC_V3
  usecase "Capturer le GPS" as UC_V7
  usecase "Enregistrer le paiement comme payé" as UC_V8
  usecase "Créer la facture" as UC_V9
  usecase "Mettre à jour le stock" as UC_V10
  usecase "Changer le statut produit" as UC_V11
}

' Ordre vertical (de haut en bas)
UC_V1 -[hidden]left-> UC_V2
UC_V2 -[hidden]left-> UC_V4
UC_V4 -[hidden]left-> UC_V5
UC_V5 -[hidden]left-> UC_V6

' Acteurs
REV -- UC_V1
REV -- UC_V2
REV -- UC_V4
REV -- UC_V5
REV -- UC_V6
UC_V9 -- DOL

' Relations
UC_V1 ..> UC_V3 : <<include>>
UC_V6 ..> UC_V7 : <<include>>
UC_V6 ..> UC_V8 : <<include>>
UC_V6 ..> UC_V9 : <<include>>
UC_V6 ..> UC_V10 : <<include>>
UC_V6 ..> UC_V11 : <<include>>

@enduml
```

### 4.2 Distribution gratuite ou subventionnée

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 4 (2/2) : Distribution gratuite ou subventionnée
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Distributeur" as DIST
actor "Dolibarr API" as DOL

rectangle "Distribution gratuite ou subventionnée" {
  usecase "Choisir le canal de distribution" as UC_D1
  usecase "Sélectionner le produit" as UC_D2
  usecase "Sélectionner le ménage" as UC_D3
  usecase "Renseigner le projet" as UC_D4
  usecase "Renseigner la localisation" as UC_D5
  usecase "Ajouter les preuves de distribution" as UC_D6
  usecase "Valider la distribution" as UC_D7
  usecase "Saisir le prix du produit\n(canal subventionné)" as UC_D9
  usecase "Marquer le paiement non applicable\n(canal gratuit)" as UC_D10
  usecase "Capturer le GPS de distribution" as UC_D8
  usecase "Marquer le paiement payé" as UC_D11
  usecase "Diminuer le stock" as UC_D12
  usecase "Marquer le produit distribué" as UC_D13
  usecase "Synchroniser Dolibarr" as UC_D14
}

' Ordre vertical (de haut en bas)
UC_D1 -[hidden]left-> UC_D2
UC_D2 -[hidden]left-> UC_D3
UC_D3 -[hidden]left-> UC_D4
UC_D4 -[hidden]left-> UC_D5
UC_D5 -[hidden]left-> UC_D6
UC_D6 -[hidden]left-> UC_D7
UC_D14 -[hidden]down-> DOL

' Maintenir les cas sources dans la colonne de l'acteur
DIST -[hidden]down-> UC_D9
DIST -[hidden]down-> UC_D10
DIST -[hidden]down-> UC_D11

' Acteurs
DIST -- UC_D1
DIST -- UC_D2
DIST -- UC_D3
DIST -- UC_D4
DIST -- UC_D5
DIST -- UC_D6
DIST -- UC_D7
UC_D14 -- DOL

' Relations
UC_D9 ..> UC_D1 : <<extend>>
UC_D10 ..> UC_D1 : <<extend>>
UC_D7 ..> UC_D8 : <<include>>
UC_D11 ..> UC_D7 : <<extend>>
UC_D7 ..> UC_D12 : <<include>>
UC_D7 ..> UC_D13 : <<include>>
UC_D7 ..> UC_D14 : <<include>>

@enduml
```

---

## 5. Consultation des produits, lots et historiques

Permet de retrouver rapidement un produit ou un lot (par saisie ou scan QR) pour consulter sa fiche, son statut, son historique de mouvements, son stock, son QR et sa localisation / cartographie. Le système vérifie les données locales et Dolibarr.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 5 : Consultation des produits, lots et historiques
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as ENT
actor "Agent terrain" as AG
actor "Dolibarr API" as DOL

rectangle "Consultation des produits, lots et historiques" {
  usecase "Rechercher par numéro de série" as UC_Serie
  usecase "Rechercher par lot" as UC_Lot
  usecase "Scanner un QR" as UC_Scan
  usecase "Vérifier l'existence\n(données locales et Dolibarr)" as UC_Verif
  usecase "Afficher la fiche produit" as UC_Fiche
  usecase "Afficher les statuts" as UC_Statut
  usecase "Afficher l'historique des mouvements" as UC_Histo
  usecase "Afficher le stock et le QR" as UC_Stock
  usecase "Afficher la localisation / cartographie" as UC_Loc
}

' Ordre vertical (de haut en bas)
UC_Serie -[hidden]left-> UC_Lot
UC_Lot -[hidden]left-> UC_Scan
UC_Statut -[hidden]left-> UC_Histo
UC_Histo -[hidden]left-> UC_Stock
UC_Stock -[hidden]left-> UC_Loc
UC_Fiche -[hidden]down-> DOL

SA -- UC_Serie
SA -- UC_Lot
ENT -- UC_Serie
ENT -- UC_Scan
AG -- UC_Scan
UC_Verif -- DOL

UC_Serie ..> UC_Verif : <<include>>
UC_Lot ..> UC_Verif : <<include>>
UC_Scan ..> UC_Verif : <<include>>
UC_Verif ..> UC_Fiche : <<include>>
UC_Statut ..> UC_Fiche : <<extend>>
UC_Histo ..> UC_Fiche : <<extend>>
UC_Stock ..> UC_Fiche : <<extend>>
UC_Loc ..> UC_Fiche : <<extend>>

@enduml
```

---

## 6. Tableau de bord, KPI et cartographie

Consolide les indicateurs clés, mouvements, anomalies, stocks, ventes, distributions et zones géographiques pour le Superadmin, les responsables d'entreprise, les bailleurs et les ministères. Offre la vision globale nécessaire au pilotage du projet.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 6 : Tableau de bord, KPI et cartographie
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as ENT
actor "Bailleur / Ministère" as INST
actor "Dolibarr API" as DOL

rectangle "Tableau de bord, KPI et cartographie" {
  rectangle "Pilotage Superadmin" as GRP_SA {
    usecase "Comparer les entreprises" as UC_Compare
    usecase "Suivre les anomalies" as UC_Ano
    usecase "Afficher les courbes mensuelles" as UC_Courbes
    usecase "Afficher les barres d'activité" as UC_Barres
  }
  rectangle "Suivi entreprise" as GRP_ENT {
    usecase "Afficher les cartes" as UC_Cartes
    usecase "Suivre les stocks" as UC_Stocks
    usecase "Afficher les points de vente" as UC_PdV
  }
  rectangle "Suivi bailleur et ministère" as GRP_INST {
    usecase "Afficher les régions couvertes" as UC_Regions
    usecase "Filtrer les interventions" as UC_Filtre
    usecase "Afficher les distributions" as UC_Distrib
  }
  usecase "Calculer les KPI" as UC_Kpi
  usecase "Exporter les données" as UC_Export
}

' Ordre vertical (de haut en bas)
UC_Compare -[hidden]left-> UC_Ano
UC_Ano -[hidden]left-> UC_Courbes
UC_Courbes -[hidden]left-> UC_Barres
UC_Barres -[hidden]left-> UC_Cartes
UC_Cartes -[hidden]left-> UC_Stocks
UC_Stocks -[hidden]left-> UC_PdV
UC_PdV -[hidden]left-> UC_Regions
UC_Regions -[hidden]left-> UC_Filtre
UC_Filtre -[hidden]left-> UC_Distrib
UC_Export -[hidden]down-> DOL

SA -- UC_Kpi
SA -- UC_Compare
SA -- UC_Ano
SA -- UC_Courbes
SA -- UC_Barres
ENT -- UC_Cartes
ENT -- UC_Stocks
ENT -- UC_PdV
INST -- UC_Regions
INST -- UC_Filtre
INST -- UC_Distrib
UC_Kpi -- DOL

UC_Export ..> UC_Kpi : <<extend>>
UC_Cartes ..> UC_Kpi : <<include>>
UC_Courbes ..> UC_Kpi : <<include>>
UC_Barres ..> UC_Kpi : <<include>>
UC_Compare ..> UC_Kpi : <<include>>

@enduml
```
