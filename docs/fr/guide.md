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
- **Orientation verrouillée :** dès que le projet contient une opération, la pièce ne tourne plus. Pour la retourner, supprimez d'abord les opérations.
- Le modèle est enregistré dans le projet avec ses contours.

### Vérifier l'accès de la fraise

**PIÈCE → Dépouille** colore la pièce vue de la broche, suivant Z :

- **vert** : la fraise atteint la face par le dessus ;
- **orange** : tranche, une paroi droite taillée par le flanc de la fraise ;
- **rouge** : face inaccessible, tournée vers le bas ou cachée. Il faut retourner la pièce. Le dessous est toujours rouge.

![Analyse de dépouille](images/draft.png)

Changez l'orientation pour comparer : les couleurs suivent. **Dépouille minimale** règle l'angle sous lequel une paroi inclinée compte comme une tranche. L'analyse ne tient pas compte du diamètre ni de la longueur de la fraise.

### Mesurer

Bouton **Mesurer** (ou touche **I**). Au survol, l'élément s'allume et sa cote s'affiche ; les points bleus (bouts, milieu, centre) peuvent aussi être cliqués.

- **Un clic** : position d'un point, longueur d'une arête, diamètre d'un cercle, diamètre et profondeur d'un trou, niveau Z et surface d'une face.
- **Deux clics** : distance, ΔX, ΔY, ΔZ et angle. Entre deux cercles ou deux trous : **Centre**, **Mini** ou **Maxi**.
- Un clic sur une valeur la copie. Un clic dans le vide ou Échap efface la mesure.

Une valeur précédée de « ≈ » vient d'une surface ou d'une courbe quelconque : elle est approchée (de l'ordre de 0,02 mm sur une distance).

## Dessiner une esquisse

**PIÈCE → Créer une esquisse.** La vue passe au-dessus du brut. **Terminer l'esquisse** crée les contours à usiner. La croix à côté, **Annuler l'esquisse**, abandonne ce qui a été fait depuis l'ouverture ; **Ctrl+Z** le ramène. Pour y revenir, sélectionnez un de ses contours puis **Modifier l'esquisse**. **Importer DXF (esquisse)** charge un dessin qui reste modifiable.

![Esquisse cotée](images/sketch.png)

### Tracer

La flèche à côté de l'outil ouvre tous les tracés :

- **Ligne**, **polyligne**, **rectangle**, **cercle**.
- **Arc** par 3 points, ou par son centre, son début et sa fin. L'arc suit le sens dans lequel vous tournez autour du centre.
- **Ellipse** : le centre, le bout du premier axe, puis l'autre axe. Les valeurs tapées sont les longueurs totales des axes.
- **Polygone inscrit** : le diamètre est pris sur les sommets. **Circonscrit** : il est pris sur les plats (une clé de 13, par exemple). **Par un côté** : les deux bouts d'un côté, puis de quel côté se trouve la forme. Le nombre de côtés se règle en bas de la vue. Un côté presque horizontal ou vertical se cale exactement ; avec **Maj**, il se cale toujours.
- **Ligne de construction** (X) : trait pointillé, jamais usiné. Le bouton s'applique à la sélection ; sans sélection, il s'applique aux prochains tracés jusqu'à ce que vous le désactiviez.

- Tapez une valeur pendant le tracé pour imposer une longueur, un angle ou un diamètre.
- Les **accroches** proposent les extrémités, milieux et centres de l'esquisse et des contours STEP.
- Une ligne presque horizontale, verticale ou perpendiculaire se cale exactement, et une étiquette l'indique.
- Un trait en **pointillé** montre l'alignement avec le premier point de la polyligne. Pour vous aligner sur un autre point, laissez la souris dessus un court instant.
- Cliquez le premier point pour fermer la polyligne : elle devient un seul objet.

### Coter

Outil **Cotation** (D) : cliquez un côté, un cercle ou deux points, tapez la valeur, puis Entrée. La cote se place seule.

- Pour choisir sa place, cliquez à côté avant de valider, ou glissez son texte ensuite avec l'outil Sélection.
- Après un premier côté, un **second côté** donne la distance s'ils sont parallèles, sinon l'angle.
- **Double-clic** sur une cote (outil Sélection) pour changer sa valeur.
- Les cases acceptent les calculs : `50/2`, `12,5+3`, `2*(10-1,5)`.
- Une valeur tapée en dessinant devient une cote. L'angle d'une ligne n'en crée pas.
- **Polygone** : un côté donne sa longueur, un second clic sur le côté opposé donne la cote sur plats, deux sommets opposés donnent le Ø sur les sommets. Une seule de ces cotes fixe la taille ; les suivantes sont en référence.
- **Ellipse** : un clic près du bout d'un axe donne la longueur de cet axe.
- **Arc** : un clic donne le rayon. Cliquez ses deux extrémités pour la distance, puis **Tab** pour l'angle.
- Le **premier élément cliqué reste fixe**, le second bouge, sauf si une autre cote le retient : c'est alors le premier qui bouge. Pour placer un trou dans une pièce, cliquez le côté de la pièce, puis le centre du trou.
- Les côtés marqués **H** ou **V** restent horizontaux ou verticaux. Pour incliner un polygone, utilisez sa poignée de rotation ou son champ Rotation.
- Les cotes déjà posées gardent leur valeur.
- Si une cote contredit les autres, l'esquisse est **surcontrainte**. Rien ne bouge : le résultat est montré en pointillé, et vous choisissez de l'appliquer ou de garder la cote en référence. Une cote de référence s'affiche entre parenthèses ; elle mesure sans rien imposer.

**Tirer une forme à la souris** : ses cotes tiennent.

- Seul ce qui n'est pas coté change. Une forme entièrement cotée se déplace d'un bloc.
- Les côtés **H** et **V**, les angles droits et les lignes jointes sont gardés aussi.
- Une autre forme liée par une cote suit, sans se déformer. Une cote prise depuis l'origine retient la forme sur place.
- Une cote de référence ne retient rien.
- Pour agrandir plusieurs formes cotées ensemble, utilisez le champ **Échelle** : les cotes prennent leurs nouvelles valeurs.

### Modifier

Le bouton aux **ciseaux** lance le dernier outil utilisé. Sa flèche ouvre le menu **Modifier** :

- **Ajuster** (T) : coupe ce qui dépasse.
- **Décalage** (O) : copie une forme à une distance donnée. Placez la souris du côté voulu, le résultat est montré en pointillé, puis cliquez. Les lignes et les arcs joints se décalent ensemble.
- **Congé** (G) et **Chanfrein** : cliquez un coin de rectangle, de polygone ou de polyligne, ou la rencontre de deux lignes. **Maj** : tous les coins de la forme. La valeur 0 rend le coin vif. Pour deux lignes qui ne se touchent pas, cliquez l'une puis l'autre. La distance du chanfrein est prise sur chaque côté.
- **Réunir**, **fusionner**, **soustraire** et **chevauchement**.

Un coin arrondi ou chanfreiné garde ses cotes : elles se prennent sur le coin vif. Une valeur identique pour tous les coins se règle aussi dans les champs de la forme. Entre deux lignes séparées, le congé raccourcit les lignes : leurs cotes de longueur changent.

### Se repérer pendant le tracé

- **Clic droit** (sans glisser) : le premier termine la forme en cours, le suivant quitte l'outil. Glisser avec le bouton droit déplace la vue.
- **Alignement** : passez la souris sur un ou deux points, puis éloignez-la. Un pointillé apparaît quand vous êtes à l'horizontale ou à la verticale de ces points, et le point se cale à leur croisement. Pour un milieu, arrêtez-vous un instant dessus.
- **Repères** : un petit carré à côté de chaque côté horizontal (trait couché) ou vertical (trait debout).
- **Accroche en déplaçant** : quand un sommet, un milieu ou un centre de la forme passe près d'un point d'une autre forme, il s'y pose exactement. Les deux formes restent libres ensuite.
- **Couleurs** : traits, sélection, accroche, repères et cotes se règlent dans **Paramètres › Couleurs › Esquisse**.

### Texte

Dans la liste des tracés, choisissez **Texte**, puis cliquez l'endroit où l'écriture commence. Tapez votre texte dans le panneau de droite ; **Entrée** passe à la ligne.

- **Police** et **style** : toutes les polices installées sur l'ordinateur. **Fichier de police…** ouvre un fichier `.ttf` ou `.otf`.
- **Hauteur des lettres** : celle des capitales, en millimètres.
- **Espace entre lettres** : une valeur négative les rapproche. **Alignement** : pour un texte sur plusieurs lignes.
- Le texte se déplace, tourne, se cote et s'ancre par son cadre, comme un rectangle.

Pour l'usiner, un seul clic prend tout le texte :

- **Gravure** : la fraise suit le bord des lettres.
- **Poche 2D** sur le texte : les lettres sont creusées.
- **Poche 2D** sur une forme qui entoure le texte : les lettres restent en relief.

La fraise doit passer dans les traits : si elle est trop grosse, des parties de lettres ne sont pas creusées.

Si vous changez le texte plus tard, les opérations suivent. Un projet s'ouvre aussi sur un ordinateur qui n'a pas la police : le texte garde sa forme, mais on ne peut pas le modifier.

### Origine et ancre

L'origine (X0 Y0) est le petit cercle orange, au croisement des axes X et Y. On peut coter depuis elle avec l'outil **Cotation** : elle ne bouge jamais.

- Glissez une forme vers l'origine : un sommet, une extrémité ou un centre s'y accroche dès qu'il en est proche. Au relâchement, il est **ancré** : une petite ancre apparaît et ce point ne bouge plus.
- Un point tracé directement sur l'origine y est ancré aussi.
- Une forme ancrée peut encore changer de taille et tourner autour de son ancre.
- Pour la libérer, cliquez l'ancre puis **Libérer** (ou **Suppr**), ou sélectionnez la forme et cliquez **Libérer** dans ses champs.
- Si vous coupez l'accroche aux points, rien ne s'accroche à l'origine.

### Points liés

- Posez un sommet, une extrémité ou un centre d'une forme sur celui d'une autre : les deux points sont **liés**, et un petit maillon apparaît. Un tracé commencé ou terminé sur un point d'une autre forme y est lié aussi.
- Les deux formes bougent alors ensemble. Si l'une change de taille, l'autre se décale pour rester sur le point commun.
- Un milieu s'accroche, mais ne se lie pas.
- Pour les séparer, cliquez le maillon puis **Libérer** (ou **Suppr**), ou sélectionnez une des formes et cliquez **Libérer** dans ses champs.
- Pour accrocher sans lier, décochez **Lier les points accrochés** dans le menu **Affichage**.

### Degrés de liberté

En bas à gauche, l'esquisse indique combien de **degrés de liberté** il lui reste : ce sont les valeurs qui peuvent encore changer. Un rectangle posé librement en a 4 (position en X et en Y, largeur, hauteur). Chaque cote, ancre ou lien en retire.

Une forme qui n'en a plus aucun passe au **vert** : elle est entièrement fixée. Il n'est pas nécessaire de tout fixer pour usiner. La couleur se règle dans **Paramètres › Couleurs › Esquisse**.

### Affichage

Le bouton en forme d'œil montre ou cache les **repères et liens**, les **cotes** et les **points**. On y règle aussi la **grille magnétique** et son pas. Les cotes cachées continuent de tenir les formes ; elles réapparaissent avec l'outil **Cotation**. Les cases, sauf la grille, sont gardées d'une fois sur l'autre.

### Répéter

Sélectionnez d'abord les formes, puis ouvrez le menu **Répétition**, à la flèche du bouton voisin :

- **Symétrie** : cliquez la ligne ou le côté qui sert d'axe, même de construction, ou deux points.
- **Répétition circulaire** : cliquez le centre, réglez le nombre et l'angle, puis **Entrée**. À 360°, les exemplaires se répartissent sur le tour.
- **Répétition rectangulaire** : nombre et pas en X et en Y, puis **Entrée**. Le pas va d'un exemplaire au suivant ; négatif, il copie vers la gauche ou vers le bas.
- **Dupliquer** (Ctrl+D).

Le nombre comprend l'original. Les copies sont indépendantes : changer l'original ne les change pas, et elles n'ont pas de cotes.

## Régler le brut et la machine

- **Brut :** dimensions et **zéro pièce**. Cliquez un des 8 coins du brut dans la vue, ou choisissez-le dans la liste. Par défaut : coin avant-gauche, dessus du brut.
- **Position de la pièce dans le brut :** cochez **Pièce centrée**, ou donnez une marge de chaque côté. La pièce et ses parcours ne bougent pas : c'est le brut qui change.
- **Machine :** format NaixonMotion, GRBL, ISO ou [votre propre post-processeur](post-processeurs.md), changeur d'outil, arcs G2/G3, Z de sécurité.
- **Outils :** votre bibliothèque de fraises, avec vitesses et avances. Elle s'exporte et s'importe en JSON.

Sans changeur d'outil ni table d'outils, l'export crée **un fichier G-code par outil**.

### Une fraise qui n'est pas à la cote

Dans **Outils**, la **Correction du Ø** remplace la case « usure » d'une commande numérique.

1. Usinez une petite poche avec sa finition, par exemple 30 × 30.
2. Mesurez-la en X et en Y, prenez la moyenne.
3. Dans la fiche de l'outil, ouvrez **Calculer d'après une pièce mesurée**, tapez les deux cotes, puis **Appliquer**.

Toutes les opérations qui utilisent cet outil sont recalculées : générez de nouveau le G-code. La correction reste dans votre bibliothèque d'outils, pas dans le projet. Elle est écrite dans le commentaire de chaque opération du G-code.

- Elle s'applique si l'outil a été choisi dans la bibliothèque, pas avec des réglages manuels.
- Elle ne sert ni au perçage, ni au chanfrein, ni aux parcours « sur le trait ».
- En alésage, elle s'ajoute à la **Correction du diamètre** de l'opération : n'utilisez que l'une des deux.
- Si X et Y diffèrent, le défaut vient de la machine : la correction du Ø ne le rattrapera pas.

### Choisir le format du G-code

Cliquez **Machine**, puis choisissez le **Format** :

| Format | Pour |
|---|---|
| **NaixonMotion** | la carte NaixonMotion |
| **GRBL** | les cartes GRBL |
| **GCode ISO ARC mm** | les autres contrôleurs, avec arcs G2/G3 |
| **GCode ISO** | les autres contrôleurs, en lignes droites seulement |

Chaque format est un fichier Lua. Pour adapter le début, la fin ou le changement d'outil à votre machine, voir [Écrire son post-processeur](post-processeurs.md).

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
| **Poche 2D** | Vider une forme | stratégie : concentrique, aller-retour ou adaptative ; départ, liaisons, surépaisseur de finition |
| **Ébauche adaptative** | Ébaucher une poche en limitant l'engagement de la fraise | fraise, passe en Z, surépaisseur de finition |
| **Contour 2D** | Découper autour ou à l'intérieur d'une forme | côté, finition, pontets, point d'entrée |
| **Gravure** | Suivre le trait | profondeur |
| **Perçage** | Un trou au centre de chaque forme | débourrage, brise-copeaux ou une passe |
| **Alésage** | Agrandir un trou à un diamètre exact, en hélice | diamètre, correction, trou existant, descente par tour, finition |
| **Trochoïdal** | Faire une rainure par petites boucles, avec une passe en Z profonde | largeur de la rainure, pas entre les boucles, finition |
| **Filetage** | Fileter à la fraise | diamètre nominal, pas, intérieur ou extérieur, sens |
| **Chanfrein** | Casser une arête avec une fraise conique | largeur, dégagement |
| **Finition** | Mettre à la cote le fond et les parois d'une poche déjà ébauchée | fraise, surépaisseurs laissées, nombre de tours |
| **Reprise de coins** | Finir les angles laissés par une fraise plus grosse | outil plus petit, recouvrement |

**Poche ouverte :** en **aller-retour**, l'outil sort légèrement de la pièce par les côtés ouverts. Avec une autre stratégie, choisissez le **Contour de la pièce** dans **Géométrie → Côtés ouverts**.

![Poche ouverte en aller-retour](images/toolpath.png)

### Poche : départ et liaisons

Ces réglages sont dans l'onglet **Passes**.

- **Départ de la poche** (stratégie concentrique) : du centre vers la paroi, ou de la paroi vers le centre.
- **Laisser l'outil baissé :** entre deux passes et entre deux niveaux, la fraise passe par la zone déjà usinée au lieu de remonter. Elle remonte quand même s'il n'y a pas de passage ou si le détour est trop long.
- **Raccords en arcs :** un S tangent remplace l'angle droit entre deux passes. En aller-retour contre une paroi, il faut une **surépaisseur de finition**.
- **Rayon min. de la trajectoire :** arrondit aussi les angles des passes elles-mêmes.

![Poche concentrique partant du centre](images/pocket.png)

Ces options sont cochées pour les nouvelles poches ; un ancien projet garde ses parcours. Le surfaçage les propose aussi, et le contour 2D avec entrée en arc peut laisser l'outil baissé.

### Finition : le fond et les parois à part

L'ébauche laisse un peu de matière, une autre opération la reprend avec sa propre fraise et ses avances.

1. Dans la poche, onglet **Passes**, cliquez **Créer la finition**. La poche garde 0,2 mm sur les parois et 0,15 mm au fond (modifiable).
2. Dans la nouvelle opération, choisissez la fraise et ses avances.

- **Fond :** une seule passe, du centre vers les parois, sans les toucher.
- **Parois :** un ou plusieurs tours, avec entrée et sortie en arc. Le dernier est à la cote. La **passe à vide** repasse à la même cote.
- **Hauteur de coupe :** si la fraise est trop courte pour les parois, elles sont faites en plusieurs passes en Z et un message le dit.
- **Angles :** si l'ébauche y laisse beaucoup de matière, un message conseille une **Reprise de coins** avant.
- **Poche modifiée ensuite :** un message apparaît dans la finition ; **Reprendre les réglages de l'ébauche** la remet d'accord.

Avec deux fraises différentes et sans changeur d'outil, l'export crée un fichier par outil.

### Alésage : un trou au diamètre exact

Choisissez des cercles plus grands que la fraise. Elle descend en hélice, fait un tour à plat au fond, puis recommence plus large si le trou est grand.

- **Finition :** avec une **surépaisseur radiale**, la dernière passe se fait à pleine profondeur, au diamètre exact.
- **Correction du diamètre :** si le trou mesuré fait 0,05 mm de moins que voulu, mettez 0,05.
- **Trou existant :** donnez son diamètre, la fraise n'usine que le reste. Il doit être au moins aussi profond que l'alésage.

### Trochoïdal : une rainure en passe profonde

La fraise avance par petites boucles dans une rainure plus large qu'elle. Elle coupe toujours une faible largeur, ce qui permet une grande passe en Z.

![Rainure trochoïdale](images/trochoidal.png)

- **Position :** dans une rainure droite dessinée (la largeur est celle du dessin), sur un trait, ou à l'extérieur ou à l'intérieur d'un contour.
- **Engagement :** l'angle affiché dit combien la fraise est prise dans la matière. Il vaut 180° en pleine matière. Réduisez le **pas entre les boucles** pour le baisser.
- **Départ conseillé dans l'aluminium :** pas de 5 à 10 %, largeur de 1,3 à 2 fois le diamètre. Commencez avec une passe en Z modeste, puis augmentez.
- **Attention à l'entrée :** la descente en hélice du départ coupe à pleine largeur.
- **Détacher une pièce :** il n'y a pas de pontets. Laissez 0,2 à 0,5 mm au fond, ou finissez par un contour 2D avec pontets.

## Simuler et exporter

- **Simuler** joue le parcours. Le panneau du bas donne le temps estimé et les longueurs.
- **Matière** montre la pièce se creuser pendant la simulation. Le curseur avance et recule. La couleur du brut reste sur ce qui n'a pas été touché. Cochez **Parcours** pour garder les trajectoires par-dessus.
- **Pièce seule** cache le brut restant et les chutes dès que leur contour est découpé. Les pontets sont cachés aussi. La case est grisée si aucun contournage ne traverse le brut.
- **Comparer au STEP** (projets avec un modèle STEP) colore la pièce simulée : **vert** = conforme, **bleu** = matière restante, **rouge** = matière enlevée en trop. La case à côté règle l'écart accepté. La légende, en haut de la vue, donne la surface concernée et l'écart le plus grand. Avant la fin du programme, le bleu montre ce qu'il reste à usiner.

La comparaison se fait vue du dessus, sur la simulation : elle contrôle le programme, pas la pièce réelle (flexion, jeu, usure de l'outil). Les parois sont contrôlées avec une marge en plus de l'écart accepté : 0,1 à 0,2 mm sur une pièce de 100 × 70 mm, davantage sur un grand brut.
- Après chaque calcul, NaixonCam cherche les **déplacements rapides qui traversent la matière**. S'il y en a, ils sont dans l'onglet **Messages** : cliquez-en un pour voir l'endroit, en rouge.

La simulation suit la forme de l'outil choisi, vue du dessus. Elle ne montre ni les contre-dépouilles, ni les flancs d'un filet, ni le 4e axe. Elle ne connaît ni les brides, ni l'étau, ni le porte-outil : une simulation sans alerte ne remplace pas la vérification du montage. Sur un grand brut, les détails sont moins fins.
- Lisez l'onglet **Messages** : il signale les réglages à vérifier.
- **Post-traiter** enregistre le G-code.
- L'icône **Enregistrer**, en haut, réécrit le fichier du projet ouvert (`.json`). **Enregistrer le projet sous…** en crée un autre.

![Pièce simulée comparée au modèle STEP](images/compare.png)

## Piloter la machine

> Gardez l'arrêt d'urgence à portée de main. Faites un premier essai sans matière.

![Page Machine](images/machine.png)

**MACHINE → Configurer** choisit le contrôleur. **Simulateur** permet d'essayer sans machine (contrôleur NaixonMotion).

### NaixonMotion

Entrez l'adresse IP et le port de la carte, puis **Connecter**.

**Changement d'outil automatique** (à l'essai, testé sur simulateur seulement) : avec un magasin linéaire, le magasin et son script s'écrivent dans NaixonMotion Config. Sans script, M6 fait une pause pour un changement à la main.

### GRBL

Choisissez un profil série, puis **Connecter** et le port USB.

**Codes G ignorés** (Paramètres → Machine) : liste des codes que NaixonCam n'envoie pas à la carte, par exemple M6 et G43 que GRBL refuse. Un fichier à plusieurs outils est refusé si M6 est ignoré.

### Lancer un programme

1. **Origine machine**, puis amenez l'outil avec les boutons de déplacement.
2. Faites le zéro pièce : **X0**, **Y0**, **Z0** ou **Palpage**.
3. **Démarrer** lance le G-code du projet. **Ouvrir** charge un autre fichier.
4. **Pause** et **Arrêt** ralentissent la machine avant de l'arrêter. Après un arrêt, **Reprise** à la ligne propose de repartir avec une approche automatique.

**Bloc par bloc** attend votre accord avant chaque ligne.

Pendant un usinage, pause comprise, le projet est en lecture seule.

**Après un plantage du PC ou une coupure de courant** (à l'essai, testé en simulation seulement), NaixonCam propose au lancement suivant de reprendre le programme interrompu. Il liste ce qu'il faut vérifier ; rien ne bouge avant le dernier bouton.

Un fichier ouvert laisse la place au G-code du projet dès que vous modifiez le projet et revenez sur la page Machine.

### Boutons personnels

Les boutons sous la commande manuelle se remplacent par les vôtres, 12 au plus, en G-code ou en script Lua.

- **GRBL :** un fichier par bouton (`.lua`, `.nc`, `.ngc` ou `.gcode`), dans un répertoire choisi dans **Paramètres → Machine**. Le nom du fichier est celui du bouton, et un numéro au début donne l'ordre : `01 Broche ON.nc`. **Ajouter des exemples** en place quelques-uns.
- **NaixonMotion :** les boutons s'écrivent dans NaixonMotion Config et sont gardés dans la carte.

Une ligne `-- confirm` (ou `; confirm` en G-code) demande un second clic avant de lancer. Essayez chaque bouton à vide, outil haut.

### Palpage

Avec une plaque posée sur le brut, un palpeur fixé sur la machine, ou par effleurement. Avec un palpeur fixe, le Z0 est mis sur la table : le programme doit avoir son zéro pièce sur le **dessous** du brut.

### Caméra

Une caméra montée à côté de la broche aide à prendre le zéro pièce et à recaler une découpe sur une impression. Les caméras MindVision et les caméras USB ordinaires sont utilisables ; une mise au point fixe est conseillée.

- **NaixonMotion :** la caméra se règle et s'étalonne dans NaixonMotion Config, et elle est gardée dans la carte.
- **GRBL, FluidNC** (à l'essai, testé en simulation seulement) : **Paramètres → Caméra**, dans le PC ou dans un fichier fait avec grblConfig.

**Choix Outil / Caméra**, près des boutons de déplacement : **Caméra** déplace la machine pour amener la caméra à la place de l'outil, **Outil** fait l'inverse. Avec **Caméra**, X0 et Y0 se prennent à la croix de l'image. Z se prend toujours avec l'outil.

> Ce choix fait bouger la machine : Z monte d'abord, puis X, puis Y.

### Fiducials : découper une feuille imprimée

Les fiducials sont des cercles imprimés avec le dessin. La caméra les retrouve, et le programme suit l'impression même si la feuille est posée de travers.

1. Dans l'onglet **USINAGE**, cliquez **Fiducials**, puis les cercles imprimés dans le dessin. Trois sont conseillés. Un fiducial n'est jamais usiné.
2. Imprimez à 100 % : une mauvaise échelle est refusée.
3. Dans la page Machine, faites l'origine machine, puis cliquez **Fiducials** sous la vue. Amenez le premier cercle dans l'image et lancez la mesure. Z ne bouge pas.
4. Cliquez **Appliquer le recalage**, prenez Z0 avec l'outil, puis **Démarrer**.

Le G-code enregistré par **Post-traiter** n'est pas recalé : seul un programme lancé depuis la page Machine l'est.

### Console

La console note chaque commande, la réponse de la machine et ses changements d'état, à la milliseconde. **Enregistrer** en fait un fichier texte, à joindre à un rapport de problème. L'application de bureau écrit aussi un journal par jour : **Dossier des journaux** ouvre le dossier. Rien n'est envoyé.

### Avance

L'onglet **Avance** compare l'avance réelle à l'avance programmée. La mesure s'enregistre dans un fichier CSV.

### Maintenance

L'onglet **MAINTENANCE** compte les heures de marche des axes et de la broche tant que NaixonCam est connecté, et prévient quand un entretien est à faire. Son analyseur logique montre les entrées, les sorties et les déplacements dans le temps, à 50 ms près environ.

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
| `E` | ellipse |
| `D` | cotation |
| `T` | ajuster (ciseaux) |
| `O` / `G` | décalage / congé |
| `X` | ligne de construction |
| `Maj` | ligne orthogonale |
| `Ctrl+D` / `Ctrl+A` | dupliquer / tout sélectionner |
