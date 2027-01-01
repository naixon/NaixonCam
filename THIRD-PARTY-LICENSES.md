# Third-party licenses / Licences tierces

NaixonCam includes the components below. Their full license texts are in the [licenses](licenses) folder.

NaixonCam contient les composants ci-dessous. Le texte complet de leurs licences est dans le dossier [licenses](licenses).

| Component | Version | License | Source |
|---|---|---|---|
| Electron | 33.4.11 | [MIT](licenses/electron.txt) | https://github.com/electron/electron |
| occt-import-js | 0.0.23 | [LGPL 2.1](licenses/occt-import-js.txt) | https://github.com/kovacsv/occt-import-js |
| Open CASCADE Technology (in occt-import-js) | — | [LGPL 2.1](licenses/opencascade.txt) | https://github.com/Open-Cascade-SAS/OCCT |
| three.js | 0.160.0 | [MIT](licenses/three.txt) | https://github.com/mrdoob/three.js |
| React, React DOM, Scheduler | 18.3.1 | [MIT](licenses/react.txt) | https://github.com/facebook/react |
| zustand | 4.5.5 | [MIT](licenses/zustand.txt) | https://github.com/pmndrs/zustand |
| use-sync-external-store | — | [MIT](licenses/use-sync-external-store.txt) | https://github.com/facebook/react |
| clipper-lib | 6.4.2 | [Boost 1.0](licenses/clipper-lib.txt) | https://sourceforge.net/projects/jsclipper/ |
| jsbn (in clipper-lib) | — | [BSD-style, © 2005 Tom Wu](http://www-cs-students.stanford.edu/~tjw/jsbn/LICENSE) | http://www-cs-students.stanford.edu/~tjw/jsbn/ |
| opentype.js | 1.3.4 | [MIT](licenses/opentype.txt) | https://github.com/opentypejs/opentype.js |
| tiny-inflate (in opentype.js) | 1.0.3 | [MIT](licenses/tiny-inflate.txt) | https://github.com/foliojs/tiny-inflate |
| string.prototype.codepointat (in opentype.js) | 0.2.1 | [MIT](licenses/string-codepointat.txt) | https://github.com/mathiasbynens/String.prototype.codePointAt |
| fengari | 0.1.5 | [MIT](licenses/fengari.txt) | https://github.com/fengari-lua/fengari |
| sprintf-js (in fengari) | 1.1.3 | [BSD 3-Clause](licenses/sprintf-js.txt) | https://github.com/alexei/sprintf.js |
| Koffi | 3.5.0 | [MIT](licenses/koffi.txt) | https://koffi.dev |

Electron also bundles Chromium and Node.js; their notices are in `LICENSES.chromium.html`, in the installation folder.

## Replacing the STEP library / Remplacer la bibliothèque STEP

The STEP library (`occt-import-js` with Open CASCADE Technology, LGPL 2.1) is not merged into the program. To use your own modified version, replace these two files in the installation folder, keeping their names, then restart NaixonCam:

La bibliothèque STEP (`occt-import-js` avec Open CASCADE Technology, LGPL 2.1) n'est pas fondue dans le programme. Pour utiliser votre propre version modifiée, remplacez ces deux fichiers dans le dossier d'installation, en gardant leurs noms, puis relancez NaixonCam :

- `resources/step/occt-import-js.js`
- `resources/step/occt-import-js.wasm`

Source code of the version used / Code source de la version utilisée : https://github.com/kovacsv/occt-import-js (0.0.23).
