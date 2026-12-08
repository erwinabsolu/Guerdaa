# Guerdaa

Site vitrine de Guerdaa. Site statique (HTML et CSS, sans étape de build), déployé sur Vercel.

## Structure

- `index.html` : page d'accueil
- `mentions-legales.html` : mentions légales (champs entre crochets à compléter)
- `cgv.html` : conditions générales de vente (projet à faire relire)
- `css/styles.css` : styles, d'après la charte v1.0 (crème, encre, orange, Fraunces, Manrope)
- `fonts/` : polices hébergées en local (licence OFL)
- `assets/` : logo, monogramme G, icônes

## Emplacements médias

Chaque emplacement vide porte un attribut `data-slot`. Fichiers attendus :

| Emplacement | Fichier | Format |
|---|---|---|
| `hero-1` à `hero-3` | `assets/video/hero-1.mp4` ... | vertical 9:16 |
| `planche-01` à `planche-15` | `assets/video/planche-01.mp4` ... | vertical 9:16 |
| `coulisses` | `assets/video/coulisses.mp4` | horizontal 16:9 |
| `fondateur` | `assets/img/fondateur.jpg` | portrait 4:5 |
| `temoignage-1`, `temoignage-2` | `assets/video/temoignage-1.mp4` ... | vertical 9:16 |
| `reservation` | lien du calendrier | Calendly |

## Avant le lancement

- Compléter les champs entre crochets des mentions légales et des CGV, puis faire relire les CGV
- Brancher le calendrier Calendly
- Écrire le texte « Qui vous filme »
- Ajouter les vidéos et la photo
- Retirer la balise `noindex` des pages
