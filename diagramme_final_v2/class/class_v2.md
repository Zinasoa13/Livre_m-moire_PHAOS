# DIAGRAMME DE CLASSES — PHAOS TRACE (v2)

Ce document présente le diagramme de classes de **PHAOS TRACE**, établi uniquement à partir des **entités TypeORM réellement présentes dans l'API** (`apps/api/src/modules/**/entities`). Le modèle étant volumineux, il est **découpé en 11 modules cohérents**, précédés d'une vue d'ensemble.

**Notation :** tous les attributs et fonctions sont précédés de `+` (public) : dans `apps/api/src/modules`, les propriétés et méthodes des entités TypeORM et des services n'ont aucun modificateur `private` / `protected` (visibilité publique par défaut de TypeScript), et les méthodes privées des services (helpers internes) ne sont pas représentées ; les cardinalités sont indiquées à chaque extrémité des associations ; les classes stéréotypées `<<externe>>` (sans attributs) appartiennent à un autre module et ne sont affichées que pour matérialiser les liens inter-modules ; les `enum` listent les valeurs des énumérations ; sous le séparateur `--`, chaque classe liste ses **fonctions** : méthodes de l'entité et opérations métier exposées par le service correspondant (`QrService`, `VentesService`, `DistributionsService`, etc.). Les types de retour absents correspondent à des types composites non simplifiables. Les champs techniques répétitifs (dates de création / mise à jour, `deletedAt`) sont omis. Les noms de classes sont ceux du domaine français ; les entités TypeORM correspondantes sont `User` (Utilisateur) et `Organization` (Organisation).

## Sommaire

0. [Vue d'ensemble des modules](#0-vue-densemble-des-modules)
1. [Identité et accès](#1-identité-et-accès)
2. [Organisations](#2-organisations)
3. [Abonnements](#3-abonnements)
4. [Produits, lots et codes QR](#4-produits-lots-et-codes-qr)
5. [Entrepôts et pièces justificatives](#5-entrepôts-et-pièces-justificatives)
6. [Distribution, bénéficiaires et projets](#6-distribution-bénéficiaires-et-projets)
7. [Ventes](#7-ventes)
8. [SAV : retours, rebuts et remplacements](#8-sav--retours-rebuts-et-remplacements)
9. [Garanties et suivi d'usage](#9-garanties-et-suivi-dusage)
10. [Alertes et anomalies](#10-alertes-et-anomalies)
11. [Audit et notifications](#11-audit-et-notifications)

---

## 0. Vue d'ensemble des modules

Le module **Produits, lots et codes QR** est le cœur métier : les **Entrepôts**, les opérations terrain (**Distribution**, **Ventes**, **SAV**) et le suivi aval (**Garanties et suivi d'usage**) s'y rattachent. Les modules transverses (**Identité et accès**, **Organisations**, **Abonnements**, **Audit et notifications**) encadrent la sécurité et les acteurs. Le module **Alertes et anomalies** référence les autres modules par simples identifiants UUID, sans relation ORM directe.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Vue d'ensemble des modules
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13

package "Transverse" {
  [1. Identité et accès] as IDENT
  [2. Organisations] as ORGA
  [3. Abonnements] as ABO
  [11. Audit et notifications] as AUDIT
}

package "Cœur métier" {
  [5. Entrepôts et preuves] as ENTR
  [4. Produits, lots et QR] as PROD
}

package "Opérations terrain" {
  [6. Distribution, bénéficiaires\net projets] as DIST
  [7. Ventes] as VENTE
  [8. SAV] as SAV
}

package "Suivi aval" {
  [9. Garanties et suivi d'usage] as GAR
}

[10. Alertes et anomalies] as ALERT

IDENT --> ORGA
ORGA --> ABO
IDENT --> AUDIT
ORGA --> ENTR
ENTR --> PROD
PROD --> DIST
PROD --> VENTE
PROD --> SAV
DIST --> GAR
VENTE --> GAR
ALERT ..> PROD

@enduml
```

---

## 1. Identité et accès

Utilisateurs, rôles, permissions (RBAC), sessions et jetons de réinitialisation de mot de passe.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Identité et accès
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Utilisateur {
    + id: UUID
    + username: string
    + email: string
    + passwordHash: string
    + firstName: string
    + lastName: string
    + phoneNumber: string
    + telephone: string
    + code_pin_hash: string
    + address: string
    + subRole: string
    + dolibarrTiersId: string
    + isActive: boolean
    + isSuspended: boolean
    + doitChangerMotDePasse: boolean
    + agentType: AgentType
    + roleId: UUID
    + organizationId: UUID
    + entrepotId: UUID
    + lastLoginAt: Date
    --
    + createByAdmin(dto, authorId)
    + creerAgentTerrain(dto, authorId): Utilisateur
    + createEnterpriseWithManager(dto, authorId)
    + updatePassword(userId, newPasswordHash, …): void
    + login(dto, channel, …)
    + loginByPin(dto, channel)
    + refresh(refreshToken, ipAddress, …)
    + logout(refreshToken, userId)
    + changePassword(userId, dto)
}


class Role {
    + id: UUID
    + name: RoleName
    + label: string
    + description: string
    + isSystem: boolean
    --
    + getRolePermissions(roleId): string[]
}


class Permission {
    + id: UUID
    + name: string
    + resource: string
    + action: string
    + description: string
}


class RolePermission {
    + id: UUID
    + roleId: UUID
    + permissionId: UUID
}


class UserSession {
    + id: UUID
    + userId: UUID
    + refreshTokenHash: string
    + ipAddress: string
    + userAgent: string
    + isRevoked: boolean
    + expiresAt: Date
    --
    + createSession(userId, refreshToken, …): UserSession
    + rotateSession(userId, oldRefreshToken, …): UserSession
    + revokeSession(sessionId, userId): void
    + revokeAllUserSessions(userId): void
}


class PasswordResetToken {
    + id: UUID
    + userId: UUID
    + tokenHash: string
    + expiresAt: Date
    + usedAt: Date
    + ipAddress: string
}


enum RoleName {
    SUPERADMIN
    RESPONSABLE_ENTREPRISE
    RESPONSABLE_PRODUIT
    AGENT_TERRAIN
    MINISTERE
    REVENDEUR
}


enum AgentType {
    INTERNE
    DISTRIBUTEUR
}


class Organisation <<externe>>

class Entrepot <<externe>>

class Abonnement <<externe>>

class AuditLog <<externe>>


Utilisateur "*" --> "1" Role : possède
Utilisateur "*" --> "0..1" Organisation : appartient à
Utilisateur "*" --> "0..1" Entrepot : rattaché à
Utilisateur "1" -- "0..1" Abonnement : abonnement client
Utilisateur "1" *-- "0..*" UserSession : ouvre
Utilisateur "1" *-- "0..*" PasswordResetToken : demande
Utilisateur "1" -- "0..*" AuditLog : auteur
Role "1" *-- "0..*" RolePermission : accorde
Permission "1" *-- "0..*" RolePermission : référencée par
Role ..> RoleName
Utilisateur ..> AgentType

@enduml
```

---

## 2. Organisations

Organisations (PHAOS, entreprises, ministères, bailleurs, revendeurs, distributeurs) et leurs profils spécialisés.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Organisations
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Organisation {
    + id: UUID
    + name: string
    + code: string
    + type: OrganizationType
    + email: string
    + phone: string
    + address: string
    + formeJuridique: string
    + activite: string
    + responsableNom: string
    + contactResponsable: string
    + dolibarrTiersId: string
    + isActive: boolean
    --
    + create(dto, authorId): Organisation
    + update(id, dto, authorId): Organisation
    + enregistrerTiersDolibarr(id, tiersId): void
}


class CompanyProfile {
    + id: UUID
    + organizationId: UUID
    + taxId: string
    + registrationNumber: string
    + industrySector: string
    + website: string
    + metadata: json
}


class DonorProfile {
    + id: UUID
    + organizationId: UUID
    + fundingFocus: string
    + countryOfOrigin: string
    + totalCommittedFunding: decimal
    + metadata: json
}


class MinistryProfile {
    + id: UUID
    + organizationId: UUID
    + jurisdiction: string
    + department: string
    + accreditationCode: string
    + metadata: json
}


enum OrganizationType {
    PHAOS
    ENTREPRISE
    MINISTERE
    BAILLEUR
    REVENDEUR
    DISTRIBUTEUR
}


class Utilisateur <<externe>>

class Subscription <<externe>>

class Entrepot <<externe>>

class Projet <<externe>>


Organisation "1" *-- "0..1" CompanyProfile
Organisation "1" *-- "0..1" DonorProfile
Organisation "1" *-- "0..1" MinistryProfile
Organisation "1" -- "0..*" Utilisateur
Organisation "1" -- "0..*" Subscription
Organisation "0..*" -- "0..*" Entrepot
Organisation "0..1" <-- "0..*" Projet
Organisation ..> OrganizationType

@enduml
```

---

## 3. Abonnements

Abonnement individuel d'un utilisateur (cycle d'un mois avec pourcentage restant) et souscription d'une organisation à un plan avec ses fonctionnalités.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Abonnements
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Abonnement {
    + id: UUID
    + utilisateur_id: UUID
    + statut: StatutAbonnement
    + date_debut: Date
    + date_expiration: Date
    + pourcentage_restant: float
    --
    + initialiserCycleAvantInsertion(): void
    + calculerPourcentageRestant(referenceDate): number
    + actualiserEtatEtPourcentage(referenceDate): void
    + suspendre(): void
    + marquerExpire(): void
    + estActifEtValide(referenceDate): boolean
    + activerAbonnementInitial(utilisateurId): Abonnement
    + verifierEtExpirerAbonnements(referenceDate): number
    + reactiverAbonnement(id, referenceDate)
}


class Subscription {
    + id: UUID
    + organizationId: UUID
    + planId: UUID
    + status: SubscriptionStatus
    + startDate: Date
    + endDate: Date
    + autoRenew: boolean
    + metadata: json
    --
    + createSubscription(dto, authorId): Subscription
    + renewSubscription(subscriptionId, durationMonths, …): Subscription
    + hasActiveFeature(organizationId, featureCode): boolean
}


class SubscriptionPlan {
    + id: UUID
    + code: string
    + name: string
    + description: string
    + price: decimal
    + currency: string
    + durationMonths: int
    + isActive: boolean
    --
    + createPlan(dto): SubscriptionPlan
}


class SubscriptionFeature {
    + id: UUID
    + code: string
    + name: string
    + description: string
}


class PlanFeature {
    + id: UUID
    + planId: UUID
    + featureId: UUID
    + isEnabled: boolean
    + limitValue: int
}


enum StatutAbonnement {
    actif
    expiree
    suspendu
}


enum SubscriptionStatus {
    ACTIF
    EXPIREE
    SUSPENDU
    ANNULEE
}


class Utilisateur <<externe>>

class Organisation <<externe>>


Utilisateur "1" -- "0..1" Abonnement : client abonné
Organisation "1" -- "0..*" Subscription : souscrit
SubscriptionPlan "1" -- "0..*" Subscription : définit
SubscriptionPlan "1" *-- "0..*" PlanFeature : comprend
SubscriptionFeature "1" -- "0..*" PlanFeature : configure
Abonnement ..> StatutAbonnement
Subscription ..> SubscriptionStatus

@enduml
```

---

## 4. Produits, lots et codes QR

Import de fichiers, lots métier, produits (numéro de série, conformité, stock) et code QR associé.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Produits, lots et codes QR
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class LotImport {
    + id: UUID
    + nom_fichier: string
    + empreinte_fichier: string
    + nombre_lignes: int
    + statut: StatutLotImport
    --
    + traiterFichierImport(nomFichier, buffer)
    + previsualiserImportProduits(nomFichier, buffer, …)
    + executerPipelineImport(lotImportId, buffer, …)
    + synchroniserProduitsDolibarr(lotImportId)
    + supprimerImport(importId)
}


class LotProduit {
    + id: UUID
    + code_lot: string
    + id_entreprise_ref: string
    + signature_caracteristiques: string
}


class Produit {
    + id: UUID
    + numero_serie: string
    + id_produit: string
    + entreprise: string
    + reference_lot: string
    + categorie: string
    + modele: string
    + combustible: string
    + materiau: string
    + prix_indicatif: decimal
    + masse: float
    + rendement: float
    + economie_combustible: float
    + dimensions: string
    + conformite: string
    + aspects_techniques: json
    + chambre_combustion: string
    + epaisseur_insert: float
    + epaisseur_coque: float
    + hauteur_pose_marmite: float
    + duree_vie: string
    + norme_reference: string
    + unites: int
    + statut_conformite: StatutConformite
    + statut_stock: StatutStock
    + statut_vente: StatutVenteProduit
    + score_risque: float
    + motifs_non_conformite: string[]
    + entrepot_id: UUID
    + lot_import_id: UUID
    + lot_produit_id: UUID
    + code_qr_id: UUID
    + id_produit_dolibarr: string
    --
    + rattacherAEntrepotEnStock(entrepotId): void
    + estBloque(): boolean
    + verifierEligibiliteDistribution(): boolean
    + peutEtreDistribue(): boolean
    + rechercher(query, user, …): Produit[]
    + obtenirDetails(id, user)
    + obtenirTrajet(produitId, filtres, …)
    + validerEtSynchroniserProduits(items)
    + marquerProduitEtQrRebuteDefinitif(manager, produit): void
}


class CodeQR {
    + id: UUID
    + code: string
    + url_image: string
    + statut: StatutCodeQr
    + date_generation: Date
    + date_activation: Date
    + produit_id: UUID
    --
    + estActivable(): boolean
    + estActive(): boolean
    + estBloque(): boolean
    + previsualiserBatch(numeroSeries, referenceLot)
    + genererBatch(numeroSeries): ResultatGenerationBatch
    + genererIndividuel(numeroSerie): CodeQR
    + verifierDoublon(ids): VerificationDoublonResultDto
    + bloquer(qrId, motif, userId)
    + regenerer(produitId, userId)
    + activerQrPhysique(dto, photo, userId)
    + exporterPlanchePdf(lotId): Buffer
    + exporterSelectionPdf(ids, user, …): Buffer
    + listerPourEntreprise(user): CodeQR[]
}


enum StatutLotImport {
    EN_COURS
    VALIDE
    REJETE
}


enum StatutConformite {
    EN_ATTENTE
    CONFORME
    VALIDE
    NON_CONFORME
    NON_CONFORME_MINEUR
    NON_CONFORME_MAJEUR
}


enum StatutStock {
    EN_ATTENTE
    EN_STOCK
    BLOQUE
    DISTRIBUE
    SOUS_GARANTIE
    REFORME
}


enum StatutVenteProduit {
    VENTE_FINALE
    VENTE_A_REVENDEUR
    VENTE_FINALE_PAR_REVENDEUR
}


enum StatutCodeQr {
    NON_ATTRIBUE
    ACTIVE
    BLOQUE
    DISTRIBUE
}


class Entrepot <<externe>>


LotImport "0..1" <-- "0..*" Produit : import source
LotProduit "0..1" <-- "0..*" Produit : lot métier
Entrepot "1" <-- "0..*" Produit : stocké dans
Produit "0..1" -- "0..1" CodeQR : QR associé

LotImport ..> StatutLotImport
Produit ..> StatutConformite
Produit ..> StatutStock
Produit ..> StatutVenteProduit
CodeQR ..> StatutCodeQr

@enduml
```

---

## 5. Entrepôts et pièces justificatives

Entrepôts géolocalisés (synchronisés avec Dolibarr), affectation des produits aux entrepôts et pièces justificatives (photos, factures) rattachées aux mouvements.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Entrepôts et pièces justificatives
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Entrepot {
    + id: UUID
    + code: string
    + nom: string
    + libelle_lieu: string
    + description: string
    + is_default: boolean
    + dolibarr_warehouse_id: string
    + region: string
    + district: string
    + commune: string
    + adresse: string
    + latitude: float
    + longitude: float
    + stock_disponible: int
    + alerte_regularisation_stock: boolean
    + est_actif: boolean
    --
    + ajusterStock(delta): void
    + creer(dto, acteurId): Entrepot
    + mettreAJour(id, dto, acteurId): Entrepot
    + obtenirMonStock(user)
}


class PiecePreuve {
    + id: UUID
    + type_source: TypeSourcePiecePreuve
    + url_fichier: string
    + type_mime: string
    + distribution_id: UUID
    + vente_id: UUID
    + retour_id: UUID
    + rebut_id: UUID
    + source_type: string
    + source_id: UUID
    + date_capture: Date
}


enum TypeSourcePiecePreuve {
    DISTRIBUTION
    VENTE
    RETOUR
    REBUT
}


class Produit <<externe>>

class Organisation <<externe>>

class Utilisateur <<externe>>

class Distribution <<externe>>

class Vente <<externe>>

class Retour <<externe>>

class Rebut <<externe>>


Entrepot "1" o-- "0..*" Produit : produits stockés
Entrepot "0..*" -- "0..*" Organisation : organisations autorisées
Entrepot "0..1" <-- "0..*" Utilisateur : rattachement
Distribution "0..1" o-- "0..*" PiecePreuve : preuves
Vente "0..1" o-- "0..*" PiecePreuve : preuves
Retour "0..1" o-- "0..*" PiecePreuve : preuves
Rebut "0..1" o-- "0..*" PiecePreuve : preuves
PiecePreuve ..> TypeSourcePiecePreuve

note bottom of PiecePreuve
source_type / source_id constituent
un lien polymorphique ; une seule
des clés distribution_id, vente_id,
retour_id, rebut_id est renseignée.
end note

@enduml
```

---

## 6. Distribution, bénéficiaires et projets

Distribution des produits aux ménages (gratuite ou subventionnée), ménages bénéficiaires et projets rattachés aux ministères et bailleurs, avec quotas régionaux.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Distribution, bénéficiaires et projets
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Distribution {
    + id: UUID
    + canal: CanalDistribution
    + produit_id: UUID
    + menage_id: UUID
    + beneficiaire: string
    + nom_beneficiaire: string
    + prenom_beneficiaire: string
    + piece_identite: string
    + nom_projet: string
    + type_projet: string
    + responsable_financement: string
    + responsable_distributeur: string
    + region: string
    + commune: string
    + district: string
    + localite: string
    + prix: float
    + statut_paiement: StatutPaiementDistribution
    + latitude: float
    + longitude: float
    + precision_gps: float
    + facture_paiement_url: string
    + date_capture_appareil: Date
    + date_distribution: Date
    + dolibarr_sync_status: StatutSynchronisationDolibarr
    + dolibarr_sync_error: string
    --
    + creer(dto, fichiers, …): Distribution
    + lister(canal, region, limite): Distribution[]
    + listerProjetsDisponibles()
    + listerProduitsDisponibles()
    + listerMenagesDisponibles(projetId)
}


class Beneficiaire {
    + id: UUID
    + nom_chef_menage: string
    + sexe: string
    + nombre_personnes: int
    + nombre_adultes: int
    + nombre_enfants: int
    + situation_professionnelle: string
    + cin: string
    + telephone: string
    + adresse: string
    + region: string
    + district: string
    + commune: string
    + village: string
    + latitude: float
    + longitude: float
    + source_energie: string
    + numero_serie: string
    + canal: CanalMenage
    + statut_vente: StatutVenteMenage
    + type_operation: TypeOperationMenage
    + achat_validee: boolean
    + produit_id: UUID
    + distribution_id: UUID
    + projet_id: UUID
    + lot_import_id: UUID
    --
    + lister()
    + modifier(id, dto, utilisateurId)
    + supprimer(id, utilisateurId)
    + exporterExcel(): Buffer
}


class Projet {
    + id: UUID
    + titre: string
    + description: string
    + regions: string[]
    + ministere_id: UUID
    + nom_ministere: string
    + bailleur_id: UUID
    + nom_bailleur: string
    + distribution_id: UUID
    + date_distribution_prevue: Date
    + date_debut_distribution: Date
    + date_fin_distribution: Date
    + statut_delai: StatutDelaiProjet
    + hors_fenetre_distribution: boolean
    --
    + creer(dto): Projet
    + modifier(id, dto): Projet
    + calculerCompteARebours(projet, referenceDate): CompteAReboursProjet
    + evaluerStatutQuotaRegion(regionQuota, projet, …): CompteAReboursProjet
}


class ProjetRegion {
    + id: UUID
    + projet_id: UUID
    + region: string
    + quota_foyers: int
    + foyers_distribues: int
    + quota_atteint: boolean
    --
    + taux_realisation(): number
}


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


enum CanalMenage {
    NON_DEFINI
    VENTE
    DISTRIBUTION
}


enum StatutVenteMenage {
    NON_VALIDEE
    VALIDEE
}


enum TypeOperationMenage {
    VENTE
    DISTRIBUTION
}


enum StatutDelaiProjet {
    A_TEMPS
    APPROCHE_ECHEANCE
    EN_RETARD
}


class Produit <<externe>>

class Organisation <<externe>>

class PiecePreuve <<externe>>


Produit "1" -- "0..1" Distribution : produit distribué
Beneficiaire "0..1" <-- "0..*" Distribution : ménage bénéficiaire
Beneficiaire "0..*" --> "0..1" Produit : produit référencé
Beneficiaire "0..*" --> "0..1" Distribution : distribution liée
Beneficiaire "0..*" --> "0..1" Projet : projet lié
Projet "0..*" --> "0..1" Distribution : rattachement
Organisation "0..1" <-- "0..*" Projet : ministère
Organisation "0..1" <-- "0..*" Projet : bailleur
Projet "1" *-- "0..*" ProjetRegion : quotas par région
Distribution "0..1" o-- "0..*" PiecePreuve : preuves

Distribution ..> CanalDistribution
Distribution ..> StatutPaiementDistribution
Distribution ..> StatutSynchronisationDolibarr
Beneficiaire ..> CanalMenage
Beneficiaire ..> StatutVenteMenage
Beneficiaire ..> TypeOperationMenage
Projet ..> StatutDelaiProjet

@enduml
```

---

## 7. Ventes

Ventes terrain en trois canaux : vente à un revendeur, vente à un ménage par l'agent terrain, vente à un ménage par le revendeur ; avec lignes de produits vendus, paiement, GPS et preuves.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Ventes
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Vente {
    + id: UUID
    + type_vente: TypeVente
    + vendeur_agent_id: UUID
    + revendeur_cree_id: UUID
    + menage_id: UUID
    + qr_code_foyer: string
    + nom_acheteur: string
    + telephone_acheteur: string
    + adresse_village_fokontany: string
    + taille_menage: int
    + prix_unitaire: decimal
    + montant_total: decimal
    + moyen_paiement: MoyenPaiementVente
    + statut_paiement: StatutPaiementVente
    + latitude: float
    + longitude: float
    + region: string
    + facture_paiement_url: string
    + date_vente: Date
    --
    + creerVenteRevendeur(dto, agentId)
    + creerVenteMenageAgent(dto, agentId, …)
    + creerVenteMenageRevendeur(dto, revendeurId)
    + listerVentes(typeVente): Vente[]
    + persisterPhotosVente(fichiers): string[]
}


class VenteProduit {
    + id: UUID
    + vente_id: UUID
    + produit_id: UUID
    + code_qr_id: UUID
    + numero_serie: string
    + quantite: int
    + prix_unitaire: string
}


enum TypeVente {
    VENTE_REVENDEUR
    VENTE_MENAGE_AGENT
    VENTE_MENAGE_REVENDEUR
}


enum MoyenPaiementVente {
    ESPECES
    ARGENT_MOBILE
    VIREMENT
    AUTRE
}


enum StatutPaiementVente {
    PAYE
}


class Utilisateur <<externe>>

class Beneficiaire <<externe>>

class Produit <<externe>>

class CodeQR <<externe>>

class PiecePreuve <<externe>>


Vente "1" *-- "1..*" VenteProduit : lignes
VenteProduit "*" --> "1" Produit : produit
VenteProduit "*" --> "0..1" CodeQR : QR
Vente "*" --> "1" Utilisateur : vendeur
Vente "*" --> "0..1" Utilisateur : revendeur
Vente "*" --> "0..1" Beneficiaire : ménage
Vente "0..1" o-- "0..*" PiecePreuve : preuves

Vente ..> TypeVente
Vente ..> MoyenPaiementVente
Vente ..> StatutPaiementVente

@enduml
```

---

## 8. SAV : retours, rebuts et remplacements

Retour en stock, mise au rebut et remplacement d'un produit, avec agent, entrepôt, GPS et preuves.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : SAV : retours, rebuts et remplacements
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Retour {
    + id: UUID
    + produit_id: UUID
    + agent_id: UUID
    + entrepot_id: UUID
    + motif: string
    + latitude: float
    + longitude: float
    + region: string
    + date_retour: Date
    --
    + creerRetour(dto, fichiers, agentId): Retour
    + listerRetours(): Retour[]
}


class Rebut {
    + id: UUID
    + produit_id: UUID
    + agent_id: UUID
    + entrepot_id: UUID
    + motif: string
    + latitude: float
    + longitude: float
    + region: string
    + date_rebut: Date
    --
    + creerRebut(dto, fichiers, agentId): Rebut
    + listerRebuts(): Rebut[]
}


class Remplacement {
    + id: UUID
    + ancien_produit_id: UUID
    + nouveau_produit_id: UUID
    + menage_id: UUID
    + vente_id: UUID
    + agent_id: UUID
    + entrepot_id: UUID
    + sous_garantie: boolean
    + prix: decimal
    + prix_indicatif: decimal
    + motif: string
    + latitude: float
    + longitude: float
    + region: string
    + date_remplacement: Date
    --
    + creerRemplacement(dto, agentId): Remplacement
    + listerRemplacements(): Remplacement[]
}


class Produit <<externe>>
class "Produit (neuf)" as ProduitNeuf <<externe>>

class Beneficiaire <<externe>>

class Vente <<externe>>

class PiecePreuve <<externe>>


Retour "*" --> "1" Produit : produit
Rebut "*" --> "1" Produit : produit
Remplacement "*" --> "1" Produit : ancien
Remplacement "*" --> "1" ProduitNeuf : nouveau
Retour "0..1" o-- "0..*" PiecePreuve : preuves
Rebut "0..1" o-- "0..*" PiecePreuve : preuves
Remplacement "*" --> "0..1" Beneficiaire : ménage
Remplacement "*" --> "0..1" Vente : vente

note bottom of Remplacement
agent_id → Utilisateur ; entrepot_id
→ Entrepot (identiques pour Retour,
Rebut et Remplacement)
end note

@enduml
```

---

## 9. Garanties et suivi d'usage

Garantie d'un produit remis à un bénéficiaire et fiches de suivi d'usage SAV (utilisation ou incident, sensibilisation, satisfaction).

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Garanties et suivi d'usage
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class Garantie {
    + id: UUID
    + produit_id: UUID
    + beneficiaire_id: UUID
    + utilisateur_id: UUID
    + date_activation: Date
    + date_expiration: Date
    + statut: StatutGarantie
    + pourcentage_restant: float
    --
    + calculerPourcentage(dateReference): number
    + activerGarantiePourProduit(produitId, dateActivation, …): Garantie
    + obtenirParNumeroSerie(numero)
    + listerGaranties(): Garantie[]
}


class SuiviUsageSAV {
    + id: UUID
    + produit_id: UUID
    + agent_id: UUID
    + type_beneficiaire: TypeBeneficiaireSuivi
    + menage_id: UUID
    + vente_id: UUID
    + id_menage: string
    + nom_menage: string
    + sensibilisation_realisee: boolean
    + categorie_suivi: CategorieSuiviUsage
    + detail_utilisation: DetailUtilisationSAV
    + detail_incident: DetailIncidentSAV
    + satisfaction_etoiles: int
    + latitude: float
    + longitude: float
    + date_suivi: Date
    --
    + creerSuiviUsage(dto, agentId)
    + arbitrerSuiviUsage(suiviId, decision, …)
    + obtenirStatistiques()
}


enum StatutGarantie {
    ACTIF
    EXPIREE
}


enum TypeBeneficiaireSuivi {
    MENAGE
    ACHETEUR
}


enum CategorieSuiviUsage {
    UTILISATION
    INCIDENT
}


enum DetailUtilisationSAV {
    MAUVAISES_PRATIQUES
    JAMAIS_UTILISE
    UTILISE_REGULIEREMENT_PARTIELLEMENT
}


enum DetailIncidentSAV {
    CASSE
    DEFAUT_FABRICATION
    INADAPTATION_MARMITES_LOCALES
    POIGNEE_DESSERREE
    ALLUMAGE_DIFFICILE
}


class Produit <<externe>>

class Beneficiaire <<externe>>

class Utilisateur <<externe>>

class Vente <<externe>>


Produit "1" -- "0..1" Garantie : couvert par
Garantie "*" --> "0..1" Beneficiaire : ménage bénéficiaire
Garantie "*" --> "0..1" Utilisateur : acheteur
SuiviUsageSAV "*" --> "1" Produit : produit suivi
SuiviUsageSAV "*" --> "1" Utilisateur : agent
SuiviUsageSAV "*" --> "0..1" Beneficiaire : ménage suivi
SuiviUsageSAV "*" --> "0..1" Vente : vente suivie

Garantie ..> StatutGarantie
SuiviUsageSAV ..> TypeBeneficiaireSuivi
SuiviUsageSAV ..> CategorieSuiviUsage
SuiviUsageSAV ..> DetailUtilisationSAV
SuiviUsageSAV ..> DetailIncidentSAV

@enduml
```

---

## 10. Alertes et anomalies

Registre des anomalies et alertes de gravité et de couleur variables. Les références vers les autres modules sont stockées comme simples UUID (aucune relation ORM directe), d'où l'absence d'associations entre classes.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Alertes et anomalies
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class AlerteAnomalie {
    + id: UUID
    + type_anomalie: string
    + gravite: GraviteAlerte
    + niveau_gravite: string
    + couleur: CouleurAlerte
    + statut: StatutAlerte
    + description: string
    + date_detection: Date
    + date_resolution: Date
    + traitee_le: Date
    + code_qr_id: UUID
    + numero_serie: string
    + produit_id: UUID
    + mouvement_id: UUID
    + mouvement_type: string
    + metadata: json
    --
    + declencherAlerte(params): AlerteAnomalie
    + obtenirAlertes(statut, couleur, …): AlerteAnomalie[]
    + obtenirAlerteParId(id): AlerteAnomalie
    + changerStatut(id, statut): AlerteAnomalie
    + traiter(id): AlerteAnomalie
    + enregistrerAnomalie(manager, parametres): AlerteAnomalie
    + enregistrerManquePreuveFacture(manager, mouvement, …): AlerteAnomalie
}


class Alerte {
    + id: UUID
    + type_anomalie: string
    + gravite: GraviteAlerte
    + niveau_gravite: string
    + couleur: CouleurAlerte
    + statut: StatutAlerte
    + description: string
    + notification_superadmin_envoyee: boolean
    + date_notification_superadmin: Date
    + code_qr_id: UUID
    + numero_serie: string
    + produit_id: UUID
    + metadata: json
    + date_detection: Date
    + date_resolution: Date
    --
    + emettreNotificationPrioritaireSuperadmin(dateNotification): void
    + marquerCommeTraite(params): void
    + mettreAJourStatut(prochainStatut, dateResolution): void
    + creerAlerte(input): Alerte
    + changerStatut(id, statut): Alerte
}


enum GraviteAlerte {
    FAIBLE
    MOYENNE
    GRAVE
}


enum CouleurAlerte {
    VERT
    ORANGE
    JAUNE
    ROUGE
}


enum StatutAlerte {
    OUVERTE
    EN_COURS
    RESOLUE
    TRAITEE
}


enum TypeAnomalie {
    DOUBLON_QR
    DOUBLON_QR_CODE
    QR_CODE_INCONNU
    LOT_INSUFFISANT
    STOCK_NEGATIF
    MANQUE_PREUVE_FACTURE
    COLLISION_PRODUIT
    CORRUPTED_PAYLOAD
    UNAUTHORIZED_ACTIVATION
}


AlerteAnomalie ..> GraviteAlerte
AlerteAnomalie ..> CouleurAlerte
AlerteAnomalie ..> StatutAlerte
AlerteAnomalie ..> TypeAnomalie
Alerte ..> GraviteAlerte
Alerte ..> CouleurAlerte
Alerte ..> StatutAlerte

note bottom of AlerteAnomalie
Références code_qr_id, produit_id et
mouvement_id stockées comme UUID ;
aucune relation ORM directe.
end note
note bottom of Alerte
Références code_qr_id et produit_id
stockées comme UUID ; aucune
relation ORM directe.
end note

@enduml
```

---

## 11. Audit et notifications

Journal d'audit des actions des utilisateurs et notifications adressées aux utilisateurs.

```plantuml
@startuml
!include https://static.visual-paradigm.com/web/resources/plantuml-stdlib/themes/rose.puml
title Module : Audit et notifications
skinparam classAttributeIconSize 0
skinparam linetype ortho
skinparam nodesep 45
skinparam ranksep 75
skinparam defaultFontSize 13
skinparam classAttributeFontSize 12
hide empty members

class AuditLog {
    + id: UUID
    + userId: UUID
    + action: string
    + entity: string
    + entityId: string
    + organizationId: UUID
    + ipAddress: string
    + userAgent: string
    + details: json
    + createdAt: Date
    --
    + log(params): AuditLog
}


class Notification {
    + id: UUID
    + destinataire_id: UUID
    + type: string
    + niveau: NiveauNotification
    + titre: string
    + message: string
    + lien: string
    + metadata: json
    + cle_dedup: string
    + lue_le: Date
    + effacee_le: Date
    + date_creation: Date
    --
    + emettre(cible, contenu): number
    + marquerLue(utilisateurId, id): Notification
    + compterNonLues(utilisateurId): number
}


enum NiveauNotification {
    critique
    importante
    info
    succes
}


class Utilisateur <<externe>>


Utilisateur "0..1" <-- "0..*" AuditLog : auteur
Utilisateur "1" .. "0..*" Notification : destinataire (UUID)
Notification ..> NiveauNotification

@enduml
```
