
### 1. Identifions les acteurs :
Qui va utiliser le système ?
- Administrateur PHAOS - maintenance et développement + déploiement
- responsable fournisseur
- responsable produit/stock
- commercial / terrain
- analyste superviseur
- bailleur
- ministère

=> Le plateforme PHAOS TRACE : Administrateur PHAOS, responsable fournisseur, analyste superviseur, bailleur, ministère
=> App scan mobile terrain / saisie formulaire : responsable produit/stock, commercial / terrain

=> Importation de données dans plateforme ou par saisie et scan : responsable produit/stock, commercial / terrain
=> visualisation et suivi traçabilité dans plateforme (dashboard) ou via mobile (scan ou recherche  ou historique/fiche) : responsable fournisseur, analyste superviseur, bailleur, ministère


### 2. Identifions les fonctionnalités :
Pour chaque acteur déterminons ce qu'ils doivent faire :

* Administrateur PHAOS : Configuration rôle/accès/utilisateur/plateforme, Gérer abonnement, audit, supervision
* responsable fournisseur / organisation : recherche traçabilité et historique mouvement de son produit
* produit / stock : saisie et suivi opérations terrain et stock
* commercial / terrain : saisie, collecte, suivi clients
* bailleur : suivi et traçabilité financement projet distribution subventionnée / production des fournisseurs selon le périmètre grâce au KPIS - consultation données selon paramètre (abonnement à chaque consultation)
* ministère : accès conditionnel pour consultation (abonnement à chaque consultation)


### 3.Définir la frontière :
Ce qui est dans l'application (web /mobile):
- génération code QR + activation
- création numéro de série /  numéro de lot (si n'existe pas encore)
- changement auto statut QR Code / produit / mouvements produits  / Garantie + SAV
- liste + statut produits / stock / mouvements produits / garantie + SAV
- scan
- import / export
- upload photos + fiche + documents
- saisie formulaire
- dashboard
- cartographie (avec localisaaiton tracké à chaque scan)
- historique / fiche
- abonnements
- configuration utilisateur + rôle + accès
- gestion anomalies
- calcul automatique stock (stock = stock initial + stock entrée - stock retirée)
- calcul KPIS

=> mobile : scan qr code, saisie formulaire, upload  photos + fiche + documents, historique/fiche, abonnements
=> Plateforme : génération code QR + activation, création numéro de série /  numéro de lot (si n'existe pas encore), import / export + saisie manuelle données, upload  photos + fiche + documents, changement auto statut QR Code / produit / mouvements produits  / Garantie + SAV, liste + statut produits / stock / mouvements produits / garantie + SAV, dashboard, cartographie, historique / fiche, abonnements, configuration utilisateur + rôle + accès, gestion anomalies ,calcul automatique stock (stock = stock initial + stock entrée - stock retirée), calcul KPIS

### 4. Affiner et structurer :
Relations d'inclusion  ou d'extension 

=> comportements qui se répètent : importation des données excell parfois non conditionnel parfoiis selon le mouvement, saisies manuelles des données selon le mouvement, gestion anomalies surtout s'il y a écart entre le stock reçu dès le début du déplacement et à la réception de ce stock pour (transfert/distribution simple ou subventionnée/expédition et livraison), vérification et validation upload de preuves (photos + fiches), mis à jour, vérification stock disponible pour chaque mouvement, vérification statut QR Code (si actif + doublon) pour chaque mouvement, scan et saisie iinformation pour chaque mouvement [est-ce dont tu parles?]

