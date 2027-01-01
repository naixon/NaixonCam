# Changelog / Versions

## 1.2.0

Version 1.1.0 was never published: if you come from 1.0.1, its changes below are new for you too. / La 1.1.0 n'a jamais été publiée : si vous venez de la 1.0.1, ses nouveautés, plus bas, sont aussi pour vous.

**English**

- **Fiducials:** to cut out a printed sheet, choose the printed circles in the drawing (**MACHINING → Fiducials**). On the Machine page, the camera measures them and the program is aligned with the print. NaixonMotion, GRBL and FluidNC.
- **Camera on the machine:** new **Tool / Camera** choice next to the jog buttons. With **Camera**, X0 and Y0 are set at the cross of the image. The camera can be shown in the 3D view, and its light can be switched by an output of the NaixonMotion board.
- Cameras: ordinary USB cameras can be used, besides MindVision ones. With GRBL and FluidNC, cameras are set up in **Parameters → Camera**, or in a file made with grblConfig.
- The **Camera…** window is removed: it is replaced by the Tool / Camera choice and the fiducials.
- New **Adaptive** button: a new roughing toolpath that limits how much the cutter is engaged in the material.
- 2D Profile: new **Continuous helix** descent, without a stop at each level.
- 2D Profile with a vertical plunge: the tool now lifts straight up at the end, **also in existing projects**. Before, it first moved away from the wall and could cut into the material next to it. The old move is an option in the **Entry** tab.
- Pocket: a pocket now passes over the holes in its floor instead of going around them. In an existing project, click the pocket contour twice again.
- STEP: in some older projects, pockets did not find their open sides. Fixed when the project is opened.
- **Resume after a crash:** if the PC or the power fails during a program, NaixonCam offers to resume it at the next start, after a list of checks.
- Change of tool by hand: the machine can go to a position you choose, and a window says which tool to fit.
- Continuous jog: the movement now stops reliably when the button is released or the window loses focus. With GRBL and soft limits on (`$20=1`), it is no longer refused. The 100 mm step is removed.
- New **MAINTENANCE** tab: running hours, maintenance jobs and log, and a simple logic analyser for the inputs, outputs and axes (CSV and VCD export).
- NaixonMotion: **stock probing marks** placed on the stock, which the camera can check one by one. Automatic probing is not available yet.
- NaixonMotion: the buttons stored in the board are read again if a reply is lost.
- Sketch: the sketch tools now take the place of the ribbon at the top. Dragging a side moves it and stretches its neighbours; the whole shape moves only when it is fully selected.
- Sketch: joined lines and arcs stay joined when a dimension changes.
- Sketch: fillets also work with arcs, and several corners share one dimension (`3× R2`).
- Sketch: a project saved with an open sketch no longer loses access to it.
- New **Export DXF** for sketches.
- **Save** writes to the open project file; new **Save the project as…** button.
- 3D view without perspective, with a button under the view.
- Automatic daily log files for support, kept 30 days on the PC. Nothing is sent: **Machine → Console → Log folder**.
- New **About** button with the version number.

*Tried in simulation only so far, not on a real machine:* adaptive roughing, continuous helix, resume after a crash, camera and fiducials with GRBL and FluidNC, continuous jog with GRBL soft limits, camera check of the probing marks, ordinary USB cameras. Make a first run without material.

**Français**

- **Fiducials :** pour découper une feuille imprimée, choisissez dans le dessin les cercles imprimés (**USINAGE → Fiducials**). Dans la page Machine, la caméra les mesure et le programme est recalé sur l'impression. NaixonMotion, GRBL et FluidNC.
- **Caméra sur la machine :** nouveau choix **Outil / Caméra** près des boutons de déplacement. Avec **Caméra**, X0 et Y0 se prennent à la croix de l'image. La caméra peut s'afficher dans la vue 3D, et sa lumière être commandée par une sortie de la carte NaixonMotion.
- Caméras : les caméras USB ordinaires sont utilisables, en plus des MindVision. Avec GRBL et FluidNC, les caméras se règlent dans **Paramètres → Caméra**, ou dans un fichier fait avec grblConfig.
- La fenêtre **Caméra…** est supprimée : le choix Outil / Caméra et les fiducials la remplacent.
- Nouveau bouton **Ébauche adaptative** : un nouveau parcours d'ébauche qui limite l'engagement de la fraise dans la matière.
- Contour 2D : nouvelle descente en **Hélice continue**, sans arrêt à chaque niveau.
- Contour 2D avec plongée verticale : l'outil remonte maintenant tout droit à la fin, **aussi dans les projets existants**. Avant, il s'écartait d'abord de la paroi et pouvait entamer la matière voisine. L'ancien mouvement reste en option dans l'onglet **Entrée**.
- Poche : une poche passe maintenant au-dessus des trous de son fond au lieu de les contourner. Dans un projet existant, recliquez deux fois le contour de la poche.
- STEP : dans certains anciens projets, les poches ne trouvaient pas leurs côtés ouverts. Corrigé à l'ouverture du projet.
- **Reprise après un plantage :** si le PC ou le courant s'arrête pendant un programme, NaixonCam propose de le reprendre au lancement suivant, après une liste de vérifications.
- Changement d'outil à la main : la machine peut aller à une position choisie, et une fenêtre indique l'outil à monter.
- Déplacement continu : le mouvement s'arrête maintenant à coup sûr quand le bouton est relâché ou que la fenêtre perd le focus. Avec GRBL et les limites logicielles actives (`$20=1`), il n'est plus refusé. Le pas de 100 mm est retiré.
- Nouvel onglet **MAINTENANCE** : heures de marche, entretiens et journal, et un analyseur logique simple des entrées, sorties et axes (export CSV et VCD).
- NaixonMotion : **repères de palpage** posés sur le brut, que la caméra peut contrôler un par un. Le palpage automatique n'est pas encore disponible.
- NaixonMotion : les boutons gardés dans la carte sont relus si une réponse se perd.
- Esquisse : les outils d'esquisse prennent maintenant la place du bandeau du haut. Tirer un côté le déplace et étire ses voisins ; toute la forme ne bouge que si elle est entièrement sélectionnée.
- Esquisse : les lignes et les arcs joints restent joints quand une cote change.
- Esquisse : le congé marche aussi avec les arcs, et plusieurs coins partagent une seule cote (`3× R2`).
- Esquisse : un projet enregistré avec une esquisse ouverte n'en perd plus l'accès.
- Nouvel **Exporter DXF** pour les esquisses.
- **Enregistrer** réécrit le fichier du projet ouvert ; nouveau bouton **Enregistrer le projet sous…**.
- Vue 3D sans perspective, par un bouton sous la vue.
- Journaux automatiques, un par jour, pour le support, gardés 30 jours sur le PC. Rien n'est envoyé : **Machine → Console → Dossier des journaux**.
- Nouveau bouton **À propos** avec le numéro de version.

*Essayé en simulation seulement pour l'instant, pas sur une vraie machine :* ébauche adaptative, hélice continue, reprise après un plantage, caméra et fiducials avec GRBL et FluidNC, déplacement continu avec les limites logicielles de GRBL, contrôle des repères de palpage à la caméra, caméras USB ordinaires. Faites un premier essai sans matière.

## 1.1.0 (not published / non publiée)

**English**

- NaixonCam now tells you when a new version is available, with a download link. It asks GitHub once a day at most; you can turn it off in **Parameters > Updates**. Nothing installs by itself.
- GRBL: a G-code file opened on the Machine page is now shown in the 3D view.
- GRBL: files with M6 and G43 H (Fusion 360 posts for example) no longer stop in HOLD with error 20. The codes to leave out are listed per machine in **Parameters > Machine > Ignored G-codes** (M6, G43, H and T by default for GRBL) and can be changed. If M6 is ignored, a file with several tools is refused before starting.
- GRBL: much faster sending when the board reports its buffer (Bf), and use of the larger buffer of ESP32 boards.
- GRBL: a board that restarts when the port opens no longer shifts the replies by a few lines.
- Feed tab: the measurement can be saved to a CSV file (time, position, actual and programmed feed, G-code line).
- **GRBL, resume at a line:** the current line now follows the tool. Before, it could be up to 16 blocks ahead, and resuming after a stop could skip some moves.
- Machine page: while a program runs, the rest of the toolpath stays visible, dimmed.
- STEP model: the orientation is locked as soon as the project contains an operation; the stock dimensions can still be changed. Undo and redo now also restore the orientation of the part.
- Stock: the part can be centred in the stock, or placed with your own margins on each side. The part and its toolpaths do not move; the G-code follows the program zero chosen on the stock. With a STEP model, "Fit to shapes" no longer moves the shapes away from the part. A project saved with margins must be opened with 1.1.0 or later: older versions ignore them.
- While a program runs or is paused, the project is read-only: no toolpath can be changed or added until it ends.
- Machine page: **Start** waits until the toolpaths are recalculated. Before, starting right after a change could run the previous toolpath.
- NaixonMotion, automatic tool change with a linear magazine (experimental, tested on the simulator only): the magazine and a Lua script are written with NaixonMotion Config and stored in the board. At each M6, NaixonCam waits for the machine to finish, runs the script, then carries on with the program. Without a script, M6 still pauses for a change by hand.
- Machine page: the buttons under the manual command can be customized, up to 12, with G-code or a Lua script. NaixonMotion: written in NaixonMotion Config and stored in the board. GRBL: one file per button in a folder on the PC, chosen in **Parameters > Machine**.
- STEP model: new **Draft** button in the PART tab. It colours the faces the tool reaches from above, the vertical sides, and the faces it cannot reach.
- Tool library: **Ø correction** for tools that do not cut at their exact diameter. Type the wanted size and the measured size, and every operation using that tool follows.
- New **Finishing** operation: brings the floor and the walls of a pocket to size with their own tool and feeds. The pocket can now leave material on the floor too.
- **Measure** (I key) redone: points, edges, circles, holes and faces of the STEP model, with diameter, depth, area, thickness, centre distance (centre / min / max), ΔX ΔY ΔZ and angle. The dimensions are drawn on the part; click a value to copy it.
- Pocket: no more small islands of material left in the corners with a large stepover or a sharp angle.
- Pocket, back-and-forth: crests left against the walls are removed, and in one-way mode the entry ramp is now cut to full depth.
- Pocket, adaptive: with an 80 % stepover or more, a link could cut into the corner of an island.
- Simulation: new **Material** option, which shows the part being cut in 3D. **Part only** hides the remaining stock.
- Simulation: **Compare to STEP** colours the simulated part: within tolerance, material left, cut too deep.
- NaixonCam now warns when a rapid move goes through material. Click the message to see the place.
- Sketch: new drawing tools, **arc by centre**, **ellipse** and **polygon from one side**. The construction line can be turned on before drawing. The scissors menu is now called **Modify**.
- Sketch: a point dropped on another shape's point is now **linked** to it: both shapes move together until you release them. This can be turned off.
- Sketch: the number of **degrees of freedom** left is shown, and fully fixed shapes turn green.
- Sketch: new **Display** menu (marks and links, dimensions, points, grid) and new **Cancel sketch** button.
- Sketch: right-click finishes the shape or leaves the tool. Dashed alignment lines from hovered points, horizontal and vertical marks on rectangles, and any point of a moved shape snaps to other shapes. The sketch colours can be changed in the settings.
- Sketch: new **Text** tool, with the fonts installed on the computer. The letters can be engraved, hollowed out or left standing out.
- Sketch: the **origin** is now visible. A corner, end or centre dragged onto it snaps and stays **anchored** there until you release it.
- Sketch, **Modify** menu: **offset**, **fillet** and **chamfer**, corner by corner or on all corners, on rectangles, polygons, polylines and lines.
- Sketch, new **Repeat** menu: **mirror**, **circular pattern** and **rectangular pattern**, with a live preview.
- Sketch: the axes of an ellipse, the angle of an arc, and the size of a polygon across flats or corners can be dimensioned. A polygon snaps to the horizontal or vertical while drawing, shows **H** or **V**, and stays that way when dragged.
- Sketch: changing a dimension between two shapes no longer changes the others (two holes dimensioned from the same side, for example). The other dimensions of a shape now follow it when a value moves it.
- Sketch: the length of a polygon side can now be changed by its dimension.
- Sketch: digits typed quickly while drawing are no longer lost.
- Sketch dimensions are faster: click, type, Enter. The dimension places itself outside the shape. Double-click a dimension to change it. Values accept calculations (`50/2`). A length, width, height or diameter typed while drawing becomes a dimension.
- Sketch dimensions now hold when you drag a shape with the mouse. Only what is not dimensioned changes; a fully dimensioned shape moves as a block.
- New operation **Boring**: enlarges a hole to any diameter with an end mill, in a helix, with a finishing pass at the exact diameter, a diameter correction and an optional spring pass.
- New operation **Trochoidal slotting**: the tool advances in small loops in a slot wider than itself, or along a contour. The tool engagement is shown, and deep passes become possible in aluminium.
- Post-processors are now Lua files: NaixonMotion, GRBL, GCode ISO ARC mm and GCode ISO are included, and you can write your own in a folder of your PC.
- LinuxCNC is removed from the output formats and from the controllers. Projects that used it open with GCode ISO ARC mm.
- Pockets: the tool can stay down between passes and levels, moving through the area already machined, and passes are joined by tangent arcs instead of right angles. Concentric pockets can start from the centre. These options are on for new pockets; existing projects keep their toolpaths. Also available for facing, and for profiles with an arc entry (tool down).
- The 4th axis is disabled until it has been tested on a real machine. A project that uses it still opens, but produces no G-code.

**Français**

- NaixonCam prévient maintenant quand une nouvelle version est disponible, avec un lien de téléchargement. Il interroge GitHub une fois par jour au maximum ; désactivable dans **Paramètres > Mises à jour**. Rien ne s'installe tout seul.
- GRBL : un fichier G-code ouvert dans la page Machine s'affiche maintenant dans la vue 3D.
- GRBL : les fichiers avec M6 et G43 H (posts Fusion 360 par exemple) ne s'arrêtent plus en HOLD avec l'erreur 20. Les codes à ne pas envoyer se règlent par machine dans **Paramètres > Machine > Codes G ignorés** (M6, G43, H et T d'origine pour GRBL). Si M6 est ignoré, un fichier à plusieurs outils est refusé avant le départ.
- GRBL : envoi bien plus rapide quand la carte donne l'état de son tampon (Bf), et utilisation du tampon plus grand des cartes ESP32.
- GRBL : une carte qui redémarre à l'ouverture du port ne décale plus les réponses de quelques lignes.
- Onglet Avance : la mesure s'enregistre dans un fichier CSV (temps, position, avance réelle et programmée, ligne de G-code).
- **GRBL, reprise à une ligne :** la ligne en cours suit maintenant l'outil. Avant, elle pouvait avoir jusqu'à 16 blocs d'avance, et une reprise après un arrêt pouvait sauter des mouvements.
- Page Machine : pendant un programme, le reste du parcours reste visible, en estompé.
- Modèle STEP : l'orientation est verrouillée dès que le projet contient une opération ; les dimensions du brut restent modifiables. Annuler et rétablir remettent aussi la pièce dans son orientation.
- Brut : la pièce peut être centrée dans le brut, ou placée avec vos propres marges de chaque côté. La pièce et ses parcours ne bougent pas ; le G-code suit le zéro pièce choisi sur le brut. Avec un modèle STEP, « Ajuster aux formes » ne décale plus les formes par rapport à la pièce. Un projet enregistré avec des marges doit être ouvert avec la 1.1.0 ou plus : les versions précédentes les ignorent.
- Pendant un usinage, pause comprise, le projet est en lecture seule : aucun parcours ne peut être modifié ou ajouté avant la fin.
- Page Machine : **Démarrer** attend la fin du calcul des parcours. Avant, un démarrage juste après une modification pouvait lancer l'ancien parcours.
- NaixonMotion, changement d'outil automatique avec un magasin linéaire (à l'essai, testé sur simulateur seulement) : le magasin et un script Lua s'écrivent dans NaixonMotion Config et sont gardés dans la carte. À chaque M6, NaixonCam attend que la machine ait fini, exécute le script, puis continue le programme. Sans script, M6 fait toujours une pause pour un changement à la main.
- Page Machine : les boutons sous la commande manuelle sont personnalisables, 12 au plus, avec du G-code ou un script Lua. NaixonMotion : écrits dans NaixonMotion Config et gardés dans la carte. GRBL : un fichier par bouton dans un répertoire du PC, choisi dans **Paramètres > Machine**.
- Modèle STEP : nouveau bouton **Dépouille** dans l'onglet PIÈCE. Il colore les faces que la fraise atteint par le dessus, les tranches, et les faces qu'elle ne peut pas atteindre.
- Bibliothèque d'outils : **Correction du Ø** pour les fraises qui ne sont pas à la cote. On tape la cote voulue et la cote mesurée, et toutes les opérations avec cet outil suivent.
- Nouvelle opération **Finition** : met à la cote le fond et les parois d'une poche, avec sa propre fraise et ses avances. La poche peut maintenant laisser aussi de la matière au fond.
- **Mesurer** (touche I) refait : points, arêtes, cercles, trous et faces du modèle STEP, avec diamètre, profondeur, surface, épaisseur, entraxe (centre / mini / maxi), ΔX ΔY ΔZ et angle. Les cotes sont tracées sur la pièce ; un clic sur une valeur la copie.
- Poche : plus de petits îlots de matière dans les angles avec un grand recouvrement latéral ou un angle aigu.
- Poche en aller-retour : les crêtes contre les parois sont enlevées, et en sens unique la zone de la rampe d'entrée est maintenant mise à profondeur.
- Poche adaptative : avec un recouvrement latéral de 80 % ou plus, une liaison pouvait mordre l'angle d'un îlot.
- Simulation : nouvelle option **Matière**, qui montre la pièce se creuser en 3D. **Pièce seule** cache le brut restant.
- Simulation : **Comparer au STEP** colore la pièce simulée : conforme, matière restante, matière enlevée en trop.
- NaixonCam prévient maintenant quand un déplacement rapide traverse la matière. Cliquez le message pour voir l'endroit.
- Esquisse : nouveaux tracés, **arc par le centre**, **ellipse** et **polygone par un côté**. La ligne de construction peut s'activer avant de tracer. Le menu des ciseaux s'appelle maintenant **Modifier**.
- Esquisse : un point posé sur celui d'une autre forme y est maintenant **lié** : les deux formes bougent ensemble jusqu'à ce qu'on les libère. Cela peut se désactiver.
- Esquisse : le nombre de **degrés de liberté** restants est affiché, et les formes entièrement fixées passent au vert.
- Esquisse : nouveau menu **Affichage** (repères et liens, cotes, points, grille) et nouveau bouton **Annuler l'esquisse**.
- Esquisse : le clic droit termine la forme ou quitte l'outil. Pointillés d'alignement au passage sur un point, repères horizontal et vertical sur les rectangles, et accroche de tous les points d'une forme déplacée. Les couleurs de l'esquisse se règlent dans les paramètres.
- Esquisse : nouvel outil **Texte**, avec les polices installées sur l'ordinateur. Les lettres peuvent être gravées, creusées ou laissées en relief.
- Esquisse : l'**origine** est maintenant visible. Un sommet, une extrémité ou un centre glissé dessus s'y accroche et y reste **ancré** jusqu'à ce qu'on le libère.
- Esquisse, menu **Modifier** : **décalage**, **congé** et **chanfrein**, coin par coin ou sur tous les coins, pour les rectangles, polygones, polylignes et lignes.
- Esquisse, nouveau menu **Répétition** : **symétrie**, **répétition circulaire** et **répétition rectangulaire**, avec aperçu en direct.
- Esquisse : les axes d'une ellipse, l'angle d'un arc et la taille d'un polygone sur plats ou sur sommets se cotent. Un polygone se cale à l'horizontale ou à la verticale pendant le tracé, affiche **H** ou **V**, et le reste quand on le tire.
- Esquisse : changer une cote entre deux formes ne change plus les autres (deux trous cotés depuis le même côté, par exemple). Les autres cotes d'une forme la suivent maintenant quand une valeur la déplace.
- Esquisse : la longueur d'un côté de polygone se change maintenant par sa cote.
- Esquisse : les chiffres tapés vite pendant un tracé ne se perdent plus.
- Cotation d'esquisse plus rapide : un clic, la valeur, Entrée. La cote se place seule à l'extérieur de la forme. Un double-clic sur une cote change sa valeur. Les cases acceptent les calculs (`50/2`). Une longueur, une largeur, une hauteur ou un diamètre tapé en dessinant devient une cote.
- Les cotes d'une esquisse tiennent quand on tire une forme à la souris. Seul ce qui n'est pas coté change ; une forme entièrement cotée se déplace d'un bloc.
- Nouvelle opération **Alésage** : agrandit un trou à n'importe quel diamètre avec une fraise, en hélice, avec une finition au diamètre exact, une correction de diamètre et une passe à vide en option.
- Nouvelle opération **Rainurage trochoïdal** : la fraise avance par petites boucles dans une rainure plus large qu'elle, ou le long d'un contour. L'engagement de la fraise est affiché, et une passe profonde devient possible dans l'aluminium.
- Les post-processeurs sont maintenant des fichiers Lua : NaixonMotion, GRBL, GCode ISO ARC mm et GCode ISO sont livrés, et vous pouvez écrire les vôtres dans un répertoire du PC.
- LinuxCNC est retiré des formats de sortie et des contrôleurs. Les projets qui l'utilisaient s'ouvrent en GCode ISO ARC mm.
- Poches : l'outil peut rester baissé entre les passes et entre les niveaux, en passant par la zone déjà usinée, et les passes sont reliées par des arcs tangents au lieu d'angles droits. Une poche concentrique peut partir du centre. Ces options sont cochées pour les nouvelles poches ; les projets existants gardent leurs parcours. Disponible aussi en surfaçage, et en contour avec entrée en arc (outil baissé).
- Le 4e axe est désactivé tant qu'il n'a pas été essayé sur une vraie machine. Un projet qui l'utilise s'ouvre toujours, mais ne produit pas de G-code.

## 1.0.1

**English**

- **Important fix, 4th axis:** the angle of contours picked on the side of the bar was not saved with the project. After reopening it, the G-code used A0 instead of the right angle, with no warning. 3-axis projects are not affected.
- Projects with a 4th axis saved with 1.0.0 do not contain this angle: select the side faces again before generating the G-code.

**Français**

- **Correction importante, 4e axe :** l'angle des contours pris sur le côté de la barre n'était pas enregistré avec le projet. Après réouverture, le G-code utilisait A0 au lieu du bon angle, sans avertissement. Les projets 3 axes ne sont pas concernés.
- Les projets 4e axe enregistrés avec la 1.0.0 ne contiennent pas cet angle : resélectionnez les faces de côté avant de générer le G-code.

## 1.0.0

**English** — First public release.

- Import of STEP parts (2.5D) and DXF drawings.
- Sketch on the stock with snaps, guides, dimensions and an over-constraint warning.
- Operations: facing, 2D pocket, 2D profile, engraving, drilling, thread milling, chamfer, corner rest machining.
- Simulation, estimated time, and G-code for GRBL, LinuxCNC and Mach3.
- Machine control: NaixonMotion, GRBL and LinuxCNC, with a built-in simulator, probing and a console log.
- 8 languages.

**Français** — Première version publique.

- Import de pièces STEP (2.5D) et de dessins DXF.
- Esquisse sur le brut avec accroches, guides, cotes et avertissement de surcontrainte.
- Opérations : surfaçage, poche 2D, contour 2D, gravure, perçage, filetage, chanfrein, reprise de coins.
- Simulation, temps estimé et G-code pour GRBL, LinuxCNC et Mach3.
- Pilotage de la machine : NaixonMotion, GRBL et LinuxCNC, avec simulateur intégré, palpage et console.
- 8 langues.
