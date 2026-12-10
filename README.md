# Guerdaa (redirigé vers MUZVI)

Depuis le 10 décembre 2026, la marketplace s'appelle MUZVI et vit sur https://www.muzvi.com (repo erwinabsolu/muzvi). Ce dépôt ne sert plus qu'à rediriger guerdaa.com vers muzvi.com.

---

# Guerdaa

Marketplace de créatrices UGC qui vivent avec une maladie chronique (endométriose, SOPK, adénomyose, maladies auto-immunes…), en français, pour le marché français. Version bêta.

Site statique (HTML et CSS, sans étape de build), déployé sur Vercel.

## Fichiers

- `index.html` : la marketplace (accueil, page créatrices, page marques et catalogue)
- `mentions-legales.html` : mentions légales (identité de l’éditeur, hébergeur)
- `confidentialite.html` : politique de confidentialité (RGPD)
- `fonts/` : Plus Jakarta Sans pour la marketplace, Fraunces et Manrope pour la page de mentions légales (licence OFL)
- `assets/supabase.js` : client Supabase (v2.45.4), hébergé sur le site
- `css/styles.css` : styles de la page de mentions légales

## Fonctionnement

- Inscription créatrice : la vidéo va dans le bucket privé `ugc-videos` (dossier `en_attente/`), le profil dans la table `ugc_creatrices` avec le statut `en_attente`.
- Publier un profil : passer `statut` à `publie` dans Supabase. Seuls les profils publiés sont visibles, sans leur e-mail.
- Catalogue vide : les marques laissent leur contact pour un accès anticipé (table `ugc_marques`, `creatrice_cliquee = early_access`).
- Catalogue rempli : la marque clique sur « Voir le contact », laisse entreprise, SIRET et e-mail pro, puis paie 99 € par mois par lien Stripe (`client_reference_id` = id de la ligne `ugc_marques`).
- Mesure : PostHog (événements `profil_cree`, `visite_marques`, `clic_voir_contact`, `acces_anticipe`, `vers_paiement`).

## Engagements de la politique de confidentialité

- Supprimer un profil (ligne et vidéo) dans les 30 jours suivant la demande de la créatrice
- Supprimer sous 30 jours les profils refusés à la relecture
- Marques : 3 ans après l'abonnement ; accès anticipé : 3 ans sans échange ; factures 10 ans

## Avant d'ouvrir le paiement

- Passer le lien Stripe du mode test au mode réel (`CFG.pay` dans `index.html`)
- Modèle de contrat de cession de droits promis aux marques
