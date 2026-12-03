# NDIAYE DIGITAL — Architecture immersive

Site vitrine architectural premium avec narration au défilement (scrollytelling), identité noire et or et mise en page responsive.

## Fonctionnalités
- Accueil cinématique plein écran
- Parcours en quatre scènes synchronisées au défilement
- Galerie, vision architecturale et approche projet
- Navigation mobile, animations d'apparition et respect de `prefers-reduced-motion`
- HTML, CSS et JavaScript natifs : aucune compilation nécessaire

## Publication
Le workflow GitHub Actions `.github/workflows/pages.yml` publie le site depuis la branche `main`.

URL prévue : https://ameth9ndiaye535-a11y.github.io/ndiaye-batiment-scroll/

Si GitHub Pages n'est pas activé automatiquement, ouvrir **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## À personnaliser avant usage commercial
Les images sont des photos d'ambiance distantes provenant d'Unsplash. Elles ne représentent pas des réalisations vérifiées de NDIAYE DIGITAL. Les remplacer par des photos autorisées de projets réels et ajouter les coordonnées de contact confirmées.

## État technique
Cette première version utilise des images et des transformations CSS pilotées par le scroll. Ce n'est pas encore une véritable scène 3D avec caméra libre. Pour reproduire un déplacement de caméra réel à travers un bâtiment, il faudra intégrer un modèle 3D GLB/GLTF ou une séquence de rendu dédiée.
