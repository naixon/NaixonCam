# Écrire son post-processeur

Un post-processeur est un fichier Lua. NaixonCam calcule les parcours et écrit les lignes de mouvement (G0, G1, G2, G3). Tout le reste vient du fichier : début du programme, opérations, changement d'outil, broche, arrosage, fin.

Quatre formats sont livrés : **NaixonMotion**, **GRBL**, **GCode ISO ARC mm** (arcs en G2/G3) et **GCode ISO** (lignes droites seulement).

## Faire le sien

1. Onglet **USINAGE**, cliquez **Machine**, puis **Choisir le répertoire…**.
2. **Copier les modèles** y place les quatre fichiers livrés. Un fichier déjà présent n'est jamais remplacé.
3. Copiez l'un d'eux sous un autre nom et changez `post.name`.
4. Modifiez-le dans un éditeur de texte et revenez dans NaixonCam : le fichier est relu et le G-code recalculé.
5. Choisissez-le dans **Format**.

Une erreur s'affiche avec son numéro de ligne, et aucun G-code n'est exporté tant qu'elle n'est pas corrigée. Avant d'usiner, relisez le G-code et essayez-le à vide.

Le projet garde le nom du fichier, pas son contenu : pour ouvrir le projet sur un autre PC, copiez aussi le fichier.

## Options

```lua
post = {
  name = "Mon atelier",
  extension = "nc",       -- extension du fichier exporté
  decimals = 3,           -- 1 à 6
  line_numbers = false,   -- true : N10, N20…
  comments = true,        -- false : aucun commentaire
  -- arcs = true          -- true : toujours G2/G3 ; false : jamais ; absent : choix de l'utilisateur
}
```

## Fonctions du fichier

| Fonction | Appelée | Valeurs reçues |
|---|---|---|
| `program_start(p)` | au début | `title`, `safe_z`, `operations`, `tools` (`number`, `name`, `diameter`) |
| `operation_start(o)`, `operation_end(o)` | à chaque opération | `number`, `name`, `title`, `type`, `tool`, `tool_name`, `diameter`, `rpm`, `feed`, `plunge`, `z_min` |
| `tool_change(t)` | au premier outil et à chaque changement | `number`, `name`, `diameter`, `title`, `previous`, `first`, `coolant_on` |
| `spindle_on(rpm, warmup)` | au démarrage et au changement de vitesse | vitesse, attente en secondes |
| `spindle_off()` | par votre fichier | |
| `coolant(mode)` | quand l'arrosage change | `"off"`, `"mist"`, `"flood"` |
| `program_end(p)` | à la fin | comme `program_start`, plus `coolant_on` |
| `motion(line, m)` | à chaque ligne de mouvement (facultatif) | le texte, et `kind`, `x`, `y`, `z`, `f` |

`operation_start`, `operation_end` et `motion` sont facultatives ; les autres sont obligatoires.

## Fonctions fournies

- `write("…")` ajoute une ligne. Les lignes `$` (réglages GRBL) sont refusées.
- `comment("…")` ajoute un commentaire entre parenthèses.
- `retract()` écrit la remontée au Z de sécurité.
- `fmt(valeur, 3)` écrit un nombre sans zéros inutiles.
- `settings` : `units` (`"mm"` ; `"inch"` est réservé pour plus tard), `tool_changer`, `tool_table`, `arcs`, `safe_z`, `warmup`.

Si `write` déplace la machine (G53, G28, X, Y, Z…), NaixonCam va ensuite d'abord en X et Y à la hauteur où vous l'avez laissée, puis descend. **Laissez donc toujours l'outil en haut**, et revenez en `G90` après un `G91`.

## Exemple : finir en haut de la machine

```lua
function program_end(p)
  write("")
  if p.coolant_on then coolant("off") end
  spindle_off()
  write("G53 G0 Z0")
  write("G53 G0 X0 Y0")
  write("M30")
end
```
