<img src="docs/images/logo.png" width="96" alt="NaixonCam">

# NaixonCam

**CAM gratuit pour machines CNC 3 axes** : d'un fichier STEP ou DXF au G-code, puis jusqu'à la machine.

[English](README.md) · [Télécharger](https://github.com/naixon/NaixonCam/releases/latest) · [Installation](docs/fr/installation.md) · [Guide utilisateur](docs/fr/guide.md) · [Versions](CHANGELOG.md)

![Parcours d'outil sur une pièce STEP](docs/fr/images/toolpath.png)

## Fonctions

- **Import** de pièces STEP (2.5D : plaques avec poches et perçages) et de dessins DXF.
- **Esquisse** directement sur le brut : lignes, polylignes, rectangles, cercles, arcs, splines, texte, cotes, accroches aux points du STEP.
- **Opérations d'usinage** : surfaçage, poche 2D (îlots et côtés ouverts), contour 2D (avec pontets), gravure, perçage, filetage, chanfrein, reprise de coins.
- **Simulation** avec temps d'usinage estimé.
- **G-code** pour GRBL, LinuxCNC et Mach3, avec arcs G2/G3.
- **Pilotage de la machine** : carte NaixonMotion, GRBL (série) et LinuxCNC (réseau), avec jog, palpage, corrections et console lisible. Un simulateur intégré permet d'essayer sans machine.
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
