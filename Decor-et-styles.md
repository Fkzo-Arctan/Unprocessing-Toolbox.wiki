# Décor, styles et rendu 3D

Les couches du groupe du circuit constituent un monde éditable dans QGIS.

1. Glisse une couche cochée dans le groupe du circuit, directement ou dans un sous-groupe comme **Piste** ou **Décor**. La scène reprend sa symbologie 3D existante, y compris les styles enregistrés dans le GeoPackage. Si tu décoches la couche ou que tu la déplaces hors du groupe, QGrandPrix retire le décor et ses étiquettes de la scène. Si la couche vectorielle arrive sans symbologie 3D, le jeu lui donne un rendu de base que tu peux modifier dans les propriétés QGIS.
2. Coche **Placage raster** pour draper les rasters visibles sur le terrain de la course. Quand tu décoches l’option, **GP · Terrain** reprend le fond de la scène. Si le décor a besoin du MNT pour ses altitudes relatives, les tuiles 3D reprennent le style 2D de **GP · Terrain**. La case de visibilité du terrain dans l’arborescence s’applique aux deux modes.
3. Tu peux modifier la visibilité, les entités et la symbologie dans QGIS pendant la course. Pour recalculer les collisions et la chaussée, relance la course ; après édition de l’axe, quitte puis reprends le circuit. Les nouveaux décors libres ne deviennent pas automatiquement des obstacles. Les matériaux Phong suivent les changements de couleur 2D compatibles. Les matériaux spécialisés conservent leurs réglages.
4. **Filaire** trace les contours et arêtes des polygones 3D, kart compris. Le terrain raster reste visible. Les modèles et autres types de couche conservent leur rendu natif.
5. **Réglages → Enregistrer les styles** sauvegarde les styles des couches du circuit dans le GeoPackage. Enregistre le projet QGIS pour conserver les autres couches, leur disposition et leurs styles.

### Altitude du décor

Dans **Propriétés de la couche → Vue 3D → Restriction d’altitude**, QGIS propose trois modes.

- **Absolu** utilise les Z de la géométrie comme cotes dans la scène. Les couches générées de la chaussée utilisent ce mode.
- **Relatif** ajoute les Z de la géométrie à l’altitude du terrain configuré dans la vue 3D. C’est le réglage de `houppiers_3d` et `troncs_branches_3d` dans le GeoPackage de test.
- **Terrain** prend l’altitude du sol comme base et applique la hauteur ou le décalage défini par le symbole.

Lors de la reprise d’une ancienne vue au terrain plat par défaut, le premier décor en altitude relative active le MNT du circuit. Les choix explicites de terrain faits pendant la course sont mémorisés avec la vue. **Réglages → MNT du circuit** rétablit le relief échantillonné. Pour masquer l’image aérienne, décoche **Placage raster**.

Glisser une couche dans le groupe du circuit l’intègre à ses coordonnées d’origine. Pour vérifier son emplacement, sélectionne-la dans QGIS puis clique sur **Réglages → Cadrer le décor**. La caméra libre centre la vue sur la couche et indique sa distance au circuit. Si une couche en altitude relative est entièrement hors de l’emprise du MNT, QGrandPrix affiche un aperçu aux Z du fichier pendant la course. Pour la poser sur le relief, sélectionne un MNT qui la couvre dans la configuration de la vue 3D.

### Étiquettes et données temporelles

L’option QGIS **Afficher les étiquettes** dans la configuration de la vue 3D inclut les étiquettes cartographiques dans la texture du terrain. Dans le panneau **QGrandPrix**, active **Étiquettes flottantes** pour afficher les libellés au-dessus des objets, face à la caméra.

Le jeu affiche les textes qui tiennent dans le cadre. Les propriétés **Étiquettes** de la couche déterminent le texte, le style, les chevauchements autorisés et la limite éventuelle définie dans QGIS. Les facettes adjacentes d’un même objet PolygonZ peuvent partager un libellé. Par exemple, l’expression `'Arbre ' || "id"` sur la couche des houppiers nomme les deux arbres du GeoPackage de test.

Pour afficher des positions successives ou des objets datés, configure **Propriétés de la couche → Temporel**, puis lance le **Contrôleur temporel** de la carte QGIS. Pendant la partie, la scène suit les images du contrôleur pour ces entités et leurs étiquettes.


**Attention :** un décor visible n’est pas automatiquement un obstacle physique ; les collisions portent sur les couches prévues par le jeu. Les étiquettes flottantes ne disposent pas d’une garantie de masquage par les objets 3D.

Voir [Architecture](Architecture) et [Dépannage](Depannage-et-limites).
