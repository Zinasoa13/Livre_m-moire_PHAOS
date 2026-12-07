# PHAOS TRACE – Diagrammes de séquence UML 2.5 : synthèse et export

## 1. Tableau de synthèse Workflows ↔ Use Cases

> Aucune liste officielle UC1–UC16 n'étant fournie dans le prompt, la numérotation ci-dessous est déduite des 7 flowcharts (v2 du 27/10/2026). À réaligner si ton diagramme de cas d'utilisation a une numérotation différente.

| Workflow | Fichier | Flowcharts sources | Use Cases |
|---|---|---|---|
| W1 – Référencement & initialisation des QR | W1_referencement_initialisation_QR | 01 | UC1 Importer le fichier Excel de fabrication · UC2 Générer et attribuer les QR codes |
| W2 – Transfert inter-dépôts & écarts | W2_transfert_inter_depots_ecarts | 03, 02 | UC3 Initier un transfert inter-dépôts · UC4 Réceptionner un lot et contrôler la réception · UC5 Traiter un écart / ajustement de stock |
| W3 – Commande, réservation, vente/distribution | W3_commande_reservation_vente_distribution | 04, 05, 06, 02 | UC6 Saisir une commande et réserver le stock · UC7 Valider la vente/distribution terrain (scan QR + preuves) · UC8 Calculer le score de risque · UC9 Vente directe / comptant · UC10 Vente à crédit (Pay-As-You-Go) · UC11 Distribution subventionnée / gratuite |
| W4 – SAV, garantie & retours | W4_sav_garantie_retours | 07 | UC12 Déclarer une panne · UC13 Vérifier la validité de la garantie · UC14 Arbitrer le dossier SAV · UC15 Réparer et remettre en service · UC16 Mettre au rebut / traiter un retour entrepôt |

## 2. Export JPG haute qualité

Les JPG fournis (300 dpi, qualité 95) sont déjà exportés. Pour régénérer ou modifier :

**Via Mermaid Live Editor (https://mermaid.live)**
1. Ouvrir le fichier `.mmd`, copier tout son contenu (front-matter `---` inclus).
2. Le coller dans le panneau « Code » de Mermaid Live.
3. Menu **Actions** → choisir PNG (ou SVG) en haute résolution. Mermaid Live n'exporte pas directement en JPG : convertir le PNG en JPG (Aperçu, Paint, ou tout convertisseur).

**Via Mermaid CLI (export JPG direct après conversion)**
```
npm install -g @mermaid-js/mermaid-cli
mmdc -i W1_referencement_initialisation_QR.mmd -o W1.png -b white -s 3
```

## 3. Notes de lecture
- Les numéros des libellés (1., 6b., 10b…) sont ceux du cahier des charges ; la pastille `autonumber` de Mermaid est séquentielle et peut différer dans les branches `else`.
- Les auto-appels utilisent `->` (trait sans pointe), conformément au prompt.
