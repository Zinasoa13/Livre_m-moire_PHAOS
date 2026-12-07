# Conception des mécanismes de contrôle, de validation et de gestion des anomalies

Dans l'architecture du **SYSTEME PHAOS** (interfacé avec **Dolibarr API**), la fiabilité de la traçabilité repose sur une chaîne de gouvernance des données en trois niveaux distincts mais complémentaires :
1. **Le mécanisme de contrôle automatique et de scoring de risque** (vérification d'intégrité, détection d'incohérences techniques et terrain).
2. **Le mécanisme de validation hybride** (validation automatique sur le terrain et validation humaine par arbitrage du Superadmin).
3. **Le mécanisme de gestion, d'escalade et de résolution des anomalies** (blocage préventif, alertes critiques et traçabilité horodatée).

---

## 1. Mécanisme de contrôle automatique et scoring de risque

### Principe de fonctionnement
Le moteur de contrôle du **SYSTEME PHAOS** agit comme un filtre systématique à chaque point d'entrée de données critique (importation Excel, activation en masse des QR codes, réception d'inventaire sur mobile, déclaration d'écart lors d'un transfert ou d'une livraison).

Il exécute une batterie de **8 règles de vérification déterministes** :
- **Intégrité des identifiants :** détection des doublons (codes QR, numéros de série) et des références produits inconnues.
- **Cohérence des stocks :** détection des quantités négatives et calcul des écarts entre le stock théorique, le brouillon système et le stock physique constaté.
- **Unicité du cycle de vie :** vérification qu'un QR code scanné n'a pas déjà été utilisé, attribué ou bloqué (rebut).
- **Complétude et cohérence contextuelle :** contrôle des incohérences chronologiques (dates), vérification de la présence des pièces jointes (photos) et validation des coordonnées GPS issues de l'API de géolocalisation.

À l'issue de ces contrôles, le système calcule un **score de risque** qui classe automatiquement l'opération selon trois niveaux :
- **Conforme (Vert — statut `Validé`) :** aucune règle violée, le flux poursuit son exécution normale.
- **Anomalie mineure (Orange — statut `En attente`) :** écart non bloquant nécessitant une revue administrative sans interrompre l'intégrité globale.
- **Anomalie majeure (Rouge — statut `Bloqué`) :** violation critique (ex. doublon de QR code, écart de stock avéré) déclenchant un verrouillage immédiat et une remontée dans la section **Alerte**.

### Diagramme Mermaid — Mécanisme de contrôle et scoring de risque

```mermaid
flowchart TB
    START(["Déclencheur : Import Excel / Activation QR / Inventaire / Écart Stock"])
    
    subgraph MOTEUR_CONTROLE["Moteur de Contrôle Automatique (SYSTEME PHAOS)"]
        direction TB
        C1["1. Vérifier doublons (QR code / N° série)"]
        C2["2. Vérifier références inconnues & QR déjà utilisé"]
        C3["3. Contrôler stocks négatifs & écarts de quantité"]
        C4["4. Vérifier cohérence des dates"]
        C5["5. Contrôler pièces jointes (photos) & géolocalisation GPS"]
        SCORE["Calculer le scoring de risque global"]
    end

    GW_SCORE{"Résultat du scoring ?"}

    RES_VERT["Statut : Validé (Vert)<br/>Poursuite du flux nominal"]
    RES_ORANGE["Statut : En attente (Orange)<br/>Enregistrement pour revue"]
    RES_ROUGE["Statut : Bloqué (Rouge)<br/>Transmission au module Anomalies & Alertes"]

    START --> C1 --> C2 --> C3 --> C4 --> C5 --> SCORE
    SCORE --> GW_SCORE

    GW_SCORE -->|"Conforme"| RES_VERT
    GW_SCORE -->|"Anomalie mineure"| RES_ORANGE
    GW_SCORE -->|"Anomalie majeure"| RES_ROUGE
```

---

## 2. Mécanisme de validation (automatique et humaine)

### Principe de fonctionnement
Pour concilier la réactivité des opérations terrain sur mobile et la rigueur comptable/logistique côté administration, le système applique une **double stratégie de validation** :

1. **La validation automatique (temps réel — Terrain & Système) :**
   - Lors de la création de compte (contrôle des champs obligatoires avant génération du mot de passe haché JWT + bcrypt).
   - Lors des mouvements terrain (`Début d'expédition`, `Livraison`, `Début de transfert`, `Réception de transfert`, `Vente`, `Distribution`, `Retour`, `Rebut`) : dès que les preuves photographiques et la géolocalisation GPS sont capturées, le système valide l'enregistrement, l'horodate et met à jour les statuts intermédiaires (ex. `en transit`, ou mise en **brouillon** de la quantité à déduire du stock).
2. **La validation humaine par arbitrage (Superadmin — Web) :**
   - **Revalidation d'import :** après le mapping Excel et le contrôle automatique, le Superadmin relit le tableau généré et peut corriger manuellement une ligne avant la sauvegarde locale définitive.
   - **Validation de réception (Transfert et Livraison commande) :** le système place la quantité à déduire en **état de brouillon** afin d'éviter toute altération prématurée du stock réel. Le Superadmin compare manuellement la quantité physique reçue (ou inscrite sur le bon de livraison Dolibarr) avec le brouillon système :
     - **S'il y a cohérence :** il clique sur `Valider` (0 anomalie), déclenchant l'ajustement définitif des stocks (décrémentation entrepôt source / incrémentation destination dans PHAOS, ou diminution automatique dans Dolibarr).
     - **S'il y a incohérence :** il bascule l'opération vers le mécanisme de gestion des anomalies.

### Diagramme Mermaid — Mécanisme de validation hybride

```mermaid
flowchart LR
    subgraph AUTO["Validation Automatique (SYSTEME PHAOS)"]
        A_IN(["Saisie Terrain / Système<br/>(Photos + GPS + Champs)"])
        A_CHK["Vérification technique & horodatage"]
        A_DRAFT["Mise en statut intermédiaire<br/>(En transit / Brouillon de stock)"]
        A_IN --> A_CHK --> A_DRAFT
    end

    subgraph HUMAINE["Validation Humaine par Arbitrage (Superadmin Web)"]
        H_REV["Comparaison manuelle :<br/>Stock reçu / BL vs Brouillon système"]
        GW_COH{"Quantités cohérentes ?"}
        H_VAL["Clic sur 'Valider'<br/>(0 anomalie)"]
        H_ANO["Création d'une anomalie<br/>(Écart de stock)"]
        H_REV --> GW_COH
        GW_COH -->|"Oui (Cohérent)"| H_VAL
        GW_COH -->|"Non (Incohérent)"| H_ANO
    end

    STOCK_OK(["Mise à jour définitive des stocks<br/>(SYSTEME PHAOS / Dolibarr API)"])
    VERS_ANO(["Envoi vers le processus<br/>de gestion des anomalies"])

    A_DRAFT --> H_REV
    H_VAL --> STOCK_OK
    H_ANO --> VERS_ANO
```

---

## 3. Mécanisme de gestion, d'escalade et de résolution des anomalies

### Principe de fonctionnement
Lorsqu'une anomalie majeure est détectée automatiquement (doublon de QR code lors de l'activation en masse, scoring rouge à l'inventaire) ou créée manuellement par le Superadmin (écart de stock lors d'un transfert ou d'une livraison), le **SYSTEME PHAOS** enclenche un protocole strict de confinement et de résolution :

1. **Confinement et alerte critique :**
   - L'entité concernée (QR code, produit, expédition ou transfert) est immédiatement basculée au statut **`Bloqué`**, empêchant toute distribution, vente ou mouvement ultérieur.
   - Une entrée est générée dans la section **Alerte** avec un niveau de gravité **`Grave`** et une signalétique visuelle **rouge**.
2. **Actions correctives ciblées :**
   - **Cas d'un doublon de QR code :** le Superadmin déclenche la **régénération unitaire** du QR code pour le seul produit impacté, puis relance le cycle d'attribution et d'activation.
   - **Cas d'une anomalie d'inventaire, de transfert ou de livraison :** tant que l'anomalie n'est pas traitée, l'opération reste verrouillée (`Bloqué`). Dès que le Superadmin résout l'écart et clique sur le bouton **`Traiter`**, le système débloque le flux, applique les régularisations de stock en attente (source/destination ou Dolibarr), bascule le statut de l'anomalie à **`Réglé`** et consigne l'intervention dans un **historique horodaté** inaltérable.

### Diagramme Mermaid — Mécanisme de gestion et résolution des anomalies

```mermaid
flowchart TB
    TRIG(["Anomalie détectée<br/>(Doublon QR / Scoring Rouge / Écart de stock)"])

    LOCK["Blocage immédiat de l'entité<br/>(Statut QR / Expédition / Transfert = 'Bloqué')"]
    ALERT["Enregistrement dans section ALERTE<br/>(Type d'anomalie + Gravité 'Grave' + Code couleur Rouge)"]

    GW_TYPE{"Nature de l'anomalie ?"}

    subgraph RES_QR["Résolution Doublon QR Code"]
        QR_REGEN["Superadmin : Clic sur 'Régénérer QR code'<br/>(pour le produit ciblé uniquement)"]
        QR_REACT["Relance génération + activation QR"]
        QR_REGEN --> QR_REACT
    end

    subgraph RES_STOCK["Résolution Anomalie Stock / Inventaire / Mouvement"]
        GW_TRAITE{"Superadmin : Anomalie traitée<br/>(Clic sur bouton 'Traiter') ?"}
        ST_KEEP_BLOCK["Maintien du blocage<br/>(Action interdite / Statut 'Bloqué')"]
        ST_UNLOCK["Déblocage & exécution des mouvements<br/>(Ajustement stock source/destination ou Dolibarr)"]
        ST_HIST["Changement statut anomalie -> 'Réglé'<br/>+ Enregistrement historique horodaté"]

        GW_TRAITE -->|"Non"| ST_KEEP_BLOCK
        GW_TRAITE -->|"Oui"| ST_UNLOCK --> ST_HIST
    end

    END_OK(["Entité active et opérationnelle<br/>(En stock / Disponible)"])

    TRIG --> LOCK --> ALERT --> GW_TYPE
    GW_TYPE -->|"Doublon QR code"| QR_REGEN
    GW_TYPE -->|"Écart de stock / Inventaire"| GW_TRAITE

    QR_REACT --> END_OK
    ST_HIST --> END_OK
```