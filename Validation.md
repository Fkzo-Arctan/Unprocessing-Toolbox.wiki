# Validation et tests

## Tests automatisés

Depuis le dossier `unprocessing` :

```bash
python -m unittest discover -s tests -v
```

21 tests Python autonomes, passés avant et après le nettoyage : physique, secteurs, collision, relief et départ. Ils n'ont pas besoin de QGIS.

Depuis le dossier parent du plugin, avec Python de QGIS :

```bash
python -m unprocessing.tests.qgis_integration -v
```

14 méthodes de test couvrent les SCR, rasters, GeoPackage, relief accidenté, reprise des couches, SDK externe, styles, temporalité, étiquettes, records, caméra et raccourcis. Le module PyQGIS n'était pas disponible dans l'environnement de nettoyage, donc ces tests n'ont pas été réexécutés ici. La documentation d'origine rapporte des essais sous QGIS 3.44.16 et 4.2.3 sous Linux ; le fichier de décor `Arbres-test_3D` cité n'est pas fourni.

## Recette interactive recommandée

| Test | Résultat attendu |
| --- | --- |
| Démo, départ, tour et retour secteur | Compte à rebours, kart mobile, chrono et validation des secteurs. |
| Deux SCR de projet | La carte suit le SCR d'affichage ; la scène et la physique restent métriques. |
| Circuit en relief | Chaussée et kart cohérents, ouvrage si nécessaire, caméra dégagée. |
| Ajout/retrait de décor | Visibilité 3D cohérente avec l'arborescence ; pas de référence détruite. |
| Styles, filaire, placage | Changements attendus, conservation des styles natifs. |
| Étiquettes et temporel | Étiquettes et entités suivent les paramètres de couche. |
| Mode Qt3D et compatibilité | Course utilisable, relever les FPS et les jobs pour chaque mode. |
| Quitter, enregistrer, rouvrir | Vue et données persistantes, pas de kart résiduel, circuit reprenable. |
| Désactiver l'extension | Plus de minuteurs, raccourcis ou sons actifs. |

Réaliser cette recette sur QGIS 3.44 et 4.x, puis documenter les versions exactes, le système, les observations et les anomalies. Voir [Performances](Performances).
