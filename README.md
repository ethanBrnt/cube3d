# cub3D — Moteur 3D Raycasting en C

Moteur graphique 3D temps réel inspiré de *Wolfenstein 3D*, développé en **C** avec la bibliothèque graphique **MiniLibX**.

### Architecture technique
- **Algorithme DDA (*Digital Differential Analyzer*) :** lancer de rayons colonne par colonne pour calculer les intersections avec les murs, corriger l'effet *fish-eye* et projeter la perspective.
- **Rendu & Textures :** application de textures différentes selon l'orientation cardinales des parois (`NO`, `SO`, `WE`, `EA`) et coloration du sol et du plafond.
- **Parsing & Contrôles :** validation stricte des fichiers de scène `.cub` (carte fermée, textures valides) et déplacements fluides au clavier/souris avec détection de collisions.

### Compilation & Lancement

```bash
make
./cub3D maps/map.cub
```

### Stack
<kbd>C</kbd> <kbd>Raycasting (DDA)</kbd> <kbd>MiniLibX</kbd> <kbd>Mathématiques 2D/3D</kbd> <kbd>Makefile</kbd>
