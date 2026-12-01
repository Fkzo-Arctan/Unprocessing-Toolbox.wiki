# Installation

## Prérequis

- QGIS 3.44 ou 4.x disposant de la vue 3D native et de PyQGIS. Les métadonnées déclarent 3.44 à 4.99, mais ce n'est pas une garantie de compatibilité avec toutes les versions intermédiaires.
- Python fourni avec QGIS ; GDAL et NumPy pour les GeoTIFF auxiliaires. Qt Multimedia et un périphérique audio pour le son.
- Un environnement graphique capable d'afficher la vue 3D de QGIS. Aucun service de jeu en ligne n'est requis par QGrandPrix.

La documentation initiale rapporte des essais sous Linux avec QGIS 3.44.16 et 4.2.3. Les tests autonomes ont été réexécutés lors du nettoyage ; la validation interactive reste à reproduire.

## Depuis le ZIP

1. Télécharger le ZIP de la release `v0.10.0` une fois publiée. Ne pas utiliser l'archive du dépôt GitHub « Source code (zip) » comme ZIP d'extension.
2. Dans QGIS, ouvrir **Extensions → Installer/Gérer les extensions → Installer depuis un ZIP**.
3. Sélectionner `UNPROCESSING_0.10.0.zip`, installer et activer le plugin.
4. Cliquer sur l'icône UNPROCESSING ou son menu. Choisir **QGrandPrix → Jouer la démonstration**.
5. Cliquer dans la vue 3D ; accélérer pour lancer le compte à rebours.

## Depuis les sources

Depuis la racine du dépôt, exécuter `python scripts/build_plugin.py`, puis installer `dist/UNPROCESSING_0.10.0.zip`. Pour développer directement, le dossier `unprocessing` doit être placé dans le dossier `python/plugins` du profil QGIS actif. Redémarrer QGIS ou recharger l'extension après une modification.

## Désinstallation

Quitter la course puis désactiver ou désinstaller l'extension dans le gestionnaire QGIS. Les GeoPackages, les projets enregistrés, les GeoTIFF auxiliaires et les records du profil sont des données locales distinctes : les sauvegarder et les gérer séparément.

Suite : [Jouer à QGrandPrix](QGrandPrix).
