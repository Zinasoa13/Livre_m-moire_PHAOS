maintenant j'aimerais que tu me crées un prompt à donner à claude bien détaillé pour construire le diagramme de cas d'utilisation sans faute ni truc inventé mais tu dois te baser sur ces flowcharts et ces réponses des étapes que tu m'as conseillée de cogiter pour construire le use case :

1. Identifions les acteurs :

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

  

=> visualisation et suivi traçabilité dans plateforme (dashboard) ou via mobile (scan ou recherche ou historique/fiche) : responsable fournisseur, analyste superviseur, bailleur, ministère

2. Identifions les fonctionnalités :

Pour chaque acteur déterminons ce qu'ils doivent faire :

- Administrateur PHAOS : Configuration rôle/accès/utilisateur/plateforme, Gérer abonnement, audit, supervision
- responsable fournisseur / organisation : recherche traçabilité et historique mouvement de son produit
- produit / stock : saisie et suivi opérations terrain et stock
- commercial / terrain : saisie, collecte, suivi clients
- bailleur : suivi et traçabilité financement projet distribution subventionnée / production des fournisseurs selon le périmètre grâce au KPIS - consultation données selon paramètre (abonnement à chaque consultation)
- ministère : accès conditionnel pour consultation (abonnement à chaque consultation)

3.Définir la frontière :

Ce qui est dans l'application (web /mobile):

- génération code QR + activation
- création numéro de série / numéro de lot (si n'existe pas encore)
- changement auto statut QR Code / produit / mouvements produits / Garantie + SAV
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

=> mobile : scan qr code, saisie formulaire, upload photos + fiche + documents, historique/fiche, abonnements

  

=> Plateforme : génération code QR + activation, création numéro de série / numéro de lot (si n'existe pas encore), import / export + saisie manuelle données, upload photos + fiche + documents, changement auto statut QR Code / produit / mouvements produits / Garantie + SAV, liste + statut produits / stock / mouvements produits / garantie + SAV, dashboard, cartographie, historique / fiche, abonnements, configuration utilisateur + rôle + accès, gestion anomalies ,calcul automatique stock (stock = stock initial + stock entrée - stock retirée), calcul KPIS

4. Affiner et structurer :

Relations d'inclusion ou d'extension

=> comportements qui se répètent : importation des données excell parfois non conditionnel parfoiis selon le mouvement, saisies manuelles des données selon le mouvement, gestion anomalies surtout s'il y a écart entre le stock reçu dès le début du déplacement et à la réception de ce stock pour (transfert/distribution simple ou subventionnée/expédition et livraison), vérification et validation upload de preuves (photos + fiches), mis à jour, vérification stock disponible pour chaque mouvement, vérification statut QR Code (si actif + doublon) pour chaque mouvement, scan et saisie iinformation pour chaque mouvement [est-ce dont tu parles?]

  

- il faut préciser les symboles à utiliser, les extensions et les relations, les acteurs et les foncitonnalités ainsi que chaque action de chaque acteur selon les étapes là et les informations là, le cadrage qui se lie à qui (comme tu as dis y a petu être des expension et inclusions)
- livrables : image jpg + mermaid
- schéma bien clair et espacé, bien précis et concis, simple à comprendre et convainquant
- dis lui qu'il est expert

Mais bien sûr pour avoir du bon résultat déjà il faut que ton prompt sois bien concis et précis aussi et bien détaillé pour constuire le diagramme de cas d'utilisation donc il faut que tu analyses bien aussi ces images là et relier les informations avec ces images, en suivant une bonne logique car je pense que toi tu connais déjà le projet PHAOS TRACE

---
il y a deux modifications :

- UC15 : au lieu de gérer abonnement je préfère accès consultation après abonnement pour le bailleur et le ministère

car c'est l'administrateur qui fait en sorte qu'il n'auront plus accès au informations qu'ils souhaitent voir si leu compte n'est pas actif ou s'il est actif mais pour le ministère par exemple s'il ne s'est pas abonné il ne peut rien consulter et pour le bailleur aussi mais pour le bailleur j'ai 2 options genre si c'est un projet de financement de distribution ou un projet de financement pour un entreprise fournisseur pour sa production alors voici l'instruction : Le bailleur accède gratuitement aux informations de suivi liées au projet ou à l'entreprise qu'il finance.

- Pourquoi ? L'accès aux résultats facilite la transparence et renforce la confiance entre PHAOS, l'entreprise et le bailleur.

et contrairement si c'est pour ca :

Le bailleur consulte les indicateurs essentiels et les résultats de ses financements gratuitement. Des fonctionnalités avancées peuvent être facturées : rapports personnalisés, analyses approfondies, exports spécifiques ou intégrations.

Pourquoi ? Il peut vérifier ses financements sans obstacle, tandis que PHAOS monétise des services supplémentaires. alors ce sont juste des abonnements une fois pour les voir

  

- voici la deuxième modificaiton: le livrable,il a généréune image mais c'est pas téléchargeable donc je veux qu'il me génère vraiment un fichier jpg et pour fichier mermaid aussi car là il m'a sorti ça : Mermaid n’a pas de type « use case » natif. Le diagramme utilise flowchart, avec des ellipses pour les cas d’utilisation, des traits pleins pour les associations et des pointillés pour «include» et «extend».