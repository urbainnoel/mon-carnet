# Mon Carnet — contexte projet pour Claude Code

## C'est quoi

Une app de suivi de dépenses/revenus façon "livre de comptes" (inspirée de
Khatabook), pour un usage personnel sur Android. L'utilisateur n'est pas
développeur — garder les explications et les prochaines étapes simples.

## Contraintes techniques (importantes, à respecter)

- **Un seul fichier `index.html`**, à la racine du dépôt (obligatoire pour
  que GitHub Pages le serve à `https://urbainnoel.github.io/mon-carnet/`).
- **Aucune dépendance externe** (pas de React, pas de CDN, pas de build
  step). Tout est en HTML/CSS/JS vanilla, en ligne dans le fichier. C'est
  voulu : ça garde le déploiement simple (upload direct sur GitHub, aucune
  étape de compilation). La synchro (voir plus bas) utilise `fetch()` brut
  vers l'API REST de Firestore — pas de SDK Firebase chargé via CDN, pour
  ne pas casser cette contrainte.
- **Persistance principale via `localStorage`** — l'app reste 100%
  utilisable hors-ligne. Une synchronisation optionnelle entre appareils
  existe en plus (voir "Synchronisation entre appareils" ci-dessous).
- Le donut chart de répartition des dépenses est fait en CSS pur
  (`conic-gradient`), pas de librairie de graphiques.

## Synchronisation entre appareils (optionnelle)

- Backend : projet Firebase **`mon-carnet-sync`** (Firestore, base
  `(default)`, région `eur3`), sur le compte Google de l'utilisateur.
- Pas de vrai compte/mot de passe : chaque "carnet" est identifié par un
  **code aléatoire de 24 caractères** généré côté client
  (`crypto.getRandomValues`). Le document Firestore associé vit à
  `carnets/{code}`. Règles de sécurité (`firestore.rules`, déployées
  manuellement via la console Firebase — le déploiement via `firebase
  deploy` échoue systématiquement sur cette machine avec une erreur
  `serviceusage.googleapis.com`, cause non identifiée) : lecture/écriture
  autorisée si `code.size() >= 20`. La sécurité repose donc sur le secret
  du code, pas sur une authentification — c'est un choix assumé pour
  rester simple (pas de compte), à garder en tête si l'app devait un jour
  stocker des données plus sensibles.
- Fonctionnement dans `index.html` : toute écriture locale
  (`save`/`saveBiz`/`savePartners`/`saveBizTx`) appelle `markChanged()`
  qui horodate le changement et programme un `PATCH` Firestore (debounce
  1,5s). Un `GET` périodique (toutes les 20s, + au retour au premier plan
  via `visibilitychange`, + au chargement) compare l'horodatage distant à
  l'horodatage local et n'écrase les données locales que si le distant est
  plus récent (dernier écrivain gagne, pas de fusion fine). Si une feuille
  (formulaire) est ouverte au moment d'une synchro entrante, le
  `render()` est sauté pour ne pas effacer une saisie en cours — les
  données sont quand même appliquées en mémoire/`localStorage` et
  s'affichent à la fermeture de la feuille.
- Config Firebase (projectId + apiKey) embarquée en clair dans
  `index.html` — c'est normal et documenté par Firebase : cette clé n'est
  pas un secret, seules les règles Firestore protègent les données.
- Fichiers `firebase.json` et `firestore.rules` à la racine du dépôt :
  utilisés uniquement pour la config des règles de sécurité, sans impact
  sur GitHub Pages (qui continue de servir `index.html`).

## Déploiement (déjà en place)

- Dépôt GitHub : `github.com/urbainnoel/mon-carnet`
- Hébergé via GitHub Pages (branche `main`, racine du dépôt)
- URL publique : `https://urbainnoel.github.io/mon-carnet/`
- Pour publier une modif : commit + push sur `main`, GitHub Pages se met à
  jour automatiquement après ~1 minute.
- Installation sur téléphone : "Ajouter à l'écran d'accueil" depuis Chrome
  (fonctionne comme une app quasi-native, hors-ligne).
- Pour un vrai `.apk` : l'utilisateur passe l'URL GitHub Pages dans
  pwabuilder.com (pas besoin d'Android Studio ni de Node.js pour cette
  étape).

## Fonctionnalités déjà présentes

- Ajout d'une écriture : type (dépense/revenu), montant, catégorie
  (chips prédéfinies), note optionnelle, date
- Catégories dépenses : Alimentation, Transport, Logement, Santé, Loisirs,
  Shopping, Factures, Autres
- Catégories revenus : Salaire, Vente, Remboursement, Autres
- Onglet "Registre" : liste des écritures groupées par mois, suppression
  possible
- Onglet "Aperçu" : sélecteur de mois, total revenus/dépenses, camembert de
  répartition des dépenses par catégorie avec % et légende
- Solde total en haut (revenus cumulés - dépenses cumulées)
- Réglage du symbole de devise (persisté)
- Onglet "Business" : gestion séparée (pas mêlée au solde personnel) de
  plusieurs "interfaces business", chacune avec ses partenaires.
  - Type de partenaire : Client, Fournisseur, Prêteur, Emprunteur. Le sens
    de la dette s'adapte automatiquement au type (voir
    `partnerDirection()`) : pour Client/Emprunteur, "Reçu"/"Dû" et le
    solde dit "le partenaire doit encore X" ; pour Fournisseur/Prêteur,
    les libellés deviennent "Payé"/"Reste à payer" et le solde dit "vous
    devez encore X" — parce que dans ces deux cas c'est l'utilisateur qui
    doit de l'argent, pas le partenaire.
  - Chaque mouvement (reçu/dû) est horodaté et supprimable individuellement
    (historique par partenaire), pas juste un solde brut.
  - Partenaires groupés par type dans la vue détail d'un business.
- Synchronisation optionnelle entre appareils (voir section dédiée
  ci-dessus) via Firebase/Firestore, activable depuis Réglages.

## Pistes d'amélioration possibles (à discuter avec l'utilisateur, pas à
faire d'office)

- Édition d'une écriture existante (pour l'instant seule la suppression
  existe)
- Export des données (CSV) pour sauvegarde/partage
- Catégories personnalisées (au-delà de la liste prédéfinie)
- Graphique d'évolution du solde dans le temps
- Filtrage/recherche dans le registre
- Mode sombre
- Pièces jointes (justificatif photo/PDF d'une facture) sur un mouvement
  business — demandé par l'utilisateur, volontairement mis de côté le
  temps de finaliser les types de partenaires et la synchro
- Abonnements récurrents pour les clients (facturation périodique
  hebdo/mensuelle) — demandé par l'utilisateur, explicitement repoussé à
  une prochaine session. Contrainte actée avec lui : comme l'app n'a pas
  de serveur, la génération des échéances en retard ne peut se faire qu'à
  l'ouverture de l'app, jamais en tâche de fond.
- Cache hors-ligne "dur" (service worker) pour garantir l'ouverture de
  l'app même sans avoir jamais eu de réseau — évoqué avec l'utilisateur,
  pas encore fait (la synchro Firestore a pris la priorité)

## Ton avec l'utilisateur

Personne non technique, qui apprend au fur et à mesure. Éviter le jargon,
expliquer les commandes git si on les utilise, proposer des étapes simples
et confirmer avant de push sur GitHub.
