SACRÉ RAYMOND — PACK SEO MUSICAL

CONTENU
- index.html : page d’accueil d’origine, enrichie de métadonnées SEO et JSON-LD MusicGroup/WebSite.
- artiste/index.html : page officielle de l’artiste.
- albums/*/index.html : 7 pages album/EP.
- chansons/*/*/index.html : 61 pages chanson construites depuis le catalogue existant.
- robots.txt : fichier robots à la racine.
- sitemap.xml : sitemap listant les 70 URL publiques.

MISE EN LIGNE GITHUB PAGES
1. Téléchargez et décompressez l’archive.
2. Dans votre dépôt GitHub Pages, remplacez index.html par celui du pack.
3. Ajoutez les dossiers artiste, albums et chansons à la racine du dépôt.
4. Ajoutez robots.txt à la racine. IMPORTANT : le nom exact est robots.txt (avec un s). Supprimez/renommez l’ancien robot.txt s’il existe.
5. Remplacez sitemap.xml par celui du pack.
6. Commit/push sur la branche publiée par GitHub Pages.
7. Après déploiement, testez /robots.txt, /sitemap.xml, /artiste/, une URL album et une URL chanson.
8. Dans Google Search Console, soumettez https://sacreraymond.site/sitemap.xml puis inspectez https://sacreraymond.site/ et https://sacreraymond.site/artiste/.

NOTES
- Les 61 pages sont générées depuis les titres, pochettes, MP3, durées, paroles et accords déjà présents dans le CATALOGUE du index.html fourni.
- Les dates de sortie ne sont pas ajoutées car elles ne figurent pas dans le catalogue HTML source.
- Les pages sont statiques, afin que le contenu soit présent dans le HTML sans dépendre de l’exécution du lecteur JavaScript. Le lecteur de la page d’accueil reste inchangé.
- Les URL utilisent le chemin /chansons/{album}/{titre}/ pour éviter les collisions de titres identiques entre albums.
- Le balisage MusicGroup/MusicAlbum/MusicRecording aide les moteurs à interpréter le contenu, mais ne garantit pas un panneau de connaissances ou un résultat enrichi.
- Vérifiez que chaque URL MP3 est encore publique et lisible.


MISE A JOUR METADONNEES SOCIALES
- Toutes les pages comportent désormais og:image et twitter:image avec la pochette principale : https://i.postimg.cc/rmtWwsKy/Sacre-EP.png
- twitter:card est défini sur summary_large_image.
- Les titres et descriptions ont été raccourcis lorsque nécessaire.
- La pochette est référencée depuis son hébergement actuel ; vérifiez qu'elle reste publique.
