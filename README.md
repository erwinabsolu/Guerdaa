# Guerdaa

Site vitrine de Guerdaa. Site statique (HTML et CSS, sans étape de build), déployé sur Vercel.

## Structure

- `index.html` : page d'accueil
- `mentions-legales.html` : mentions légales
- `cgv.html` : conditions générales de vente (projet à faire relire)
- `css/styles.css` : styles, d'après la charte v1.0 (crème, encre, orange, Fraunces, Manrope)
- `fonts/` : polices hébergées en local (licence OFL)
- `assets/` : logo, monogramme G, icônes

## Emplacements médias

Chaque emplacement vide porte un attribut `data-slot`. Fichiers attendus :

| Emplacement | Fichier | Format |
|---|---|---|
| `hero-1` à `hero-5` | `assets/video/hero-1.mp4` ... | vertical 9:16 |
| `collage-centre` | `assets/img/collage-centre.jpg` | vertical 9:16 |
| `collage-1` à `collage-4` | `assets/img/collage-1.jpg` ... | carré ou 4:5 |
| `methode-1` à `methode-4` | `assets/img/methode-1.jpg` ... | vertical |
| `video-histoire`, `video-expertise`, `video-equipes`, `video-clients` | `assets/video/video-histoire.mp4` ... | vertical 9:16 |
| `fondateur` | `assets/img/fondateur.png` | portrait détouré 4:5 |
| `reservation` | calendrier Calendly | intégration en ligne |

## Avant le lancement

- Préciser le régime de TVA dans les CGV, puis les faire relire
- Brancher le calendrier Calendly
- Remplacer les vidéos de coulisses par les vidéos montées (histoire, équipes, clients)
- Retirer la balise `noindex` des pages
