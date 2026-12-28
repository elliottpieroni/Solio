# Terrasses au soleil (PWA)

Application installable : plein écran, hors ligne, géolocalisation « Autour de moi ».
Elle doit être servie en **HTTPS** (obligatoire pour l'installation, le mode hors ligne et la localisation).

## Mettre en ligne (gratuit, 2 minutes)
- **Netlify Drop** : ouvrir app.netlify.com/drop et glisser le dossier décompressé. Un lien https:// est créé.
- **GitHub Pages** : créer un dépôt, y déposer tous les fichiers à la racine, puis Settings > Pages > Deploy from a branch.
- **Cloudflare Pages / Vercel** : importer le dossier, aucune commande de build.

## Installer sur iPhone
1. Ouvrir le lien https:// dans **Safari**.
2. Bouton Partager > **Sur l'écran d'accueil** > Ajouter.
3. Lancer « Terrasses » depuis l'icône. Au premier lancement, attendre la fin de l'intro : tout est alors mis en cache pour le hors ligne.

## Contenu
index.html, style.css, app.js : l'app. zone/ : relief LiDAR IGN, bâtiments, rues et établissements, par morceaux de 512 m (chargés autour de l'utilisateur). construire.html : outil qui (re)fabrique zone/ pour toute la commune.
thumbs/ : vues aériennes IGN des lieux 80 à 234 ; pour les autres, l'app dessine un plan avec les ombres. terrasses.json : nos propres vérifications de terrasses, par numéro de ligne dans zone/places.json (2 = terrasse, 0 = pas de terrasse) ; ne pas y mettre de contenu Google. photos/ et photos.json : photos dont l'origine reste à établir, non affichées (PHOTOS_ON dans app.js). sw.js : cache hors ligne. manifest.webmanifest et icons/ : installation.
Pour publier une mise à jour, changer le nom de cache `terrasses-v1` dans sw.js.

Zone couverte : centre d'Antibes. Hors zone, choisir un point de départ dans la liste.

## Sources et licences
Lieux et terrasses : © les contributeurs d'OpenStreetMap, licence ODbL (https://www.openstreetmap.org/copyright). zone/places.json en est dérivé et reste sous ODbL.
Relief, bâtiments, rues et vues aériennes : © IGN, Licence Ouverte 2.0.
L'app n'appelle aucune API payante ; « Y aller » et « Street View » sont de simples liens vers Google Maps.
