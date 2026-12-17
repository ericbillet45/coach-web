# TRI'PERF Web — Coach & Séances hebdomadaires

Version Web statique conçue pour être ajoutée au dépôt existant `ericbillet45/ericbillet45.github.io` sans remplacer l'accueil, les pages de séances déjà publiées ni le README du site.

## Contenu

- `index.html` : interface responsive Coach / Séances hebdo / Publication Web.
- `worker/` : service Cloudflare Worker pour publier une page de séance dans le dépôt GitHub Pages.

## Fonctionnalités

- Saisie de la VMA par l'athlète (aucune donnée personnelle n'est préremplie).
- Zones Sprint, VMA, 5 km, 10 km, SV2, Semi, Marathon, SV1 et EF, avec les coefficients TRI'PERF.
- Estimations 5 km, 10 km, semi-marathon et marathon.
- Espace Paramètres vélo responsive : bibliothèque de vélos, vélo actif partagé, hauteur de selle, gonflage, préventif pneus et conversion PSI/Bar. Les réglages sont sauvegardés séparément sur chaque vélo.
- Préparation de trois séances hebdomadaires : date, nom, notes, échauffement, retour au calme, fractionnés multiples, répétitions, durée, zone, récupération intra-bloc et récupération entre blocs.
- Calcul automatique des distances par répétition, vitesses, allures et durée totale.
- Profil temps / % VMA, aperçu d'une page de séance, impression PDF du navigateur.
- Sauvegarde locale, export et import JSON.
- Publication d'une page HTML individuelle par séance, sans écraser les autres pages du site.

## Mise en place sur GitHub Pages

1. Décompresser l'archive.
2. Dans le dépôt `ericbillet45/ericbillet45.github.io`, créer un dossier `coach-web/` et y placer `index.html`.
3. L'accueil actuel reste inchangé. L'application sera disponible à `https://ericbillet45.github.io/coach-web/`.
4. Les pages de séances déjà présentes à la racine restent inchangées.

## Publication automatique (configuration initiale requise)

GitHub Pages est un hébergement statique : la page Web ne peut pas conserver un jeton GitHub secret côté navigateur. Le dossier `worker/` contient un Cloudflare Worker qui reçoit la page HTML et l'enregistre via l'API GitHub Contents.

1. Installer Wrangler : `npm install -g wrangler`.
2. Depuis le dossier `worker/`, se connecter à Cloudflare : `wrangler login`.
3. Déployer : `wrangler deploy`.
4. Créer un jeton GitHub finement limité au dépôt `ericbillet45/ericbillet45.github.io`, avec accès `Contents: Read and write`.
5. Enregistrer le jeton comme secret : `wrangler secret put GITHUB_TOKEN`.
6. Vérifier les variables dans `wrangler.toml`, puis renseigner l'URL du Worker dans l'onglet « Publication Web » de l'application.

Après cette configuration, le bouton « Publier automatiquement » crée ou met à jour `seance-AAAA-MM-JJ-nom.html` à la racine du dépôt. Le lien public est renvoyé dans l'application.

**Sécurité :** ne jamais mettre le jeton GitHub dans `index.html`, dans le dépôt ou dans le navigateur. Ne pas partager le jeton. Restreindre le jeton au seul dépôt et au seul droit d'écriture du contenu.

## Limites de cette première version Web

Cette première version Web porte sur le périmètre Coach / Séances hebdomadaires et Paramètres vélo. Elle ne remplace pas l'application Python complète (natation, vélo, triathlon, météo, bibliothèque, etc.). Les données de saisie sont stockées dans le navigateur utilisé ; elles ne sont pas synchronisées entre appareils. Les calculs de zones et de séances reprennent les coefficients du module Python TRI'PERF.
