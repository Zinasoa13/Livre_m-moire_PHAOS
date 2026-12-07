# Diagramme de classes — découpage par module (PlantUML)

Ce document découpe le diagramme de classes global en 12 modules cohérents.
Dans chaque diagramme, les classes déclarées `<<externe>>` (sans attributs) appartiennent à un autre module et ne sont affichées que pour montrer les liens inter-modules.

## Sommaire

0. [Vue d'ensemble des modules](#0-vue-densemble-des-modules)
1. [Identité et accès](#1-identité-et-accès)
2. [Organisations](#2-organisations)
3. [Abonnements](#3-abonnements)
4. [Produits, lots et codes QR](#4-produits-lots-et-codes-qr)
5. [Entrepôts et contrôle d'inventaire](#5-entrepôts-et-contrôle-dinventaire)
6. [Commandes et expéditions](#6-commandes-et-expéditions)
7. [Transferts entre entrepôts](#7-transferts-entre-entrepôts)
8. [Distribution, bénéficiaires et projets](#8-distribution-bénéficiaires-et-projets)
9. [Alertes et anomalies](#9-alertes-et-anomalies)
10. [Audit](#10-audit)
11. [Ventes, retours et rebuts (conceptuel)](#11-ventes-retours-et-rebuts-conceptuel)
12. [Garanties et suivi d'usage (conceptuel)](#12-garanties-et-suivi-dusage-conceptuel)

---

## 0. Vue d'ensemble des modules

```plantuml
---
config:
  layout: elk
---
@startuml

title Vue d'ensemble des modules

' Define modules
rectangle "1. Identité et accès" as IAM
rectangle "2. Organisations" as ORG
rectangle "3. Abonnements" as ABO
rectangle "4. Produits, lots et QR" as PROD
rectangle "5. Entrepôts et inventaire" as ENT
rectangle "6. Commandes et expéditions" as CMD
rectangle "7. Transferts" as TRF
rectangle "8. Distribution et bénéficiaires" as DIST
rectangle "9. Alertes" as ALE
rectangle "10. Audit" as AUD
rectangle "11. Ventes, retours, rebuts" as VEN
rectangle "12. Garanties et suivi d'usage" as GAR

' Dependencies
IAM ..> ORG
ABO ..> IAM
ABO ..> ORG
AUD ..> IAM
ENT ..> ORG
ENT ..> PROD
PROD ..> ENT
CMD ..> PROD
TRF ..> ENT
TRF ..> PROD
DIST ..> PROD
DIST ..> ORG
DIST ..> ENT
VEN ..> PROD
GAR ..> PROD
GAR ..> DIST
ALE ..> TRF : UUID, sans ORM
ALE ..> ENT : UUID, sans ORM
ALE ..> PROD : UUID, sans ORM

@enduml
```

---

## 1. Identité et accès

Utilisateurs, rôles, permissions (RBAC) et sessions.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Identité et accès

' Define concrete classes
class Utilisateur {
    + id: UUID
    + username: String
    + email: String
    + passwordHash: String
    + firstName: String
    + lastName: String
    + phoneNumber: String
    + isActive: boolean
    + isSuspended: boolean
    + agentType: AgentType
    + roleId: UUID
    + organizationId: UUID
    + dolibarrTiersId: String
    + lastLoginAt: Date
    + nom(): String
    + est_actif(): boolean
}

class Role {
    + id: UUID
    + name: RoleName
    + label: String
    + description: String
    + isSystem: boolean
}

class Permission {
    + id: UUID
    + name: String
    + resource: String
    + action: String
    + description: String
}

class RolePermission {
    + id: UUID
    + roleId: UUID
    + permissionId: UUID
    + createdAt: Date
}

class UserSession {
    + id: UUID
    + userId: UUID
    + refreshTokenHash: String
    + ipAddress: String
    + userAgent: String
    + isRevoked: boolean
    + expiresAt: Date
}

' External class (other module)
class Organisation <<externe>>

' Enumerations
enum RoleName {
    SUPER_ADMIN
    COMPANY_MANAGER
    STOCK_MANAGER
    FIELD_AGENT
    MINISTRY
    DONOR
}

enum AgentType {
    INTERNAL
    RESELLER
    DISTRIBUTOR
}

' Relationships
Utilisateur "*" --> "1" Role : possède
Utilisateur "0..*" --> "0..1" Organisation : appartient à
Utilisateur "1" *-- "0..*" UserSession : ouvre
Role "1" *-- "0..*" RolePermission : accorde
Permission "1" *-- "0..*" RolePermission : référencée par

' Dependencies on enumerations
Utilisateur ..> RoleName : role métier
Utilisateur ..> AgentType : type agent

@enduml
```

---

## 2. Organisations

Organisations (PHAOS, entreprises, ministères, bailleurs, revendeurs, distributeurs) et leurs profils spécialisés.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Organisations

' Define concrete classes
class Organisation {
    + id: UUID
    + name: String
    + code: String
    + type: OrganizationType
    + email: String
    + phone: String
    + address: String
    + dolibarrTiersId: String
    + isActive: boolean
    + statut_validation: StatutValidationCompte
}

class CompanyProfile {
    + id: UUID
    + organizationId: UUID
    + taxId: String
    + registrationNumber: String
    + industrySector: String
    + website: String
}

class DonorProfile {
    + id: UUID
    + organizationId: UUID
    + fundingFocus: String
    + countryOfOrigin: String
    + totalCommittedFunding: decimal
}

class MinistryProfile {
    + id: UUID
    + organizationId: UUID
    + jurisdiction: String
    + department: String
    + accreditationCode: String
}

' External class (other module)
class Entrepot <<externe>>

' Enumerations
enum OrganizationType {
    PHAOS
    COMPANY
    MINISTRY
    DONOR
    RESELLER
    DISTRIBUTOR
}

enum StatutValidationCompte {
    EN_ATTENTE
    VALIDE
    REJETE
}

' Relationships
Organisation "1" *-- "0..1" CompanyProfile : profil entreprise
Organisation "1" *-- "0..1" DonorProfile : profil bailleur
Organisation "1" *-- "0..1" MinistryProfile : profil ministère
Entrepot "0..*" -- "0..*" Organisation : organisations autorisées

' Dependencies on enumerations
Organisation ..> OrganizationType : type
Organisation ..> StatutValidationCompte : validation

@enduml
```

---

## 3. Abonnements

Abonnement individuel d'un utilisateur (cycle de 30 jours) et abonnement d'une organisation à un plan de souscription avec ses fonctionnalités.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Abonnements

' Define concrete classes
class Abonnement {
    + id: UUID
    + utilisateur_id: UUID
    + statut: StatutAbonnement
    + date_debut: Date
    + date_expiration: Date
    + pourcentage_restant: float
    + initialiserCycleAvantInsertion(): void
    + calculerPourcentageRestant(referenceDate: Date): double
    + actualiserEtatEtPourcentage(referenceDate: Date): void
    + activerCycle30Jours(dateDebut: Date): void
    + suspendre(): void
    + marquerExpire(): void
    + estActifEtValide(referenceDate: Date): boolean
}

class Subscription {
    + id: UUID
    + organizationId: UUID
    + planId: UUID
    + status: SubscriptionStatus
    + startDate: Date
    + endDate: Date
    + autoRenew: boolean
}

class SubscriptionPlan {
    + id: UUID
    + code: String
    + name: String
    + price: decimal
    + currency: String
    + durationMonths: int
    + isActive: boolean
}

class SubscriptionFeature {
    + id: UUID
    + code: String
    + name: String
    + description: String
}

class PlanFeature {
    + id: UUID
    + planId: UUID
    + featureId: UUID
    + isEnabled: boolean
    + limitValue: int
}

' External classes (other modules)
class Utilisateur <<externe>>
class Organisation <<externe>>

' Enumerations
enum StatutAbonnement {
    ACTIF
    EXPIRE
    SUSPENDU
}

enum SubscriptionStatus {
    ACTIVE
    EXPIRED
    SUSPENDED
    CANCELLED
}

' Relationships
Utilisateur "1" -- "0..1" Abonnement : client abonné
Organisation "1" -- "0..*" Subscription : souscrit
SubscriptionPlan "1" -- "0..*" Subscription : définit
SubscriptionPlan "1" *-- "0..*" PlanFeature : comprend
SubscriptionFeature "1" -- "0..*" PlanFeature : configure

' Dependencies on enumerations
Abonnement ..> StatutAbonnement : état
Subscription ..> SubscriptionStatus : état

@enduml
```

---

## 4. Produits, lots et codes QR

Import de fichiers, lots métier, produits (numéro de série, conformité, stock) et code QR associé.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Produits, lots et codes QR

' Define concrete classes
class LotImport {
    + id: UUID
    + nom_fichier: String
    + empreinte_fichier: String
    + nombre_lignes: int
    + statut: StatutLotImport
    + nomFichier(): String
    + empreinteFichier(): String
}

class LotProduit {
    + id: UUID
    + code_lot: String
    + id_entreprise_ref: UUID
    + signature_caracteristiques: String
}

class Produit {
    + id: UUID
    + numero_serie: String
    + id_produit: String
    + entreprise: String
    + reference_lot: String
    + categorie: String
    + modele: String
    + combustible: String
    + materiau: String
    + prix_indicatif: double
    + masse: double
    + rendement: double
    + economie_combustible: double
    + dimensions: String
    + unites: int
    + statut_conformite: StatutConformite
    + score_risque: float
    + statut_stock: StatutStock
    + unites_en_transit: int
    + entrepot_id: UUID
    + lot_import_id: UUID
    + lot_produit_id: UUID
    + code_qr_id: UUID
    + id_produit_dolibarr: String
    + rattacherAEntrepotEnStock(entrepotId: UUID): void
    + verrouillerEnLitigeTransfert(motif: String): void
    + leverLitigeTransfert(prochainStatutStock: StatutStock): void
    + verifierEligibiliteDistributionOuTransfert(): boolean
    + peutEtreDistribueOuTransfere(): boolean
    + estBloque(): boolean
}

class CodeQR {
    + id: UUID
    + code: String
    + url_image: String
    + statut: StatutCodeQr
    + date_generation: Date
    + date_activation: Date
    + produit_id: UUID
    + estActivable(): boolean
    + estActive(): boolean
    + estReserve(): boolean
    + estBloque(): boolean
}

' External class (other module)
class Entrepot <<externe>>

' Enumerations
enum StatutLotImport {
    EN_COURS
    VALIDE
    REJETE
}

enum StatutStock {
    EN_ATTENTE
    EN_STOCK
    RESERVE
    EN_TRANSIT
    BLOQUE
    DISTRIBUE
    REFORME
}

enum StatutConformite {
    EN_ATTENTE
    CONFORME
    VALIDE
    NON_CONFORME
    NON_CONFORME_MINEUR
    NON_CONFORME_MAJEUR
}

enum StatutCodeQr {
    NON_ATTRIBUE
    ACTIVE
    RESERVE
    BLOQUE
    DISTRIBUE
}

' Relationships
LotImport "0..1" <-- "0..*" Produit : import source
LotProduit "0..1" <-- "0..*" Produit : lot métier
Entrepot "1" <-- "0..*" Produit : stocké dans
Produit "0..1" -- "0..1" CodeQR : QR associé

' Dependencies on enumerations
LotImport ..> StatutLotImport : état
Produit ..> StatutStock : état stock
Produit ..> StatutConformite : conformité
CodeQR ..> StatutCodeQr : état QR

@enduml
```

---

## 5. Entrepôts et contrôle d'inventaire

Entrepôts géolocalisés (synchronisés avec Dolibarr), contrôles d'inventaire et pièces justificatives.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Entrepôts et contrôle d'inventaire

' Define concrete classes
class Entrepot {
    + id: UUID
    + code: String
    + nom: String
    + libelle_lieu: String
    + description: String
    + is_default: boolean
    + dolibarr_warehouse_id: String
    + region: String
    + district: String
    + commune: String
    + latitude: float
    + longitude: float
    + stock_disponible: int
    + unites_en_transit: int
    + est_actif: boolean
    + ajusterStockEtTransit(params: Object): void
}

class ControleInventaire {
    + id: UUID
    + type_controle: String
    + lieu_entrepot: String
    + nom_responsable: String
    + contact_responsable: String
    + latitude: float
    + longitude: float
    + score_risque: ScoreRisqueControle
    + statut: StatutControleInventaire
    + decision_resolution: String
    + commentaire_resolution: String
    + date_resolution: Date
    + entrepot_id: UUID
}

class PiecePreuve {
    + id: UUID
    + type_source: TypeSourcePiecePreuve
    + url_fichier: String
    + type_mime: String
    + controle_inventaire_id: UUID
    + distribution_id: UUID
    + source_type: String
    + source_id: UUID
    + date_capture: Date
}

' External classes (other modules)
class Organisation <<externe>>
class Produit <<externe>>
class Distribution <<externe>>

' Enumerations
enum ScoreRisqueControle {
    VERT
    ORANGE
    ROUGE
}

enum StatutControleInventaire {
    SOUMIS
    CONFORME
    ANOMALIE
    RESOLU
}

enum TypeSourcePiecePreuve {
    INVENTAIRE
    TRANSFERT
    DISTRIBUTION
}

' Relationships
Entrepot "1" -- "0..*" ControleInventaire : contrôles
Entrepot "0..*" -- "0..*" Organisation : organisations autorisées
ControleInventaire "0..*" -- "0..*" Produit : vérifie
ControleInventaire "0..1" o-- "0..*" PiecePreuve : preuves
Distribution "0..1" o-- "0..*" PiecePreuve : preuves

' Dependencies on enumerations
ControleInventaire ..> ScoreRisqueControle : score
ControleInventaire ..> StatutControleInventaire : statut
PiecePreuve ..> TypeSourcePiecePreuve : source

' Notes
note right of PiecePreuve
  source_type/source_id constituent un lien polymorphique;
  la relation dépend du type de source.
end note

@enduml
```

---

## 6. Commandes et expéditions

Commandes clients (synchronisées avec Dolibarr), réservation de produits et de codes QR, et expéditions.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Commandes et expéditions

' Define concrete classes
class Commande {
    + id: UUID
    + reference_dolibarr: String
    + bon_commande_ref: String
    + statut_commande: StatutCommande
    + client_tiers_id: String
    + entrepot_destinataire_id: UUID
    + date_commande: Date
    + codeStatut(): int
}

class CommandeProduit {
    + id: UUID
    + commande_id: UUID
    + produit_id: UUID
    + code_qr_id: UUID
    + quantite_reservee: int
    + date_reservation: Date
}

class Expedition {
    + id: UUID
    + commande_id: UUID
    + etape: EtapeExpedition
    + statut: StatutExpedition
    + quantite_livree: int
    + quantite_brouillon_deduction: int
    + bon_livraison_ref: String
    + bon_livraison_url: String
    + photos_chargement: JSON
    + photos_livraison: JSON
    + latitude_depart: float
    + longitude_depart: float
    + date_depart: Date
    + latitude_arrivee: float
    + longitude_arrivee: float
    + date_livraison: Date
    + motif_blocage: String
}

' External classes (other modules)
class Produit <<externe>>
class CodeQR <<externe>>

' Enumerations
enum StatutCommande {
    VALIDEE
    EN_COURS_EXPEDITION
    DELIVREE
}

enum EtapeExpedition {
    DEBUT_EXPEDITION
    LIVRAISON
}

enum StatutExpedition {
    EN_COURS
    LIVRE
    BLOQUE
}

' Relationships
Commande "1" *-- "0..*" CommandeProduit : lignes réservées
Produit "1" -- "0..*" CommandeProduit : réservé via
CodeQR "0..1" -- "0..*" CommandeProduit : QR réservé
Commande "1" *-- "0..*" Expedition : expéditions

' Dependencies on enumerations
Commande ..> StatutCommande : état
Expedition ..> EtapeExpedition : étape
Expedition ..> StatutExpedition : état

@enduml
```

---

## 7. Transferts entre entrepôts

Transferts inter-entrepôts avec réception en brouillon, gestion des écarts de quantité et anomalies.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Transferts entre entrepôts

' Define concrete classes
class Transfert {
    + id: UUID
    + entrepot_source_id: UUID
    + entrepot_destination_id: UUID
    + statut: StatutTransfert
    + quantite_expediee: int
    + quantite_recue: int
    + ecart_quantite: int
    + quantite_brouillon_deduction: int
    + latitude_expedition: float
    + longitude_expedition: float
    + date_expedition: Date
    + latitude_reception: float
    + longitude_reception: float
    + date_reception: Date
    + motif_anomalie: String
    + calculerEcart(): double
    + aEcartQuantite(): boolean
    + transitionnerVers(prochainStatut: StatutTransfert): void
    + enregistrerReceptionBrouillon(params: Object): void
    + validerTransfert(params: Object): void
    + declarerAnomalieEcart(params: Object): void
    + regulariserTransfert(params: Object): void
    + bloquerTransfert(params: Object): void
}

' External classes (other modules)
class Entrepot <<externe>>
class Produit <<externe>>

' Enumerations
enum StatutTransfert {
    INITIE
    EN_TRANSIT
    RECEPTION_BROUILLON
    VALIDE
    BLOQUE
    ANOMALIE
}

' Relationships
Entrepot "1" <-- "0..*" Transfert : entrepôt source
Entrepot "1" <-- "0..*" Transfert : entrepôt destination
Transfert "0..*" -- "0..*" Produit : produits expédiés
Transfert "0..*" -- "0..*" Produit : produits reçus

' Dependencies on enumerations
Transfert ..> StatutTransfert : état

@enduml
```

---

## 8. Distribution, bénéficiaires et projets

Distribution des produits aux ménages (gratuite ou subventionnée), bénéficiaires et projets rattachés aux ministères et bailleurs.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Distribution, bénéficiaires et projets

' Define concrete classes
class Distribution {
    + id: UUID
    + canal: CanalDistribution
    + produit_id: UUID
    + menage_id: UUID
    + nom_beneficiaire: String
    + prenom_beneficiaire: String
    + piece_identite: String
    + nom_projet: String
    + type_projet: String
    + responsable_financement: String
    + responsable_distributeur: String
    + region: String
    + commune: String
    + district: String
    + localite: String
    + prix: double
    + statut_paiement: StatutPaiementDistribution
    + latitude: float
    + longitude: float
    + date_distribution: Date
    + dolibarr_sync_status: StatutSynchronisationDolibarr
}

class Beneficiaire {
    + id: UUID
    + nom_chef_menage: String
    + sexe: String
    + nombre_personnes: int
    + telephone: String
    + district: String
    + commune: String
    + region: String
    + village: String
    + numero_serie: String
    + produit_id: UUID
    + distribution_id: UUID
    + projet_id: UUID
    + statut_achat: StatutAchatMenage
}

class Projet {
    + id: UUID
    + titre: String
    + description: String
    + regions: String[]
    + ministere_id: UUID
    + nom_ministere: String
    + bailleur_id: UUID
    + nom_bailleur: String
    + distribution_id: UUID
    + date_distribution_prevue: Date
}

' External classes (other modules)
class Produit <<externe>>
class Organisation <<externe>>
class PiecePreuve <<externe>>

' Enumerations
enum CanalDistribution {
    GRATUIT
    SUBVENTIONNE
}

enum StatutPaiementDistribution {
    NON_APPLICABLE
    EN_ATTENTE
    PAYE
}

enum StatutSynchronisationDolibarr {
    EN_ATTENTE
    SYNCHRONISEE
    NON_APPLICABLE
}

enum StatutAchatMenage {
    VALIDEE
    NON_VALIDEE
}

' Relationships
Produit "1" -- "0..1" Distribution : produit distribué
Beneficiaire "0..1" <-- "0..*" Distribution : bénéficiaire
Beneficiaire "0..1" --> "0..*" Produit : produit référencé
Distribution "0..1" o-- "0..*" PiecePreuve : preuves
Organisation "0..1" <-- "0..*" Projet : ministère
Organisation "0..1" <-- "0..*" Projet : bailleur
Distribution "0..1" <-- "0..*" Projet : rattachement
Distribution "0..1" <-- "0..*" Beneficiaire : distribution liée
Projet "0..1" <-- "0..*" Beneficiaire : projet lié

' Dependencies on enumerations
Distribution ..> CanalDistribution : canal
Distribution ..> StatutPaiementDistribution : paiement
Distribution ..> StatutSynchronisationDolibarr : synchronisation
Beneficiaire ..> StatutAchatMenage : achat

@enduml
```

---

## 9. Alertes et anomalies

Alertes de gravité et de couleur variables. Les références vers les autres modules sont stockées comme simples UUID (aucune relation ORM directe), d'où l'absence de relations entre classes dans ce diagramme.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Alertes et anomalies

' Define concrete classes
class Alerte {
    + id: UUID
    + type_anomalie: String
    + gravite: GraviteAlerte
    + couleur: CouleurAlerte
    + statut: StatutAlerte
    + description: String
    + transfert_id: UUID
    + ecart_quantite: int
    + controle_inventaire_id: UUID
    + code_qr_id: UUID
    + numero_serie: String
    + produit_id: UUID
    + date_detection: Date
    + date_resolution: Date
    + emettreNotificationPrioritaireSuperadmin(dateNotification: Date): void
    + marquerCommeTraite(params: Object): void
    + maintenirAlerteActiveEnLitige(params: Object): void
    + mettreAJourStatut(prochainStatut: StatutAlerte, dateResolution: Date): void
    + {static} creerAlerteEcartTransfert(params: Object): Alerte
}

class AlerteAnomalie {
    + id: UUID
    + type_anomalie: String
    + gravite: GraviteAlerte
    + couleur: CouleurAlerte
    + statut: StatutAlerte
    + description: String
    + date_detection: Date
    + date_resolution: Date
    + code_qr_id: UUID
    + numero_serie: String
    + produit_id: UUID
    + metadata: JSON
}

' Enumerations
enum GraviteAlerte {
    FAIBLE
    MOYENNE
    GRAVE
}

enum CouleurAlerte {
    VERT
    ORANGE
    ROUGE
}

enum StatutAlerte {
    OUVERTE
    EN_COURS
    RESOLUE
}

' Dependencies on enumerations
Alerte ..> GraviteAlerte : gravité
Alerte ..> CouleurAlerte : couleur
Alerte ..> StatutAlerte : statut
AlerteAnomalie ..> GraviteAlerte : gravité
AlerteAnomalie ..> CouleurAlerte : couleur
AlerteAnomalie ..> StatutAlerte : statut

' Notes
note right of Alerte
  Références transfert_id, controle_inventaire_id, code_qr_id
  et produit_id stockées comme UUID; aucune relation ORM directe.
end note

note right of AlerteAnomalie
  Références produit_id et code_qr_id stockées comme UUID;
  aucune relation ORM directe.
end note

@enduml
```

---

## 10. Audit

Journal d'audit des actions des utilisateurs.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Audit

' Define concrete classes
class AuditLog {
    + id: UUID
    + userId: UUID
    + action: String
    + entity: String
    + entityId: String
    + organizationId: UUID
    + ipAddress: String
    + details: JSON
    + createdAt: Date
}

' External class (other module)
class Utilisateur <<externe>>

' Relationships
Utilisateur "0..1" <-- "0..*" AuditLog : auteur

@enduml
```

---

## 11. Ventes, retours et rebuts (conceptuel)

Classes marquées `<<conceptuel>>` : elles ne sont pas encore implémentées dans le modèle persistant.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Ventes, retours et rebuts (conceptuel)

' Define conceptual classes
class Vente <<conceptuel>> {
    + id: UUID
    + client: String
    + terminal: String
    + date_vente: Date
    + montant_total: double
    + moyen_paiement: String
    + statut_paiement: StatutPaiementVente
    + latitude: float
    + longitude: float
    + date_capture: Date
    + calculerTotal(): double
    + marquerPaiementPaye(): void
    + valider(): void
}

class VenteProduit <<conceptuel>> {
    + id: UUID
    + vente_id: UUID
    + produit_id: UUID
    + numero_serie: String
    + prix_vente: double
}

class Retour <<conceptuel>> {
    + id: UUID
    + produit_id: UUID
    + mouvement_origine: String
    + motif: String
    + preuves: String[]
    + latitude: float
    + longitude: float
    + date_retour: Date
    + valider(): void
}

class Rebut <<conceptuel>> {
    + id: UUID
    + produit_id: UUID
    + mouvement_origine: String
    + motif: String
    + preuves: String[]
    + latitude: float
    + longitude: float
    + date_rebut: Date
    + valider(): void
}

' External class (other module)
class Produit <<externe>>

' Enumeration
enum StatutPaiementVente {
    PAYE
}

' Relationships
Vente "1" *-- "1..*" VenteProduit : lignes vendues
Produit "1" -- "0..*" VenteProduit : vendu comme
Produit "1" -- "0..*" Retour : retourné
Produit "1" -- "0..*" Rebut : mis au rebut

' Dependencies on enumerations
Vente ..> StatutPaiementVente : paiement automatique

@enduml
```

---

## 12. Garanties et suivi d'usage (conceptuel)

Garantie d'un produit pour un ménage bénéficiaire et suivi de l'usage après distribution.

```plantuml
---
config:
  layout: elk
---
@startuml

title Module Garanties et suivi d'usage (conceptuel)

' Define conceptual classes
class Garantie <<conceptuel>> {
    + id: UUID
    + produit_id: UUID
    + beneficiaire_id: UUID
    + date_activation: Date
    + date_expiration: Date
    + pourcentage_restant: float
    + statut: String
    + activer(dateReception: Date): void
    + calculerPourcentageRestant(dateReference: Date): double
    + estActive(dateReference: Date): boolean
}

class SuiviUsage <<conceptuel>> {
    + id: UUID
    + garantie_id: UUID
    + beneficiaire_id: UUID
    + type_suivi: String
    + detail_usage_ou_incident: String
    + sensibilisation_realisee: boolean
    + satisfaction: int
    + latitude: float
    + longitude: float
    + date_suivi: Date
    + valider(): void
}

' External classes (other modules)
class Produit <<externe>>
class Beneficiaire <<externe>>

' Relationships
Produit "1" -- "0..1" Garantie : couvert par
Beneficiaire "1" -- "0..*" Garantie : bénéficiaire
Garantie "1" *-- "0..*" SuiviUsage : suivis
Beneficiaire "1" <-- "0..*" SuiviUsage : ménage suivi

@enduml
```
