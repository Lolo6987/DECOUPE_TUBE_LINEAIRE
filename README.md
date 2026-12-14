# Découpe linéaire

Outil web d'optimisation de découpe linéaire : on saisit des longueurs et des quantités à débiter dans des barres de longueur fixe, et l'appli propose les découpes qui minimisent les chutes.

Port JavaScript de la macro VBA « Découpe » (classeur Decouli). Sans dépendance ni étape de build ; installable comme application sur téléphone, tablette et ordinateur, et utilisable hors ligne.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (HTML, CSS et JavaScript dans un seul fichier) |
| `manifest.webmanifest` | Manifeste d'application : nom, couleurs, icônes |
| `sw.js` | Service worker : installation et mode hors ligne |
| `icons/` | Icônes (SVG, PNG 192 et 512, maskable, Apple, favicon) |

## Publication avec GitHub Pages

Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Mise à jour

Après une modification, changer `VERSION` dans `sw.js` pour que les appareils déjà installés récupèrent la nouvelle version.
