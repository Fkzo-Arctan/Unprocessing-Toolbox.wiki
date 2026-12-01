# Jouer à QGrandPrix


1. Dans **Extensions → Installer/Gérer les extensions → Installer depuis un ZIP**, sélectionne `UNPROCESSING_0.10.0.zip`.
2. Ouvre **UNPROCESSING**, sélectionne **QGrandPrix** dans la ligne **Jeu** et clique sur **Jouer la démonstration**. Le circuit de démo est créé dans le profil QGIS au premier lancement.
3. Clique dans la vue 3D puis accélère avec **Z**, **W** ou **↑** pour lancer le compte à rebours **1 → 2 → 3 → START !**. Le kart et le chrono démarrent au signal. Le compteur **fps** est dans le bandeau natif de la vue. Le panneau **QGrandPrix** affiche le tour, le chrono, les commandes et les options de scène.
4. Franchis les secteurs dans l’ordre et dans le sens de la course pendant trois tours. **Records** affiche les dix meilleurs temps de ce circuit. Les temps sont conservés dans le profil QGIS.

Le kart atteint **79 km/h** sur la piste et **108 km/h** avec un turbo. Un choc contre une glissière, un garde-corps, un tronc ou un stand casse la vitesse. Les vibreurs et accotements font partie du circuit. Si le kart roule au-delà pendant **0,85 s** ou s’écarte trop de la piste, il revient au dernier secteur validé. Le chrono continue pendant le retour.

| Touches | Action |
| --- | --- |
| Z / W / ↑ | Accélérer |
| S / ↓ | Freiner ou reculer |
| Q / A / ← et D / → | Tourner |
| Espace | Déraper |
| C | Changer de caméra |
| R | Repartir du dernier secteur validé |
| Échap | Pause |
| F | Suivre le kart sur la carte 2D |
| I | Basculer le filaire |
| M | Activer ou couper la musique |
| H | Ouvrir les commandes |

**Moteur**, **Musique** et **Bips du départ** se règlent séparément. Le moteur change avec la vitesse. La musique est une boucle de synthétiseur décrite dans le paquet initial comme originale et créée pour QGrandPrix. Les WAV sont dans `games/racing/assets/audio/`, dont `tour-de-piste.wav`. Le jeu utilise la sortie audio de Qt Multimedia.


## Caméras et affichage

Six modes : poursuite, haute orientée nord, haute orientée kart, cockpit, capot et libre QGIS. Le mode libre rend les commandes de navigation à la vue native. La course affiche la vitesse, le tour, les secteurs et les chronos. Les trois palettes sont Arcade, Neon et Cartographique.

Pour recommencer, utilise les commandes du panneau ; R replace le kart au dernier secteur validé. Voir [Performances](Performances) pour les réglages 3D.
