# Diagrammes de cas d'utilisation — Fonctionnalités clés (v3)

Ce document présente les diagrammes de cas d'utilisation des **5 fonctionnalités essentielles** de **PHAOS TRACE**. Chaque diagramme décrit uniquement le **processus général** de la fonctionnalité, tel qu'il est effectivement codé dans l'API (`apps/api/src/modules`) : contrôleurs, rôles `@Roles` et services.

Chaque diagramme est positionné selon la **plateforme réellement utilisée** (application web `apps/web` ou application mobile `apps/mobile`) : une fonctionnalité uniquement web n'affiche que la plateforme, une fonctionnalité uniquement mobile n'affiche que le mobile, et une fonctionnalité présente sur les deux sépare distinctement « Plateforme web » et « Application mobile ».

Les fonctionnalités de support (activation des QR, gestion des comptes, abonnements, organisations, imports, garanties, notifications, etc.) ne sont pas représentées ici.

## Sommaire

1. [Génération des QR codes](#1-génération-des-qr-codes)
2. [Enregistrement des mouvements de produit](#2-enregistrement-des-mouvements-de-produit)
3. [Gestion des anomalies et alertes](#3-gestion-des-anomalies-et-alertes)
4. [Consultation des produits et historiques](#4-consultation-des-produits-et-historiques) (4.1 web, 4.2 mobile)
5. [Tableau de bord et cartographie](#5-tableau-de-bord-et-cartographie)

## Acteurs (rôles existants dans le code)

| Acteur | Rôle applicatif |
|---|---|
| Superadmin | `SUPERADMIN` |
| Responsable entreprise | `RESPONSABLE_ENTREPRISE` |
| Agent terrain | `AGENT_TERRAIN` |
| Revendeur | `REVENDEUR` |
| Ministère | `MINISTERE` |
| Dolibarr API | système externe (ERP) |

## Conventions de mise en page

- Chaque fonctionnalité est cadrée par un rectangle « Plateforme web » et/ou « Application mobile » ; un même acteur présent sur les deux supports est représenté séparément dans chacun.
- Le Responsable produit n'utilise que le mobile (activation des QR, hors périmètre des 5 fonctionnalités) : il n'apparaît pas ici.
- Acteurs humains à gauche, système externe (Dolibarr API) à droite, cas d'utilisation à l'intérieur du rectangle du système.
- Le « Système PHAOS » est représenté par la frontière du système (le `rectangle`), pas par un acteur.
- Directives : `left to right direction`, `skinparam linetype ortho`, `nodesep 110`, `ranksep 160`, liens invisibles `-[hidden]left->` pour l'ordre vertical, `rectangle` imbriqués pour regrouper les cas.

---

## 1. Génération des QR codes

*Support : plateforme web uniquement.*

Le Superadmin soumet une liste de numéros de série. Le système prépare les charges utiles QR signées (HMAC) en mémoire (prévisualisation), puis génère en lot, dans une transaction unique, le QR (image PNG) rattaché 1-à-1 à son produit avec le statut initial « non attribué ». Le Responsable entreprise consulte la liste de ses QR. Le Superadmin peut contrôler les doublons, régénérer ou bloquer un QR (le blocage déclenche une alerte) et exporter les planches d'étiquettes en PDF.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 1 : Génération des QR codes (plateforme web)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as RE

rectangle "Plateforme web : Génération des QR codes" {
  usecase "Prévisualiser un lot de QR" as UC_Prev
  usecase "Générer un lot de QR" as UC_Gen
  usecase "Enregistrer le QR et son image" as UC_Stock
  usecase "Vérifier les doublons" as UC_Doublon
  usecase "Régénérer un QR" as UC_Regen
  usecase "Bloquer un QR" as UC_Bloquer
  usecase "Générer une alerte" as UC_Alerte
  usecase "Lister les QR" as UC_Liste
  usecase "Exporter les étiquettes en PDF" as UC_Pdf
}

' Ordre vertical (de haut en bas)
UC_Prev -[hidden]left-> UC_Gen
UC_Gen -[hidden]left-> UC_Doublon
UC_Doublon -[hidden]left-> UC_Regen
UC_Regen -[hidden]left-> UC_Bloquer
UC_Bloquer -[hidden]left-> UC_Liste
UC_Liste -[hidden]left-> UC_Pdf

' Acteurs
SA -- UC_Prev
SA -- UC_Gen
SA -- UC_Regen
SA -- UC_Bloquer
SA -- UC_Doublon
SA -- UC_Liste
SA -- UC_Pdf
RE -- UC_Liste

' Relations
UC_Gen ..> UC_Stock : <<include>>
UC_Regen ..> UC_Stock : <<include>>
UC_Bloquer ..> UC_Alerte : <<include>>
UC_Prev ..> UC_Gen : <<extend>>

@enduml
```

---

## 2. Enregistrement des mouvements de produit

*Support : application mobile uniquement.*

Enregistre les mouvements de produits réalisés sur le terrain, avec leurs preuves (photos, coordonnées GPS) :

- **Vente** : à un revendeur (par l'agent terrain), à un ménage (par l'agent terrain) ou à un ménage (par le revendeur), avec synchronisation vers Dolibarr.
- **Distribution** : gratuite ou subventionnée, à un ménage dans le cadre d'un projet.
- **SAV** : retour, rebut et remplacement de produit.

Les ventes sont faites par l'agent terrain (au revendeur ou au ménage) et par le revendeur (au ménage) ; les distributions, retours, rebuts et remplacements par l'agent terrain. Chaque mouvement met à jour le stock et émet l'événement `stock.mouvement`.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 2 : Enregistrement des mouvements de produit (application mobile)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Agent terrain" as AG
actor "Revendeur" as REV
actor "Dolibarr API" as DOL

rectangle "Application mobile : Enregistrement des mouvements de produit" {
  rectangle "Ventes" as GRP_VTE {
    usecase "Enregistrer une vente\n(revendeur ou ménage)" as UC_Vente
  }
  rectangle "Distributions" as GRP_DIS {
    usecase "Enregistrer une distribution\n(gratuite ou subventionnée)" as UC_Distrib
  }
  rectangle "SAV" as GRP_SAV {
    usecase "Enregistrer un retour" as UC_Retour
    usecase "Enregistrer un rebut" as UC_Rebut
    usecase "Enregistrer un remplacement" as UC_Remp
  }
  usecase "Ajouter les preuves\n(photos, GPS)" as UC_Preuves
  usecase "Mettre à jour le stock" as UC_Stock
  usecase "Synchroniser Dolibarr" as UC_SyncDol
}

' Ordre vertical (de haut en bas)
UC_Vente -[hidden]left-> UC_Distrib
UC_Distrib -[hidden]left-> UC_Retour
UC_Retour -[hidden]left-> UC_Rebut
UC_Rebut -[hidden]left-> UC_Remp
UC_SyncDol -[hidden]down-> DOL

' Acteurs
AG -- UC_Vente
REV -- UC_Vente
AG -- UC_Distrib
AG -- UC_Retour
AG -- UC_Rebut
AG -- UC_Remp
UC_SyncDol -- DOL

' Relations
UC_Vente ..> UC_Preuves : <<include>>
UC_Vente ..> UC_Stock : <<include>>
UC_Vente ..> UC_SyncDol : <<include>>
UC_Distrib ..> UC_Preuves : <<include>>
UC_Distrib ..> UC_Stock : <<include>>
UC_Distrib ..> UC_SyncDol : <<include>>
UC_Retour ..> UC_Stock : <<include>>
UC_Rebut ..> UC_Stock : <<include>>
UC_Remp ..> UC_Stock : <<include>>

@enduml
```

---

## 3. Gestion des anomalies et alertes

*Support : plateforme web uniquement.*

Le système enregistre des anomalies (doublon ou QR inconnu, écart de quota de distribution, preuve de facture manquante, etc.) et leur attribue une gravité (critique, élevée, moyenne ↔ rouge, orange, jaune) avec un score de risque. Les alertes sont consultables et filtrables par statut, couleur et type ; le Superadmin change le statut d'une anomalie (ouverte, en cours, résolue) et la traite.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 3 : Gestion des anomalies et alertes (plateforme web)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as RE

rectangle "Plateforme web : Gestion des anomalies et alertes" {
  usecase "Détecter une anomalie" as UC_Det
  usecase "Définir la gravité et le score de risque" as UC_Grav
  usecase "Générer une alerte" as UC_Alerte
  usecase "Consulter et filtrer les alertes" as UC_Liste
  usecase "Consulter le détail d'une anomalie" as UC_Detail
  usecase "Changer le statut de l'anomalie" as UC_Statut
  usecase "Traiter l'anomalie" as UC_Trait
}

' Ordre vertical (de haut en bas)
UC_Det -[hidden]left-> UC_Grav
UC_Grav -[hidden]left-> UC_Alerte
UC_Alerte -[hidden]left-> UC_Liste
UC_Liste -[hidden]left-> UC_Detail
UC_Detail -[hidden]left-> UC_Statut
UC_Statut -[hidden]left-> UC_Trait

' Acteurs
SA -- UC_Liste
SA -- UC_Detail
SA -- UC_Statut
SA -- UC_Trait
RE -- UC_Liste
RE -- UC_Detail

' Relations
UC_Det ..> UC_Grav : <<include>>
UC_Det ..> UC_Alerte : <<include>>
UC_Detail ..> UC_Liste : <<extend>>
UC_Statut ..> UC_Detail : <<extend>>
UC_Trait ..> UC_Detail : <<extend>>

@enduml
```

---

## 4. Consultation des produits et historiques

*Support : plateforme web **et** application mobile (deux diagrammes distincts).*

### 4.1 Plateforme web

Traçabilité d'un produit par numéro de série, historique des mouvements (filtrable, exportable), vérification des mouvements avec détail, et galerie des preuves photos (Superadmin uniquement).

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 4.1 : Consultation des produits et historiques (plateforme web)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as RE
actor "Ministère" as MIN

rectangle "Plateforme web : Consultation des produits et historiques" {
  usecase "Consulter la traçabilité d'un produit\n(par numéro de série)" as UC_Trace
  usecase "Consulter l'historique des mouvements" as UC_Histo
  usecase "Filtrer l'historique" as UC_Filtre
  usecase "Exporter l'historique" as UC_Export
  usecase "Vérifier les mouvements" as UC_Verif
  usecase "Consulter le détail d'un mouvement" as UC_Detail
  usecase "Consulter la galerie des preuves photos" as UC_Galerie
}

' Ordre vertical (de haut en bas)
UC_Trace -[hidden]left-> UC_Histo
UC_Histo -[hidden]left-> UC_Filtre
UC_Filtre -[hidden]left-> UC_Export
UC_Export -[hidden]left-> UC_Verif
UC_Verif -[hidden]left-> UC_Detail
UC_Detail -[hidden]left-> UC_Galerie

' Acteurs
SA -- UC_Trace
SA -- UC_Histo
SA -- UC_Verif
SA -- UC_Galerie
RE -- UC_Trace
RE -- UC_Histo
RE -- UC_Verif
MIN -- UC_Histo
MIN -- UC_Verif

' Relations
UC_Histo ..> UC_Filtre : <<include>>
UC_Export ..> UC_Histo : <<extend>>
UC_Detail ..> UC_Verif : <<extend>>

@enduml
```

### 4.2 Application mobile

Recherche d'un produit (saisie ou scan du QR) puis consultation de sa fiche et de son historique, pour le Superadmin et le Responsable entreprise.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 4.2 : Consultation des produits (application mobile)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as RE

rectangle "Application mobile : Consultation des produits" {
  usecase "Rechercher un produit\n(saisie ou scan du QR)" as UC_Scan
  usecase "Consulter la fiche du produit" as UC_Fiche
  usecase "Consulter l'historique du produit" as UC_Histo
}

' Ordre vertical (de haut en bas)
UC_Scan -[hidden]left-> UC_Fiche
UC_Fiche -[hidden]left-> UC_Histo

' Acteurs
SA -- UC_Scan
RE -- UC_Scan

' Relations
UC_Scan ..> UC_Fiche : <<include>>
UC_Histo ..> UC_Fiche : <<extend>>

@enduml
```

---

## 5. Tableau de bord et cartographie

*Support : plateforme web uniquement.*

Trois vues de pilotage selon le profil : **Superadmin** (vue globale regroupant les vues entreprise et institutionnelle), **Responsable entreprise** (stock, ventes du mois, chiffre d'affaires, distributions, QR actifs, taux d'atteinte) et **Ministère** (projets actifs, quota, distributions réalisées, reste à distribuer, taux d'avancement). La cartographie positionne les mouvements (GPS mobile ou, à défaut, région). Un rapport unifié est consultable et exportable.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Fonctionnalité 5 : Tableau de bord et cartographie (plateforme web)
left to right direction
skinparam linetype ortho
skinparam nodesep 110
skinparam ranksep 160
skinparam defaultTextAlignment center

actor "Superadmin" as SA
actor "Responsable entreprise" as RE
actor "Ministère" as MIN

rectangle "Plateforme web : Tableau de bord et cartographie" {
  usecase "Consulter le tableau de bord global" as UC_Global
  usecase "Consulter le tableau de bord entreprise" as UC_Ent
  usecase "Consulter le tableau de bord institutionnel" as UC_Inst
  usecase "Calculer les indicateurs (KPI)" as UC_Kpi
  usecase "Consulter la cartographie des mouvements" as UC_Carte
  usecase "Filtrer par région" as UC_Region
  usecase "Consulter le rapport unifié" as UC_Rapport
  usecase "Exporter le rapport" as UC_Export
}

' Ordre vertical (de haut en bas)
UC_Global -[hidden]left-> UC_Ent
UC_Ent -[hidden]left-> UC_Inst
UC_Inst -[hidden]left-> UC_Carte
UC_Carte -[hidden]left-> UC_Region
UC_Region -[hidden]left-> UC_Rapport
UC_Rapport -[hidden]left-> UC_Export

' Acteurs
SA -- UC_Global
SA -- UC_Ent
SA -- UC_Inst
SA -- UC_Carte
SA -- UC_Rapport
RE -- UC_Ent
RE -- UC_Carte
RE -- UC_Rapport
MIN -- UC_Inst
MIN -- UC_Carte
MIN -- UC_Rapport

' Relations
UC_Global ..> UC_Kpi : <<include>>
UC_Ent ..> UC_Kpi : <<include>>
UC_Inst ..> UC_Kpi : <<include>>
UC_Region ..> UC_Carte : <<extend>>
UC_Export ..> UC_Rapport : <<extend>>

@enduml
```
