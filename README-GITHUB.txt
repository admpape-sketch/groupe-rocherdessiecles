CPERS — VERSION CORRIGÉE POUR GITHUB PAGES

IMPORTANT : les pages HTML restent à la racine du dépôt GitHub.
Les dossiers css et js doivent être conservés à côté des pages HTML.

Structure à obtenir dans le dépôt :
/
  index.html
  apropos.html
  activites.html
  membres.html
  contact.html
  espace-membre.html
  css/
    style.css
  js/
    main.js
    auth.js
    firebase-config.js
  .nojekyll

INSTALLATION
1. Décompressez cette archive sur votre ordinateur.
2. Ouvrez le dossier extrait.
3. Envoyez TOUS les éléments qui se trouvent dedans vers la racine du dépôt GitHub.
   N'envoyez pas seulement les fichiers HTML.
4. Acceptez le remplacement des anciens fichiers si GitHub le demande.
5. Dans GitHub : Settings > Pages, vérifiez que la publication utilise la branche voulue
   et le dossier / (root).
6. Attendez la fin du déploiement puis rechargez le site avec Ctrl + F5.

CHEMINS UTILISÉS
Les pages chargent le design avec : css/style.css
Les scripts communs sont chargés avec : js/main.js
L'espace membre charge aussi : js/auth.js

ESPACE MEMBRE
Pour activer les inscriptions et connexions, configurez les valeurs Firebase dans
js/firebase-config.js et activez Email/Password dans Firebase Authentication.
Sans cette configuration, les autres pages du site restent consultables, mais les
comptes membres ne pourront pas être créés.

Les liens WhatsApp utilisent le numéro fourni : +509 3413 1572.
