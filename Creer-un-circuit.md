# Créer un circuit

1. Ouvrir un projet QGIS avec un SCR valide. Charger un MNT/MNS si nécessaire.
2. Dans UNPROCESSING, choisir QGrandPrix puis **Créer un circuit**.
3. Sélectionner les paramètres ci-dessous et un nouveau GeoPackage dans un dossier existant.
4. Dessiner l'emprise : clic gauche pour les sommets, Retour arrière pour corriger, clic droit pour fermer ; Échap annule. Le rectangle et les polygones sélectionnés sont aussi disponibles.
5. Examiner l'aperçu ; accepter le tracé ou essayer une autre graine. Le jeu construit ensuite les couches du circuit et ouvre la vue 3D.

| Paramètre | Valeurs / rôle |
| --- | --- |
| Emprise | Polygone, rectangle ou polygones sélectionnés ; 5 km maximum par axe. |
| Altitude | Terrain plat/synthétique ou raster valide et bande sélectionnée. |
| Altitude de base | −1 000 à 9 000 m (terrain synthétique). |
| Amplitude synthétique | 0 à 40 m. |
| Pas cible | 0,5 à 25 m, valeur initiale 2 m ; réduction automatique de la grille si nécessaire. |
| Largeur de piste | 4 à 15 m, valeur initiale 8 m. |
| Tracé | Simple, Technique, Extrême, Sinueux, Épingles, Aléatoire. |
| Graine | Entier de 0 à 2 147 483 647 ; 42 par défaut. |
| Décor | Arbres, stands et glissières activables. |
| Sortie | Nouveau fichier `.gpkg` ; aucun écrasement volontaire d'un fichier existant. |

## Relief

Le plugin construit un SCR azimutal équidistant métrique centré sur l'emprise. Les altitudes du raster sont échantillonnées dans leur SCR d'origine après transformation des coordonnées. La grille de relief est interpolée par triangles et ne conserve pas forcément la résolution native du raster. Le rectangle englobant doit être couvert sans NoData aux échantillons et les altitudes doivent être en mètres.

En relief accidenté, le générateur compare des tracés possibles et calcule une chaussée visant une pente maximale de 12 % sur les triangles générés. Les zones surélevées peuvent générer tabliers, garde-corps et piles. L'aperçu indique les métriques calculées.

## Conseils

Commencer sur un terrain plat ou un petit MNT. Si le circuit ne tient pas dans l'emprise, réduire la largeur, modifier la graine ou agrandir le polygone. Les formes très contraintes peuvent ne pas produire de boucle valide. Utiliser un projet de travail, pas un projet de production non sauvegardé.

Suite : [Décor et styles](Decor-et-styles), [Persistance](Persistance).
