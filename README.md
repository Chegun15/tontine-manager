# Tontine Manager

Version MVP gratuite, sans serveur et sans base de données externe.

## Fonctionnalités
- Connexion / inscription locale
- Ajouter / modifier / supprimer un membre
- Enregistrer les cotisations
- Enregistrer les retraits
- Historique filtrable
- Rapports journaliers, mensuels et annuels
- Situation de caisse = entrées - sorties
- Export et restauration des données

## Important
Cette première version utilise `localStorage` du navigateur. Les comptes et données ne sont donc pas synchronisés entre plusieurs appareils et ne constituent pas encore une solution de production sécurisée.

## Mise en ligne gratuite
Le fichier `index.html` peut être publié sur un hébergement statique gratuit comme GitHub Pages, Netlify ou Cloudflare Pages.

Pour une vraie application multi-utilisateur, il faudra ensuite remplacer le stockage local par une base de données et une authentification côté serveur.
