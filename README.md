# Eurorack Designer

Dessinez les faces avant de vos modules Eurorack directement dans le navigateur, sur ordinateur ou sur mobile :

- largeur en HP (tableau des largeurs réelles Doepfer), formats 3U et 1U, trous de fixation M3 placés automatiquement ;
- jacks 3,5 et 6,35 mm, MIDI DIN, alimentation DC, potentiomètres (capuchons au choix), encodeurs, faders, inverseurs, interrupteurs on/off, boutons, LED, barres de LED, VU-mètre, écran OLED, découpes, textes, logos SVG/PNG, à glisser-déposer avec aimantation et rotation ;
- alertes de chevauchement, y compris l'encombrement des composants derrière la plaque ;
- 14 polices, dont plusieurs au style des synthés vintage ;
- aperçu réaliste et vue 3D (aluminium, noir, blanc ou MDF), avec les modèles 3D réels des composants ;
- banque de symboles à graver (masse, formes d'onde, filtres, jack, casque…) et recherche parmi 1 600 icônes Lucide ;
- image de référence en filigrane, pour décalquer un agencement existant ;
- import d'un panneau SVG existant (fabricants open source) converti en éléments modifiables ;
- bibliothèque de modules, import/export en .json, annuler/rétablir ;
- export SVG 1:1 en mm pour la découpe et la gravure laser (textes convertis en tracés), DXF pour un fabricant, G-code pour une fraiseuse ;
- rack virtuel pour organiser ses modules, et générateur de rails ;
- thèmes jour, nuit et phosphore.

**▶ Utiliser l'app : https://meutedechien.github.io/eurorack-panel/**

## Aperçu

L'éditeur : cotes, trous de fixation M3 placés automatiquement, rouge pour la découpe et bleu pour la gravure.

![L'éditeur en vue plan](captures/plan.png)

La vue 3D, avec les modèles réels des composants et le matériau du panneau.

![Vue 3D du module](captures/3d.png)

Le rack : les modules enregistrés se posent et se glissent d'une rangée à l'autre, aimantés au HP.

![Vue rack](captures/rack.png)

Une seule page HTML, sans installation ni serveur. Pour la modifier, forkez le dépôt et éditez `index.html`.

Licence MIT.

## Crédits

Les modèles 3D des composants (dossier `models/`) proviennent de la bibliothèque [Jolin](https://jolin.tech/componentslibrary), sous licence CC BY 4.0. Ils ont été convertis et allégés pour le web.

Les icônes de la recherche viennent de [Lucide](https://lucide.dev) (licence ISC), chargées depuis jsDelivr à la demande.

Pour les caractéristiques des modules du commerce (largeur en HP, profondeur, visuels de panneaux), la référence est [ModularGrid](https://modulargrid.net/) : consultation manuelle, l'application ne fait aucune récupération automatique. Les cotes du format suivent le standard Doepfer A-100.
