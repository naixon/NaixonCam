# Changelog / Versions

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
