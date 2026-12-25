# Guide utilisateur

[English](../en/guide.md) · [Retour au README](../../README.fr.md)

1. [L'écran](#lécran)
2. [Importer une pièce STEP](#importer-une-pièce-step)
3. [Dessiner une esquisse](#dessiner-une-esquisse)
4. [Régler le brut et la machine](#régler-le-brut-et-la-machine)
5. [Créer une opération](#créer-une-opération)
6. [Les opérations](#les-opérations)
7. [Simuler et exporter](#simuler-et-exporter)
8. [Piloter la machine](#piloter-la-machine)
9. [Raccourcis](#raccourcis)

Les dimensions sont en mm. **Z0 est le dessus du brut** : les profondeurs sont négatives.

## L'écran

Trois onglets suivent l'ordre du travail :

- **PIÈCE** : importer ou dessiner.
- **USINAGE** : outils, opérations, G-code.
- **MACHINE** : piloter la machine.

À gauche, le navigateur liste le brut, les formes et les opérations. À droite, les réglages de l'élément sélectionné. En bas, la simulation, le G-code et les messages. La langue se change en haut à droite.

## Importer une pièce STEP

**PIÈCE → Importer STEP.** Le logiciel est prévu pour les pièces 2.5D : plaques avec poches et perçages.

![Pièce STEP importée](images/step.png)

- **Orientation :** choisissez la direction du dessus, ou cliquez une face plane puis **Face sélectionnée vers le haut**. Le brut s'ajuste à la pièce.
- **Contours :** ils sont calculés à l'import, chacun à son niveau Z.
- Le modèle STEP n'est pas enregistré dans le projet, seulement ses contours.

## Dessiner une esquisse

**PIÈCE → Créer une esquisse.** La vue passe au-dessus du brut. **Terminer l'esquisse** crée les contours à usiner. Pour y revenir, sélectionnez un de ses contours puis **Modifier l'esquisse**. **Importer DXF (esquisse)** charge un dessin qui reste modifiable.

![Esquisse cotée](images/sketch.png)

### Tracer

- Tapez une valeur pendant le tracé pour imposer une longueur, un angle ou un diamètre.
- Les **accroches** proposent les extrémités, milieux et centres de l'esquisse et des contours STEP.
- Une ligne presque horizontale, verticale ou perpendiculaire se cale exactement, et une étiquette l'indique.
- Un trait en **pointillé** montre l'alignement avec le premier point de la polyligne. Pour vous aligner sur un autre point, laissez la souris dessus un court instant.
- Cliquez le premier point pour fermer la polyligne : elle devient un seul objet.

### Coter

Outil **Cotation** (D) : cliquez deux points ou un côté, placez la cote, entrez la valeur.

- Le **premier point cliqué reste fixe**, le second bouge.
- Les côtés marqués **H** ou **V** restent horizontaux ou verticaux.
- Les cotes déjà posées gardent leur valeur.
- Si une cote contredit les autres, l'esquisse est **surcontrainte**. Rien ne bouge : le résultat est montré en pointillé, et vous choisissez de l'appliquer ou de garder la cote en référence. Une cote de référence s'affiche entre parenthèses ; elle mesure sans rien imposer.

### Modifier

Le menu des ciseaux permet de couper, de réunir des lignes en un objet, de fusionner, de soustraire ou de garder la partie commune de deux formes.

## Régler le brut et la machine

- **Brut :** dimensions et **zéro pièce**. Cliquez un des 8 coins du brut dans la vue, ou choisissez-le dans la liste. Par défaut : coin avant-gauche, dessus du brut.
- **Machine :** format GRBL, LinuxCNC ou Mach3, changeur d'outil, arcs G2/G3, Z de sécurité.
- **Outils :** votre bibliothèque de fraises, avec vitesses et avances. Elle s'exporte et s'importe en JSON.

Sans changeur d'outil ni table d'outils, l'export crée **un fichier G-code par outil**.

## Créer une opération

Cliquez une opération dans l'onglet **USINAGE**, puis réglez ses onglets de gauche à droite.

### Géométrie

Cliquez les contours dans la vue. Le contour que prendra le clic s'affiche en blanc épais.

![Contour d'une poche ouverte](images/contour.png)

- Un contour se clique **là où il est dessiné**, à son niveau Z, même au fond d'un trou.
- Si plusieurs contours se superposent, recliquez pour passer au suivant.
- Une **poche ouverte** sur le bord de la pièce se montre par ses parois seulement.
- Dans une poche, les formes intérieures deviennent des îlots, non usinés.

### Hauteur

Cinq hauteurs : dégagement, retrait, avance, dessus et fond. Chacune part d'une référence, avec un décalage. Avec la référence **Sélection (face)**, cliquez une face de la pièce : son Z est repris. C'est le plus simple pour donner le fond d'une poche.

### Passes et entrée

Profondeur, passe en Z, recouvrement, stratégie, sens de coupe, puis la façon d'entrer dans la matière : rampe, hélice, arc ou plongée, selon l'opération.

## Les opérations

| Opération | Usage | À régler |
|---|---|---|
| **Surfaçage** | Aplanir le dessus du brut | direction, recouvrement |
| **Poche 2D** | Vider une forme | stratégie : concentrique, aller-retour ou adaptative ; surépaisseur de finition |
| **Contour 2D** | Découper autour ou à l'intérieur d'une forme | côté, finition, pontets, point d'entrée |
| **Gravure** | Suivre le trait | profondeur |
| **Perçage** | Un trou au centre de chaque forme | débourrage, brise-copeaux ou une passe |
| **Filetage** | Fileter à la fraise | diamètre nominal, pas, intérieur ou extérieur, sens |
| **Chanfrein** | Casser une arête avec une fraise conique | largeur, dégagement |
| **Reprise de coins** | Finir les angles laissés par une fraise plus grosse | outil plus petit, recouvrement |

**Poche ouverte :** en **aller-retour**, l'outil sort légèrement de la pièce par les côtés ouverts. Avec une autre stratégie, choisissez le **Contour de la pièce** dans **Géométrie → Côtés ouverts**.

![Poche ouverte en aller-retour](images/toolpath.png)

## Simuler et exporter

- **Simuler** joue le parcours. Le panneau du bas donne le temps estimé et les longueurs.
- Lisez l'onglet **Messages** : il signale les réglages à vérifier.
- **Post-traiter** enregistre le G-code.
- L'icône **Enregistrer**, en haut, sauvegarde le projet (`.json`).

## Piloter la machine

> Gardez l'arrêt d'urgence à portée de main. Faites un premier essai sans matière.

![Page Machine](images/machine.png)

**MACHINE → Configurer** choisit le contrôleur. **Simulateur** permet d'essayer sans machine (contrôleur NaixonMotion).

### NaixonMotion

Entrez l'adresse IP et le port de la carte, puis **Connecter**.

### GRBL

Choisissez un profil série, puis **Connecter** et le port USB.

### LinuxCNC

Le PC LinuxCNC doit lancer le serveur `linuxcncrsh` (port 5007 par défaut) :

```
linuxcncrsh -- -ini /chemin/machine.ini
```

Le G-code est envoyé ligne par ligne en MDI : la machine termine chaque bloc avant le suivant. Utilisez-le seulement sur un réseau de confiance, car ce serveur a des mots de passe par défaut connus.

### Lancer un programme

1. **Origine machine**, puis amenez l'outil avec les boutons de déplacement.
2. Faites le zéro pièce : **X0**, **Y0**, **Z0** ou **Palpage**.
3. **Démarrer** lance le G-code du projet. **Ouvrir** charge un autre fichier.
4. **Pause** et **Arrêt** ralentissent la machine avant de l'arrêter. Après un arrêt, **Reprise** à la ligne propose de repartir avec une approche automatique.

**Bloc par bloc** attend votre accord avant chaque ligne.

Un fichier ouvert laisse la place au G-code du projet dès que vous modifiez le projet et revenez sur la page Machine.

### Palpage

Avec une plaque posée sur le brut, un palpeur fixé sur la machine, ou par effleurement. Avec un palpeur fixe, le Z0 est mis sur la table : le programme doit avoir son zéro pièce sur le **dessous** du brut.

### Caméra

Une caméra industrielle compatible aide à placer l'origine sur un trou, un coin ou un repère : bouton **Caméra…**. Elle doit d'abord être étalonnée.

### Console

La console note chaque commande, la réponse de la machine et ses changements d'état, à la milliseconde. **Enregistrer** en fait un fichier texte, à joindre à un rapport de problème.

## Raccourcis

| Touche | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Y` | annuler / rétablir |
| `F` | cadrer la vue |
| `Suppr` | supprimer la sélection |
| `Échap` | quitter l'outil en cours |

**En esquisse :**

| Touche | Outil |
|---|---|
| `S` | sélection |
| `L` / `W` | ligne / polyligne |
| `R` / `C` / `A` / `P` | rectangle / cercle / arc / polygone |
| `D` | cotation |
| `T` | ciseaux |
| `X` | géométrie de construction |
| `Maj` | ligne orthogonale |
| `Ctrl+D` / `Ctrl+A` | dupliquer / tout sélectionner |
