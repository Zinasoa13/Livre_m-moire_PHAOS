# Diagrammes de cas d'utilisation — 6 modules essentiels (MVP)

Ce document extrait de `usecase.md` les 6 modules du noyau central de PHAOS. Ils forment la chaîne complète de valeur du projet :

**identifier (QR) → stocker / transférer → acheminer (commandes / livraisons) → céder (ventes / distributions) → tracer (consultation / historique) → piloter (KPI / carte)**

Les modules de gestion des comptes, sessions, abonnements, organisations, retours, rebuts et SAV restent utiles mais s'appuient sur ce noyau dans une première phase.

## Sommaire

1. [Génération et activation des QR codes](#1-génération-et-activation-des-qr-codes)
2. [Gestion des stocks, inventaire et transferts entre entrepôts](#2-gestion-des-stocks-inventaire-et-transferts-entre-entrepôts)
3. [Gestion, expédition et livraison des commandes](#3-gestion-expédition-et-livraison-des-commandes)
4. [Enregistrement des ventes et distribution (gratuite ou subventionnée)](#4-enregistrement-des-ventes-et-distribution-gratuite-ou-subventionnée)
5. [Consultation des produits, lots et historiques](#5-consultation-des-produits-lots-et-historiques)
6. [Tableau de bord, KPI et cartographie](#6-tableau-de-bord-kpi-et-cartographie)

> Convention : le « Système PHAOS » est représenté par la frontière du système (le `rectangle`). Seules les personnes et les systèmes externes (Dolibarr API) sont des acteurs.

---

## 1. Génération et activation des QR codes

Assure l'identification unique de chaque produit : génération, contrôle des doublons, impression / export PDF et activation en masse, avec blocage ou régénération en cas d'anomalie. C'est le socle technique de la traçabilité produit.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 1 : Génération et activation des QR codes
left to right direction
actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Génération et activation des QR codes" {
  usecase "Prévisualiser un lot" as UC_Prev
  usecase "Générer les QR" as UC_Gen
  usecase "Stocker le code QR" as UC_Stock
  usecase "Vérifier les doublons" as UC_Doublon
  usecase "Lister les QR" as UC_Liste
  usecase "Bloquer un QR" as UC_Bloquer
  usecase "Générer une alerte" as UC_Alerte
  usecase "Régénérer un QR" as UC_Regen
  usecase "Activer en masse" as UC_Activer
  usecase "Synchroniser la fiche sans QR" as UC_Sync
  usecase "Imprimer les étiquettes" as UC_Print
  usecase "Exporter en PDF" as UC_Pdf
}

SA -- UC_Prev
SA -- UC_Liste
SA -- UC_Activer
SA -- UC_Print
SA -- UC_Regen
UC_Alerte -- SA

UC_Prev ..> UC_Gen : <<include>>
UC_Gen ..> UC_Stock : <<include>>
UC_Stock ..> UC_Doublon : <<include>>
UC_Doublon <.. UC_Bloquer : <<extend>>
UC_Bloquer ..> UC_Alerte : <<include>>
UC_Regen ..> UC_Gen : <<include>>
UC_Activer ..> UC_Sync : <<include>>
UC_Print ..> UC_Pdf : <<include>>
UC_Sync -- DOL

@enduml
```

---

## 2. Gestion des stocks, inventaire et transferts entre entrepôts

Garantit la fiabilité des quantités (entrées, sorties, unités en transit, preuves, géolocalisation) et l'arbitrage des écarts et anomalies avant la mise à jour définitive des stocks. Regroupe l'inventaire initial / contrôle d'inventaire et les transferts.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 2 : Gestion des stocks, inventaire et transferts entre entrepôts
left to right direction
actor "Responsable produits / stock" as RESP
actor "Agent entreprise" as AG
actor "Superadmin" as SA
actor "Dolibarr API" as DOL

rectangle "Stocks, inventaire et transferts entre entrepôts" {
  ' --- Inventaire initial et contrôle d'inventaire ---
  usecase "Consulter les produits préparés" as UC_Prep
  usecase "Effectuer le comptage physique" as UC_Compt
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
  usecase "Consulter l'anomalie" as UC_ConsAno
  usecase "Traiter l'anomalie" as UC_Traiter
  usecase "Clôturer l'anomalie" as UC_Clot
  usecase "Créer / synchroniser le produit\net augmenter le stock entrant" as UC_StockIn
  usecase "Consulter l'historique d'inventaire" as UC_Hist

  ' --- Transferts entre entrepôts ---
  usecase "Sélectionner les entrepôts et les produits" as UC_TSel
  usecase "Déclarer le départ" as UC_TDep
  usecase "Ajouter les preuves de départ" as UC_TPreuve
  usecase "Capturer le GPS de départ" as UC_TGps
  usecase "Passer en transit" as UC_TTransit
  usecase "Déclarer la réception" as UC_TRecep
  usecase "Scanner les produits reçus" as UC_TScan
  usecase "Créer le brouillon de réception" as UC_TBrouillon
  usecase "Comparer quantité reçue et expédiée" as UC_TComp
  usecase "Valider le transfert" as UC_TValid
  usecase "Déclarer l'écart" as UC_TEcart
  usecase "Arbitrer l'anomalie" as UC_TArbitre
  usecase "Bloquer le transfert" as UC_TBloque
  usecase "Ajuster les stocks\n(source diminue, destination augmente)" as UC_TAjuste
}

' --- Inventaire : acteurs ---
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

' --- Inventaire : relations ---
UC_Compt ..> UC_Prep : <<include>>
UC_Compt ..> UC_Soum : <<include>>
UC_Soum ..> UC_Entrepot : <<include>>
UC_Soum ..> UC_Photos : <<include>>
UC_Soum ..> UC_Gps : <<include>>
UC_Soum ..> UC_Ctrl : <<include>>
UC_Ctrl ..> UC_Score : <<include>>
UC_Comp <.. UC_Vert : <<extend>>
UC_Comp <.. UC_Orange : <<extend>>
UC_Comp <.. UC_Rouge : <<extend>>
UC_Vert ..> UC_StockIn : <<include>>
UC_Traiter ..> UC_ConsAno : <<include>>
UC_Traiter ..> UC_Clot : <<include>>
UC_Traiter ..> UC_StockIn : <<include>>
UC_StockIn <.. UC_TAjuste : <<extend>>

' --- Transferts : acteurs ---
AG -- UC_TSel
AG -- UC_TDep
AG -- UC_TRecep
AG -- UC_TScan
SA -- UC_TValid
SA -- UC_TEcart
SA -- UC_TArbitre

' --- Transferts : relations ---
UC_TDep ..> UC_TPreuve : <<include>>
UC_TDep ..> UC_TGps : <<include>>
UC_TDep ..> UC_TTransit : <<include>>
UC_TRecep ..> UC_TScan : <<include>>
UC_TRecep ..> UC_TBrouillon : <<include>>
UC_TRecep ..> UC_TComp : <<include>>
UC_TComp <.. UC_TEcart : <<extend>>
UC_TValid ..> UC_TAjuste : <<include>>
UC_TArbitre ..> UC_TAjuste : <<include>>
UC_TArbitre <.. UC_TBloque : <<extend>>

@enduml
```

---

## 3. Gestion, expédition et livraison des commandes

Couvre la récupération / synchronisation des commandes validées depuis Dolibarr, la réservation des produits, l'exécution de l'expédition et de la livraison avec preuves terrain (GPS, photos, horodatage) et l'arbitrage des écarts de livraison.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 3 : Gestion, expédition et livraison des commandes
left to right direction
actor "Superadmin" as SA
actor "Agent PHAOS" as AG
actor "Dolibarr API" as DOL

rectangle "Commandes, expédition et livraison" {
  ' --- Commandes et réservations ---
  usecase "Afficher les commandes Dolibarr" as UC_CAff
  usecase "Afficher les commandes validées" as UC_CVal
  usecase "Aperçu du bon de commande" as UC_CApercu
  usecase "Exporter le bon de commande" as UC_CExport
  usecase "Synchroniser les commandes" as UC_CSync
  usecase "Réserver les produits" as UC_CReserv
  usecase "Suivre la commande" as UC_CSuivi
  usecase "Changer le statut de la commande" as UC_CStatut

  ' --- Expédition et livraison ---
  usecase "Choisir une commande" as UC_ECmd
  usecase "Démarrer l'expédition" as UC_EStart
  usecase "Ajouter les preuves\n(photos, GPS, horodatage)" as UC_EPreuve
  usecase "Confirmer la livraison" as UC_ELivr
  usecase "Générer le bon de livraison" as UC_EBl
  usecase "Créer la quantité brouillon" as UC_EBrouillon
  usecase "Comparer les quantités" as UC_EComp
  usecase "Valider la livraison" as UC_EValid
  usecase "Diminuer définitivement le stock" as UC_EStock
  usecase "Déclarer un écart" as UC_EEcart
  usecase "Arbitrer l'anomalie" as UC_EArbitre
  usecase "Bloquer l'expédition" as UC_EBloque
}

' --- Commandes : acteurs ---
SA -- UC_CAff
SA -- UC_CVal
SA -- UC_CApercu
SA -- UC_CExport
SA -- UC_CSync
SA -- UC_CSuivi
UC_CAff -- DOL
UC_CVal -- DOL
UC_CSync -- DOL

' --- Commandes : relations ---
UC_CSync ..> UC_CReserv : <<include>>
UC_CReserv ..> UC_CStatut : <<include>>
UC_CSuivi <.. UC_CStatut : <<extend>>

' --- Expédition : acteurs ---
AG -- UC_ECmd
AG -- UC_EStart
AG -- UC_ELivr
SA -- UC_EComp
SA -- UC_EValid
SA -- UC_EEcart
SA -- UC_EArbitre
UC_EBl -- DOL
UC_EBrouillon -- DOL

' --- Expédition : relations ---
UC_EStart ..> UC_EPreuve : <<include>>
UC_ELivr ..> UC_EPreuve : <<include>>
UC_ELivr ..> UC_EBl : <<include>>
UC_ELivr ..> UC_EBrouillon : <<include>>
UC_EComp <.. UC_EValid : <<extend>>
UC_EComp <.. UC_EEcart : <<extend>>
UC_EValid ..> UC_EStock : <<include>>
UC_EArbitre <.. UC_EBloque : <<extend>>

@enduml
```

---

## 4. Enregistrement des ventes et distribution (gratuite ou subventionnée)

Capture les deux grands canaux de sortie finale vers les clients ou ménages bénéficiaires, avec validation, preuves, coordonnées GPS, mise à jour des stocks et des statuts, et synchronisation avec Dolibarr. Aucun suivi de recouvrement n'est prévu pour les ventes ; le prix n'est saisi que pour une distribution subventionnée.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module 4 : Enregistrement des ventes et distribution (gratuite ou subventionnée)
left to right direction
actor "Revendeur" as REV
actor "Distributeur" as DIST
actor "Dolibarr API" as DOL

rectangle "Ventes et distribution" {
  ' --- Enregistrement des ventes ---
  usecase "Saisir la vente" as UC_V1
  usecase "Ajouter les produits" as UC_V2
  usecase "Calculer le montant" as UC_V3
  usecase "Renseigner le moyen de paiement" as UC_V4
  usecase "Ajouter les preuves" as UC_V5
  usecase "Valider la vente" as UC_V6
  usecase "Capturer le GPS" as UC_V7
  usecase "Enregistrer le paiement comme payé" as UC_V8
  usecase "Créer la facture" as UC_V9
  usecase "Mettre à jour le stock" as UC_V10
  usecase "Changer le statut produit" as UC_V11

  ' --- Distribution gratuite ou subventionnée ---
  usecase "Choisir le canal de distribution" as UC_D1
  usecase "Sélectionner le produit" as UC_D2
  usecase "Sélectionner le ménage" as UC_D3
  usecase "Renseigner le projet" as UC_D4
  usecase "Renseigner la localisation" as UC_D5
  usecase "Ajouter les preuves de distribution" as UC_D6
  usecase "Valider la distribution" as UC_D7
  usecase "Capturer le GPS de distribution" as UC_D8
  usecase "Saisir le prix du produit\n(canal subventionné)" as UC_D9
  usecase "Marquer le paiement non applicable\n(canal gratuit)" as UC_D10
  usecase "Marquer le paiement payé" as UC_D11
  usecase "Diminuer le stock" as UC_D12
  usecase "Marquer le produit distribué" as UC_D13
  usecase "Synchroniser Dolibarr" as UC_D14
}

' --- Ventes : acteurs ---
REV -- UC_V1
REV -- UC_V2
REV -- UC_V4
REV -- UC_V5
REV -- UC_V6
UC_V9 -- DOL

' --- Ventes : relations ---
UC_V1 ..> UC_V3 : <<include>>
UC_V6 ..> UC_V7 : <<include>>
UC_V6 ..> UC_V8 : <<include>>
UC_V6 ..> UC_V9 : <<include>>
UC_V6 ..> UC_V10 : <<include>>
UC_V6 ..> UC_V11 : <<include>>

' --- Distribution : acteurs ---
DIST -- UC_D1
DIST -- UC_D2
DIST -- UC_D3
DIST -- UC_D4
DIST -- UC_D5
DIST -- UC_D6
DIST -- UC_D7
UC_D14 -- DOL

' --- Distribution : relations ---
UC_D1 <.. UC_D9 : <<extend>>
UC_D1 <.. UC_D10 : <<extend>>
UC_D7 ..> UC_D8 : <<include>>
UC_D7 <.. UC_D11 : <<extend>>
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
UC_Fiche <.. UC_Statut : <<extend>>
UC_Fiche <.. UC_Histo : <<extend>>
UC_Fiche <.. UC_Stock : <<extend>>
UC_Fiche <.. UC_Loc : <<extend>>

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
actor "Superadmin" as SA
actor "Responsable entreprise" as ENT
actor "Bailleur / Ministère" as INST
actor "Dolibarr API" as DOL

rectangle "Tableau de bord, KPI et cartographie" {
  usecase "Calculer les KPI" as UC_Kpi
  usecase "Exporter les données" as UC_Export
  usecase "Afficher les cartes" as UC_Cartes
  usecase "Afficher les courbes mensuelles" as UC_Courbes
  usecase "Afficher les barres d'activité" as UC_Barres
  usecase "Comparer les entreprises" as UC_Compare
  usecase "Suivre les anomalies" as UC_Ano
  usecase "Suivre les stocks" as UC_Stocks
  usecase "Afficher les points de vente" as UC_PdV
  usecase "Afficher les régions couvertes" as UC_Regions
  usecase "Filtrer les interventions" as UC_Filtre
  usecase "Afficher les distributions" as UC_Distrib
}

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

UC_Kpi <.. UC_Export : <<extend>>
UC_Cartes ..> UC_Kpi : <<include>>
UC_Courbes ..> UC_Kpi : <<include>>
UC_Barres ..> UC_Kpi : <<include>>
UC_Compare ..> UC_Kpi : <<include>>

@enduml
```
