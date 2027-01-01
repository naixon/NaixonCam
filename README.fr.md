<img src="docs/images/logo.png" width="96" alt="NaixonCam">

# NaixonCam

**CAM gratuit pour machines CNC 3 axes** : d'un fichier STEP ou DXF au G-code, puis jusqu'à la machine.

[English](README.md) · [Télécharger](https://github.com/naixon/NaixonCam/releases/latest) · [Installation](docs/fr/installation.md) · [Guide utilisateur](docs/fr/guide.md) · [Versions](CHANGELOG.md)

![Pièce simulée comparée au modèle STEP](docs/fr/images/compare.png)

## Fonctions

- **Import** de pièces STEP (2.5D : plaques avec poches et perçages) et de dessins DXF.
- **Esquisse** directement sur le brut : lignes, polylignes, rectangles, cercles, arcs, splines, texte, cotes, accroches aux points du STEP.
- **Opérations d'usinage** : surfaçage, poche 2D (îlots et côtés ouverts), ébauche adaptative, contour 2D (avec pontets), gravure, perçage, alésage à la fraise, rainurage trochoïdal, filetage, chanfrein, reprise de coins.
- **Simulation** avec temps d'usinage estimé, enlèvement de matière et comparaison au modèle STEP.
- **G-code** pour NaixonMotion, GRBL et les contrôleurs ISO, avec arcs G2/G3. Les post-processeurs sont des fichiers Lua modifiables.
- **Recalage à la caméra** : la caméra retrouve des cercles imprimés (fiducials) et recale la découpe sur l'impression.
- **Pilotage de la machine** : carte NaixonMotion, GRBL et FluidNC (série), avec jog, palpage, corrections et console lisible. Un simulateur intégré permet d'essayer sans machine.
- **8 langues** : français, anglais, allemand, espagnol, portugais, italien, russe, chinois.

Les fichiers du programme sont dans les [Releases](https://github.com/naixon/NaixonCam/releases). Ce dépôt contient la documentation, pas le code source.

## Démarrage rapide

1. Téléchargez l'installateur de la [dernière version](https://github.com/naixon/NaixonCam/releases/latest) et [installez-le](docs/fr/installation.md).
2. Importez un fichier STEP depuis l'onglet **PIÈCE**.
3. Dans l'onglet **USINAGE**, ajoutez une opération et cliquez les contours dans la vue.
4. Vérifiez la simulation, puis cliquez **Post-traiter** pour enregistrer le G-code.

Le [guide utilisateur](docs/fr/guide.md) détaille chaque étape.

## Sécurité

Une machine CNC peut causer des blessures et des dégâts graves. Vérifiez toujours la simulation et le G-code, faites un premier essai sans matière et gardez l'arrêt d'urgence à portée de main. Le bouton Arrêt du logiciel ne remplace pas un arrêt d'urgence physique.

## Signaler un problème

Ouvrez une [issue](https://github.com/naixon/NaixonCam/issues) avec le numéro de version (en haut à gauche de la fenêtre), ce que vous avez fait et le fichier concerné si vous pouvez le partager. Pour un problème machine, joignez la console : **MACHINE → Console → Enregistrer**.

## Licence

Voir [LICENSE](LICENSE). Composants tiers : [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
