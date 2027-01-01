# Installation

[English](../en/installation.md) · [Retour au README](../../README.fr.md)

## Windows (64 bits)

Deux fichiers sont proposés dans la [dernière version](https://github.com/naixon/NaixonCam/releases/latest) :

| Fichier | Usage |
|---|---|
| **NaixonCam-Setup-x.y.z.exe** | Installateur. Vous choisissez le dossier ; pas besoin de droits administrateur pour une installation par utilisateur. |
| **NaixonCam-x.y.z-portable.exe** | Version portable : se lance sans installation, par exemple depuis une clé USB. |

### Windows affiche un avertissement

Le programme n'est pas encore signé : Windows SmartScreen peut afficher « Windows a protégé votre ordinateur ». Vérifiez que le fichier vient bien de ce dépôt, puis cliquez **Informations complémentaires → Exécuter quand même**.

## Ouvrir des fichiers

L'installateur associe les fichiers `.step`, `.stp`, `.dxf` et `.svg` au programme : utilisez **Ouvrir avec** dans l'explorateur.

## Mettre à jour

NaixonCam vous prévient quand une nouvelle version est disponible. Il interroge GitHub une fois par jour au maximum ; désactivable dans **Paramètres → Mises à jour**. Rien ne s'installe tout seul.

Téléchargez le nouvel installateur et lancez-le par-dessus l'ancienne version. Avant une mise à jour, enregistrez vos projets (icône **Enregistrer**, fichier `.json`).

## Relier une machine

- **NaixonMotion** : câble réseau ; port 4002 par défaut.
- **GRBL** : USB ; installez le pilote de la puce USB-série de votre carte si Windows ne la trouve pas.
