# Dépannage

| Symptôme | Vérification ou solution |
| --- | --- |
| Extension introuvable | Vérifier le ZIP installable, le dossier racine `unprocessing`, le gestionnaire d'extensions et la version QGIS. |
| Aucun jeu chargé | Consulter le journal UNPROCESSING ; vérifier les modules PyQGIS/3D et la version du SDK pour un jeu tiers. |
| Le kart ne démarre pas | Cliquer dans la vue 3D ; W/Z/↑ ; attendre le compte à rebours. Vérifier la pause et le mode de caméra. |
| Pas de tracé valide | Agrandir l'emprise, réduire la largeur, modifier le tracé ou la graine. |
| Erreur NoData | Choisir un raster couvrant tout le rectangle englobant ou un relief synthétique. |
| GeoPackage déjà existant | Choisir un nouveau fichier ; pour un circuit valide existant, utiliser Ouvrir/Reprendre. |
| Décor invisible | Vérifier qu'il est coché et dans le groupe du circuit, son style 3D, son SCR et sa restriction d'altitude. Utiliser Cadrer le décor. |
| Décor relatif mal placé | Vérifier le MNT de la vue 3D ; utiliser MNT du circuit ou sélectionner un MNT adéquat. |
| Kart 3D invisible / instable | Essayer Compatibilité 3D, réduire la complexité de la scène, vérifier le rendu 3D de QGIS. |
| Pas d'étiquettes flottantes | Activer l'étiquetage de la couche et Étiquettes flottantes ; vérifier le texte et les réglages d'échelle. |
| Pas de son | Vérifier les réglages Moteur/Musique/Bips et le périphérique Qt Multimedia. |
| Vue 3D perdue | Réouvrir la vue via Vue → Vue 3D ; enregistrer le projet après la course. |
| Records non retrouvés | Vérifier le profil QGIS et l'identité du circuit ; les anciens records peuvent être associés au chemin. |

## Limites


## Données et génération

- L'emprise doit mesurer au plus 5 km en largeur et en hauteur. Les parcelles trop étroites ou des formes très contraintes peuvent ne pas accepter de circuit fermé. Essaie une largeur de piste moindre, une autre graine ou une emprise plus large.
- Le raster d'altitude doit couvrir le rectangle englobant, sans NoData aux échantillons, avec des cotes en mètres. Le SCR horizontal est transformé ; le plugin ne réalise pas de conversion de référentiel vertical.
- Le pas demandé (0,5 à 25 m) est une cible : la grille est réduite autour d'un budget de 10 000 cellules et d'environ 220 subdivisions par axe. Le MNT LiDAR n'est donc pas reproduit à sa résolution brute.
- La chaussée sur relief vise une pente maximale de 12 % sur le modèle calculé. Les ouvrages et les géométries restent des représentations ludiques, pas des dimensionnements d'infrastructure.

## Jeu et rendu

- Un seul jeu et une seule session active sont disponibles dans le paquet. Pas de multijoueur, d'adversaires IA ou de mode réseau implémentés.
- Les collisions utilisent les glissières, bâtiments, troncs et garde-corps du circuit. Les couches décoratives ajoutées ne sont pas automatiquement intégrées à la physique ; la visibilité d'un obstacle ne définit pas son état de collision.
- Les modifications de géométries et du tracé peuvent nécessiter un rafraîchissement des index ou une reprise du circuit. Les changements de style ne modifient pas les règles de conduite.
- Le rendu repose sur la vue native, y compris les détails internes Qt3D utilisés pour accélérer le déplacement du kart. Des changements de QGIS/Qt peuvent casser ce mode ; le mode **Compatibilité 3D** force le chemin par couche.
- Les étiquettes flottantes sont une superposition 2D de textes projetés ; le recouvrement à l'écran est géré mais le masquage par les géométries 3D n'est pas garanti. Les modèles importés et les expressions complexes peuvent demander des essais.
- Les symboles spécialisés, les styles complexes, l'affichage temporel et les couches 3D volumineuses doivent être testés au cas par cas. La cadence demandée ne correspond pas nécessairement aux FPS affichés.

## Persistance et environnement

- Les GeoPackages, styles, vues, thèmes et rasters auxiliaires sont enregistrés localement. Utiliser une copie de travail, notamment pour un projet de production.
- Les records sont propres au profil QGIS et à l'identifiant du circuit (ou à son chemin pour les anciens formats) ; ils ne sont pas exportés dans le fichier de circuit.
- La sauvegarde du projet après la course conserve la vue native et ses ressources persistantes ; les étiquettes flottantes et le kart sont liés à la session.
- Les jeux tiers sont des paquets Python exécutés dans QGIS, sans bac à sable dédié. Installer seulement des extensions de confiance.
- L'interface est principalement française. Le son requiert un backend Qt Multimedia et un périphérique compatible ; les tests autonomes ne vérifient ni le son ni la fenêtre 3D.

## Signaler un problème

Joindre la version QGIS/Qt, le système, le matériel graphique, les étapes précises et les logs UNPROCESSING. Utiliser des données partageables. Ne pas publier de données privées ou propriétaires.
