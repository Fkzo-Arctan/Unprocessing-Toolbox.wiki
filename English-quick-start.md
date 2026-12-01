# English quick start

UNPROCESSING is a technical experiment in GIS-driven games. Its first game, QGrandPrix, uses real QGIS layers and the native 3D map view to build and race on georeferenced kart tracks. The current UI is mostly in French.

1. Install the plugin ZIP through the QGIS plugin manager. Use QGIS 3.44 or 4.x with 3D support; the original project documentation reports Linux tests on 3.44.16 and 4.2.3.
2. Open UNPROCESSING, select QGrandPrix and click **Jouer la démonstration**. Focus the 3D view and press W/Z/Up to start the countdown.
3. Use A/Q/Left and D/Right to steer, S/Down to brake or reverse, Space to drift, C to cycle camera, R to respawn, Esc to pause, F for 2D tracking, I for wireframe, M for music and H for help.
4. Choose **Créer un circuit** to build a track from a polygon/rectangle or selected features, using a DEM/DSM or synthetic terrain. Supply a new GeoPackage path. The bounding area must not exceed 5 km per axis, and raster elevations must be in metres with full sampled coverage.
5. Edit layers in QGIS, add visible scenery to the circuit group, and use **Reprendre un circuit du projet** to reload. Additional scenery is not automatically included in the collision system. Save your QGIS project and keep its referenced auxiliary GeoTIFFs.

The standalone Python tests passed during repository cleanup; the PyQGIS integration suite and interactive rendering/audio were not rerun. The prototype is not a finished game engine. See [Architecture](Architecture), [Game SDK](Game-SDK) and [Known limits (French)](Depannage-et-limites).
