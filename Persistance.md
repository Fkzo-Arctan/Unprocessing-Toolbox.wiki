# Enregistrer et reprendre un circuit


1. Quitte la course pour modifier le circuit dans QGIS. Tu peux renommer ou déplacer ses couches, modifier les géométries, changer les styles et ajouter du décor.
2. Dans **UNPROCESSING → QGrandPrix**, clique sur **Reprendre un circuit du projet**. Si plusieurs circuits sont présents, le sélecteur propose en premier lieu celui de la couche active.
3. QGrandPrix réutilise les couches et leurs styles, recharge le tracé et les collisions depuis les géométries en mémoire et retrouve les records. Les altitudes de la piste et des accotements reprennent celles de leurs géométries PolygonZ sur les nouveaux circuits. Enregistre le projet et les modifications de la couche si tu souhaites les conserver au prochain démarrage de QGIS.

Pour les couches du circuit, la 3D reprend aussi les changements de couleur 2D et d’opacité pris en charge après une première session en 0.6. Les matériaux 3D modifiés explicitement gardent la priorité. **Ouvrir un circuit GeoPackage** sert également à charger un fichier depuis le disque.


## Retrouver la vue après la course


**Quitter la course** laisse la vue 3D à disposition pour naviguer dans QGIS. Les étiquettes flottantes appartiennent à la session QGrandPrix. Si tu fermes la fenêtre 3D, rouvre-la via **Vue → Vue 3D → QGrandPrix · nom du circuit**. Enregistre le projet QGIS après la course pour conserver la vue et sa caméra.

Lorsque le placage ou un décor en altitude relative utilise le MNT du jeu, QGrandPrix enregistre une copie échantillonnée et ajoute **GP · MNT de la vue 3D** dans l’arborescence. Si tu déplaces le projet, emporte aussi le GeoTIFF `*.relief-3d-*.tif` référencé par cette couche. Il est créé à côté du GeoPackage ou dans le profil QGIS si le dossier du circuit est en lecture seule.

La carte 2D suit le SCR d’affichage de QGIS. La scène de jeu et la physique gardent le SCR métrique du circuit. La vue conservée s’appuie sur les couches du projet et le kart appartient à la session.


## Format des données

Les couches du circuit utilisent le préfixe `gp_`. La table attributaire `gp_metadata` contient un manifeste JSON (schéma 2), avec largeur, graine, origine du relief, grille, version de design, identifiant du record et métriques éventuelles du profil. Les styles sont conservés dans le GeoPackage. Les records sont stockés dans `QgsSettings` dans le profil QGIS, pas dans le GeoPackage.

Copie les fichiers auxiliaires avec le GeoPackage et le projet. Si des modifications touchent l'axe ou l'emprise, quitte puis reprends la course afin de reconstruire les objets de piste. Après une erreur de génération, vérifie le GeoPackage avant de le réutiliser ; une création partielle peut laisser un fichier incomplet.
